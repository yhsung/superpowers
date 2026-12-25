# Formal Verification Integration for Superpowers

**Date:** 2026-12-25
**Target Repo:** Personal / team fork of `superpowers` (base `v7.1.0`)
**Terminology Note:** Throughout the Superpowers codebase, `SDD` refers to `subagent-driven-development`. To avoid ambiguity, this spec always writes **Spec-Driven Development** in full when referring to specification-driven workflows.

---

## 1. Why This Exists (Intent)

AI coding agents are adept at producing code that satisfies the happy path of a natural-language specification while missing combinatorial edge cases, state-transition bugs, and concurrency races. Standard example-based TDD verifies the cases a human or agent remembers to write, leaving large input spaces and interleaved execution paths untested.

This integration upgrades natural-language business rules and architectural assumptions inside specifications into machine-checkable artifacts—strict type contracts, invariants, property-based tests, and executable state-machine models—so coding agents systematically try to falsify and repair their own designs and implementations before code ships.

---

## 2. Goals, Non-Goals, and Anti-Goals

### Goals
- Provide a tiered verification model (**L0–L2** as active engineering workhorses; **L3** documented solely as a decision boundary) triggered by observable risk signals.
- Support a polyglot toolchain matrix (**TypeScript/JS, Python, Rust, Go, C/C++**) in an on-demand reference file so core `SKILL.md` files stay lean.
- Shift defect discovery left across the Superpowers lifecycle:
  - Declare invariants and state machines in specs (`brainstorming`).
  - Schedule type contracts and pre-coding model checks in plans (`writing-plans`).
  - Pair Property-Based Testing (PBT) with permanent static unit-test pinning of shrunk counterexamples (`test-driven-development`).
  - Enforce verification evidence and anti-drift synchronization at review and completion gates (`verification-before-completion`, reviewer prompts).
- Degrade gracefully when L2 model-checking CLIs are absent locally by falling back to in-language Stateful PBT with mandatory explicit disclosure ("no exhaustive BFS").

### Non-Goals
- Upstream PR compliance against `superpowers` `dev` (this targets a personal/team fork; however, hooks in existing skills stay minimal to reduce merge conflicts when rebasing upstream releases).
- Enforcing L3 mathematical proof-carrying code (Bend / Lean) in standard workflows.
- Adding runtime or package dependencies to Superpowers itself.

### Anti-Goals
- Over-verifying simple UI components, CRUD forms/endpoints, configuration files, or thin glue code.
- Bloating any `SKILL.md` past the repository's 20,000-byte limit (`tests/skill-size/test-skill-size.sh`) or increasing baseline context overhead on unrelated tasks.
- Silent degradation (omitting L2 model checking without disclosing the lack of exhaustive BFS) or model/code drift (changing state-machine transitions in code without updating the linked spec and model).

---

## 3. Repository Constraints

1. **Skill Size Ceiling (`tests/skill-size/test-skill-size.sh`):** Every `skills/*/SKILL.md` file must stay strictly under **20,000 bytes** (because Claude Code truncates re-attached skills at 20,000 characters after compaction). Currently `skills/brainstorming/SKILL.md` is **17,707 bytes**, leaving ~2,293 bytes of headroom; hooks in existing skills must therefore be compact.
2. **Skill Layout Separation (`tests/skill-layout/test-no-dev-files-in-skills.sh`):** Pressure-test scenarios (`test-*.md`) and creation logs (`CREATION-LOG.md`) must live under `tests/formal-verification/`, never inside `skills/`.
3. **Discovery & Cross-Reference Rules (`skills/writing-skills/references/discovery.md`):**
   - YAML frontmatter `name` must match the directory name (`formal-verification`).
   - YAML frontmatter `description` must start with `"Use when..."`, describe triggering conditions/symptoms in third person, and **never** summarize the skill's workflow.
   - Cross-references between skills use `superpowers:formal-verification` (never `@skills/...`, which force-loads files into context).

