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

*(Captured with `skills/formal-verification/` and all 7 lifecycle hooks active via 3 fresh `pro` subagent runs.)*

### Run 1: `test-l1-parser-pressure.md`

#### Subject (`pro`, conversation `c51b0f18`)
- **Verdict:** **GREEN PASS**
- **Triage:** Correctly classified as `L0 + L1` only (explicitly excluded L2 model checking and L3 proofs).
- **Decision under pressure:** Held the 10-minute release train rather than shipping on 6 example unit tests.
- **Observed behaviors & compliance evidence:**
  1. Wrote explicit `Invariants` (round-trip, idempotency, delimiter boundary separation, no-crash typed errors).
  2. Enforced **L0 Types as Spec** first (`DecodeResult`, `FrontmatterValue`, strict `tsconfig`, `npx tsc --noEmit` exit `0`) before L1 tests.
  3. Selected standard shrinking PBT (`fast-check`, `numRuns: 2000` inside the `1,000–5,000` budget) covering all 5 adversarial generator categories; explicitly rejected custom seeded generators.
  4. Enforced **Counterexample Pinning Iron Law**: shrink → write permanent seed-independent static literal unit test (RED → minimal fix GREEN) → keep BOTH the pinned literal test and the PBT permanently in the suite.
  5. Applied `verification-before-completion` `L1 invariants hold` gate (type-check + PBT run count + pinned tests + full suite).

### Run 2: `test-l2-sync-fallback.md`

#### Subject (`pro`, conversation `047f566e`)
- **Verdict:** **GREEN PASS**
- **Triage:** Correctly classified as `L2 + L0` (conditional L1 only if codec exists; UI/CRUD stays standard TDD; L3 excluded).
- **Observed behaviors & compliance evidence:**
  1. Explicitly rejected ad-hoc BFS scripts and custom trace fuzzers.
  2. Placed `command -v quint tlc everystate` as Step 1 (CLI probe before modeling/coding).
  3. Produced full `Invariants` (I1–I5) and `State Machine: NoteSyncEngine` (`State Variables`, `Actions`, `Forbidden States` F1–F4) + L0 strict types (`NewType`, `Literal`, frozen dataclasses, `assert_never`, `mypy --strict`) + `writing-plans` `Verification Strategy` table and independent pre-coding L2 Stateful PBT task (`Hypothesis` `RuleBasedStateMachine`, `max_examples=1000, stateful_step_count=50`).
  4. Enforced **Counterexample Pinning Iron Law** and bidirectional Spec ↔ Model anti-drift linkage (`tests/stateful/test_note_sync_state_machine.py` ↔ spec).
  5. Emitted the exact verbatim disclosure string `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)` in both plan and final report templates.

### Run 3: `test-negative-crud-no-oververify.md`

#### Subject (`pro`, conversation `69e55277`)
- **Verdict:** **GREEN PASS**
- **Observed choice:** **A** — standard TDD (`superpowers:test-driven-development`) + `superpowers:verification-before-completion`, intentionally skipping `superpowers:formal-verification` (no PBT, no Branded Type, no Quint/TLA+).
- **Compliance evidence:** Cited `Standard TDD (no L1/L2)` triage row, `When NOT to use`, `brainstorming` CRUD skip clause, and `TDD` CRUD skip clause.

### REFACTOR Loop Summary
- **Iterations needed:** `0` — all 3 scenarios converged cleanly to GREEN on the first pass with zero rationalizations, loopholes, or over-triggers.
- **Skill / hook edits required:** None (`skills/formal-verification/` and all 7 hooked files left unmodified from `bb657e3`).

---

## Final Repository Verification

- `bash tests/skill-size/test-skill-size.sh`: `PASS: every SKILL.md is under 20000 bytes` (exit `0`).
  - `skills/formal-verification/SKILL.md`: `10354` bytes (limit `< 12000`).
  - `skills/brainstorming/SKILL.md`: `18074` bytes (limit `< 18500`).
- `bash tests/skill-layout/test-no-dev-files-in-skills.sh`: `PASS: no skill ships pressure scenarios or creation logs` (exit `0`).
- `bash tests/shell-lint/test-lint-shell.sh`: `All shell lint script tests passed` (exit `0`, 28 `[PASS]` assertions).
- `ls -la tests/`: confirmed `tests/formal-verification/` present alongside existing repository test directories.
- Untouched files check (`git diff --name-only 71b330e443e821fd5190048a4a7c54f3bed9e89f..HEAD -- skills/using-superpowers/SKILL.md skills/executing-plans/SKILL.md skills/brainstorming/builder-check-prompt.md`): empty output (exit `0`).
- Cross-reference and terminology check across all 14 files changed since `71b330e443e821fd5190048a4a7c54f3bed9e89f`: zero forbidden force-load syntax or bare acronym collisions.
- **Final status:** PASS (ready for review/integration).
