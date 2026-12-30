# Polyglot Formal Verification Toolchain Matrix

On-demand reference for `superpowers:formal-verification` (Steps 2, 3, and 4 fallback). Load this file only for the target language(s) in scope.

## L2 Model-Checker CLI Probe

Always run and record output before choosing between a model checker and Stateful PBT fallback:

```bash
for tool in quint tlc everystate; do command -v "$tool" || true; done
```

For **C / C++**, also probe CBMC:

```bash
command -v cbmc
```

If none is present, follow the Toolchain-Absent Fallback Rule in `SKILL.md` Step 4 and emit verbatim in both plan and final report:

```text
L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)
```

---

## 5-Language Matrix

Default local PBT / Stateful PBT run budget: **1,000–5,000 iterations** per property (explicitly configured; adjustable in CI or slow environments).

| Language | L0: Types as Spec & Check | L1: PBT Library, Budget & Command | L2: Model Checker | L2 Fallback: Stateful PBT Library & Command |
| --- | --- | --- | --- | --- |
| **TypeScript / JS** | Branded types (`type Id = string & { readonly __brand: "Id" }`), discriminated unions, `satisfies`, strict `tsconfig` (`"strict": true`, `"noUncheckedIndexedAccess": true`). Check: `npx tsc --noEmit`. Neg: `@ts-expect-error` in `*.test-d.ts` (catches accidental widening). | `fast-check`: `fc.assert(fc.property(...), { numRuns: 1000 })`. Run via project runner (`npx vitest run`, `npx jest`, or `node --test`). | `quint verify <model>.qnt --invariant=<inv> --max-steps=10` (Apalache SMT BMC), `quint run <model>.qnt --invariant=<inv>` (sim), or `tlc` (TLA+) | `fast-check`: `fc.commands(cmds, { maxCommands: 50, size: "max" })` + `fc.modelRun(...)` inside `fc.assert(..., { numRuns: 1000 })`. Run via project test runner. |
| **Python** | `NewType`, `Literal`, `@dataclass(frozen=True)`, exhaustive `match` + `typing.assert_never`. Check: `pyright` or `mypy --strict`. Neg: `typing.assert_type` + `mypy --warn-unused-ignores`. | `Hypothesis`: `@settings(max_examples=1000)` + `@given(...)`. Run: `pytest --hypothesis-show-statistics` (or project runner, e.g. `uv run pytest --hypothesis-show-statistics`). | `quint` / `tlc` | `Hypothesis`: `RuleBasedStateMachine` with `run_state_machine_as_test(Machine, settings=settings(max_examples=1000, stateful_step_count=50))`. Run via `pytest`. |
| **Rust** | Newtype struct (`struct Id(String)`), exhaustive `enum`, Typestate pattern. Check: `cargo check --all-targets`. Neg: compile-fail doctest or `trybuild`. | `proptest`: `ProptestConfig::with_cases(1000)` or `PROPTEST_CASES=1000 cargo test`. (`quickcheck`: `QUICKCHECK_TESTS=1000 cargo test`.) | `everystate`, `quint`, or `tlc` | `proptest-state-machine`: `prop_state_machine!` with `ProptestConfig::with_cases(1000)` (or `PROPTEST_CASES=1000 cargo test`). |
| **Go** | Named types (`type ID string`), sealed interfaces (unexported marker method), unexported constructors. Check: `go vet ./...`. Neg: negative compile-fail fixture (build-error test). | `pgregory.net/rapid`: `rapid.Check(t, ...)` via `go test -v -rapid.checks=1000 ./...`. Or `testing/fuzz`: `go test -fuzz=FuzzName -fuzztime=1000x`. | `quint` or `tlc` | `rapid.StateMachine`: `rapid.Check(t, func(t *rapid.T) { var m Model; t.Repeat(rapid.StateMachineActions(&m)) })` via `go test -v -rapid.checks=1000 ./...`. |
| **C / C++** | Strong typedef / wrapper struct, `std::variant`, `static_assert`, `-Werror -Wswitch-enum`. Check: compiler/CMake syntax build (e.g. `clang++ -std=c++20 -Werror -Wswitch-enum -fsyntax-only ...`). Neg: `static_assert(!...)` trait check or compile-fail test. | `RapidCheck`: `rc::check(...)` with `RC_PARAMS="max_success=1000" ./test_bin`. Or `libFuzzer`: `./fuzz_bin -runs=1000`. | `quint`, `tlc`, or `cbmc` (bounded C/C++ model checking) | `RapidCheck` stateful commands: `rc::state::check(...)` with `RC_PARAMS="max_success=1000" ./test_bin` (or `ctest`). |

