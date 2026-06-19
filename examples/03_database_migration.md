# Example: Database Migration (Orange Tier)

## Task

```sql
ALTER TABLE users DROP COLUMN legacy_phone_format;
ALTER TABLE users ADD COLUMN phone_e164 VARCHAR(20);
```

Migration to be run against the production `users` table as part of a phone-number format standardization.

## Step 1: Tier Classification

*   **Blast Radius:** Cross-system — `users` table is read/written by the API service, the notification service, and a nightly analytics job. Search shows `legacy_phone_format` referenced in 6 files across 2 services.
*   **Risk Properties:** Side effect ✅, hard to reverse (dropping a column loses data unless backed up) ✅, shared state across services ✅. Three boxes checked.
*   **Confidence:** Medium — migrations have been run before in this codebase with a rollback convention, but no existing migration has dropped a column with active readers elsewhere.
*   **Existing Guardrails:** Migration rollback scripts exist as a convention in this repo (partial guardrail), but no automated check confirms all readers of a dropped column have been updated first.

→ **Tier:** 🟠 Orange. Cross-system blast radius and irreversible data loss risk, but not a correctness-class failure like a race condition — Standard Contract is appropriate.

## Step 2 & 3: Standard Risk Contract

### ⚠️ Column drop can break services not yet redeployed

*   **Asset:** Service availability (notification delivery specifically) and deploy-pipeline correctness.
*   **Assumption:** All services reading `legacy_phone_format` will have been redeployed to stop reading it before this migration runs.
*   **Evidence:** None found — migrations and deploys run independently in this pipeline; there's no enforced ordering between them.
*   **Scenario:** Migration runs first (common in CI/CD pipelines that migrate-then-deploy). The notification service, still on old code, throws on every phone lookup. Outbound SMS notifications silently fail for all users until the redeploy catches up.
*   **Current Guardrails:** A rollback script convention exists, but nothing prevents the ordering problem itself — rollback only helps after the fact.

| | Shield | Fix | Accepted Risk |
|---|---|---|---|
| **Approach** | Keep `legacy_phone_format` in this migration (don't drop it yet); add `phone_e164` alongside it. Drop the old column in a later, separate migration once all services confirm they no longer read it. | Coordinate strict deploy-then-migrate ordering (e.g. feature flags) so services are guaranteed to be on new code before the column disappears. | Run as a single migration now, accepting the notification-failure window if deploy timing doesn't line up. |
| **What it solves** | Removes the risk entirely by simply not removing data old-code readers still need | Solves it without a two-step migration, if the ordering is implemented correctly | Nothing — saves a migration step, accepts the outage scenario above |
| **What it doesn't solve** | Table temporarily carries both columns — minor cleanup debt | More process to get right; a missed flag still causes the same failure | — |
| **Complexity Tax** | Implementation: trivial (split one migration into two) | Operational: needs deploy orchestration infrastructure if it doesn't already exist | — |

**Exit Condition:** Revisit the single-migration Accepted-Risk option only if this team gets reliable, enforced deploy-before-migrate ordering in its pipeline — until then, the Shield's two-step approach is the safer default regardless of the extra step.

**Question to weigh:** Has migration/deploy ordering ever caused an incident on this team before? If so, that's direct evidence the Shield is worth the extra step here.

---

### ⚠️ Backfill bugs could cause irreversible data loss

*   **Asset:** User contact data integrity (the phone numbers themselves).
*   **Assumption:** The backfill script correctly converts every row from `legacy_phone_format` to `phone_e164` before the old column is dropped.
*   **Evidence:** None found — no dry run or validation pass exists yet for the backfill logic.
*   **Scenario:** The backfill script has an edge case for international numbers, silently writes NULL or malformed E.164 values for a subset of users — and the original data needed to fix it by hand is already gone once the old column is dropped.
*   **Current Guardrails:** None found specific to this backfill.

⚠️ **Weak Shield only.** Backing up `legacy_phone_format` to a separate table or export before dropping it doesn't catch a backfill bug, but it does make one recoverable instead of catastrophic — reducing blast radius from "permanent data loss" to "recoverable with effort." This is a Weak Shield, not a full solution.

**Fix required for the actual bug risk:** Run the backfill against a copy of production data first, diff old vs. new format for every row, and manually review any row where the conversion looks ambiguous (e.g. numbers without a clear country code) before running it against the live table.

**Accepted Risk:** Not recommended here given the asset (user contact data) and the lack of any evidence the backfill logic has been validated — but ultimately the call of whoever owns this migration.

## Outcome

The team split the migration: added `phone_e164` and ran a backup-then-backfill-then-verify pass first, leaving `legacy_phone_format` in place. The column drop was scheduled as a separate migration two weeks later, after confirming via logs that nothing was still reading the old column.
