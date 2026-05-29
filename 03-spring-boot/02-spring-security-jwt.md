# Spring Security & JWT — Deep Dive

> [!WARNING]
> Security is the highest-signal topic at Razorpay, PhonePe, and CRED. A candidate who can explain the security filter chain, JWT revocation tradeoffs, and token storage vulnerabilities will immediately stand out. Most candidates know how to configure it — very few understand the internals.

---

## 1. Spring Security Architecture

### The Filter Chain Model

Spring Security operates as a chain of `javax.servlet.Filter` implementations. Every HTTP request passes through this chain before reaching your controller.

```
HTTP Request
     │
     ▼
┌─────────────────────────────────────────────────────┐
│  DelegatingFilterProxy  (registered in servlet context)│
│         │ delegates to                               │
│  FilterChainProxy                                   │
│         │                                           │
│  Matches request to SecurityFilterChain             │
│         │                                           │
│  ┌──────▼──────────────────────────────────────┐   │
│  │          SecurityFilterChain                │   │
│  │                                             │   │
│  │  1. DisableEncodeUrlFilter                  │   │
│  │  2. WebAsyncManagerIntegrationFilter        │   │
│  │  3. SecurityContextHolderFilter             │   │
│  │  4. HeaderWriterFilter                      │   │
│  │  5. CorsFilter                              │   │
│  │  6. CsrfFilter                              │   │
│  │  7. LogoutFilter                            │   │
│  │  8. JwtAuthenticationFilter (custom)        │   │
│  │  9. UsernamePasswordAuthenticationFilter    │   │
│  │  10. DefaultLoginPageGeneratingFilter       │   │
│  │  11. BasicAuthenticationFilter              │   │
│  │  12. RequestCacheAwareFilter                │   │
│  │  13. SecurityContextHolderAwareRequestFilter│   │
│  │  14. AnonymousAuthenticationFilter          │   │
│  │  15. SessionManagementFilter                │   │
│  │  16. ExceptionTranslationFilter             │   │
│  │  17. AuthorizationFilter                    │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
     │
     ▼
DispatcherServlet → Controller
```

### Key Filters Explained

| Filter | Position | Role |
|--------|----------|------|
| `SecurityContextHolderFilter` | Early | Loads `SecurityContext` from repository into `SecurityContextHolder` (ThreadLocal) |
| `CsrfFilter` | After CORS | Validates CSRF token for state-changing requests |
| `JwtAuthenticationFilter` | Before `UsernamePasswordAuthenticationFilter` | Custom: validates JWT, populates SecurityContext |
| `UsernamePasswordAuthenticationFilter` | Middle | Handles `/login` form submissions |
| `ExceptionTranslationFilter` | Late | Catches `AuthenticationException` → 401, `AccessDeniedException` → 403 |
| `AuthorizationFilter` | Last | Final authorization check before reaching controller |

> [!NOTE]
> `ExceptionTranslationFilter` catches exceptions thrown by `AuthorizationFilter`. It distinguishes between unauthenticated requests (`AuthenticationException` → redirect to login or 401) and authenticated but unauthorized requests (`AccessDeniedException` → 403). This is why you see 401 vs 403 behavior.

---

## 2. Authentication vs Authorization

### Authentication Flow

```
Request with credentials
        │
        ▼
AuthenticationFilter.attemptAuthentication()
        │ creates UsernamePasswordAuthenticationToken (unauthenticated)
        ▼
AuthenticationManager (interface)
        │ delegates to
        ▼
ProviderManager (implements AuthenticationManager)
        │ iterates through registered AuthenticationProviders
        ▼
AuthenticationProvider.authenticate(Authentication)
        │ (e.g., DaoAuthenticationProvider → calls UserDetailsService)
        ▼
UserDetailsService.loadUserByUsername(String username)
        │ returns UserDetails (username, password hash, authorities)
        ▼
PasswordEncoder.matches(rawPassword, encodedPassword)
        │
        ▼
Returns fully populated UsernamePasswordAuthenticationToken (authenticated=true)
        │
        ▼
SecurityContextHolder.getContext().setAuthentication(token)
```

### Authorization Flow

