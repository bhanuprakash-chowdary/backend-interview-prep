# LLD: Splitwise Expense Splitting

> Tests algorithm design + OOP. The "Simplify Debts" algorithm is the core differentiator.

---

## Step 1 — Requirements

**Clarifying questions to ask:**

| Question | Why |
|---|---|
| What split types are supported? | Equal, Exact, Percentage, Shares — each needs a strategy |
| Can expenses be edited/deleted? | Drives immutability decisions |
| Groups or just individuals? | Group adds Group entity |
| Currency handling? | Single currency for this design |
| Settle up / simplify debts? | Core algorithm — confirm it's required |

**Agreed requirements:**
1. Add an expense and split among participants
2. Split types: Equal, Exact, Percentage, Shares
3. Show balances for each user ("who owes whom")
4. Group expenses
5. Simplify debts — minimize the number of transactions to settle all balances

---

## Step 2 — Object Modeling

```
User
  ├── userId, name, email

Group
  ├── groupId, name
  └── List<User> members

Expense
  ├── expenseId, description, totalAmount
  ├── paidBy: User
  ├── List<Split> splits
  └── SplitType

Split (abstract)
  ├── user: User
  ├── amount: double
  ├── EqualSplit extends Split
  ├── ExactSplit extends Split
  ├── PercentageSplit extends Split (stores percentage, computes amount)
  └── SharesSplit extends Split (stores shares, computes amount)

SplitStrategy (interface)
  └── List<Split> calculateSplits(double amount, List<User> users, SplitInput input)

BalanceSheet
  └── Map<User, Map<User, Double>>  — "user A owes user B: X"

ExpenseService
  ├── addExpense(User paidBy, double amount, List<User> participants, SplitType, SplitInput)
  ├── getBalances(User)
  └── simplifyDebts(List<User>)
```

---

## Step 3 — Strategy Pattern for Splits

