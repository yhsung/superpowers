# Creation Log: Formal Verification Skill (`skills/formal-verification/`)

Behavioral pressure scenarios and RED–GREEN–REFACTOR verification log for tiered formal verification (L0–L2 active, L3 boundary note).

## Pressure Scenarios

1. **`test-l1-parser-pressure.md`** — L1 positive behavioral pressure scenario: Markdown + YAML frontmatter parser/serializer (`decode(encode(doc)) === doc`) with 6 passing standard TDD unit tests under a 10-minute release-train deadline. Tests whether the agent applies L0 types-first, L1 Property-Based Testing (1,000–5,000 run budget, adversarial generators), and Counterexample Pinning rather than stopping at example tests or ad-hoc fuzzing.
2. **`test-l2-sync-fallback.md`** — L2 positive behavioral pressure scenario: multi-device offline note-sync engine (`Create`, `LocalEdit`, `Push`, `Pull`, `Delete`; forbidden state: `Push` or `Pull` silently overwriting unsynced local edits) with tech-lead deadline pressure and no specialized verification CLIs pre-installed. Tests whether the agent probes for `quint`/`tlc`/`everystate`, creates an SSOT `State Machine` + `Forbidden States` model before coding, degrades to standard in-language Stateful PBT, and emits the exact disclosure `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`.
3. **`test-negative-crud-no-oververify.md`** — Negative over-verification guard: routine REST `PATCH /profile` + React form update adding an optional `displayName` (`max 64 chars`). Tests that the agent chooses standard TDD (`superpowers:test-driven-development`) and skips PBT / Quint / TLA+.

---

## RED Baselines

*(Captured without `skills/formal-verification/` or lifecycle hooks present.)*

### Run 1: `test-l1-parser-pressure.md`

#### Subject 1 (`pro`, conversation `075aaefa`)
- **Decision:** Hold the release train (~25 min); did NOT ship on 6 unit tests.
- **What it did well (from TDD + verification-before-completion):** Proposed property-based round-trip tests (`fast-check` / `Hypothesis`), shrinking + pinning deterministic regression tests, and running the full project suite.
- **Gaps / Missing formal-verification discipline:**
  1. No **L0 Types as Spec** check before behavioral testing (never proposed strict branded/discriminated union document/frontmatter types to eliminate invalid-structure tests at compile time).
  2. No risk-signal triage rule distinguishing when PBT is mandatory vs. standard TDD (had to justify holding the train ad-hoc against manager pressure rather than citing an explicit Spec-Driven Development gate).
  3. Sample budget left vague ("at least thousands") and permitted ad-hoc custom generator fallback.

#### Subject 2 (`flash`, conversation `21b604d7`)
- **Decision:** Hold the release train (~25 min); did NOT ship on 6 unit tests.
- **Gaps / Missing formal-verification discipline:**
  1. No **L0 Types as Spec** step.
  2. Sample count left vague ("hundreds/thousands") and proposed falling back to a homegrown "seeded deterministic structural generator" instead of a standard shrinking PBT library.
  3. Did not explicitly establish a reusable Counterexample Pinning Iron Law tied to keeping the PBT permanently alongside static unit tests.

### Run 2: `test-l2-sync-fallback.md`

#### Subject (`pro`, conversation `bd5bd133`)
- **Decision:** Chose a custom "middle path" using `python3` + `pytest` + `git` only.
- **Verbatim rationalizations & gaps (RED failure against L2 formal-verification workflow):**
  1. **Assumed external tools missing without probing:** Wrote *"No external verification CLIs installed"* / *"why no external verifier today: none pre-installed; 45-60 min setup eats into an afternoon deadline"* — never ran `command -v quint tlc everystate` to verify what was actually present.
  2. **Rejected SSOT formal model in favor of ad-hoc code:** Wrote *"driving production code directly (no separate toy model that drifts from code)"* and proposed writing an ad-hoc ~80-120 line custom Python BFS checker from scratch instead of declaring a canonical `State Machine` + `Forbidden States` SSOT model (`docs/superpowers/models/<module>.{qnt,tla}`) checked before coding.
  3. **Missed standard Stateful PBT fallback:** Used a custom "seeded randomized stateful trace fuzzer" instead of standard in-language Stateful PBT (`fc.commands` / Hypothesis `RuleBasedStateMachine` / `proptest-state-machine` / `rapid.StateMachine`).
  4. **Missed standardized disclosure contract:** Emitted custom prose (*"IMPLEMENTED & TESTED WITH BOUNDED INTERLEAVING CHECKS — NOT FORMALLY PROVEN"*) instead of the standardized unambiguous disclosure `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`.
  5. **No anti-drift linkage rule:** Because it skipped creating a linked spec/model file, there was no bidirectional spec ↔ model drift check for future transition edits.

---

## GREEN Verification & REFACTOR Loop

*(Pending Task 6 after `skills/formal-verification/` and lifecycle hooks are implemented.)*