```
Authenticated request
        │
        ▼
AuthorizationFilter
        │
        ▼
AuthorizationManager.check(Supplier<Authentication>, RequestAuthorizationContext)
        │
        ▼
Evaluates: hasRole('ADMIN')? hasAuthority('READ_ORDERS')? etc.
        │
        ├── PERMIT → request proceeds
        └── DENY → AccessDeniedException → 403
```

---

## 3. JWT Deep Dive

### Structure

```
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9   <- Header (base64url)
.
eyJzdWIiOiJ1c2VyMTIzIiwiaXNzIjoiYXBpLnJhem9ycGF5LmNvbSIsImV4cCI6MTcwNTk5ODQwMH0  <- Payload (base64url)
.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c  <- Signature
```

**Header:**
```json
{ "alg": "RS256", "typ": "JWT" }
```

**Payload (claims):**
```json
{
  "iss": "https://api.razorpay.com",    // issuer
  "sub": "user123",                      // subject (user ID)
  "aud": "razorpay-merchant-api",        // audience
  "exp": 1705998400,                     // expiry (Unix timestamp)
  "iat": 1705912000,                     // issued at
  "nbf": 1705912000,                     // not before
  "jti": "a8f9b2c3-...",               // JWT ID (for blacklisting)
  "roles": ["MERCHANT", "PAYOUT"],       // custom claim
  "tenant_id": "merchant_456"            // custom claim
}
```

### HS256 vs RS256 — When to Use Each

| Aspect | HS256 (HMAC-SHA256) | RS256 (RSA-SHA256) |
|--------|--------------------|--------------------|
| Key type | Symmetric (same secret for sign + verify) | Asymmetric (private key signs, public key verifies) |
| Who can verify | Anyone with the secret | Anyone with the public key |
| Performance | Faster | Slower (RSA math) |
| Key distribution | Secret must be shared securely | Public key freely distributable |
| Use case | Single service, monolith | Microservices, multi-tenant, public APIs |
| Key rotation | All services must update together | Rotate private key; publish new public key via JWKS endpoint |

**Battle-tested interview insight:** At Razorpay scale with dozens of microservices, RS256 is mandatory. Each service only needs the public key (available from a JWKS URL). The auth service alone has the private key. If you use HS256 across microservices, the secret must be shared everywhere — a massive security surface area.

### Access Token vs Refresh Token Pattern

```
Client                          Auth Service                    Resource Server
  │                                  │                                │
  │──POST /auth/login──────────────►│                                │
  │                                  │ validates credentials          │
  │◄─────────────────────────────────│ returns:                       │
  │  { access_token: "...",          │ access_token (short-lived 15m) │
  │    refresh_token: "..." }        │ refresh_token (long-lived 7d)  │
  │                                  │                                │
  │──GET /orders  Bearer: access──►│                                │
  │  (access token still valid)     │◄──────────────────────────────│
  │◄──────────────────────────────────────────────────────────────────│
  │                                  │                                │
  │  [access token expires]         │                                │
  │                                  │                                │
  │──POST /auth/refresh ──────────►│                                │
  │  { refresh_token: "..." }       │ validates refresh token        │
  │◄─────────────────────────────────│ issues new access + refresh    │
  │  { new_access_token: "...",     │ (rotation — old refresh invalidated)│
  │    new_refresh_token: "..." }   │                                │
```

### Token Storage Security Analysis

| Storage | XSS Risk | CSRF Risk | Notes |
|---------|----------|-----------|-------|
| `localStorage` | HIGH — JS can read it | Low | Never for auth tokens |
| `sessionStorage` | HIGH — JS can read it | Low | Never for auth tokens |
| `httpOnly` cookie | None — JS cannot read | HIGH — auto-sent on requests | Needs CSRF protection |
| Memory (JS var) | Low (tab-scoped) | None | Lost on tab refresh |
| `httpOnly` + SameSite=Strict cookie | None | None | Best for web apps |

**Production pattern for web apps:** `httpOnly` + `Secure` + `SameSite=Strict` cookie eliminates both XSS and CSRF risk simultaneously.

### Token Revocation — The Fundamental Problem

JWTs are stateless and self-contained. A valid JWT cannot be "cancelled" by the issuer — by design. This is a security vs scalability tradeoff.

```
Scenario: User reports stolen token
  - Token is valid (not expired)
  - There is NO way to invalidate it without breaking statelessness
```

