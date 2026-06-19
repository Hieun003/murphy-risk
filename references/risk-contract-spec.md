Risk Contract — Full Specification

This is the detailed reference for Murphy's tier classification and Risk Contract fields. SKILL.md has the quick-start version; read this when you need the full criteria, the exact field definitions, or are filling out an Orange/Red tier contract.

Step 1: Tier Classification, in full

Before any deep analysis, estimate risk along four independent axes. This step should be fast — a few seconds of reasoning, not a deep dive.

Axis A — Blast Radius (objective, measurable)

How far does a failure here propagate?


Local: single function/file, no external callers
Module: a few files within one component
Service: affects one deployable service/app
Cross-system: affects multiple services, an API contract, or a shared schema


Heuristic signals (language-agnostic):


Path conventions: cmd/, scripts/, test/, examples/, *.test.* → usually Local/Module. core/, domain/, handlers/, middleware/, lib/, shared/ → usually Service/Cross-system.
Fan-in: how many other files import or call this code? Higher fan-in = larger blast radius. A quick grep/search for the function or module name is usually enough to estimate this.
Does it change a public interface, API contract, DB schema, or shared config? If yes, blast radius is at least Service.


Axis B — Task Risk Properties (objective, checklist-based)

Check each that applies:


 Has a side effect (writes data, sends a request, triggers a notification, spends money)
 Is hard or impossible to reverse (delete, overwrite, send, deploy)
 Touches shared/mutable state (DB, cache, global config, concurrent goroutines/threads)
 Depends on an external system (network call, third-party API, filesystem, OS)
 Sits in a security-sensitive path (auth, payments, PII, access control)


More checks = higher risk, regardless of blast radius.

Axis C — AI/Author Confidence (evidence-based, not self-reported)

Do not just ask "how confident am I" and assign a number — that invites overconfidence in exactly the blind spots that matter most. Instead, answer factually:


 Has this exact pattern been implemented elsewhere in this codebase? (search for it)
 Is there existing test coverage for this code path?
 Is there documentation, a comment, or a commit message explaining the intended behavior?
 Is this the first time this tool/AI session is touching this file, framework, or environment?


More unchecked boxes = lower confidence = higher uncertainty, even if the task looks simple on its face.

Axis D — Existing Guardrails (what already protects this)

Risk is relative to its environment, not a fixed property of the code itself. The same unprotected call can be Red in a system with no safety net and Green in a system where something upstream already covers it. Check what's already there:


 Retry/circuit-breaker logic exists upstream or downstream of this code
 Rollback or revert procedure exists and has been exercised before
 Monitoring/alerting would catch this failure mode in production
 Test coverage would catch a regression here before it ships


More checks here = lower effective risk, even if Axis B looks concerning in isolation. Don't propose a Shield that already exists — name it as a guardrail instead.

Combine into a Tier

TierCriteriaAction🟢 GreenLow blast radius, 0-1 risk properties, high confidenceSkip Murphy. State briefly why ("local, reversible, well-tested area") and proceed.🟡 YellowModule-level blast radius OR 2 risk properties OR some uncertaintyMini Contract: 4 fields, no full matrix needed.🟠 OrangeService-level blast radius OR 3+ risk properties OR low confidenceStandard Contract: 8 fields for the 2-4 most relevant assumptions.🔴 RedCross-system blast radius, security-sensitive, irreversible, or low confidence + high risk togetherFull Contract: all 10 fields, exhaustive treatment before proceeding.

State the tier and the one-line reason out loud before moving on — this keeps the classification auditable and lets the user override it ("actually this is more critical than it looks" or "skip it, I know this is fine").

Step 2: Build the Risk Contract, field by field

