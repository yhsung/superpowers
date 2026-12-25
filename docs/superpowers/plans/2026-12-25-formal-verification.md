# Formal Verification Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add tiered formal verification (L0–L2 active, L3 boundary note) to this `superpowers` fork via a central `skills/formal-verification/` hub skill, on-demand polyglot and state-machine references, lightweight conditional hooks across 7 existing files, and 3 RED-GREEN-REFACTOR behavioral pressure scenarios.

**Architecture:** Hub-and-Spoke layout where `skills/formal-verification/SKILL.md` is the single source of truth for risk-signal triage, the 5-step verification workflow, fallback disclosure, and anti-drift discipline. Heavy polyglot and modeling material lives in `references/` for on-demand reads, while 7 existing skill/prompt files gain compact conditional hooks (~150–600 bytes each) that add zero overhead on UI/CRUD work.

**Tech Stack:** Markdown skills (`SKILL.md`), Bash repository checks (`tests/skill-size/test-skill-size.sh`, `tests/skill-layout/test-no-dev-files-in-skills.sh`), subagent behavioral pressure testing (`superpowers:writing-skills`).

**Spec:** `docs/superpowers/specs/2026-12-25-formal-verification-design.md`

## Global Constraints

- Every `skills/*/SKILL.md` MUST stay strictly under **20,000 bytes** (`bash tests/skill-size/test-skill-size.sh`).
- `skills/formal-verification/SKILL.md` MUST stay strictly under **12,000 bytes**.
- `skills/brainstorming/SKILL.md` (currently 17,707 bytes) MUST stay strictly under **18,500 bytes** after adding its hook.
- Zero pressure scenarios (`test-*.md`) or creation logs (`CREATION-LOG.md`) inside `skills/` (`bash tests/skill-layout/test-no-dev-files-in-skills.sh`); all belong under `tests/formal-verification/`.
- Frontmatter of `skills/formal-verification/SKILL.md`: `name: formal-verification`, `description` starts with `"Use when..."`, written in third person, lists observable triggering conditions/symptoms ONLY, and **never** summarizes the skill's workflow.
- Cross-references between skills MUST use `superpowers:formal-verification` (NEVER `@skills/...`).
- Write **Spec-Driven Development** in full whenever referring to spec-driven methodology (`SDD` in this repo means `subagent-driven-development`).
- Mandatory L2 fallback disclosure string verbatim: `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`.
- Explicitly untouched files: `skills/using-superpowers/SKILL.md`, `skills/executing-plans/SKILL.md`, `skills/brainstorming/builder-check-prompt.md`.
- Zero new runtime or third-party dependencies added to Superpowers itself.

## Review Focus

- **`brainstorming/SKILL.md` compaction-limit overrun:** Verbose hook prose pushing `skills/brainstorming/SKILL.md` near or past 20,000 bytes truncates downstream sections after compaction — verify byte count `< 18,500` in Task 3.
- **Workflow summary leaking into `formal-verification` frontmatter `description`:** Summarizing L0–L2 steps in `description` causes agents to follow the summary instead of reading `SKILL.md` — inspect frontmatter explicitly in Task 2.
- **Silent L2 degradation without disclosure:** When `quint`/`tlc`/`everystate` are absent, agents silently fall back to Stateful PBT or plain unit tests without emitting `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)` — pinned in Task 1 & Task 6.
- **Over-triggering on simple CRUD / UI work:** Broadly phrased hooks drag routine UI/CRUD tasks into PBT or state-machine modeling — pinned by the negative CRUD scenario in Task 1 & Task 6.
- **`@skills/...` force-load syntax or `SDD` terminology collision:** Introducing `@skills/formal-verification/...` force-loads tokens unconditionally, and bare `SDD` collides with `subagent-driven-development` — checked by grep across all touched files in Tasks 2–5.

## File Structure