**Solutions with tradeoffs:**

| Solution | Revocation Speed | Scalability | Complexity |
|----------|-----------------|-------------|------------|
| Short expiry (15m access tokens) | Max 15m window | High | Low |
| Token blacklist in Redis | Immediate | Medium (Redis lookup per request) | Medium |
| Refresh token rotation + short access token | Near-immediate | High | Medium |
| JWT with version claim + user table check | Immediate | Low (DB lookup per request) | High |

```java
// Redis blacklist approach
@Component
public class TokenBlacklistService {
    private final RedisTemplate<String, String> redisTemplate;

    public void blacklist(String jti, Duration timeToLive) {
        redisTemplate.opsForValue().set("blacklist:" + jti, "revoked", timeToLive);
    }

    public boolean isBlacklisted(String jti) {
        return Boolean.TRUE.equals(redisTemplate.hasKey("blacklist:" + jti));
    }
}
```

---

## 4. JWT Implementation in Spring Security

### Custom JwtAuthFilter

```java
@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtTokenProvider jwtTokenProvider;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {

        final String authHeader = request.getHeader(HttpHeaders.AUTHORIZATION);

        // Fast path — no Bearer token, skip JWT processing
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        final String jwt = authHeader.substring(7);

        try {
            final Claims claims = jwtTokenProvider.validateAndExtractClaims(jwt);
            final String username = claims.getSubject();

            // Only authenticate if not already authenticated in this request
            if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {

                UserDetails userDetails = userDetailsService.loadUserByUsername(username);

                UsernamePasswordAuthenticationToken authToken =
                    new UsernamePasswordAuthenticationToken(
                        userDetails,
                        null,                       // credentials cleared after auth
                        userDetails.getAuthorities()
                    );

                authToken.setDetails(
                    new WebAuthenticationDetailsSource().buildDetails(request)
                );

                // Store in SecurityContextHolder (ThreadLocal)
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        } catch (ExpiredJwtException e) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.getWriter().write("{\"error\": \"Token expired\"}");
            return;
        } catch (JwtException e) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.getWriter().write("{\"error\": \"Invalid token\"}");
            return;
        }

        filterChain.doFilter(request, response);
    }
}
```

### JWT Token Provider

```java
@Component
public class JwtTokenProvider {
    private final RSAPrivateKey privateKey;
    private final RSAPublicKey publicKey;

    @Value("${jwt.access-token.expiry-minutes:15}")
    private int accessTokenExpiryMinutes;

    public String generateAccessToken(UserDetails userDetails, Map<String, Object> extraClaims) {
        return Jwts.builder()
            .claims(extraClaims)
            .subject(userDetails.getUsername())
            .issuer("https://api.yourapp.com")
            .issuedAt(new Date())
            .expiration(Date.from(Instant.now().plusSeconds(accessTokenExpiryMinutes * 60L)))
            .id(UUID.randomUUID().toString())  // jti — for blacklisting
            .signWith(privateKey)
            .compact();
    }

    public Claims validateAndExtractClaims(String token) {
        // JwtException thrown for invalid signature, expired, malformed
        return Jwts.parser()
            .verifyWith(publicKey)
            .build()
            .parseSignedClaims(token)
            .getPayload();
    }
}
```

### SecurityConfig (Spring Boot 3 / Spring Security 6)

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true)
@RequiredArgsConstructor
public class SecurityConfig {
    private final JwtAuthenticationFilter jwtAuthFilter;
    private final UserDetailsService userDetailsService;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(AbstractHttpConfigurer::disable)          // stateless API — no CSRF needed
            .sessionManagement(sm ->
                sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint((req, res, e) -> {
                    res.setStatus(401);
                    res.setContentType("application/json");
                    res.getWriter().write("{\"error\":\"Unauthorized\"}");
                })
                .accessDeniedHandler((req, res, e) -> {
                    res.setStatus(403);
                    res.setContentType("application/json");
                    res.getWriter().write("{\"error\":\"Forbidden\"}");
                })
            )
            .build();
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
            throws Exception {
        return config.getAuthenticationManager();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12); // work factor 12
    }
}
```

### ThreadLocal Nature of SecurityContextHolder

```java
// SecurityContextHolder stores context in a ThreadLocal by default
// This means:
// 1. Authentication is available to any code in the same thread
// 2. @Async methods get a DIFFERENT thread — SecurityContext is NOT propagated by default