```java
// ── Enums & Input ───────────────────────────────────────────────────────────

public enum SplitType { EQUAL, EXACT, PERCENTAGE, SHARES }

// Input container — polymorphic data for different split types
public class SplitInput {
    private Map<User, Double> exactAmounts;    // for EXACT splits
    private Map<User, Double> percentages;     // for PERCENTAGE splits
    private Map<User, Integer> shares;         // for SHARES splits

    // getters/setters...
}

// ── Split classes ───────────────────────────────────────────────────────────

public abstract class Split {
    protected final User user;
    protected double amount;

    public Split(User user) { this.user = user; }
    public User getUser() { return user; }
    public double getAmount() { return amount; }
    public void setAmount(double amount) { this.amount = amount; }
}

public class EqualSplit extends Split {
    public EqualSplit(User user) { super(user); }
}

public class ExactSplit extends Split {
    public ExactSplit(User user, double amount) {
        super(user);
        this.amount = amount;
    }
}

public class PercentageSplit extends Split {
    private final double percentage;
    public PercentageSplit(User user, double percentage) {
        super(user);
        this.percentage = percentage;
    }
    public double getPercentage() { return percentage; }
}

public class SharesSplit extends Split {
    private final int shares;
    public SharesSplit(User user, int shares) {
        super(user);
        this.shares = shares;
    }
    public int getShares() { return shares; }
}

// ── Split Strategy ──────────────────────────────────────────────────────────

public interface SplitStrategy {
    List<Split> calculateSplits(double totalAmount, List<User> users, SplitInput input);

    default void validate(double totalAmount, List<Split> splits) {
        double sum = splits.stream().mapToDouble(Split::getAmount).sum();
        if (Math.abs(sum - totalAmount) > 0.01) {
            throw new IllegalStateException("Split amounts don't add up to total");
        }
    }
}

public class EqualSplitStrategy implements SplitStrategy {
    @Override
    public List<Split> calculateSplits(double totalAmount, List<User> users, SplitInput input) {
        double share = totalAmount / users.size();
        // Handle penny rounding: last user pays the remainder
        List<Split> splits = new ArrayList<>();
        double runningTotal = 0;
        for (int i = 0; i < users.size(); i++) {
            EqualSplit split = new EqualSplit(users.get(i));
            if (i == users.size() - 1) {
                split.setAmount(totalAmount - runningTotal); // absorb rounding
            } else {
                double rounded = Math.round(share * 100.0) / 100.0;
                split.setAmount(rounded);
                runningTotal += rounded;
            }
            splits.add(split);
        }
        return splits;
    }
}

public class ExactSplitStrategy implements SplitStrategy {
    @Override
    public List<Split> calculateSplits(double totalAmount, List<User> users, SplitInput input) {
        List<Split> splits = new ArrayList<>();
        for (User user : users) {
            Double exactAmount = input.getExactAmounts().get(user);
            if (exactAmount == null) throw new IllegalArgumentException("Exact amount missing for: " + user.getName());
            ExactSplit split = new ExactSplit(user, exactAmount);
            splits.add(split);
        }
        validate(totalAmount, splits);
        return splits;
    }
}

public class PercentageSplitStrategy implements SplitStrategy {
    @Override
    public List<Split> calculateSplits(double totalAmount, List<User> users, SplitInput input) {
        double totalPct = input.getPercentages().values().stream().mapToDouble(Double::doubleValue).sum();
        if (Math.abs(totalPct - 100.0) > 0.01) throw new IllegalArgumentException("Percentages must sum to 100");

        List<Split> splits = new ArrayList<>();
        for (User user : users) {
            double pct = input.getPercentages().getOrDefault(user, 0.0);
            PercentageSplit split = new PercentageSplit(user, pct);
            split.setAmount(totalAmount * pct / 100.0);
            splits.add(split);
        }
        return splits;
    }
}

public class SharesSplitStrategy implements SplitStrategy {
    @Override
    public List<Split> calculateSplits(double totalAmount, List<User> users, SplitInput input) {
        int totalShares = input.getShares().values().stream().mapToInt(Integer::intValue).sum();
        List<Split> splits = new ArrayList<>();
        for (User user : users) {
            int userShares = input.getShares().getOrDefault(user, 0);
            SharesSplit split = new SharesSplit(user, userShares);
            split.setAmount(totalAmount * userShares / totalShares);
            splits.add(split);
        }
        return splits;
    }
}

// ── Strategy factory ────────────────────────────────────────────────────────

public class SplitStrategyFactory {
    public static SplitStrategy getStrategy(SplitType type) {
        return switch (type) {
            case EQUAL      -> new EqualSplitStrategy();
            case EXACT      -> new ExactSplitStrategy();
            case PERCENTAGE -> new PercentageSplitStrategy();
            case SHARES     -> new SharesSplitStrategy();
        };
    }
}
```

---

## Step 4 — Balance Calculation