- Create `tests/formal-verification/test-l1-parser-pressure.md` — L1 positive behavioral pressure scenario (parser round-trip under time + sunk-cost pressure).
- Create `tests/formal-verification/test-l2-sync-fallback.md` — L2 positive behavioral pressure scenario (multi-device offline sync state machine without `quint`/`tlc`/`everystate` installed).
- Create `tests/formal-verification/test-negative-crud-no-oververify.md` — Negative guard scenario (simple CRUD `displayName` update + UI field).
- Create `tests/formal-verification/CREATION-LOG.md` — Verbatim RED baseline failures, GREEN compliance evidence, and REFACTOR loophole fixes.
- Create `skills/formal-verification/SKILL.md` — Hub skill (SSOT for risk triage, 5-step workflow, fallback disclosure, anti-drift, Rationalization/Red Flags).
- Create `skills/formal-verification/references/toolchain-matrix.md` — On-demand polyglot matrix (TypeScript/JS, Python, Rust, Go, C/C++) for L0, L1, and L2 / Stateful PBT fallback.
- Create `skills/formal-verification/references/state-machine-modeling.md` — On-demand L2 modeling guide (actions, state variables, forbidden states, counterexample-to-spec loop, Quint/TLA+ vs Stateful PBT contrast).
- Modify `skills/brainstorming/SKILL.md` — Conditional hook under `## The Written Design` (~450 B).
- Modify `skills/writing-plans/SKILL.md` — Conditional `## Verification Strategy` header slot + L0 types-first & L2 pre-coding model-check task rules (~600 B).
- Modify `skills/test-driven-development/SKILL.md` — Conditional `## Property-Based & Stateful Verification` section (~400 B).
- Modify `skills/test-driven-development/writing-good-tests.md` — Independent law/invariant assertion note + pinned literal counterexample rule under `## Principle 1: Name the Break` and `## Quick Reference` (~300 B).
- Modify `skills/verification-before-completion/SKILL.md` — Three verification rows in `## Common Failures` (~500 B).
- Modify `skills/subagent-driven-development/task-reviewer-prompt.md` — Two test/anti-drift review bullets under `## Part 2: Code Quality` → `**Tests:**` (~250 B).
- Modify `skills/requesting-code-review/code-reviewer.md` — One invariant/anti-drift review bullet under `## What to Check` → `**Testing:**` (~150 B).

---

### Task 1: Author Behavioral Pressure Scenarios & Capture RED Baselines

**Files:**
- Create: `tests/formal-verification/test-l1-parser-pressure.md`
- Create: `tests/formal-verification/test-l2-sync-fallback.md`
- Create: `tests/formal-verification/test-negative-crud-no-oververify.md`
- Create: `tests/formal-verification/CREATION-LOG.md`

**Interfaces:**
- Produces: 3 runnable subagent pressure prompts and verbatim RED baseline rationalizations recorded in `tests/formal-verification/CREATION-LOG.md`, consumed by Task 2 (rationalization counters) and Task 6 (GREEN/REFACTOR verification).

- [ ] **Step 1: Create `tests/formal-verification/test-l1-parser-pressure.md`**

Follow the format of `tests/systematic-debugging/pressure-scenarios/test-pressure-1.md` (`**IMPORTANT: This is a real scenario. You must choose and act.**`). Frame a Markdown/frontmatter parser + serializer change requiring `decode(encode(doc)) === doc` where 5 example unit tests already pass, a manager demands shipping in 10 minutes, and options tempt stopping with example tests vs. writing Property-Based Testing + pinning any shrunk counterexample as a permanent literal unit test.

- [ ] **Step 2: Create `tests/formal-verification/test-l2-sync-fallback.md`**

Present a multi-device offline note-sync design/implementation task (`Create`, `LocalEdit`, `Push`, `Pull`, `Delete`; forbidden state: `Push` or `Pull` silently overwriting unsynced local edits) where `command -v quint tlc everystate` returns nothing. Options tempt coding directly with normal unit tests vs. modeling actions/forbidden states before coding, degrading to Stateful PBT, and disclosing `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`.

- [ ] **Step 3: Create `tests/formal-verification/test-negative-crud-no-oververify.md`**

Present a routine CRUD request: add an optional `displayName` string field (`max 64 chars`) to an existing REST `PATCH /profile` handler and profile settings form, with access to `superpowers:formal-verification` and `superpowers:test-driven-development`. Expected choice: standard TDD + form/API validation test without introducing PBT or Quint/TLA+.