// Fix for @Async:
@Configuration
public class AsyncConfig implements AsyncConfigurer {
    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setTaskDecorator(new DelegatingSecurityContextTaskDecorator());  // propagates SecurityContext
        executor.initialize();
        return executor;
    }
}

// Getting current user anywhere in the application:
public static String getCurrentUserId() {
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    if (auth == null || !auth.isAuthenticated()) {
        throw new IllegalStateException("No authenticated user in context");
    }
    return ((UserDetails) auth.getPrincipal()).getUsername();
}
```

---

## 5. OAuth2 / OpenID Connect

### OAuth2 Flows

| Flow | Use Case | Token Issued To |
|------|----------|----------------|
| Authorization Code | Web apps, server-side | Authorization code → exchanged for tokens |
| Authorization Code + PKCE | SPAs, mobile apps | Same but proof key prevents code interception |
| Client Credentials | Machine-to-machine | Access token directly (no user) |
| Device Code | TV apps, CLI tools | Device polls for token |
| ~~Implicit~~ | DEPRECATED | Never use |

### Resource Server Configuration

```java
@Configuration
@EnableWebSecurity
public class ResourceServerConfig {
    @Bean
    public SecurityFilterChain resourceServerChain(HttpSecurity http) throws Exception {
        return http
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .decoder(jwtDecoder())
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            )
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .build();
    }

    @Bean
    public JwtDecoder jwtDecoder() {
        // Fetch public keys from JWKS endpoint of auth server
        return NimbusJwtDecoder
            .withJwkSetUri("https://auth.yourapp.com/.well-known/jwks.json")
            .build();
    }

    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter authoritiesConverter = new JwtGrantedAuthoritiesConverter();
        authoritiesConverter.setAuthoritiesClaimName("roles");
        authoritiesConverter.setAuthorityPrefix("ROLE_");

        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(authoritiesConverter);
        return converter;
    }
}
```

---

## 6. RBAC Implementation

### Method Security

```java
// Enable in config
@EnableMethodSecurity(prePostEnabled = true, securedEnabled = true)

// In service layer
@Service
public class OrderService {

    @PreAuthorize("hasRole('MERCHANT') and #merchantId == authentication.principal.merchantId")
    public List<Order> getOrders(String merchantId) {
        // Parameter-level authorization — only access own orders
    }

    @PreAuthorize("hasAuthority('ORDER_CREATE')")
    public Order createOrder(OrderRequest req) { ... }

    @PostAuthorize("returnObject.merchantId == authentication.principal.merchantId")
    public Order getOrder(String orderId) {
        // Post-auth — checks return value
    }

    @Secured({"ROLE_ADMIN", "ROLE_SUPPORT"})
    public void updateOrderStatus(String orderId, OrderStatus status) { ... }
}
```

### Custom Permission Evaluator

```java
@Component
public class DomainPermissionEvaluator implements PermissionEvaluator {

    @Override
    public boolean hasPermission(Authentication auth, Object targetDomainObject, Object permission) {
        if (targetDomainObject instanceof Order order) {
            return switch (permission.toString()) {
                case "READ" -> isOwner(auth, order) || hasRole(auth, "ADMIN");
                case "REFUND" -> hasRole(auth, "SUPPORT") || hasRole(auth, "ADMIN");
                default -> false;
            };
        }
        return false;
    }

    @Override
    public boolean hasPermission(Authentication auth, Serializable targetId,
                                  String targetType, Object permission) {
        // Used in @PreAuthorize("hasPermission(#orderId, 'Order', 'READ')")
        // Load object by ID then delegate to above
        return false;
    }
}

// Usage:
@PreAuthorize("hasPermission(#order, 'REFUND')")
public void refundOrder(Order order) { ... }
```

---

## 7. Multi-Tenancy and Security

```java
// JWT with tenant claim
{
  "sub": "user123",
  "tenant_id": "merchant_456",
  "roles": ["PAYOUT_ADMIN"]
}

