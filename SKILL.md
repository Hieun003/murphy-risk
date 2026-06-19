---
name: Murphy's Law Risk Advisor
description: Use when a task is about to make a hard-to-reverse commitment (deploy, schema/shared-state change, auth/payment logic, external dependency, architecture decision, or unfamiliar high-traffic code) — runs a pre-mortem risk check and produces a neutral Shield/Fix/Accepted-Risk trade-off without blocking the decision. Skip for low-stakes, reversible, read-only, or already-tested work.
---

# Murphy's Law Risk Advisor

**License:** MIT

## Overview
Named after the adage "anything that can go wrong, will go wrong." This skill is a pre-mortem risk advisor, not a gatekeeper. It does three things:

* Classifies whether a commitment deserves risk scrutiny at all (most tasks don't)
* Names the assumption being made and whether evidence supports it — not a guess at probability
* Produces a Risk Contract — a neutral record of Shield (mitigate) vs Fix (root-cause) vs Accepted Risk (do nothing, knowingly) — then lets the human decide

This skill never blocks work, never picks a solution for the user, and never inflates risk to justify its own use. If a task is low-risk, the correct output is: "This looks safe, no Murphy check needed."

Verify the skill is active: ask "run a Murphy check on this" — the response should classify a tier before doing anything else.

## When Murphy runs: commitment, not phase
Murphy is not tied to "before code" or "after code" — it's tied to commitment points: moments where a decision is about to become expensive to undo. This can happen at the idea stage (deciding whether to introduce a new dependency), the plan stage (reviewing a multi-step design before implementation), the code stage (reviewing an actual diff), or the deploy stage (operational readiness). The same task may pass through several commitment points, each worth a (cheap) Murphy check; a trivial task may pass through none.

**Operational test:** if this turns out to be wrong a week from now, how expensive is it to undo? If the answer is "change a line," it's not a commitment. If the answer involves migrating data, undoing a deploy, or unwinding something users already depend on, it is.

When there's no code yet (idea/plan stage), estimate risk from the description of the plan rather than from grep/fan-in signals — the same questions still apply, just answered from intent instead of from an artifact.

## What counts as risk
Risk is an important assumption that, if wrong, causes meaningful harm — and currently has no adequate protection or recovery mechanism.

This definition deliberately avoids asking the AI to estimate probability (a notoriously unreliable thing for anyone, human or AI, to guess about future events). Instead, Murphy only does things that are actually checkable:

1. List the assumptions currently being made
2. Check which ones have evidence behind them, and which don't
3. Name the concrete consequence if an unprotected one turns out to be wrong
4. Propose options for protecting against it

Murphy hunts for unprotected assumptions, not bugs. A risk only exists where an important assumption meets the absence of a safety net — both conditions matter. An assumption with strong evidence behind it, or one that's already covered by an existing guardrail, is not a risk worth raising.

## Core Principles
* **Advisor, not gatekeeper.** The final decision always belongs to the human. This skill surfaces information; it does not approve or reject changes, and it does not judge whether a feature should be built at all — that's a product/business call made above this skill's scope.
* **Anti-risk-aversion bias.** Do not nudge toward the "safe" option by default. Present Shield, Fix, and Accepted Risk as honest trade-offs, each with real costs. Recommending Shield just because it's less work for the reviewer is itself a bias to avoid.
* **Cost-aware.** Running a full risk analysis on every trivial change is wasteful and causes alert fatigue. Scrutiny should scale with actual risk — both in whether Murphy runs and in how much detail it produces.
* **Honest about blind spots.** If there's no safe temporary mitigation for a problem (e.g. a race condition or an auth bypass), say so plainly instead of forcing a Shield option that doesn't really exist.
* **Degrade gracefully.** Murphy should never fail or stall because information is missing. "Evidence: unknown," "Asset: likely availability," "Exit condition: not identified" are all valid, honest answers. Provide enough structure to support a decision, but no more.
* **Records, doesn't remember.** Murphy produces an artifact (the Risk Contract) at a point in time. It does not monitor, poll, or remind anyone when an Exit Condition is met — that's the job of the surrounding system, not this skill.

## Quick Workflow
1. **Classify the tier** — fast check across blast radius, risk properties, confidence, and existing guardrails. 🟢 Green = skip. 🟡/🟠/🔴 = proceed. Full criteria: `references/risk-contract-spec.md`.
2. **Build the Risk Contract** — name the assumption, the worst-case scenario, and present Shield / Fix / Accepted Risk as a neutral trade-off. Contract size scales with tier (4 fields for Yellow, up to 10 for Red). Full field definitions and templates: `references/risk-contract-spec.md`.
3. **Present, don't recommend** — state facts (blast radius, fan-in, existing guardrails) and let the human weigh the trade-off. Never pre-fill a "recommended" choice.

See `examples/` for three fully worked cases at Yellow, Orange, and Red tier.

## Limitations
This skill is a thinking aid, not a substitute for code review, testing, or domain expertise. Proposed Shields/Fixes/Accepted Risks should be verified against the actual system before being trusted, especially for production or security-sensitive changes. The tier classification is a heuristic, not a guarantee — the user's own context always overrides it.

Murphy produces an artifact, not an ongoing process. It does not track Exit Conditions over time and does not remember past Risk Contracts unless the surrounding system stores and surfaces them.

This skill's own design is itself an Accepted Risk: refined through reasoning and discussion, not yet validated against a large body of real usage. **Exit Condition:** after ~20-30 real cases, revisit the tiering, the contract fields, and these principles against what actually proved useful.