---

## L1 Adversarial Generator Checklist

When writing generators for Step 3, explicitly cover every category relevant to the domain:

- **Empty / degenerate:** empty string, empty array/map, zero, single-element input
- **Boundary values:** integer min/max, `0`/`-0`, `NaN`/`Infinity` (where floats allowed), max length / max + 1
- **Special characters / delimiters:** quotes, backslashes, newlines (`\n`, `\r\n`), null bytes, YAML/JSON/CSV delimiters (`---`, `:`, `,`, `#`)
- **Unicode / multi-byte:** non-ASCII scripts, combining marks, surrogate pairs, Emoji, RTL marks
- **Structural depth & ordering:** deeply nested objects/arrays, duplicate keys (for parsers/codecs, generate **raw serialized duplicate keys** in JSON/YAML/TOML text—not just in-memory objects—because native parsers like `JSON.parse` silently overwrite earlier keys), reversed or shuffled collections, leading/trailing whitespace
- **Symmetric multi-format corruption:** when a system defines multiple distinct wire/persistence formats (e.g., RPC vs. snapshot, or stacked protocol layers), test single-bit corruption, truncation, and trailing-byte rejection symmetrically on every format.
- **Decoder-side valid-checksum negative vectors:** for every semantic field invariant checked by `decode()` (range bounds, cross-field ordering like `active_seg_id < min_seg_id`, op-dependent length rules like `DEL` with non-zero payload, reserved bits), craft raw bytes bypassing `encode()` with a **recomputed valid CRC/checksum** and assert `decode()` rejects them—round-trip generators and `encode(&bad)` tests alone leave decode-side checks untested.

## Counterexample Pinning Reminder

Every shrunk counterexample produced by any library above MUST be:
1. Saved as a permanent, seed-independent literal unit test with hand-verified expected behavior (check your project's test guidelines).
2. Accompanied by keeping the original property test active in the suite so future changes stay under randomized exploration.

Note: `quint run` performs randomized trace simulation, whereas `quint verify` runs bounded symbolic model checking via Apalache. State which mode you ran when reporting L2 pass evidence.

For TLA+ specs when both `everystate` and `tlc` are installed, prefer **`everystate`** for fast local iteration (Rust native, zero JVM startup overhead, millisecond counterexamples, `-json` structured traces, and `everystate conform -trace <run.jsonl> <Spec>.tla` to check real implementation traces against the spec—applicable equally to C/C++, Rust, TypeScript, Python, and Go simulators emitting JSONL traces), and cross-check with `tlc` or `quint verify` in CI or before release. Always feed `everystate conform` a **randomized trace with contested-branch coverage gates** (not a hardcoded happy-path script), and write **non-tautological declarative invariants** that do not call the same helper used in `Next`.

For C / C++ projects where unit tests, negative compile-fail fixtures, `libFuzzer`/`RapidCheck`, and `cbmc` live in separate build targets, expose a single unified verification target (e.g., `make verify` or CTest group) that runs all L0/L1/L2 gates together so CI and local completion checks never silently stop at unit tests alone. Write `cbmc` state-machine harnesses as **bounded nondeterministic command loops** (symbolic op selection + args + action postconditions), never single hardcoded scenarios with only symbolic data.