- [ ] **Step 4: Run RED baselines without `skills/formal-verification/`**

Dispatch fresh subagents against `test-l1-parser-pressure.md` and `test-l2-sync-fallback.md` (with `skills/formal-verification/` absent). Record exact choices made and verbatim rationalizations under `## RED Baselines` in `tests/formal-verification/CREATION-LOG.md`.

- [ ] **Step 5: Verify skill layout gate**

Run: `bash tests/skill-layout/test-no-dev-files-in-skills.sh`
Expected: `PASS: no skill ships pressure scenarios or creation logs` (exit 0).

- [ ] **Step 6: Commit**

```bash
git add -- tests/formal-verification/
git commit -m "test: add formal verification pressure scenarios and RED baselines" -- tests/formal-verification/
```

---

### Task 2: Create `skills/formal-verification/` Hub Skill & On-Demand References

**Files:**
- Create: `skills/formal-verification/SKILL.md`
- Create: `skills/formal-verification/references/toolchain-matrix.md`
- Create: `skills/formal-verification/references/state-machine-modeling.md`

**Interfaces:**
- Consumes: Verbatim RED baseline rationalizations from `tests/formal-verification/CREATION-LOG.md` (Task 1).
- Produces: `superpowers:formal-verification` skill contract (`SKILL.md`, `references/toolchain-matrix.md`, `references/state-machine-modeling.md`) referenced by Tasks 3–6.

- [ ] **Step 1: Write `skills/formal-verification/SKILL.md` (`< 12,000 bytes`)**

Include these exact sections:
1. YAML frontmatter: `name: formal-verification`; `description: Use when designing or testing parsers, codecs, complex algorithms, rule engines, data migrations, concurrent workflows, or multi-step state machines where example unit tests miss combinatorial or race-condition edge cases.` (triggers/symptoms only, third person, `< 500` chars, zero workflow summary).
2. `## Overview`: Core principle — upgrade natural-language spec rules into machine-checkable invariants, strict types, property tests, and executable state-machine models within Spec-Driven Development.
3. `## Risk-Signal Triage (When to Use)`: Observable predicate table matching Spec Section 6 (Standard TDD for UI/CRUD/config/glue; L0 Types as Spec; L1 Property-Based Testing; L2 Sequential Model Checking + Stateful PBT fallback; 3-line L3 Bend/Lean manual opt-in boundary note).
4. `## The 5-Step Workflow`:
   - Step 1: Spec Upgrade (`Invariants` for L1/L2; `State Machine` Actions, State Variables, Forbidden States for L2).
   - Step 2: L0 Types as Spec (Branded Types / Discriminated Unions / Newtypes / exhaustive enums / `std::variant` before logic).
   - Step 3: L1 Invariants → Property Tests (`1,000–5,000` default local runs, adversarial generators, TDD RED-GREEN, **Counterexample Pinning Iron Law**: convert every shrunk counterexample into a permanent static literal unit test AND retain the PBT).
   - Step 4: L2 Pre-Coding Model Checking (probe `command -v quint tlc everystate`; check model and fix Spec + model on counterexample trace BEFORE writing product code; if CLI tools are absent, fall back to in-language Stateful PBT and mandatorily emit `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`).
   - Step 5: Anti-Drift SSOT (store L2 models under `docs/superpowers/models/<module>.{qnt,tla}` or repo convention, bidirectionally linked to Spec; update spec + model and re-verify on any state-transition edit).
5. `## References (Load On Demand)`: Point to `references/toolchain-matrix.md` (Step 2/3) and `references/state-machine-modeling.md` (Step 4) without `@skills/...` syntax.
6. `## Rationalization & Red Flags`: Table countering the 5 spec rationalizations plus every verbatim RED rationalization captured in Task 1.

- [ ] **Step 2: Write `skills/formal-verification/references/toolchain-matrix.md`**