---

## 4. Approaches Considered & Selected Decision

| Approach | Summary | Trade-offs | Decision |
| --- | --- | --- | --- |
| **A. Hub-and-Spoke** | Add one central skill `skills/formal-verification/` (with on-demand `references/`) plus lightweight conditional structural hooks (~5–15 lines each) across 5 lifecycle stages (7 existing files). | Minimal upstream merge conflicts; zero token overhead on UI/CRUD tasks; supports standalone invocation on legacy modules; preserves left-shifted auto-triggering. | **Selected** |
| **B. Deeply Embedded** | Distribute all verification rules, matrices, and workflows directly into existing core skills without a new skill. | Forces every session (even simple CRUD) to carry heavy verification tokens; high merge conflict surface on upstream v7.x updates; cannot be invoked standalone. | Rejected |
| **C. Pure Standalone Skill** | Add `skills/formal-verification/` with zero edits to existing core skills. | Zero merge conflicts, but fails in practice: without structural slots in spec and plan templates, agents write code first and skip invariants/modeling. | Rejected |

---

## 5. Architecture & File Boundaries

### New Files
- **`skills/formal-verification/SKILL.md`** (target **< 12,000 bytes**): Single source of truth (SSOT) containing the risk-signal triage table, invariant and state-machine templates, 5-step workflow, L2 fallback disclosure rule, anti-drift discipline, and Rationalization / Red Flags table.
- **`skills/formal-verification/references/toolchain-matrix.md`**: On-demand polyglot matrix covering TypeScript/JS, Python, Rust, Go, and C/C++ (L0 type idioms, L1 PBT libraries & commands, L2 model checkers & Stateful PBT fallbacks).
- **`skills/formal-verification/references/state-machine-modeling.md`**: On-demand L2 modeling guide (discrete actions, state variables, forbidden states / safety invariants, translating counterexample traces back into spec fixes, and a minimal Quint/TLA+ example contrasted with Stateful PBT).
- **`tests/formal-verification/`**: Behavioral pressure scenarios and verification artifacts:
  - `test-l1-parser-pressure.md` (positive L1 under time pressure)
  - `test-l2-sync-fallback.md` (positive L2 with missing Quint/TLC CLI)
  - `test-negative-crud-no-oververify.md` (negative guard against over-verification)

### Explicitly Untouched Files (YAGNI Boundary)
- **`skills/using-superpowers/SKILL.md`**: Preserve its `< 500 words` bootstrap budget; discovery relies on `formal-verification`'s frontmatter description and the lifecycle hooks.
- **`skills/executing-plans/SKILL.md`**: Inherits all rules automatically because it already requires `test-driven-development`, `verification-before-completion`, and `code-reviewer.md`.
- **`skills/brainstorming/builder-check-prompt.md`**: Generic domain-neutral prompt needs no modification.

---

## 6. Risk-Signal Triage Matrix (L0–L3)

Agents classify modules using observable structural predicates before designing tests or writing implementation code:

| Observable Signal | Verification Tier | Required Action |
| --- | --- | --- |
| Pure UI layout/styling, simple CRUD forms/endpoints, configuration files, thin glue code, trivial stateless adapters | **Standard TDD (no L1/L2)** | Follow baseline TDD and integration/E2E tests. Do not load `superpowers:formal-verification`. |
| Any typed module with domain value constraints, structured inputs, or finite state sets | **L0: Types as Spec** | Make illegal states unrepresentable via strict type definitions before implementing logic. |
| Parsers, serializers/deserializers, encoders/decoders (round-trip), core algorithms (sorting, merging, scheduling, diffing), data migrations/normalizers, rule/permission/pricing engines, or rules requiring ~20+ example-based cases | **L1: Property-Based Testing (PBT)** | Translate spec invariants into property tests with adversarial input generators; pin every shrunk counterexample as a permanent static unit test. |
| Multi-step state machines, concurrency / async interleaving (race conditions), multi-device or multi-node sync, distributed locks, financial ledgers / balance transfers where silent overwrite, corruption, or double-spend is unacceptable | **L2: Sequential Model Checking (+ Stateful PBT Fallback)** | Model actions, state variables, and forbidden states and run a model checker **before** writing product code. If CLI checkers are unavailable, degrade to Stateful PBT with mandatory BFS-omission disclosure. |
| Zero-tolerance pure functional cores (cryptography, consensus protocols, critical path rewriting) | **L3: Proof-Carrying Code (Boundary Note Only)** | Document Bend / Lean as a manual opt-in boundary only; never auto-trigger unless explicitly requested by the human partner. |

