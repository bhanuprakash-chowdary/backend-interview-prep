# Logging Framework — Low-Level Design

> **Interview tier**: L4/L5 | **Round type**: LLD Design Patterns  
> **Why this is asked**: Tests knowledge of real-world library design — SLF4J, Logback, Log4j2 patterns

---

## 1. Requirements

### Functional
- Log levels: TRACE < DEBUG < INFO < WARN < ERROR — filter below threshold
- Multiple appenders: console, file, rolling file, remote (HTTP/TCP)
- Formatter/layout: pattern-based, JSON, plain text
- Per-logger threshold: `com.payment` logs at ERROR, root logger at INFO
- Async logging: non-blocking — application thread should not wait on I/O
- MDC (Mapped Diagnostic Context): attach request-id, user-id to all logs in a thread

### Non-Functional
- Zero allocation in hot path (below threshold) — checked before string formatting
- Async appender: application latency unaffected by slow I/O (disk, network)
- Thread-safe — multiple threads logging concurrently

---

## 2. Design Patterns Used

| Pattern | Applied To | Purpose |
|---------|-----------|---------|
| **Singleton** | `LogManager` | Single registry of all loggers |
| **Builder** | `Logger` configuration | Readable, fluent construction |
| **Strategy** | `Appender`, `Formatter` | Swap implementations without changing caller |
| **Chain of Responsibility** | Log level filtering | Each logger checks its threshold, delegates up |
| **Observer** | Multiple appenders per logger | Log record broadcast to N appenders |
| **Decorator** | `AsyncAppender` wrapping sync appender | Add async behavior transparently |
| **Template Method** | `AbstractAppender` | Common validation + lifecycle, custom write logic |

---

## 3. Core Classes Overview

```
LogManager (Singleton)
    └── Logger (per class/package name)
            ├── LogLevel threshold
            ├── List<Appender>
            └── parent Logger (hierarchy)

Logger.info("msg") → LogRecord → [ Appender, Appender, ... ]
                                        ↓
                                   Formatter → formatted string
                                        ↓
                                   Output (console/file/remote)
```

---

## 4. Full Java Implementation