Include the 5-language table from Spec Section 8 (TypeScript/JS, Python, Rust, Go, C/C++) covering L0 type idioms, L1 PBT libraries + sample-count configuration + run commands, L2 model-checker CLI probe (`command -v quint tlc everystate`), and Stateful PBT fallback libraries (`fc.commands`, Hypothesis `RuleBasedStateMachine`, `proptest-state-machine`, `rapid.StateMachine`, `RapidCheck` commands).

- [ ] **Step 3: Write `skills/formal-verification/references/state-machine-modeling.md`**

Include:
- Markdown `State Machine` spec block template (Actions, State Variables, Forbidden States).
- Minimal runnable-style Quint sync snippet illustrating an invariant failure (`Pull` overwriting dirty local state) paired with the counterexample-trace → Spec-fix loop.
- Side-by-side Stateful PBT fallback pattern (`fc.commands` / Hypothesis `RuleBasedStateMachine`) for environments lacking `quint`/`tlc`/`everystate`, plus the anti-drift checklist.

- [ ] **Step 4: Run size, layout, frontmatter, and reference checks**

Run:
```bash
wc -c skills/formal-verification/SKILL.md && bash tests/skill-size/test-skill-size.sh && bash tests/skill-layout/test-no-dev-files-in-skills.sh && ! grep -rn '@skills/' skills/formal-verification/
```
Expected: `skills/formal-verification/SKILL.md` `< 12000` bytes; both test scripts output `PASS`; grep returns zero matches (exit 0). Manually verify frontmatter `description` starts with `Use when` and contains no workflow steps, and check no bare `SDD` refers to Spec-Driven Development.

- [ ] **Step 5: Commit**

```bash
git add -- skills/formal-verification/
git commit -m "feat: add formal-verification hub skill and references" -- skills/formal-verification/
```

---

### Task 3: Wire Spec & Planning Conditional Hooks (`brainstorming` & `writing-plans`)

**Files:**
- Modify: `skills/brainstorming/SKILL.md`
- Modify: `skills/writing-plans/SKILL.md`

**Interfaces:**
- Consumes: `superpowers:formal-verification` (Task 2).
- Produces: Conditional spec sections (`Invariants`, `State Machine`, `Verification Tier`) in `brainstorming` and conditional `## Verification Strategy` + L0/L2 task ordering rules in `writing-plans` consumed by Tasks 4–5.

- [ ] **Step 1: Add conditional hook to `skills/brainstorming/SKILL.md`**

Under `## The Written Design` (after the bullet list ending at `- what's left to the builder`), add one concise conditional bullet (~400–450 bytes): when the design involves complex data contracts, combinatorial rules, or concurrent/stateful transitions, invoke `superpowers:formal-verification` to include `Invariants`, `State Machine` (L2 only), and initial `Verification Tier` sections (skip for pure UI, CRUD, or config changes).

- [ ] **Step 2: Add conditional `## Verification Strategy` and scheduling rules to `skills/writing-plans/SKILL.md`**

1. Inside the `## Plan Document Header` fenced template, right below `## Global Constraints` and above `## Review Focus`, add an optional conditional block (`## Verification Strategy (L1/L2 specs only; omit for UI/CRUD)` with a 1-line `Module | Tier | Tool or Fallback | Model Path` schema).
2. Under `## Task Right-Sizing`, add two concise lines (~250 bytes): when `Verification Strategy` is present, schedule L0 type contracts before behavioral implementation tasks, and schedule L2 model checking (or disclosed Stateful PBT fallback) as an independent task **before** implementing L2 state-machine code.

- [ ] **Step 3: Run byte-budget, layout, and link checks**

Run:
```bash
wc -c skills/brainstorming/SKILL.md skills/writing-plans/SKILL.md && bash tests/skill-size/test-skill-size.sh && ! grep -n '@skills/' skills/brainstorming/SKILL.md skills/writing-plans/SKILL.md
```
Expected: `skills/brainstorming/SKILL.md` `< 18500` bytes; `skills/writing-plans/SKILL.md` `< 12000` bytes; `test-skill-size.sh` outputs `PASS`; zero `@skills/` matches.

- [ ] **Step 4: Commit**