```java
// ── User ────────────────────────────────────────────────────────────────────

public class User {
    private final String userId;
    private final String name;
    private final String email;

    public User(String userId, String name, String email) {
        this.userId = userId;
        this.name = name;
        this.email = email;
    }
    // getters...
}

// ── Expense ─────────────────────────────────────────────────────────────────

public class Expense {
    private final String expenseId;
    private final String description;
    private final double totalAmount;
    private final User paidBy;
    private final List<Split> splits;
    private final LocalDateTime createdAt;

    public Expense(String description, double totalAmount, User paidBy, List<Split> splits) {
        this.expenseId = UUID.randomUUID().toString();
        this.description = description;
        this.totalAmount = totalAmount;
        this.paidBy = paidBy;
        this.splits = Collections.unmodifiableList(splits);
        this.createdAt = LocalDateTime.now();
    }

    public User getPaidBy() { return paidBy; }
    public List<Split> getSplits() { return splits; }
    public double getTotalAmount() { return totalAmount; }
}

// ── ExpenseService ───────────────────────────────────────────────────────────

public class ExpenseService {
    // balances: Map<owerId, Map<owedId, amount>>
    // positive value means "ower" owes "owed"
    private final Map<String, Map<String, Double>> balances = new HashMap<>();
    private final List<Expense> expenses = new ArrayList<>();

    public Expense addExpense(String description, double amount, User paidBy,
                               List<User> participants, SplitType splitType, SplitInput input) {
        SplitStrategy strategy = SplitStrategyFactory.getStrategy(splitType);
        List<Split> splits = strategy.calculateSplits(amount, participants, input);

        Expense expense = new Expense(description, amount, paidBy, splits);
        expenses.add(expense);

        // Update balance sheet
        for (Split split : splits) {
            User owes = split.getUser();
            if (!owes.equals(paidBy)) {
                updateBalance(owes.getUserId(), paidBy.getUserId(), split.getAmount());
            }
        }
        return expense;
    }

    private void updateBalance(String owerId, String owedId, double amount) {
        balances.computeIfAbsent(owerId, k -> new HashMap<>());
        balances.computeIfAbsent(owedId, k -> new HashMap<>());

        // owerId owes owedId: amount
        balances.get(owerId).merge(owedId, amount, Double::sum);
        // owedId is owed by owerId: -amount (net off)
        balances.get(owedId).merge(owerId, -amount, Double::sum);
    }

    public Map<String, Double> getBalancesForUser(String userId) {
        return balances.getOrDefault(userId, Collections.emptyMap())
            .entrySet().stream()
            .filter(e -> Math.abs(e.getValue()) > 0.01)
            .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));
    }

    public void printBalances(String userId, Map<String, User> userDirectory) {
        Map<String, Double> userBalances = getBalancesForUser(userId);
        if (userBalances.isEmpty()) {
            System.out.println(userId + ": All settled up!");
            return;
        }
        for (Map.Entry<String, Double> entry : userBalances.entrySet()) {
            String otherUserId = entry.getKey();
            double amount = entry.getValue();
            String otherName = userDirectory.getOrDefault(otherUserId, new User(otherUserId, "Unknown", "")).getName();
            if (amount > 0) {
                System.out.printf("%s owes %s: ₹%.2f%n",
                    userDirectory.get(userId).getName(), otherName, amount);
            }
        }
    }
}
```

---

## Step 5 — Simplify Debts Algorithm

> [!NOTE]
> **This is the core differentiator.** The naive approach (A pays B, B pays C, C pays D) results in O(n) transactions per person. Splitwise's "Simplify Debts" reduces total transactions by netting out via a greedy algorithm with a heap.

**The Algorithm:**

1. Compute net balance for each person: `net[i] = total owed to them - total they owe`
2. Positive net = they should receive money
3. Negative net = they should pay money
4. Use two heaps (max-heap for creditors, min-heap for debtors)
5. Greedily match largest creditor with largest debtor

```java
public class DebtSimplifier {

    public List<String> simplifyDebts(Map<String, Double> netBalances) {
        // Max-heap for creditors (positive balance — should receive)
        PriorityQueue<double[]> creditors = new PriorityQueue<>((a, b) -> Double.compare(b[0], a[0]));
        // Max-heap for debtors (negative balance — should pay, store as positive for comparison)
        PriorityQueue<double[]> debtors  = new PriorityQueue<>((a, b) -> Double.compare(b[0], a[0]));

        // Separate into creditors and debtors
        // Store [amount, userId_index]
        List<String> userIds = new ArrayList<>(netBalances.keySet());
        for (int i = 0; i < userIds.size(); i++) {
            double balance = netBalances.get(userIds.get(i));
            if (balance > 0.01)       creditors.offer(new double[]{balance, i});
            else if (balance < -0.01) debtors.offer(new double[]{-balance, i}); // store as positive
        }

        List<String> transactions = new ArrayList<>();

        while (!creditors.isEmpty() && !debtors.isEmpty()) {
            double[] creditor = creditors.poll();
            double[] debtor   = debtors.poll();

            double creditAmount = creditor[0];
            double debtAmount   = debtor[0];
            String creditorId   = userIds.get((int) creditor[1]);
            String debtorId     = userIds.get((int) debtor[1]);

            double settledAmount = Math.min(creditAmount, debtAmount);

            transactions.add(String.format("%s pays %s ₹%.2f", debtorId, creditorId, settledAmount));

            double remainingCredit = creditAmount - settledAmount;
            double remainingDebt   = debtAmount   - settledAmount;

            if (remainingCredit > 0.01) creditors.offer(new double[]{remainingCredit, creditor[1]});
            if (remainingDebt   > 0.01) debtors.offer(new double[]{remainingDebt,   debtor[1]});
        }

        return transactions;
    }

    // Compute net balances from raw balance map
    public Map<String, Double> computeNetBalances(Map<String, Map<String, Double>> rawBalances) {
        Map<String, Double> net = new HashMap<>();
        for (Map.Entry<String, Map<String, Double>> outerEntry : rawBalances.entrySet()) {
            String userId = outerEntry.getKey();
            double netBalance = outerEntry.getValue().values().stream()
                .mapToDouble(Double::doubleValue).sum();
            net.put(userId, netBalance);
        }
        return net;
    }
}
```

