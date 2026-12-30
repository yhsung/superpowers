---
name: formal-verification
description: Use when designing or testing parsers, codecs, complex algorithms, rule engines, data migrations, concurrent workflows, or multi-step state machines where example unit tests miss combinatorial or race-condition edge cases.
---

# Formal Verification

## Overview

Upgrade natural-language specification rules into machine-checkable invariants, strict types, property-based tests (PBT), and executable state-machine models within **Spec-Driven Development**. Example unit tests confirm remembered paths; tiered formal verification systematically tries to falsify the design and implementation across boundary spaces and interleaved execution paths.

**Violating the letter of these rules is violating the spirit of these rules.**

## Risk-Signal Triage (When to Use)

Classify each module using observable structural predicates before designing tests or writing code:

| Observable Signal | Tier | Action |
| --- | --- | --- |
| Pure UI layout/styling, simple CRUD forms/endpoints, config files, thin glue, trivial stateless adapters | **Standard TDD (no L1/L2)** | Use baseline `superpowers:test-driven-development` + integration/E2E tests. Stop; do not add PBT or models. |
| Typed module with domain value constraints, structured inputs, or finite state sets | **L0: Types as Spec** | Make illegal states unrepresentable via strict types before logic. Stacks with L1 and L2. |
| Parsers, codecs, serializers (round-trip), core algorithms (sort/merge/schedule/diff), data migrations/normalizers, rule/permission/pricing engines, or rules needing ~20+ examples | **L1: Property-Based Testing (PBT)** | Translate invariants into property tests with adversarial generators (standard shrinking PBT library); pin every shrunk counterexample as a static literal unit test. |
| Multi-step state machines, concurrency/async interleaving (races), multi-device/multi-node sync, distributed locks, financial ledgers where silent overwrite, corruption, or double-spend is unacceptable | **L2: Model Checking (+ Stateful PBT Fallback)** | Declare `State Machine` + `Forbidden States`, probe `quint`/`tlc`/`everystate`, and verify model **before** product code. If absent, degrade to Stateful PBT with verbatim disclosure. |
| Zero-tolerance pure functional cores (cryptography, consensus, critical path rewriting) | **L3: Proof-Carrying Code (Boundary Note)** | Bend / Lean are manual opt-in only; never auto-trigger unless your human partner asks. |

**When NOT to use:** Routine CRUD fields, UI styling, config plumbing, and thin adapters.

## The 5-Step Workflow

### Step 1: Spec Upgrade (`Invariants` & `State Machine`)

- **L1 and L2 modules:** Add an explicit **Invariants** section stating properties that must hold across all valid inputs:
  - Round-trip: `decode(encode(doc)) === doc`
  - Idempotency: `f(f(x)) === f(x)`
  - Conservation / monotonicity / bounds
  - Oracle equivalence against a simple reference model
  - No-crash / typed-error guarantees on malformed input
- **L2 modules:** Add an explicit **State Machine** section listing:
  - Discrete **Actions** (e.g., `Create`, `LocalEdit`, `Push`, `Pull`, `Delete`)
  - Key **State Variables**
  - **Forbidden States / Safety Invariants** (e.g., *"Neither Push nor Pull may silently overwrite unsynced local edits"*)

### Step 2: L0 Types as Spec (Before Implementation)

Load `references/toolchain-matrix.md` for target-language L0 idioms and negative assertion patterns. Emit strict domain types before L1/L2 tests or behavioral code so illegal states fail static checking, and pair key contracts (brands, discriminated unions, finite literal sets) with minimal negative static type assertions (e.g., `@ts-expect-error`, `static_assert`, compile-fail tests) to block silent widening. Run the type-checker cleanly before Step 3; skip redundant unit tests for states types already exclude.

### Step 3: L1 Invariants → Property Tests & Counterexample Pinning (Inside TDD)

Load `references/toolchain-matrix.md` for standard shrinking PBT libraries and run commands.