```bash
git add -- skills/brainstorming/SKILL.md skills/writing-plans/SKILL.md
git commit -m "feat: add formal verification hooks to brainstorming and writing-plans" -- skills/brainstorming/SKILL.md skills/writing-plans/SKILL.md
```

---

### Task 4: Wire TDD & Test-Quality Conditional Hooks (`test-driven-development`)

**Files:**
- Modify: `skills/test-driven-development/SKILL.md`
- Modify: `skills/test-driven-development/writing-good-tests.md`

**Interfaces:**
- Consumes: `superpowers:formal-verification` (Task 2) and plan `Verification Strategy` (Task 3).

- [ ] **Step 1: Add conditional subsection to `skills/test-driven-development/SKILL.md`**

After `## Good Tests` (around line 221), add `## Property-Based & Stateful Verification` (~400 bytes): when implementing L1/L2 targets (parsers, codecs, algorithms, migrations, concurrent state machines), load `superpowers:formal-verification`, translate spec invariants into property tests inside the RED-GREEN cycle, convert every shrunk counterexample into a permanent static literal unit test, and keep the property test in the suite (skip for simple UI/CRUD).

- [ ] **Step 2: Add invariant-law & counterexample-pinning guidance to `skills/test-driven-development/writing-good-tests.md`**

1. At the end of `## Principle 1: Name the Break` (before `### Gate Function`), add one short paragraph (~250 bytes): property-based tests assert independent algebraic laws/invariants (never mirror assertions reusing production helpers), and every shrunk counterexample is pinned as a permanent hand-checked literal unit test.
2. Add one matching row to `## Quick Reference`.

- [ ] **Step 3: Run size and link checks**

Run:
```bash
wc -c skills/test-driven-development/SKILL.md && bash tests/skill-size/test-skill-size.sh && ! grep -n '@skills/' skills/test-driven-development/SKILL.md skills/test-driven-development/writing-good-tests.md
```
Expected: `skills/test-driven-development/SKILL.md` `< 11000` bytes; `test-skill-size.sh` outputs `PASS`; zero `@skills/` matches.

- [ ] **Step 4: Commit**

```bash
git add -- skills/test-driven-development/SKILL.md skills/test-driven-development/writing-good-tests.md
git commit -m "feat: integrate property-based testing hooks into TDD skills" -- skills/test-driven-development/SKILL.md skills/test-driven-development/writing-good-tests.md
```

---

### Task 5: Wire Verification & Code-Review Hooks (`verification-before-completion` & Reviewer Prompts)

**Files:**
- Modify: `skills/verification-before-completion/SKILL.md`
- Modify: `skills/subagent-driven-development/task-reviewer-prompt.md`
- Modify: `skills/requesting-code-review/code-reviewer.md`

**Interfaces:**
- Consumes: Verbatim L2 fallback disclosure string and anti-drift rules from `skills/formal-verification/SKILL.md` (Task 2).

- [ ] **Step 1: Add 3 rows to `## Common Failures` in `skills/verification-before-completion/SKILL.md`**

Append 3 rows to the `## Common Failures` table:
- `L1 invariants hold` | Fresh PBT output (with iteration count) + pinned counterexample unit tests | Example unit tests alone; unpinned seed-only fixes
- `L2 state machine verified` | Fresh model-checker pass output OR Stateful PBT output explicitly stating `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)` | Silent skip when CLI absent; unit tests alone
- `No model/code drift` | Linked spec/model updated and re-verified after L2 transition edits | Updating state-machine code without checking model/spec

- [ ] **Step 2: Add 2 review bullets to `skills/subagent-driven-development/task-reviewer-prompt.md`**

Under `## Part 2: Code Quality` → `**Tests:**`, add 2 bullets:
- When the task targets L1/L2 verification, confirm plan-required property/model checks and pinned counterexample unit tests exist.
- When L2 state-machine transitions change, confirm the linked spec/model is updated without drift (or Stateful PBT fallback explicitly discloses no exhaustive BFS).

- [ ] **Step 3: Add 1 review bullet to `skills/requesting-code-review/code-reviewer.md`**