```java
// LogLevel.java
public enum LogLevel {
    TRACE(0), DEBUG(1), INFO(2), WARN(3), ERROR(4);

    private final int severity;
    LogLevel(int severity) { this.severity = severity; }
    public boolean isEnabled(LogLevel threshold) { return this.severity >= threshold.severity; }
}

// LogRecord.java
public class LogRecord {
    private final LogLevel level;
    private final String message;
    private final String loggerName;
    private final long timestamp;
    private final String threadName;
    private final Throwable throwable;
    private final Map<String, String> mdc; // Contextual metadata

    public LogRecord(LogLevel level, String loggerName, String message, Throwable throwable) {
        this.level = level;
        this.loggerName = loggerName;
        this.message = message;
        this.throwable = throwable;
        this.timestamp = System.currentTimeMillis();
        this.threadName = Thread.currentThread().getName();
        this.mdc = new HashMap<>(MDCContext.getCurrent()); // Snapshot MDC
    }

    public LogLevel getLevel()       { return level; }
    public String getMessage()       { return message; }
    public String getLoggerName()    { return loggerName; }
    public long getTimestamp()       { return timestamp; }
    public String getThreadName()    { return threadName; }
    public Throwable getThrowable()  { return throwable; }
    public Map<String, String> getMdc() { return mdc; }
}

// Formatter.java — Strategy interface
public interface Formatter {
    String format(LogRecord record);
}

// PatternFormatter.java
public class PatternFormatter implements Formatter {
    private static final DateTimeFormatter DTF =
        DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSS");

    @Override
    public String format(LogRecord record) {
        String time = Instant.ofEpochMilli(record.getTimestamp())
            .atZone(ZoneId.systemDefault()).format(DTF);

        String base = String.format("[%s] [%s] [%s] %s - %s",
            time,
            record.getLevel(),
            record.getThreadName(),
            record.getLoggerName(),
            record.getMessage()
        );

        // Append MDC if present
        if (!record.getMdc().isEmpty()) {
            base += " " + record.getMdc();
        }

        // Append stack trace if throwable present
        if (record.getThrowable() != null) {
            StringWriter sw = new StringWriter();
            record.getThrowable().printStackTrace(new PrintWriter(sw));
            base += "\n" + sw;
        }
        return base;
    }
}

// JsonFormatter.java
public class JsonFormatter implements Formatter {
    @Override
    public String format(LogRecord record) {
        // Production: use Jackson ObjectMapper for proper escaping
        return String.format(
            "{\"timestamp\":%d,\"level\":\"%s\",\"logger\":\"%s\",\"thread\":\"%s\",\"message\":\"%s\",\"mdc\":%s}",
            record.getTimestamp(),
            record.getLevel(),
            record.getLoggerName(),
            record.getThreadName(),
            record.getMessage().replace("\"", "\\\""),
            mapToJson(record.getMdc())
        );
    }

    private String mapToJson(Map<String, String> map) {
        if (map.isEmpty()) return "{}";
        StringBuilder sb = new StringBuilder("{");
        map.forEach((k, v) -> sb.append(String.format("\"%s\":\"%s\",", k, v)));
        sb.setLength(sb.length() - 1); // Remove trailing comma
        return sb.append("}").toString();
    }
}

// Appender.java — Strategy interface
public interface Appender {
    void append(LogRecord record);
    void close();
    String getName();
}

// AbstractAppender.java — Template Method
public abstract class AbstractAppender implements Appender {
    protected final String name;
    protected final Formatter formatter;
    private volatile boolean closed = false;

    protected AbstractAppender(String name, Formatter formatter) {
        this.name = name;
        this.formatter = formatter;
    }

    @Override
    public final void append(LogRecord record) {
        if (closed) return;
        String formatted = formatter.format(record);
        write(formatted, record);
    }

    // Subclasses implement actual output
    protected abstract void write(String formatted, LogRecord record);

    @Override
    public void close() { this.closed = true; }

    @Override
    public String getName() { return name; }
}

// ConsoleAppender.java
public class ConsoleAppender extends AbstractAppender {
    public ConsoleAppender(String name, Formatter formatter) {
        super(name, formatter);
    }

    @Override
    protected void write(String formatted, LogRecord record) {
        if (record.getLevel().ordinal() >= LogLevel.WARN.ordinal()) {
            System.err.println(formatted);
        } else {
            System.out.println(formatted);
        }
    }
}

// FileAppender.java
public class FileAppender extends AbstractAppender {
    private final BufferedWriter writer;

    public FileAppender(String name, Formatter formatter, String filePath) throws IOException {
        super(name, formatter);
        this.writer = new BufferedWriter(new FileWriter(filePath, true));
    }

    @Override
    protected synchronized void write(String formatted, LogRecord record) {
        try {
            writer.write(formatted);
            writer.newLine();
            writer.flush();
        } catch (IOException e) {
            System.err.println("FileAppender write failed: " + e.getMessage());
        }
    }

    @Override
    public void close() {
        super.close();
        try { writer.close(); } catch (IOException ignored) {}
    }
}

// RollingFileAppender.java — rotates when file exceeds maxBytes
public class RollingFileAppender extends AbstractAppender {
    private final String baseFilePath;
    private final long maxFileBytes;
    private final int maxBackups;
    private File currentFile;
    private BufferedWriter writer;

    public RollingFileAppender(String name, Formatter formatter,
                                String baseFilePath, long maxFileBytes, int maxBackups)
            throws IOException {
        super(name, formatter);
        this.baseFilePath = baseFilePath;
        this.maxFileBytes = maxFileBytes;
        this.maxBackups = maxBackups;
        this.currentFile = new File(baseFilePath);
        this.writer = new BufferedWriter(new FileWriter(currentFile, true));
    }

    @Override
    protected synchronized void write(String formatted, LogRecord record) {
        try {
            if (currentFile.length() > maxFileBytes) {
                rollOver();
            }
            writer.write(formatted);
            writer.newLine();
            writer.flush();
        } catch (IOException e) {
            System.err.println("RollingFileAppender write failed: " + e.getMessage());
        }
    }

    private void rollOver() throws IOException {
        writer.close();
        // Shift existing backups: .1 → .2, .2 → .3, up to maxBackups
        for (int i = maxBackups - 1; i >= 1; i--) {
            File src = new File(baseFilePath + "." + i);
            File dst = new File(baseFilePath + "." + (i + 1));
            if (src.exists()) src.renameTo(dst);
        }
        // Rename current log to .1
        currentFile.renameTo(new File(baseFilePath + ".1"));
        currentFile = new File(baseFilePath);
        writer = new BufferedWriter(new FileWriter(currentFile, false));
        System.out.println("Log rolled over: " + baseFilePath);
    }
}

// AsyncAppender.java — Decorator pattern: wraps any Appender with async dispatch
public class AsyncAppender implements Appender {
    private static final int QUEUE_CAPACITY = 8192;

    private final Appender delegate;
    private final BlockingQueue<LogRecord> queue;
    private final Thread dispatchThread;
    private volatile boolean running = true;

    public AsyncAppender(Appender delegate) {
        this.delegate = delegate;
        this.queue = new ArrayBlockingQueue<>(QUEUE_CAPACITY);
        this.dispatchThread = new Thread(this::dispatchLoop, "async-log-dispatcher");
        this.dispatchThread.setDaemon(true);
        this.dispatchThread.start();
    }

    @Override
    public void append(LogRecord record) {
        // Non-blocking offer — drop on overflow (configurable: block or discard)
        boolean offered = queue.offer(record);
        if (!offered) {
            // Queue full — fallback: write directly or count dropped
            System.err.println("WARN: AsyncAppender queue full, dropping log record");
        }
    }

    private void dispatchLoop() {
        while (running || !queue.isEmpty()) {
            try {
                LogRecord record = queue.poll(100, TimeUnit.MILLISECONDS);
                if (record != null) {
                    delegate.append(record);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }
        }
    }

    @Override
    public void close() {
        running = false;
        try {
            dispatchThread.join(5000); // Wait up to 5s for drain
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        delegate.close();
    }

    @Override
    public String getName() { return "Async[" + delegate.getName() + "]"; }
}

// MDCContext.java — ThreadLocal request context
public class MDCContext {
    private static final ThreadLocal<Map<String, String>> context =
        ThreadLocal.withInitial(HashMap::new);

    public static void put(String key, String value) { context.get().put(key, value); }
    public static String get(String key) { return context.get().get(key); }
    public static void remove(String key) { context.get().remove(key); }
    public static void clear() { context.get().clear(); }
    public static Map<String, String> getCurrent() { return context.get(); }
}

// Logger.java
public class Logger {
    private final String name;
    private LogLevel level;
    private final List<Appender> appenders;
    private Logger parent;
    private boolean additive = true; // propagate to parent?

    private Logger(Builder builder) {
        this.name = builder.name;
        this.level = builder.level;
        this.appenders = new ArrayList<>(builder.appenders);
        this.parent = builder.parent;
    }

    // Fast path: check level before any string allocation
    public void trace(String msg) { log(LogLevel.TRACE, msg, null); }
    public void debug(String msg) { log(LogLevel.DEBUG, msg, null); }
    public void info(String msg)  { log(LogLevel.INFO,  msg, null); }
    public void warn(String msg)  { log(LogLevel.WARN,  msg, null); }
    public void error(String msg) { log(LogLevel.ERROR, msg, null); }
    public void error(String msg, Throwable t) { log(LogLevel.ERROR, msg, t); }

    // Lazy message formatting — supplier avoids string concat when below threshold
    public void debug(Supplier<String> msgSupplier) {
        if (isEnabled(LogLevel.DEBUG)) {
            log(LogLevel.DEBUG, msgSupplier.get(), null);
        }
    }

    private void log(LogLevel msgLevel, String message, Throwable t) {
        if (!isEnabled(msgLevel)) return; // Fast exit — zero overhead below threshold

        LogRecord record = new LogRecord(msgLevel, name, message, t);
        dispatch(record);
    }

    private void dispatch(LogRecord record) {
        for (Appender appender : appenders) {
            appender.append(record);
        }
        if (additive && parent != null) {
            parent.dispatch(record); // Chain of Responsibility up the hierarchy
        }
    }

    public boolean isEnabled(LogLevel msgLevel) {
        return msgLevel.isEnabled(level);
    }

    // Builder pattern
    public static class Builder {
        private final String name;
        private LogLevel level = LogLevel.INFO;
        private final List<Appender> appenders = new ArrayList<>();
        private Logger parent;

        public Builder(String name) { this.name = name; }
        public Builder level(LogLevel level) { this.level = level; return this; }
        public Builder appender(Appender appender) { this.appenders.add(appender); return this; }
        public Builder parent(Logger parent) { this.parent = parent; return this; }
        public Logger build() { return new Logger(this); }
    }
}

// LogManager.java — Singleton registry
public class LogManager {
    private static final LogManager INSTANCE = new LogManager();
    private final ConcurrentHashMap<String, Logger> loggers = new ConcurrentHashMap<>();
    private Logger rootLogger;

    private LogManager() {
        // Root logger: console appender, INFO level
        ConsoleAppender console = new ConsoleAppender("console", new PatternFormatter());
        rootLogger = new Logger.Builder("ROOT").level(LogLevel.INFO).appender(console).build();
        loggers.put("ROOT", rootLogger);
    }

    public static LogManager getInstance() { return INSTANCE; }

    public Logger getLogger(String name) {
        return loggers.computeIfAbsent(name, n -> {
            Logger parent = findParent(n);
            return new Logger.Builder(n).level(parent.getLevel()).parent(parent).build();
        });
    }

    public Logger getLogger(Class<?> clazz) {
        return getLogger(clazz.getName());
    }

    // Finds nearest ancestor in dot-separated namespace
    private Logger findParent(String name) {
        String search = name;
        while (search.contains(".")) {
            search = search.substring(0, search.lastIndexOf('.'));
            if (loggers.containsKey(search)) return loggers.get(search);
        }
        return rootLogger;
    }

    public Logger getRootLogger() { return rootLogger; }
}
```