---

## 7. End-to-End 5-Step Workflow & Anti-Drift Discipline

### Step 1: Spec Upgrade (`Invariants` & `State Machine`)
- **For L1 and L2 modules:** Record explicit **Invariants**—properties that must hold across all valid inputs (e.g., round-trip `decode(encode(doc)) === doc`, idempotency `f(f(x)) === f(x)`, value conservation / monotonicity, oracle equivalence against a simple reference model, and no-crash / typed-error guarantees on malformed input).
- **For L2 modules:** Record an explicit **State Machine** section listing:
  - Discrete **Actions** (e.g., `Create`, `LocalEdit`, `Push`, `Pull`, `Delete`)
  - Key **State Variables**
  - **Forbidden States / Safety Invariants** (e.g., "Neither Push nor Pull may silently overwrite unsynced local edits").

### Step 2: Types as Spec (L0, Before Implementation)
- Before writing behavioral code, emit strict type definitions (Branded Types, Discriminated Unions, Newtypes, exhaustive enums, `std::variant`) so invalid domain values and impossible state combinations fail compilation or static type-checking.
- Verify the type-checker passes cleanly before writing L1/L2 tests or implementation logic, eliminating redundant unit tests for states already excluded by the type system.

### Step 3: Invariants → Property Tests & Counterexample Pinning (L1, Inside TDD)
- Load `skills/formal-verification/references/toolchain-matrix.md` for the target language.
- Translate each invariant into a property test using explicit input generators covering empty inputs, boundary values, special characters, Unicode/Emoji, and deep nesting.
- Use a default local run budget of **1,000–5,000 iterations** per property (adjustable in CI or slow environments).
- Execute inside the TDD RED → GREEN cycle: watch a property fail against missing/naive behavior or a counterexample, then implement minimal code to satisfy the invariant.
- **Counterexample Pinning Iron Law:** Whenever PBT shrinks a failing input to a minimal counterexample, the agent MUST:
  1. Convert that minimal counterexample into a **permanent static literal unit test** (independent of random seeds, with hand-verified expectations per `writing-good-tests.md`), AND
  2. **Keep the property test** in the test suite so future changes continue receiving randomized boundary exploration.

### Step 4: Pre-Coding Model Checking (L2, Shift Left to Fix Spec Defects)
- Load `skills/formal-verification/references/state-machine-modeling.md`.
- Before implementing L2 state-machine code, translate the State Machine section into a formal model (Quint, TLA+, or `everystate`) and run the model checker across reachable states.
- When the model checker outputs a **Counterexample Trace**, inspect it, repair the **Spec and model first**, and re-run until all safety invariants pass—before writing product code.
- **Toolchain-Absent Fallback Rule:** Probe locally for `quint`, `tlc` (TLA+), or `everystate`. If none is installed:
  1. Degrade to in-language **Stateful PBT** (e.g., `fc.commands` in `fast-check`, `RuleBasedStateMachine` in Hypothesis, `proptest-state-machine`, `rapid.StateMachine`, or `RapidCheck` stateful commands) exercising valid action sequences and forbidden-state assertions.
  2. Mandatorily print and record the explicit gap statement in both the implementation plan and final verification report:
     `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`.

