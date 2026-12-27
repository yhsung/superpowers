# Rationalization Catalog (Verbatim RED Failures)

On-demand reference for `superpowers:formal-verification`. Full catalog of excuses observed in pressure tests (and regression gaps) paired with the binding engineering rule.

| Excuse (Including Verbatim RED Failures) | Reality |
| --- | --- |
| *"I wrote plenty of unit tests, so PBT isn't needed"* | Example tests verify remembered paths; L1 is a Spec-Driven Development gate targeting combinatorial boundaries humans miss under deadline pressure. |
| *"Existing types are fine; I'll jump straight to behavioral/property tests"* | Skipping L0 misses illegal-state elimination at compile time. Emit and check strict types before L1/L2 tests or logic. |
| *"Strict types are defined, so no negative type tests are needed"* | Future refactors can silently widen unions or brands (e.g., `0 | 8` → `number`) while runtime tests stay green. Pair key L0 contracts with minimal `@ts-expect-error`, `static_assert`, or compile-fail checks. |
| *"I'll run 'hundreds/thousands' of samples"* | Vague budgets drift downward. Configure an explicit **1,000–5,000** iteration count and report the exact run output. |
| *"I'll write a quick seeded deterministic structural generator instead of a PBT library"* | Hand-rolled generators lack automatic shrinking and bias toward happy paths. Use the standard PBT library in [toolchain-matrix.md](toolchain-matrix.md). |
| *"PBT found the bug and I fixed it, so no static unit test is needed"* | Random seeds skip edge cases later. Pin every shrunk counterexample as a permanent literal unit test AND keep the PBT. |
| *"No external verification CLIs installed"* / *"none pre-installed; 45-60 min setup eats into an afternoon deadline"* | Never assume tools are missing. Run `for tool in quint tlc everystate; do command -v "$tool" || true; done` and show its output before invoking fallback. |
| *"driving production code directly (no separate toy model that drifts from code)"* / custom ~80–120 line BFS script | An SSOT model checked pre-coding catches spec flaws before implementation exists; custom BFS scripts hide checker bugs. Link spec ↔ model to prevent drift. |
| Custom *"seeded randomized stateful trace fuzzer"* | Use standard shrinking Stateful PBT (`fc.commands`, Hypothesis `RuleBasedStateMachine`, `proptest-state-machine`, `rapid.StateMachine`, `RapidCheck`). |
| *"IMPLEMENTED & TESTED WITH BOUNDED INTERLEAVING CHECKS — NOT FORMALLY PROVEN"* | Custom prose hides the gap. Emit verbatim: `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`. |
| *"It's a small transition tweak, no need to touch the model"* | Unsynced models silently rot (drift). Every transition edit requires spec + model update and fresh verification. |
| *"I'll add strict types and properties after the implementation works"* | Post-hoc types and properties miss design flaws and violate L0 types-first and TDD RED-GREEN. |