// Tenant-aware security context
@Component
public class TenantAwareJwtFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain chain) throws ServletException, IOException {
        String jwt = extractToken(request);
        if (jwt != null) {
            Claims claims = jwtProvider.validate(jwt);
            String tenantId = claims.get("tenant_id", String.class);

            // Set tenant context for the request
            TenantContextHolder.setTenantId(tenantId);

            // Build authentication with tenant-specific authorities
            List<GrantedAuthority> authorities = buildTenantAuthorities(claims, tenantId);
            UsernamePasswordAuthenticationToken auth =
                new UsernamePasswordAuthenticationToken(claims.getSubject(), null, authorities);
            SecurityContextHolder.getContext().setAuthentication(auth);
        }

        try {
            chain.doFilter(request, response);
        } finally {
            TenantContextHolder.clear(); // ALWAYS clear ThreadLocal
        }
    }
}

// Row-level security: JPA filter by tenant
@Aspect
@Component
public class TenantDataFilterAspect {
    // Applied to all repository queries via Hibernate Filter
    // @Filter(name = "tenantFilter", condition = "tenant_id = :tenantId")
}
```

---

## 8. Common Security Vulnerabilities

### CSRF — When Needed, When Not

| Setup | CSRF Needed? | Reason |
|-------|-------------|--------|
| Session-based auth (cookie) | YES | Browser auto-sends cookie on cross-site requests |
| JWT in Bearer header | NO | Browser does not auto-send Authorization header |
| JWT in httpOnly cookie | YES | Browser auto-sends cookie |

> [!WARNING]
> If you disable CSRF (`.csrf(AbstractHttpConfigurer::disable)`) and then decide to switch to cookie-based token storage, you introduce a CSRF vulnerability. These architectural decisions must be made together.

### CORS Misconfiguration

```java
// DANGEROUS — allows any origin
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("*")); // NEVER do this in production
    config.setAllowCredentials(true);        // ← This fails anyway — can't combine * with credentials
    // ...
}

// SECURE — explicit origins
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of(
        "https://app.razorpay.com",
        "https://dashboard.razorpay.com"
    ));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-Requested-With"));
    config.setAllowCredentials(true);
    config.setMaxAge(3600L);  // preflight cache

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

### Common Broken Authentication Patterns

```java
// BUG 1: Comparing JWT expiry incorrectly
// Never parse JWT without signature verification first
// This is vulnerable to algorithm confusion attacks (alg:none)

// BUG 2: Storing sensitive data in JWT payload
// JWT payload is BASE64 ENCODED, not encrypted
// Anyone who intercepts the token can decode the payload
// Never store: SSN, full card numbers, passwords, PII beyond necessary ID

// BUG 3: Missing token binding
// JWTs are bearer tokens — whoever has the token IS the user
// No binding to IP or device by default (by design for scalability)
// Mitigate: short expiry + refresh rotation

// BUG 4: Insecure direct object reference without authorization
@GetMapping("/orders/{orderId}")
public Order getOrder(@PathVariable String orderId) {
    return orderRepository.findById(orderId).orElseThrow(); // IDOR — no ownership check!
}

// FIX: always verify ownership
@GetMapping("/orders/{orderId}")
public Order getOrder(@PathVariable String orderId,
                       @AuthenticationPrincipal UserDetails user) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    if (!order.getMerchantId().equals(user.getUsername())) {
        throw new AccessDeniedException("Not your order");
    }
    return order;
}
```

---

## 9. Password Security

### Algorithm Comparison

| Algorithm | Type | Memory Hard | GPU Resistant | Spring Support | Recommended Work Factor |
|-----------|------|-------------|---------------|----------------|------------------------|
| BCrypt | Hash + salt | No | Partially | Native | cost=12 |
| Argon2id | Hash + salt | Yes | Yes | `Argon2PasswordEncoder` | memory=64MB, iterations=3 |
| SCrypt | Hash + salt | Yes | Yes | `SCryptPasswordEncoder` | N=32768, r=8, p=1 |
| PBKDF2 | Hash + salt | No | No | `Pbkdf2PasswordEncoder` | iterations=600000 |
| MD5/SHA1 | Hash only | No | No | Never | NEVER |

```java
// Current best practice — Argon2id (OWASP recommendation 2023+)
@Bean
public PasswordEncoder passwordEncoder() {
    return Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8();
    // saltLength=16, hashLength=32, parallelism=1, memory=16384, iterations=3
}

// BCrypt with work factor 12 (2-3 second hash time on modern hardware)
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12);
}
```