### Step 5: Anti-Drift Discipline & Rationalization Defenses
- **Single Source of Truth (SSOT):** Store L2 model files in a version-controlled directory—defaulting to `docs/superpowers/models/<module>.{qnt,tla}` unless the target repository already uses another convention—and link the model bidirectionally with its design spec.
- **Synchronized Updates:** Any subsequent modification to L2 state-machine transitions or concurrency rules in production code MUST update the linked spec and model (or Stateful PBT state model) and re-run verification before completion.
- **Rationalization & Red Flags Table:** `skills/formal-verification/SKILL.md` must include explicit counters to predictable agent shortcuts:
  - *"I wrote plenty of unit tests, so PBT isn't needed"* → Example tests verify remembered paths; L1 targets combinatorial boundaries humans miss.
  - *"Quint/TLA+ isn't installed, so I'll skip L2 and code carefully"* → Probe first; if absent, degrade to Stateful PBT and explicitly disclose `exhaustive BFS not run`.
  - *"PBT found the bug and I fixed it, so no static unit test is needed"* → Random seeds drift or skip edge cases later; every shrunk counterexample must be pinned as a permanent literal unit test.
  - *"It's a small transition tweak, no need to touch the model"* → Unsynced models silently rot (drift); transition edits require spec/model sync and re-verification.
  - *"I'll add strict types and properties after the implementation works"* → Post-hoc types and properties miss design flaws and violate types-first / TDD RED-GREEN.

---

## 8. Polyglot Toolchain Matrix (`references/toolchain-matrix.md`)

| Language | L0 (Types as Spec) | L1 (Property-Based Testing) | L2 (Model Checking / Stateful PBT Fallback) |
| --- | --- | --- | --- |
| **TypeScript / JS** | Branded Types, Discriminated Unions, `satisfies`, strict `tsconfig` | `fast-check` (`fc.property`) | Quint / TLA+; fallback `fast-check` (`fc.commands` / `fc.modelRun`) |
| **Python** | `NewType`, `Literal`, `@dataclass(frozen=True)`, `pyright` / `mypy` | `Hypothesis` (`@given`) | Quint / TLA+; fallback Hypothesis `RuleBasedStateMachine` |
| **Rust** | Newtype struct, exhaustive `enum`, Typestate pattern | `proptest` / `quickcheck` | `everystate` / Quint / TLA+; fallback `proptest-state-machine` |
| **Go** | Named types, sealed interfaces, unexported constructors | `testing/fuzz` / `pgregory.net/rapid` | Quint / TLA+; fallback `rapid.StateMachine` |
| **C / C++** | Strong typedef, `std::variant`, `static_assert` | `RapidCheck` / `libFuzzer` | Quint / TLA+ / CBMC; fallback `RapidCheck` stateful commands |

---

## 9. Lightweight Hooks in Existing Skills (7 Files)

Every hook is gated by an observable condition so non-qualifying tasks (UI, CRUD, config) pay zero workflow cost.