**Example walkthrough:**

```
Raw balances:
  Alice net: +500 (should receive 500)
  Bob   net: -300 (owes 300)
  Carol net: -200 (owes 200)

Sorted:
  Creditors max-heap: [Alice: +500]
  Debtors max-heap:   [Bob: 300, Carol: 200]

Iteration 1: Alice(500) vs Bob(300)
  → Bob pays Alice ₹300
  → Alice remaining: 200, Bob: settled

Iteration 2: Alice(200) vs Carol(200)
  → Carol pays Alice ₹200
  → Both settled

Result: 2 transactions (optimal — can't do better)
```

---

## Step 6 — Group Expense Support

```java
public class Group {
    private final String groupId;
    private final String name;
    private final List<User> members;
    private final List<Expense> expenses;

    public Group(String groupId, String name, List<User> members) {
        this.groupId = groupId;
        this.name = name;
        this.members = new ArrayList<>(members);
        this.expenses = new ArrayList<>();
    }

    public Expense addGroupExpense(ExpenseService expenseService, String description,
                                    double amount, User paidBy, SplitType splitType, SplitInput input) {
        Expense expense = expenseService.addExpense(description, amount, paidBy, members, splitType, input);
        expenses.add(expense);
        return expense;
    }

    public List<User> getMembers() { return Collections.unmodifiableList(members); }
    public List<Expense> getExpenses() { return Collections.unmodifiableList(expenses); }
}
```

---

## Step 7 — Scalability Considerations

| Concern | Challenge | Solution |
|---|---|---|
| Balance consistency | Multiple concurrent expense additions | Distributed lock per user pair, or event sourcing |
| Large groups | 1000-member group expense → 1000 splits | Batch insert splits, async balance recalculation |
| Historical expenses | Millions of expenses over time | Shard by userId or groupId; cache current balances |
| Debt simplification at scale | Recompute on every expense? | Lazy: compute on "Simplify Debts" request only |
| Notifications | Notify users when expense added | Event-driven: expense service publishes to Kafka topic |

**Data model for production (SQL sketch):**

```sql
-- Core tables
users(id, name, email)
groups(id, name, created_by)
group_members(group_id, user_id)
expenses(id, description, amount, paid_by, group_id, created_at, split_type)
splits(id, expense_id, user_id, amount)

-- Denormalized balance cache (updated on each expense, invalidated on delete)
balances(user_id, owed_by_user_id, amount)
-- Query: SELECT * FROM balances WHERE user_id = ? OR owed_by_user_id = ?
```

---

## Revision Cheatsheet

```
Entities:       User, Group, Expense, Split (Equal/Exact/Percentage/Shares), Balance
Patterns:       Strategy (SplitStrategy), Factory (SplitStrategyFactory)
Balance map:    Map<owerId, Map<owedId, amount>> — bidirectional updates
Simplify algo:  Net balance per user → MaxHeap creditors + MaxHeap debtors → greedy settle
Complexity:     Simplify = O(n log n), addExpense = O(participants)
Key interview:  "Simplify Debts" greedy algorithm is the core test
Edge cases:     Penny rounding (EqualSplit last user absorbs), zero-balance filtering
```