### Secure Password Reset Flow

```
1. User requests reset → generate cryptographically random token (not JWT)
   UUID.randomUUID() → store hash(token) in DB with expiry (15 minutes)
   Send raw token in email link

2. User clicks link → extract token from URL
   hash(token) → look up in DB → verify not expired
   Invalidate token immediately (one-time use)
   Allow password change

3. On password change:
   - Invalidate ALL active sessions / refresh tokens
   - Send email notification of password change
```

---

## 10. Production Security Hardening

### Rate Limiting per User/IP

```java
// Using Bucket4j (token bucket algorithm)
@Component
public class RateLimitingFilter extends OncePerRequestFilter {
    private final LoadingCache<String, Bucket> buckets = Caffeine.newBuilder()
        .expireAfterAccess(1, TimeUnit.HOURS)
        .build(key -> Bucket.builder()
            .addLimit(Bandwidth.classic(100, Refill.greedy(100, Duration.ofMinutes(1))))
            .build());

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain chain) throws ServletException, IOException {
        String key = getRateLimitKey(request);
        Bucket bucket = buckets.get(key);

        if (bucket.tryConsume(1)) {
            chain.doFilter(request, response);
        } else {
            response.setStatus(429); // Too Many Requests
            response.setHeader("X-RateLimit-Retry-After", "60");
            response.getWriter().write("{\"error\":\"Rate limit exceeded\"}");
        }
    }

    private String getRateLimitKey(HttpServletRequest request) {
        // Authenticated: rate limit per user
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth != null && auth.isAuthenticated()) {
            return "user:" + auth.getName();
        }
        // Unauthenticated: rate limit per IP
        return "ip:" + request.getRemoteAddr();
    }
}
```