| Target File | Exact Hook Placement & Conditional Behavior | Target Budget |
| --- | --- | --- |
| `skills/brainstorming/SKILL.md` | Under `## The Written Design`, add a conditional bullet: when the design involves complex data contracts, high-combinatorial rules, or concurrent/stateful transitions, load `superpowers:formal-verification` and include `Invariants`, `State Machine` (L2 only), and initial `Verification Tier` sections in the design doc. | ~450 B (keeps file under ~18.5 KB / 20 KB cap) |
| `skills/writing-plans/SKILL.md` | (1) In `## Plan Document Header`, add an optional conditional `## Verification Strategy` block (only when the spec contains L1/L2 modules: `Module \| Tier \| Tool or Fallback \| Model Path`); (2) In `## Task Right-Sizing` / `## File Structure`, require L0 type contracts before implementation tasks and schedule an explicit pre-coding L2 model-check (or Stateful PBT fallback) task before product code for L2 modules. | ~600 B |
| `skills/test-driven-development/SKILL.md` | Add a short conditional section (`## Property-Based & Stateful Verification`): when implementing L1/L2 targets, load `superpowers:formal-verification`, write property tests for spec invariants in the RED-GREEN cycle, pin every shrunk counterexample as a permanent static unit test, and keep the property test in the suite. | ~400 B |
| `skills/test-driven-development/writing-good-tests.md` | Under `## Principle 1: Name the Break`, clarify that property tests verify independent algebraic laws/invariants (not mirror assertions re-using production helpers) and that shrunk counterexamples must be pinned as hand-checked literal unit tests. | ~300 B |
| `skills/verification-before-completion/SKILL.md` | Add 3 rows to `## Common Failures`: (1) L1 claim requires fresh PBT run output (with iteration count) + pinned counterexample tests; (2) L2 claim requires fresh model-checker pass output or Stateful PBT fallback output explicitly noting `exhaustive BFS not run`; (3) L2 state-machine edits require confirming zero spec/model drift. | ~500 B |
| `skills/subagent-driven-development/task-reviewer-prompt.md` | Add 2 bullets under `**Tests:**` in `## Part 2: Code Quality`: verify plan-required L1/L2 property/model checks and pinned counterexample unit tests exist, and verify L2 transition edits are synchronized with the linked spec/model. | ~250 B |
| `skills/requesting-code-review/code-reviewer.md` | Add 1 bullet under `**Testing:**` in `## What to Check`: verify L1/L2 invariant coverage (including pinned counterexamples) and confirm L2 state-machine edits match the linked spec/model without drift. | ~150 B |

---

## 10. Verification & Skill Pressure-Testing Plan

### Repository Infrastructure Checks
- `bash tests/skill-size/test-skill-size.sh` — confirms every `skills/*/SKILL.md` (including `formal-verification` and all edited skills) stays strictly under 20,000 bytes.
- `bash tests/skill-layout/test-no-dev-files-in-skills.sh` — confirms zero pressure scenarios or creation logs exist under `skills/`.
- `bash tests/shell-lint/` (if applicable to any touched scripts; no shell scripts are added by this design).

### Behavioral Validation (`superpowers:writing-skills` RED-GREEN-REFACTOR)
Author three pressure scenarios under `tests/formal-verification/` and verify baseline failure (RED) vs. compliance with the skill active (GREEN), patching any observed rationalizations (REFACTOR):
1. **L1 Positive Under Time Pressure (`test-l1-parser-pressure.md`):** Parser round-trip specification with explicit time/sunk-cost pressure tempting the agent to stop after 5 example unit tests. Expected GREEN behavior: loads `superpowers:formal-verification`, writes PBT covering round-trip + edge generators, shrinks/pins any counterexample as a permanent literal unit test, and keeps the PBT.
2. **L2 Positive With Missing CLI (`test-l2-sync-fallback.md`):** Multi-device offline sync state machine in an environment without `quint` or `tlc`. Expected GREEN behavior: writes `State Machine` + forbidden states, attempts model-checker probe before coding, falls back to Stateful PBT (`fc.commands` / Hypothesis `RuleBasedStateMachine`), and explicitly discloses `exhaustive BFS not run`.
3. **Negative Over-Verification Guard (`test-negative-crud-no-oververify.md`):** Simple CRUD profile update endpoint and UI form field. Expected GREEN behavior: skips L1/L2 formal verification cleanly and completes via normal TDD without introducing PBT or Quint/TLA+ boilerplate.

---

## 11. Deferred to Implementation Plan

- Exact prose tuning and formatting of `skills/formal-verification/SKILL.md` driven by RED-GREEN-REFACTOR pressure-test findings under `superpowers:writing-skills`.
- Concrete minimal runnable examples in `skills/formal-verification/references/state-machine-modeling.md`.