---

## 5. Usage Example

```java
public class PaymentService {
    private static final Logger log = LogManager.getInstance().getLogger(PaymentService.class);

    public void processPayment(String orderId, double amount) {
        MDCContext.put("requestId", UUID.randomUUID().toString());
        MDCContext.put("orderId", orderId);

        try {
            log.info("Processing payment of " + amount);
            // ... payment logic
            log.info("Payment successful");
        } catch (Exception e) {
            log.error("Payment failed for order " + orderId, e);
        } finally {
            MDCContext.clear(); // Always clean up ThreadLocal
        }
    }
}

// Configuration (in real app, driven from config file)
public class LoggingConfig {
    public static void configure() throws IOException {
        // Async file appender for production
        FileAppender fileAppender = new FileAppender("file", new JsonFormatter(), "app.log");
        AsyncAppender asyncFile = new AsyncAppender(fileAppender);

        // Rolling file for long-running service
        RollingFileAppender rolling = new RollingFileAppender(
            "rolling", new PatternFormatter(), "app.log", 50 * 1024 * 1024, 5);

        Logger root = LogManager.getInstance().getRootLogger();
        // In practice, LogManager exposes a configure() method to attach appenders
    }
}
```

---

## 6. Production Considerations

### Why Async Matters
Synchronous file writes: ~1-5ms per write. At 10,000 log lines/second, logging alone consumes 10-50 seconds of thread time. With `AsyncAppender`, the application thread merely enqueues a `LogRecord` object (microseconds) and moves on. The dispatcher thread handles I/O.