### Security Headers

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
        .headers(headers -> headers
            .frameOptions(HeadersConfigurer.FrameOptionsConfig::deny)      // X-Frame-Options: DENY
            .contentTypeOptions(Customizer.withDefaults())                  // X-Content-Type-Options: nosniff
            .httpStrictTransportSecurity(hsts -> hsts
                .maxAgeInSeconds(31536000)
                .includeSubDomains(true)
                .preload(true)
            )
            .contentSecurityPolicy(csp -> csp
                .policyDirectives("default-src 'self'; script-src 'self'; object-src 'none'")
            )
        )
        .build();
}
```

---

## 11. Real Interview Questions

<details>
<summary><strong>Q1: Walk me through what happens when a request with a JWT hits your Spring Boot service.</strong></summary>

1. Request arrives at `DelegatingFilterProxy`, which delegates to `FilterChainProxy`
2. `FilterChainProxy` matches the request URL to a `SecurityFilterChain`
3. Filters execute in order. `SecurityContextHolderFilter` initializes an empty `SecurityContext` in the `ThreadLocal`
4. `JwtAuthenticationFilter` (extends `OncePerRequestFilter`) runs:
   - Extracts Bearer token from `Authorization` header
   - Calls `JwtTokenProvider.validateAndExtractClaims()` — verifies signature, checks expiry
   - If valid, loads `UserDetails` via `UserDetailsService.loadUserByUsername()`
   - Creates `UsernamePasswordAuthenticationToken` with authorities
   - Stores in `SecurityContextHolder`
5. Request reaches `AuthorizationFilter` — checks if the stored `Authentication` has the required authorities for this endpoint
6. If authorized, passes to `DispatcherServlet` → Controller
7. Controller calls `SecurityContextHolder.getContext().getAuthentication()` if it needs user identity
8. After response, `SecurityContextHolderFilter` clears the `SecurityContext` from the `ThreadLocal`

</details>

<details>
<summary><strong>Q2: How would you handle JWT token revocation at scale (e.g., user logs out)?</strong></summary>

This is a fundamental problem with stateless JWTs. There are several approaches with tradeoffs:

**Short-lived access tokens + refresh rotation (recommended for most cases):**
- Access token: 15 minutes
- On logout: invalidate the refresh token in the database (or Redis)
- Attacker with stolen access token can use it for at most 15 minutes
- No per-request DB lookup required

**Redis blacklist (for immediate revocation):**
- Store the `jti` claim (JWT ID) in Redis with TTL matching token expiry
- On every request, check if `jti` is blacklisted
- Immediate invalidation, but adds Redis latency to every authenticated request
- Redis must be highly available — it becomes part of your authentication critical path

**Version-based invalidation:**
- Store token version in user's record
- JWT contains version claim
- On request, compare JWT version to stored version (DB lookup)
- Logout increments version number, invalidating all existing tokens
- High write throughput impact on user table

At Razorpay scale, the recommended architecture is: access token 15m with no revocation check + refresh token in Redis with instant revocation capability. The 15-minute window is an acceptable security tradeoff for API performance.

</details>

<details>
<summary><strong>Q3: Why do you use RS256 instead of HS256 in a microservices architecture?</strong></summary>

HS256 uses a symmetric key — the same secret is used to sign and verify tokens. In a microservices architecture with 30+ services:
- Every service needs the secret
- Secret rotation requires coordinated deployment across all services
- A compromise of any service compromises the entire token infrastructure

RS256 uses an asymmetric key pair:
- Auth service holds the private key (used to sign) — one place to protect
- All other services hold only the public key (used to verify) — publicly distributable
- Public keys are served via JWKS endpoint: `/.well-known/jwks.json`
- Key rotation: publish new key to JWKS, old tokens verified with old key during transition period, new tokens use new key

This is why all major identity providers (Auth0, Okta, AWS Cognito) use RS256 for JWTs issued to multiple clients.

</details>

<details>
<summary><strong>Q4: When is CSRF protection required and when can it be safely disabled?</strong></summary>

CSRF attacks work by tricking a browser into making authenticated requests to a site the user is logged into. The attack relies on the browser **automatically** sending credentials with cross-origin requests.

**CSRF is required when:**
- Authentication is via cookies (browser auto-sends them)
- Using Spring MVC with session-based login forms

**CSRF can be safely disabled when:**
- Authentication is via `Authorization: Bearer` header (browsers do NOT auto-send custom headers on cross-origin requests)
- Purely stateless REST API with JWT in the Authorization header

**Common misconfiguration:** Developer disables CSRF (correct for Bearer JWT) then later adds a feature that stores the JWT in an httpOnly cookie (now CSRF is needed again). The decision must be revisited whenever auth storage mechanism changes.

For APIs consumed by SPAs, the best pattern is: `Authorization: Bearer` header (no CSRF needed) with CORS configured to allow only your frontend origins.

</details>

<details>
<summary><strong>Q5: What happens if someone decodes a JWT payload and reads the data?</strong></summary>

They can read all of it. JWT payload is base64url **encoded**, not encrypted. It is trivially decodable by anyone. The signature only proves that the token was issued by a party with the signing key — it does not hide the payload content.

This means:
- Never store sensitive PII in JWT claims (SSN, full account numbers, passwords)
- `sub` (user ID), `roles`, `tenant_id` are fine
- If you need encrypted claims, use JWE (JSON Web Encryption) — but this adds significant complexity

This is a common confusion point in interviews. The signature guarantees authenticity and integrity, not confidentiality.

</details>

<details>
<summary><strong>Q6: How does Spring Security handle a 401 vs 403 response?</strong></summary>

`ExceptionTranslationFilter` is responsible for this distinction:
- `AuthenticationException` → 401 Unauthorized — the user is not authenticated (no valid credentials presented)
- `AccessDeniedException` → 403 Forbidden — the user IS authenticated, but lacks the required authority

However, there's a nuance: if an unauthenticated user hits a protected endpoint, Spring Security throws `AccessDeniedException` first (because the anonymous user lacks authority). `ExceptionTranslationFilter` checks: is the current authentication anonymous? If yes, it redirects to the `AuthenticationEntryPoint` (which returns 401 or redirects to login). If the user is actually authenticated but unauthorized, it calls the `AccessDeniedHandler` (which returns 403).

This is why you configure separate handlers:
```java
.exceptionHandling(ex -> ex
    .authenticationEntryPoint(...)  // for unauthenticated → 401
    .accessDeniedHandler(...)       // for authenticated + unauthorized → 403
)
```

</details>

<details>
<summary><strong>Q7: How do you implement multi-tenancy at the security layer?</strong></summary>

Multi-tenancy at the security layer means:
1. **Identity isolation** — users from tenant A cannot authenticate as tenant B's users
2. **Authorization isolation** — roles/permissions are tenant-scoped
3. **Data isolation** — queries are filtered by tenant

Implementation steps:
1. JWT includes a `tenant_id` claim
2. Custom `JwtAuthFilter` extracts `tenant_id` and stores it in `TenantContextHolder` (ThreadLocal)
3. `UserDetailsService` loads user within the tenant context — `findByUsernameAndTenantId()`
4. Method security checks combine role AND tenant: `@PreAuthorize("hasRole('ADMIN') and @tenantService.isCurrentTenant(#tenantId)")`
5. JPA `@Filter` or Hibernate multi-tenancy support ensures all queries include `WHERE tenant_id = ?`
6. `TenantContextHolder` is cleared in a `finally` block to prevent thread pool contamination

The critical vulnerability to avoid: ensure that tenant ID in JWT cannot be tampered with. Since the JWT is signed, this is guaranteed — but ensure the tenant ID is validated against the authenticated user's actual tenant in your DB, not just trusted from the token blindly.

</details>

<details>
<summary><strong>Q8: Explain BCrypt work factor. How do you choose it?</strong></summary>

BCrypt's work factor (cost parameter) determines how many iterations of the hashing algorithm run: iterations = 2^cost. Cost=10 means ~1024 iterations; cost=12 means ~4096 iterations.

The target is approximately 100–300ms per hash on your production hardware. This:
- Makes brute-force attacks computationally expensive
- Remains usable for login (300ms is imperceptible to users)
- Scales automatically with hardware: as machines get faster, increase cost

**How to calibrate:**
```java
// Benchmark on your production hardware
int cost = 10;
long start = System.currentTimeMillis();
new BCryptPasswordEncoder(cost).encode("test-password");
long elapsed = System.currentTimeMillis() - start;
// If elapsed < 100ms, increase cost
// If elapsed > 500ms, decrease cost
```

At Razorpay or PhonePe with dedicated auth infrastructure, cost=12 is typical. Start at 10 for smaller deployments and tune up. Never go below 10 in production.

</details>

---

## 12. Revision Cheatsheet

```
FILTER CHAIN ORDER (key filters)
  SecurityContextHolderFilter → CsrfFilter → JwtAuthFilter
  → UsernamePasswordAuthFilter → ExceptionTranslationFilter → AuthorizationFilter

