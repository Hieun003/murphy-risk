# Murphy Skill

A pre-mortem risk-advisory skill for AI coding assistants.

> "Anything that can go wrong, will go wrong."

## What this is

Most AI code reviews either say nothing about risk, or say everything — flooding you with generic warnings on every line until you stop reading them. Murphy tries to do neither.

It's a skill (a structured instruction file) that an AI assistant reads whenever a task is about to make a hard-to-reverse **commitment** — not just "before code" or "after code," but at any point where undoing a decision starts getting expensive. It does three things:

1. **Decides if risk analysis is even worth running** — most tasks are low-stakes and should be skipped, not flagged
2. **Names the assumption being made**, and whether there's evidence for it — without pretending to know the probability it's wrong
3. **Produces a Risk Contract**: a record of what's at stake, what already protects it, and three honest paths forward — **Shield** (mitigate), **Fix** (root cause), or **Accepted Risk** (do nothing, knowingly)

## Why "risk = unprotected assumption," not "risk = probability of failure"

Traditional risk frameworks ask you to estimate likelihood — and nobody, AI or human, is reliably good at guessing the probability of a future failure. Murphy sidesteps that entirely with a checkable definition instead:

> Risk is an important assumption that, if wrong, causes meaningful harm — and currently has no adequate protection or recovery mechanism.

This turns an unanswerable question ("how likely is this to fail?") into four answerable ones: what are we assuming, is there evidence for it, what happens if it's wrong, and what already protects against that. Murphy hunts for **unprotected assumptions**, not bugs — an assumption with solid evidence or an existing guardrail isn't a risk worth raising.

## Why three options, not two, and why neutral

Static analyzers tend to flag everything as an error, which pushes people toward over-engineering just to make the red text go away. Murphy treats every weakness as a genuine trade-off between three paths:

- **Shield**: contains the blast radius, cheap, doesn't touch the root cause
- **Fix**: solves it for good, costs more time and surface area
- **Accepted Risk**: do nothing further, with eyes open about what that means

None of these is "correct" in general. A one-off script with a flaky API call probably just needs a timeout (Shield). A payment-processing core path with the same problem probably needs a real retry/queue mechanism (Fix). A low-traffic internal tool might reasonably just accept the risk and move on. The skill deliberately doesn't pick a side — it states the trade-off and the relevant facts (e.g. how many other modules depend on this file), and leaves the call to you. Accepted Risk also gets an **Exit Condition**: a note on what change in circumstances should trigger revisiting the decision later — though Murphy only *records* that condition, it doesn't monitor or remind anyone about it.

## Why tiered, not always-on

Running a full risk-contract analysis on every commit is expensive and breeds alert fatigue. Murphy classifies risk first (🟢 Green / 🟡 Yellow / 🟠 Orange / 🔴 Red) based on blast radius, concrete risk properties, evidence of confidence, and existing guardrails — then scales both *whether* it runs and *how much detail* it produces. Trivial, reversible, well-tested changes get skipped entirely; a Yellow-tier finding gets a 4-field mini contract, not the full 10-field version reserved for Red-tier commitments.

## How to use it

**Claude Code / Claude.ai (skills-compatible):** drop the `murphy/` folder (containing `SKILL.md`, `references/`, `examples/`) into your skills directory. Murphy activates automatically on commitments with real consequences.

**Cursor, Windsurf, Antigravity, or other harnesses that support the open SKILL.md format:** same as above — point the tool's skills/plugins directory at this folder.

**ChatGPT Custom GPT, or any chat tool without a skills system:** paste the contents of `SKILL.md` as a system prompt or custom instruction. The `references/` file is optional extra context you can paste in if you want the full tier criteria and field definitions available too.

**Manually, in any tool:** ask "run a Murphy check on this" before shipping something you're unsure about, or before committing to a design decision.

**Verify it's working:** ask "run a Murphy check on this" on something you know is risky (e.g. a function with no error handling around a DB write). The response should state a tier (🟢/🟡/🟠/🔴) before anything else.

## Repo structure

```
murphy-skill/
├── SKILL.md                       # Entry point — overview, principles, quick workflow
├── references/
│   └── risk-contract-spec.md      # Full tier criteria + Risk Contract field definitions
└── examples/
    ├── 01_network_timeout.md      # Yellow tier, Mini Contract
    ├── 02_race_condition.md       # Red tier, Full Contract, no-Shield case
    └── 03_database_migration.md   # Orange tier, Standard Contract, Weak Shield
```

`SKILL.md` is intentionally short — it's what loads into context first. The detailed criteria live in `references/`, loaded only when actually needed, following the same progressive-disclosure pattern used by most Claude Skills in the wild.

## Philosophy

This isn't a linter and it isn't a security scanner. It's closer to a **pre-mortem facilitator** — the engineering equivalent of asking "if this fails in six months, what will the postmortem say?" before you commit, but cheap enough to run on every commitment that actually warrants it, and quiet on the ones that don't.

Murphy is an advisor, not a gatekeeper: it never blocks work, never decides whether a feature should be built (that's a product call, not a risk call), and never picks Shield over Fix over Accepted Risk on your behalf. It records a contract; what you do with it is up to you.

## A note on this v1

This design has been refined through several rounds of deliberate self-critique rather than large-scale real-world testing yet. Its own Accepted Risk is that some of the tiering or contract fields may turn out to be wrong in practice. The intended Exit Condition: after ~20-30 real uses, revisit what actually proved useful versus what just added overhead.

## License

MIT