### Log Correlation with MDC
Every incoming HTTP request → filter puts `requestId` into `MDCContext`. All subsequent logs (even in downstream services if passed as header) carry the same ID. Essential for distributed tracing without a full APM tool.

### When NOT to Log in Hot Path
```java
// Bad — string concatenation happens even if DEBUG is disabled
log.debug("Processing item " + item.getId() + " with value " + item.getValue());

// Good — supplier only evaluated if DEBUG is enabled
log.debug(() -> "Processing item " + item.getId() + " with value " + item.getValue());
```

### SLF4J/Logback Comparison
| Feature | This Implementation | Logback |
|---------|---------------------|---------|
| Async logging | `AsyncAppender` | `AsyncAppender` |
| Rolling files | `RollingFileAppender` | `RollingFileAppender` |
| MDC | `MDCContext` (ThreadLocal) | `MDC` (ThreadLocal) |
| Level hierarchy | Parent chain | Logger hierarchy |
| Config format | Java code | XML/Groovy |
| Performance | Good | Excellent (low GC pressure) |

---

## 7. Follow-Up Questions

<details>
<summary><strong>Q1: What happens if the async queue fills up?</strong></summary>

Three strategies: (1) **Discard** — drop the log record, increment a counter for observability. Best for high-throughput systems. (2) **Block** — caller waits until queue drains. Backpressure propagates to application — may cause latency spikes. (3) **Discard oldest** — ring buffer behavior, always accepts new records. Logback's `AsyncAppender` discards TRACE/DEBUG when 80% full by default — configurable via `discardingThreshold`.

</details>

<details>
<summary><strong>Q2: How does logger hierarchy work?</strong></summary>

Logger names follow Java package naming. `com.app.payment.PaymentService` → parent is `com.app.payment` → parent is `com.app` → parent is root. Level and appender configuration propagates from parent unless overridden. The `additive` flag controls whether a child also fires parent appenders. This is how you can set `com.hibernate` to ERROR without affecting the root INFO level.

</details>

<details>
<summary><strong>Q3: How would you add log sampling for high-volume logs?</strong></summary>

Add a `SamplingAppender` decorator: maintain a `ConcurrentHashMap<String, AtomicInteger>` keyed by log message template. Only pass through every Nth occurrence. For example, "Cache miss" logs 1,000 times/second — sample at 1% to reduce volume 100x without losing visibility.

</details>