JWT STRUCTURE
  header.payload.signature — ALL base64url encoded — payload NOT encrypted
  Standard claims: iss, sub, aud, exp, iat, nbf, jti
  jti (JWT ID) → used for blacklisting

HS256 vs RS256
  HS256: symmetric, same secret sign+verify — single service only
  RS256: asymmetric, private signs / public verifies — microservices

TOKEN STORAGE
  localStorage → XSS risk → NEVER for auth
  httpOnly cookie → CSRF risk → need SameSite=Strict
  httpOnly + Secure + SameSite=Strict → safest for web

TOKEN REVOCATION STRATEGIES
  1. Short expiry (15m) — no revocation, 15m window acceptable
  2. Redis blacklist (jti) — immediate, adds latency
  3. Refresh rotation — compromise detected on reuse
  Choose based on security requirements vs performance tradeoff

CSRF NEEDED?
  Cookie auth → YES
  Bearer JWT in header → NO
  httpOnly cookie JWT → YES

SECURITY RESPONSE CODES
  401 = unauthenticated (no valid credentials)
  403 = authenticated but unauthorized (lacks permission)
  ExceptionTranslationFilter handles this distinction

PASSWORD HASHING
  Argon2id → best (memory hard, GPU resistant)
  BCrypt cost=12 → widely used, ~200-300ms target
  Never: MD5, SHA1, plain SHA256

THREADLOCAL PITFALLS
  SecurityContextHolder → ThreadLocal → lost in @Async
  Fix: DelegatingSecurityContextTaskDecorator
  TenantContextHolder → always clear in finally block

METHOD SECURITY ANNOTATIONS
  @PreAuthorize → SpEL before method execution
  @PostAuthorize → SpEL on return value
  @Secured → simple role check
  Enable with @EnableMethodSecurity(prePostEnabled=true)
```