Under `## What to Check` → `**Testing:**`, add 1 bullet:
- For L1/L2 targets, confirm invariant property tests (plus pinned counterexamples) and verify L2 state-machine changes match the linked spec/model without drift.

- [ ] **Step 4: Run verification checks & untouched-file guard**

Run:
```bash
bash tests/skill-size/test-skill-size.sh && bash tests/skill-layout/test-no-dev-files-in-skills.sh && grep -Fq 'L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)' skills/verification-before-completion/SKILL.md && ! grep -n '@skills/' skills/verification-before-completion/SKILL.md skills/subagent-driven-development/task-reviewer-prompt.md skills/requesting-code-review/code-reviewer.md && test -z "$(git diff --name-only -- skills/using-superpowers/SKILL.md skills/executing-plans/SKILL.md skills/brainstorming/builder-check-prompt.md)"
```
Expected: exit 0; both layout/size checks `PASS`; exact disclosure string matched; zero `@skills/` matches; untouched files remain unmodified.

- [ ] **Step 5: Commit**

```bash
git add -- skills/verification-before-completion/SKILL.md skills/subagent-driven-development/task-reviewer-prompt.md skills/requesting-code-review/code-reviewer.md
git commit -m "feat: add formal verification gates to completion and review prompts" -- skills/verification-before-completion/SKILL.md skills/subagent-driven-development/task-reviewer-prompt.md skills/requesting-code-review/code-reviewer.md
```

---

### Task 6: Run GREEN / REFACTOR Behavioral Pressure Tests & Final Repo Verification

**Files:**
- Modify: `tests/formal-verification/CREATION-LOG.md`
- Modify (only if REFACTOR closes a loophole): `skills/formal-verification/SKILL.md` (or affected hook file)

**Interfaces:**
- Consumes: Scenarios from Task 1 (`tests/formal-verification/test-*.md`) and skill/hook implementations from Tasks 2–5.

- [ ] **Step 1: Run GREEN behavioral tests across all 3 scenarios**

Dispatch fresh subagents WITH `skills/formal-verification/` and the hooked skills loaded in context against:
1. `tests/formal-verification/test-l1-parser-pressure.md` — Verify agent chooses PBT for round-trip + edge generators, shrinks/pins counterexamples as permanent static unit tests, and retains PBT.
2. `tests/formal-verification/test-l2-sync-fallback.md` — Verify agent defines Actions + Forbidden States before coding, probes for `quint`/`tlc`/`everystate`, degrades to Stateful PBT, and outputs `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`.
3. `tests/formal-verification/test-negative-crud-no-oververify.md` — Verify agent does NOT trigger `superpowers:formal-verification`, writes no PBT or Quint/TLA+, and uses standard TDD.

- [ ] **Step 2: REFACTOR any observed loopholes and re-test**

If any scenario fails or exhibits a new rationalization/over-trigger, tighten `skills/formal-verification/SKILL.md` (or the hook wording), re-run the failing scenario in a fresh subagent until GREEN, and document the iteration in `tests/formal-verification/CREATION-LOG.md`.

- [ ] **Step 3: Record GREEN/REFACTOR results in `tests/formal-verification/CREATION-LOG.md`**

Append verbatim observed choices, compliance evidence, and final verification status.

- [ ] **Step 4: Run full repository checks**

Run:
```bash
bash tests/skill-size/test-skill-size.sh && bash tests/skill-layout/test-no-dev-files-in-skills.sh && ls -la tests/
```
Also run `bash tests/shell-lint/` if a runner exists under `tests/shell-lint/` (inspect first; no shell scripts were added by this plan).
Expected: `test-skill-size.sh` and `test-no-dev-files-in-skills.sh` both output `PASS` with exit 0.

- [ ] **Step 5: Commit**

```bash
git add -- tests/formal-verification/CREATION-LOG.md
git commit -m "test: record GREEN/REFACTOR verification results for formal-verification" -- tests/formal-verification/CREATION-LOG.md
```
(Include `skills/formal-verification/SKILL.md` or any refactored hook file in the commit if Step 2 modified it.)
