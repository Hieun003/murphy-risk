# Example: Race Condition (Red Tier, No-Shield Case)

## Task

```go
func (a *Account) Withdraw(amount float64) error {
    if a.Balance < amount {
        return ErrInsufficientFunds
    }
    // ... time passes, no lock held ...
    a.Balance -= amount
    return nil
}
```

Called concurrently from multiple goroutines handling simultaneous withdrawal requests for the same account.

## Step 1: Tier Classification

*   **Blast Radius:** Service — this is the core balance-mutation path, called by every withdrawal request across the API.
*   **Risk Properties:** Side effect ✅, hard to reverse (money already left the account) ✅, shared mutable state across goroutines ✅, security/financial-sensitive path ✅. Four of five boxes checked.
*   **Confidence:** Low — no existing lock pattern found elsewhere for `Account` mutations; no test exercises concurrent withdrawals.
*   **Existing Guardrails:** None found — no mutex, no DB-level constraint enforcing non-negative balance, no alerting on negative balances.

→ **Tier:** 🔴 Red. High blast radius, multiple risk properties, low confidence, no existing guardrails. Full Contract required before shipping.

## Step 2 & 3: Full Risk Contract

### ⚠️ Check-then-mutate is not atomic

*   **Asset:** Data integrity of account balances (and, downstream, the company's actual money).
*   **Assumption:** No two withdrawal requests for the same account will be processed at the exact same time.
*   **Evidence:** None — no test exercises concurrent withdrawals, and nothing in the code enforces this assumption.
*   **Scenario:** Account with $100 receives two concurrent $80 withdrawal requests. Both read `Balance = 100`, both pass the `< amount` check, both succeed. Final balance: -$60. This is a real financial loss, not just a logic bug — money has already been disbursed twice against funds that only existed once.
*   **Current Guardrails:** None found.

⚠️ **No adequate Shield available.** This is a race condition on shared financial state. No fallback, timeout, or retry reduces the actual risk here — those mitigations help with availability problems, not correctness problems. A "quick" mitigation like adding a delay would not prevent the double-read; it would only make the race harder to reproduce in testing, which is worse than not mitigating at all (false confidence).

**Fix required:** Make the check-and-mutate atomic. Two standard approaches:

1.  **Mutex per account** — lock `a.mu.Lock()` around the read-check-write sequence. Simple, correct, but a contention point under very high concurrent traffic on one account.
2.  **Database-level atomic operation** — e.g. `UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ?`, checking rows-affected to detect insufficient funds. Pushes the atomicity guarantee to the DB, scales better, but requires the balance to live in a transactional store rather than just an in-memory struct.

*   **Complexity Tax:** Implementation tax is low for either fix (a few lines), but maintenance tax differs — a DB-level fix needs no in-process coordination if other processes also write to the same row, while a mutex-only fix would silently fail to close the race if the balance is also written elsewhere outside this process.
*   **Accepted Risk:** Not applicable here — there's no version of "accept and move on" that doesn't mean accepting silent financial loss. This is a case where Accepted Risk is not a reasonable option, and the contract should say so rather than force-fill the field.
*   **Exit Condition:** Not applicable — this should be fixed before shipping, not deferred.

**Question to weigh:** Is `Account.Balance` authoritative in memory, or backed by a database? This determines which Fix approach is viable — worth checking before deciding, since retrofitting a mutex onto state that's also written directly to a DB elsewhere won't actually close the race.

## Outcome

The team confirmed `Balance` was also persisted directly to Postgres elsewhere, so an in-memory mutex alone would not have closed the race (a DB write from another process could still interleave). They moved to the database-level atomic update.