- Use the language's standard shrinking PBT library from `references/toolchain-matrix.md`, **never** a homegrown random/seeded generator.
- Cover every relevant category in the `L1 Adversarial Generator Checklist` in `references/toolchain-matrix.md`, including **raw serialized duplicate keys** (e.g., raw JSON/YAML/TOML text, since native parsers silently keep only the last value) and symmetric corruption/checksum checks across every distinct wire/persistence format.
- **Decoder-side valid-checksum negative vectors:** Never validate codec/wire semantic constraints (range bounds, cross-field ordering such as `active_seg < min_seg`, op-dependent length rules such as `DEL` carrying non-zero value, or reserved bits) only via `encode(&bad)` or valid-only round-trip generators. Bypass `encode()` to construct raw bytes with **valid magic, version, and recomputed CRC/checksum** violating each decode constraint, and assert `decode()` rejects them.
- Default local run budget: **1,000–5,000 iterations** per property (explicitly configured; report actual run count; adjustable in CI).
- Run inside **REQUIRED SUB-SKILL:** `superpowers:test-driven-development` RED → GREEN: watch the property fail first, then write minimal code.

**Counterexample Pinning Iron Law:** For every shrunk counterexample, do **both**:
1. Add a **permanent static literal unit test** (no random seeds; hand-verified expectations per `superpowers:test-driven-development`'s `writing-good-tests.md`).
2. **Keep the property test** in the suite permanently for ongoing boundary exploration.

**No exceptions:** Fixing code without pinning the literal case exposes regressions to seed drift.

### Step 4: L2 Pre-Coding Model Checking

Load `references/state-machine-modeling.md`.

- **Probe first** — never assume CLIs are absent:
  ```bash
  for tool in quint tlc everystate; do command -v "$tool" || true; done
  ```
  (C/C++: also probe `command -v cbmc`.) Record exact output, even if empty.
- **If present:** Translate `State Machine` into a Quint, TLA+, or `everystate` model and check reachable states **before** product code. On any **Counterexample Trace**, fix the **Spec and model first**, re-run until clean, then implement.
- **Sanity-check the invariant checker first (non-vacuous proof):** Whether using a model checker or Stateful PBT fallback, run a temporary broken-transition / faulty-model control case that intentionally violates a core safety invariant—**and** when selection/ordering rules exist (e.g., priority/FIFO winner choice), include a **wrong-selection / transition-postcondition fault** control, not only dropping a state-invariant update—and confirm the checker fails before trusting any green verification run.
- **Anti-tautology & nondeterminism (Anti-Verification-Theater):**
  - Never define a safety invariant by calling the same helper that computes the transition update (state invariants must express independent declarative properties, e.g., `eff[t] >= base[t]` and `forall w waiting on t: eff[t] >= eff[w]`, not `eff = ComputeEff(...)`).
  - C/C++ CBMC harnesses for state machines MUST use a **bounded nondeterministic operation loop** (symbolic op + symbolic args), never a hardcoded single-scenario script with only symbolic data.
  - Fuzzing / PBT harnesses MUST verify **action-level transition postconditions** (or compare against an independent reference oracle), never state invariants alone (which miss wrong-selection bugs when secondary mechanisms restore invariants).
  - **Post-reuse handle ABA checks:** When handles, tokens, or slots use generations, epochs, or recycled slots, assert stale-handle rejection **after** closing a handle and reallocating the same slot to a new holder (`acquire(h1) -> release(h1) -> mutate -> acquire(h2) -> use(h1)` must fail), never only while the slot is idle.
  - **Cross-file metadata divergence recovery tests:** When crash recovery enforces invariants spanning multiple persisted files (e.g., `MANIFEST.last_durable_lsn` vs. surviving WAL tail, or index vs. data segment), include at least one negative recovery test where **every individual file has valid magic and CRC** yet the cross-file invariant is violated, and assert recovery fails instead of silently truncating or losing durability.
- **If absent (Toolchain-Absent Fallback Rule):**
  1. Keep the canonical SSOT `State Machine` + `Forbidden States` spec section linked to the Stateful PBT model — never substitute an ad-hoc BFS script or custom trace fuzzer.
  2. Degrade to the language's standard shrinking **Stateful PBT** library in `references/toolchain-matrix.md` checking action sequences and forbidden states (1,000–5,000 sequences where practical, plus Counterexample Pinning). Implement meaningful `check(model)` / `@precondition` guards—never return `true` unconditionally—configure non-truncated sequence length (e.g., `size: "max"` in `fast-check`), and assert deep-state coverage counters (`> 0`) so the step budget hits target transitions.
  3. Emit this **exact verbatim disclosure** in both plan and final verification report (do not paraphrase):
     `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`

### Step 5: Anti-Drift SSOT

- Store L2 models at `docs/superpowers/models/<module>.{qnt,tla}` (or repo convention), bidirectionally linked to the spec. In fallback mode, bidirectionally link the spec's `State Machine` section to the Stateful PBT file and list it in the plan's `Verification Strategy` table.
- **Synchronized Updates:** Any edit to L2 state transitions or concurrency rules in code MUST update the linked spec and model (or Stateful PBT state model) and re-run verification before completion.
- **Unified Verification Gate:** Wire L0 negative type checks, L1 PBT/fuzz targets, and L2 model/CBMC checks into a single project verification target (e.g., `make verify` or CI gate) so routine `make test` runs never silently bypass L1/L2. When TLA+ + `everystate` are used (in any language, including C/C++ and Rust), drive `everystate conform` from **randomized/stateful long traces with explicit contested-transition coverage gates** (e.g., multi-waiter contention, reverse-priority blocking, concurrent timeout/cancel `> 0`)—never a single hardcoded happy-path trace.

## References (Load On Demand)

- [references/toolchain-matrix.md](references/toolchain-matrix.md) — Steps 2, 3, and 4 (fallback): 5-language L0/L1/L2 matrix, sample-count config, run commands, CLI probes.
- [references/state-machine-modeling.md](references/state-machine-modeling.md) — Step 4: `State Machine` template, Quint sync model + trace-to-spec loop, Stateful PBT fallback examples, anti-drift checklist.
- [references/rationalization-catalog.md](references/rationalization-catalog.md) — Full 12-row catalog of verbatim RED rationalizations and rebuttals.

## Rationalization & Red Flags

| Excuse (Including Verbatim RED Failures) | Reality |
| --- | --- |
| *"I wrote plenty of unit tests, so PBT isn't needed"* | Example tests verify remembered paths; L1 targets combinatorial boundaries humans miss under deadline pressure. |
| *"No external verification CLIs installed"* / *"none pre-installed; 45-60 min setup eats into an afternoon deadline"* | Never assume tools are missing. Run `for tool in quint tlc everystate; do command -v "$tool" || true; done` and show its output before invoking fallback. |
| *"driving production code directly"* / custom BFS script or seeded fuzzer | An SSOT model checked pre-coding catches spec flaws early; custom BFS/fuzzers hide checker bugs. Use standard shrinking PBT/Stateful PBT linked to the spec. |
| *"IMPLEMENTED & TESTED WITH BOUNDED INTERLEAVING CHECKS — NOT FORMALLY PROVEN"* | Custom prose hides the gap. Emit verbatim: `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`. |

Full 12-row catalog (budgets, pinning, L0, drift): [references/rationalization-catalog.md](references/rationalization-catalog.md).

## Red Flags — STOP

- Starting L1/L2 behavioral code before L0 strict types compile/check cleanly.
- Defining key L0 type contracts without minimal negative static type assertions (silent type-widening regressions).
- Stopping at example tests for a parser, codec, rule engine, algorithm, or migration because of a release deadline.
- Writing a custom random/seeded generator or ad-hoc BFS checker instead of a standard shrinking PBT / Stateful PBT library.
- Claiming verification CLIs are absent without pasting per-tool `command -v <tool>` probe output for `quint`, `tlc`, and `everystate`.
- Paraphrasing the L2 fallback disclosure instead of using the exact verbatim string.
- Fixing a shrunk counterexample without committing both a static literal unit test and the ongoing property test.
- Accepting a green L2 model or Stateful PBT run without first proving the invariant checker fails on a broken transition.
- Writing Stateful PBT commands whose `check()`/preconditions unconditionally return `true` (diluting the step budget with no-ops and creating vacuous coverage).
- Editing L2 transition logic without updating the bidirectionally linked spec and model (or Stateful PBT state model).
- Satisfying `everystate conform` with a hardcoded happy-path trace instead of randomized traces with contested-branch coverage gates.
- Writing a CBMC state-machine harness with a fixed action sequence (only symbolic data values) instead of a nondeterministic command loop.
- Fuzzing/PBT loops or TLA+ invariants that check only self-consistent state invariants (calling the transition helper itself) with no action-level postcondition or independent oracle.
- Testing semantic codec/wire constraints only through `encode(&bad)` or valid-only round-trip generators without raw valid-checksum negative `decode()` vectors.
- Checking stale handle/slot rejection only before slot reuse (misses ABA bugs where a closed handle silently aliases a newly allocated holder).
- Testing crash recovery only with single-file corruption or happy-path replays, omitting valid-CRC cross-file metadata divergence cases (e.g., manifest claiming a higher durable LSN than the surviving log tail).
- Rewriting simple UI/CRUD/config tasks into PBT or Quint/TLA+ (over-verification).