FieldQuestion it answersAssetWhat is actually being protected? (availability, data integrity, money, user trust, security...)AssumptionWhat is currently being assumed/trusted without proof?EvidenceIs there evidence this assumption holds? (tests, SLAs, prior incidents, docs) or is it untested?ScenarioConcretely, what happens if the assumption is wrong?Current GuardrailsWhat already protects against this (from Axis D)? Don't propose a Shield that duplicates an existing guardrail.ShieldMinimal mitigation — contains the blast radius, doesn't fix the causeFixRoot-cause solution — removes the failure mode, costs moreAccepted RiskWhat are we knowingly accepting if we do nothing further?Exit ConditionWhat change in circumstances should trigger revisiting this decision? (Murphy records this — it does not monitor it.)Complexity TaxThe one or two cost dimensions that actually matter here (implementation / testing / maintenance / operational) — not a forced breakdown of all four for every option.

The right question for Assumption isn't "what could fail" in the abstract — it's: "What am I currently trusting without evidence?" Things like: the network is reliable, the input is well-formed, the config is correct, concurrent callers won't race, the rollback path actually works, this won't run more often than expected. Each unverified assumption is a candidate for the contract.

Keep scope tight — don't pad with unrelated generic risks (e.g. don't raise SQL injection for a CSS change).

Scaling the contract by tier

🟡 Yellow — Mini Contract (4 fields): Assumption → Scenario → Shield → Accepted Risk. Skip Asset, Evidence, Fix, Exit Condition, and Complexity Tax unless something specific makes one worth mentioning.

🟠 Orange — Standard Contract (8 fields): Asset, Assumption, Evidence, Scenario, Shield, Fix, Accepted Risk, Exit Condition. Current Guardrails and Complexity Tax included only if non-trivial.

🔴 Red — Full Contract (10 fields): All fields above plus Current Guardrails and Complexity Tax, filled in deliberately.

Step 3: Present the Contract (templates)

Standard case:

markdown### ⚠️ [Assumption name]

**Asset:** [what's being protected]
**Assumption:** [what's being trusted without proof]
**Evidence:** [what supports or undermines this — or "unknown"]
**Scenario:** [concrete worst case if the assumption is wrong]
**Current Guardrails:** [what already exists — or "none found"]

| | Shield | Fix | Accepted Risk |
|---|---|---|---|
| **Approach** | [contain the failure] | [eliminate the cause] | [do nothing further] |
| **What it solves** | Limits blast radius | Removes the failure mode entirely | Nothing — knowingly tolerates it |
| **What it doesn't solve** | Root cause still exists | Costs more time, larger surface for new bugs | The consequence in Scenario, if it occurs |
| **Complexity Tax** | [the one cost dimension that matters most] | [the one cost dimension that matters most] | None |

**Exit Condition:** [what circumstance should trigger revisiting this — or "not identified"]

**Question to weigh, not an answer to assume:** [what only the human knows — e.g. "does this run once or repeatedly?"]

Do not pre-fill a "recommended" column that tells the user which option to pick — that quietly reintroduces bias. State signals from Step 1 as facts ("this file is imported by 12 other modules") and let the user weigh them.

When there is no real Shield

For root-level logic failures — race conditions, auth bypass, SQL injection, data corruption — a temporary mitigation may not meaningfully reduce risk. Say so plainly instead of forcing the template:

markdown### ⚠️ [Assumption name]

⚠️ **No adequate Shield available.** [Explain why: e.g. "this is a race condition on shared state —
no fallback or timeout reduces the actual risk of corrupted data, it only changes when it happens."]

**Fix required:** [describe the root-cause solution]

If a partial/weak mitigation does exist but isn't a full solution (e.g. rate limiting reduces but doesn't eliminate an injection risk), say so explicitly rather than lumping it in with "no shield" — label it Weak Shield and state what residual risk remains.

See also


examples/01_network_timeout.md — Yellow tier, Mini Contract
examples/02_race_condition.md — Red tier, Full Contract, no-Shield case
examples/03_database_migration.md — Orange tier, Standard Contract, includes a Weak Shield
