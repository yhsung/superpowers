# State-Machine Modeling & Stateful PBT Fallback (L2)

On-demand reference for `superpowers:formal-verification` (Steps 1, 4, and 5). Load this file only for L2 modules (multi-step state machines, concurrency/async interleaving, multi-device sync, distributed locks, financial ledgers).

## 1. Spec Template (`State Machine` Section)

Add this block to the design specification before modeling or coding:

```markdown
## State Machine: <Module Name>

- **Linked Model:** `docs/superpowers/models/<module>.qnt` (or `<module>.tla`; in fallback mode, link the Stateful PBT file path)
- **Verification Mode:** `quint verify` / `tlc` / `everystate` OR `L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)`

### State Variables
- `exists`: boolean — whether the note exists locally
- `localRev`: int — monotonic local revision counter
- `remoteRev`: int — monotonic remote revision counter
- `localDirty`: boolean — true when local changes have not been pushed
- `hasConflict`: boolean — true when remote diverged while `localDirty` is true
- `lostLocalEdit`: boolean — ghost/history flag set if an action silently discards unsynced local edits

### Actions
- `Create`: creates a new note when `not(exists)`; marks `localDirty = true`
- `LocalEdit`: mutates an existing note; increments `localRev`; marks `localDirty = true`
- `RemoteEdit`: models another device advancing `remoteRev`
- `Delete`: deletes an existing note locally; increments `localRev`; marks `localDirty = true`
- `Push`: uploads local state when `localDirty`, `not(hasConflict)`, and `localRev >= remoteRev`
- `Pull`: fetches remote state when `remoteRev > localRev`

### Forbidden States (Safety Invariants)
- **F1 (`noSilentOverwrite`):** Neither `Push` nor `Pull` may silently discard unsynced local edits (`not(lostLocalEdit)`).

### Optional Liveness / UX Invariant (Recommended for Retry Protocols)
- **L1 (`noSelfConflictAfterAckLoss`):** If `Push(op1)` commits on the server but its ACK is lost and the client performs `LocalEdit(v2)` before retrying, retrying must not trigger a spurious self-conflict against the client's own committed revision. Prefer freezing an immutable `inFlightOp` (with payload fingerprint / `lastOpId` recognition on `Pull`) over overwriting a single mutable `pendingOpId` field.
```

---

## 2. Minimal Quint Example & Counterexample-to-Spec Loop

Store under `docs/superpowers/models/note_sync.qnt` (or your repository's existing models convention).

### Initial Model (Surfaces a Spec Bug Before Coding)

```quint
// docs/superpowers/models/note_sync.qnt
// Linked spec: docs/superpowers/specs/YYYY-MM-DD-note-sync-design.md
module note_sync {
  var exists: bool
  var localRev: int
  var remoteRev: int
  var localDirty: bool
  var hasConflict: bool
  var lostLocalEdit: bool

  action init = all {
    exists' = false,
    localRev' = 0,
    remoteRev' = 0,
    localDirty' = false,
    hasConflict' = false,
    lostLocalEdit' = false,
  }

  action create = all {
    not(exists),
    exists' = true,
    localRev' = localRev + 1,
    remoteRev' = remoteRev,
    localDirty' = true,
    hasConflict' = hasConflict,
    lostLocalEdit' = lostLocalEdit,
  }

  action localEdit = all {
    exists,
    exists' = exists,
    localRev' = localRev + 1,
    remoteRev' = remoteRev,
    localDirty' = true,
    hasConflict' = hasConflict,
    lostLocalEdit' = lostLocalEdit,
  }

  action remoteEdit = all {
    exists' = exists,
    localRev' = localRev,
    remoteRev' = remoteRev + 1,
    localDirty' = localDirty,
    hasConflict' = hasConflict,
    lostLocalEdit' = lostLocalEdit,
  }

  action delete = all {
    exists,
    exists' = false,
    localRev' = localRev + 1,
    remoteRev' = remoteRev,
    localDirty' = true,
    hasConflict' = hasConflict,
    lostLocalEdit' = lostLocalEdit,
  }

  action push = all {
    localDirty,
    not(hasConflict),
    localRev >= remoteRev,
    exists' = exists,
    localRev' = localRev,
    remoteRev' = localRev,
    localDirty' = false,
    hasConflict' = false,
    lostLocalEdit' = lostLocalEdit,
  }

  // BUGGY Pull: resets localDirty unconditionally when remoteRev > localRev
  action pull = all {
    remoteRev > localRev,
    exists' = true,
    localRev' = remoteRev,
    remoteRev' = remoteRev,
    localDirty' = false,
    hasConflict' = false,
    lostLocalEdit' = localDirty or lostLocalEdit,
  }

  action step = any { create, localEdit, remoteEdit, delete, push, pull }

  val noSilentOverwrite = not(lostLocalEdit)
}
```

### Run & Interpret the Counterexample Trace

```bash
# Exhaustive bounded model check (Apalache backend)
quint verify docs/superpowers/models/note_sync.qnt --invariant=noSilentOverwrite --max-steps=10

# Or randomized trace simulation when exploring quickly
quint run docs/superpowers/models/note_sync.qnt --invariant=noSilentOverwrite
```

Expected counterexample trace (5 states / 4 transitions):
1. `init` → `exists=false, localRev=0, remoteRev=0, localDirty=false, lostLocalEdit=false`
2. `create` → `exists=true, localRev=1, remoteRev=0, localDirty=true`
3. `remoteEdit` → `remoteRev=1, localDirty=true`
4. `remoteEdit` → `remoteRev=2, localDirty=true`
5. `pull` → `remoteRev > localRev` (`2 > 1`) resets `localDirty=false` and sets `lostLocalEdit=true` (**`noSilentOverwrite` violated**)

### Counterexample-to-Spec Repair Loop (Before Product Code)

1. **Fix the Spec first:** Update `Pull` to state: *"If `localDirty` is true when `remoteRev > localRev`, preserve local state, keep `localDirty = true`, and set `hasConflict = true` until explicitly resolved; `Push` is blocked while `hasConflict` is true."* (Add a `ResolveConflict` action when implementing full conflict resolution.)
2. **Update the model:**
   ```quint
   action pull = all {
     remoteRev > localRev,
     if (localDirty) {
       all {
         exists' = exists,
         localRev' = localRev,
         remoteRev' = remoteRev,
         localDirty' = true,
         hasConflict' = true,
         lostLocalEdit' = lostLocalEdit,
       }
     } else {
       all {
         exists' = true,
         localRev' = remoteRev,
         remoteRev' = remoteRev,
         localDirty' = false,
         hasConflict' = false,
         lostLocalEdit' = lostLocalEdit,
       }
     },
   }
   ```
3. **Re-run the checker** until `noSilentOverwrite` passes with zero violations, **then** write L0 types and implementation code.
4. **Pin the failing trace** (`create → remoteEdit → remoteEdit → pull`) as a permanent literal unit test in your product test suite.

---

## 3. Stateful PBT Fallback Pattern (When `quint`, `tlc`, and `everystate` Are Absent)

After running `for tool in quint tlc everystate; do command -v "$tool" || true; done` and confirming none is installed, emit verbatim in both plan and final report:

```text
L2 degraded to Stateful PBT (random command exploration; exhaustive BFS not run)
```

Use your language's standard shrinking Stateful PBT library — never a homegrown trace fuzzer or ad-hoc BFS script.

### Faulty-Model Sanity Check (Required Before Trusting Green Runs)

Before accepting a passing model-checker or Stateful PBT run, verify the invariant checker is non-vacuous: run one intentionally broken transition (e.g., a `Pull` that unconditionally clears `localDirty`) as a control test and confirm the checker fails with a counterexample trace.

### Precondition Discipline (Avoid No-Op Dilution)

Never make every command's `check(model)` / `@precondition` unconditionally return `true`. If invalid commands run as no-ops (e.g., editing or deleting missing tasks, pushing already-synced records, or resolving nonexistent conflicts), most of a 50-step budget is wasted and long ordered bug chains (such as `remoteRev >= baseRev + 2` before `Pull` or cross-task retry eviction) can stay missed even at 10,000 random runs.

For `fast-check` v3 specifically, omitting `size: "max"` caps `fc.commands(cmds, { maxCommands: 50 })` at the default `"small"` length distribution—and commands rejected by `check()` are discarded without resampling, which can leave `< 1` executed command per run. Always set `size: "max"` and add lightweight **coverage assertions** verifying average executed steps and key deep-state branch counters (`> 0`) actually ran.

### Spurious Self-Conflict Check (Retry Protocols)

When modeling ACK loss combined with subsequent local edits, check safety (`noSilentOverwrite`) **and** liveness (`noSelfConflictAfterAckLoss`). Overwriting a single mutable `pendingOpId` keeps safety intact (no silent data loss) yet lets a retry collide with the client's own committed revision; freezing an immutable `inFlightOp` (verified via payload fingerprint and `lastOpId` on `Pull`) avoids that spurious self-conflict.

### TypeScript / JS (`fast-check`: `fc.commands` + `fc.modelRun`)

```ts
import fc from "fast-check";

// Plus CreateCmd, LocalEditCmd, RemoteEditCmd, DeleteCmd, PushCmd matching the spec.
class PullCmd implements fc.Command<SyncModel, SyncClient> {
  check = (m: Readonly<SyncModel>) => m.remoteRev > m.localRev;
  run(m: SyncModel, real: SyncClient): void {
    const wasDirty = m.localDirty;
    real.pull();
    if (wasDirty) {
      // Safety invariant F1: Pull must preserve dirty edits and raise conflict
      expect(real.isDirty()).toBe(true);
      expect(real.hasConflict()).toBe(true);
      m.hasConflict = true;
    } else {
      m.exists = true;
      m.localRev = m.remoteRev;
      m.localDirty = false;
      m.hasConflict = false;
    }
  }
  toString = () => "Pull";
}

// Execute inside the test runner with an explicit run budget
fc.assert(
  fc.property(fc.commands(allSyncCommands, { maxCommands: 50, size: "max" }), (cmds) => {
    const setup = () => ({ model: initialSyncModel(), real: createSyncClient() });
    fc.modelRun(setup, cmds);
  }),
  { numRuns: 1000 },
);
```

### Python (`Hypothesis`: `RuleBasedStateMachine`)

```python
from hypothesis import settings
from hypothesis.stateful import RuleBasedStateMachine, invariant, precondition, rule, run_state_machine_as_test

class NoteSyncMachine(RuleBasedStateMachine):
    def __init__(self) -> None:
        super().__init__()
        self.client = create_sync_client()
        self.exists = False
        self.local_dirty = False
        self.has_conflict = False
        self.local_rev = 0
        self.remote_rev = 0

    @precondition(lambda self: not self.exists)
    @rule()
    def create(self) -> None:
        self.client.create()
        self.exists = True
        self.local_rev += 1
        self.local_dirty = True

    @precondition(lambda self: self.exists)
    @rule()
    def local_edit(self) -> None:
        self.client.local_edit()
        self.local_rev += 1
        self.local_dirty = True

    @rule()
    def remote_edit(self) -> None:
        self.client.simulate_remote_edit()
        self.remote_rev += 1

    # Plus delete() and push() rules matching the spec.

    @precondition(lambda self: self.remote_rev > self.local_rev)
    @rule()
    def pull(self) -> None:
        was_dirty = self.local_dirty
        self.client.pull()
        if was_dirty:
            assert self.client.is_dirty, "F1 violated: Pull overwrote dirty local edits"
            assert self.client.has_conflict
            self.has_conflict = True
        else:
            self.exists = True
            self.local_rev = self.remote_rev
            self.local_dirty = False
            self.has_conflict = False

    @invariant()
    def no_silent_overwrite(self) -> None:
        if self.local_dirty:
            assert self.client.is_dirty

def test_note_sync_state_machine() -> None:
    run_state_machine_as_test(
        NoteSyncMachine,
        settings=settings(max_examples=1000, stateful_step_count=50),
    )
```

For Rust (`proptest-state-machine`), Go (`rapid.StateMachine`), and C/C++ (`RapidCheck` `rc::state::check`), see [toolchain-matrix.md](toolchain-matrix.md).

---

## 4. Anti-Drift Checklist

Before marking any L2 task or PR complete:

- [ ] Model file (or Stateful PBT file in fallback mode) lives in version control (default: `docs/superpowers/models/<module>.{qnt,tla}`).
- [ ] Design spec and model file contain bidirectional links to each other.
- [ ] Any edit to L2 state-transition guards, actions, or concurrency rules updated **both** the spec and the model / Stateful PBT state model.
- [ ] Invariant checker passed a faulty-model / broken-transition sanity check (proved non-vacuous before trusting green runs).
- [ ] In Stateful PBT fallback mode, command `check()`/preconditions filter out invalid no-ops (not unconditionally returning `true`) so the step budget explores reachable transitions.
- [ ] Fresh verification output ran after the final edit (with mode stated: `quint verify`, `quint run`, `tlc`, `everystate`, or the verbatim Stateful PBT fallback disclosure).
- [ ] Optional (recommended when `everystate` is installed): run `everystate -config <Spec>.cfg -deadlock -json <Spec>.tla` for fast local BFS and `everystate conform -config <Spec>.cfg -trace <run.jsonl> -json <Spec>.tla` to verify recorded real-system traces conform to the spec. Prefer string-keyed or nested TLA+ records (e.g., `[d \in Devices |-> [t \in Tasks |-> ...]]`) over tuple-keyed functions for zero-translation JSONL trace matching.
- [ ] Every counterexample trace or shrunk command sequence that uncovered a bug is pinned as a permanent static literal unit test alongside the model / Stateful PBT suite.

---

## 5. Anti-Verification-Theater Patterns

Real-world audits show that full multi-layer suites can stay 100% green while hiding wrong-selection bugs (e.g., waking the lowest-priority waiter instead of the highest) or tautological spec bugs (e.g., a model function dropping `BasePrio(t)` when waiters are non-empty while the invariant calls the same function). Guard against these four failure modes:

### A. Randomized `everystate conform` with Coverage Gates (No Hardcoded Happy Path)
Never feed a single scripted happy-path scenario to `everystate conform`. Drive trace export with a randomized command loop over reachable states and fail the export if contested transitions never fired:

```c
/* Export randomized 100+ step trace matching TLA+ JSONL schema */
assert(multi_waiter_unlocks >= 5);
assert(timeout_wakes >= 2);
assert(reverse_prio_blocks >= 2); /* e.g., low-prio task blocking on high-prio owner */
```

### B. Independent (Non-Tautological) Invariants
Never write `Inv == stateVar = HelperFn(otherVars)` where `Next` updates `stateVar' = HelperFn(otherVars')`. That only checks consistency with `HelperFn`, hiding bugs inside `HelperFn`. Instead state the declarative requirement directly:

```tla
\* BAD (tautological): passes even if PiStep drops BasePrio(t) when waiters /= {}
TransitivePiExact == taskEffPrio = ComputeEffPrio(taskBlockedOn, mutexOwner)

\* GOOD (independent declarative bounds + exactness):
TransitivePiLowerBound ==
    \A t \in Tasks :
        /\ taskEffPrio[t] >= BasePrio(t)
        /\ \A w \in Tasks :
            (taskBlockedOn[w] # 0 /\ mutexOwner[taskBlockedOn[w]] = t)
                => taskEffPrio[t] >= taskEffPrio[w]
```

### C. Action-Postcondition / Differential Oracle Inside Fuzz Loops
State invariants alone miss wrong-selection bugs whenever secondary mechanisms restore the state invariant after the bad step (e.g., PI re-boosting the wrong woken owner). Inside fuzz/PBT loops, assert **per-action postconditions** on the transition itself (e.g., `assert(new_owner == argmax_waiter_by_eff_prio_then_fifo)` on `Unlock`), or compare against a minimal independent reference model.

### D. Nondeterministic CBMC Command Loops
For C/C++ state-machine harnesses, do not hardcode one scenario with symbolic data values. Loop over symbolic operations and arguments:

```c
for (int step = 0; step < MAX_STEPS; step++) {
    uint8_t op = nondet_u8();
    uint16_t tid = nondet_u16();
    uint16_t mid = nondet_u16();
    __CPROVER_assume(tid >= 1u && tid <= MAX_T && mid >= 1u && mid <= MAX_M);
    switch (op % 4u) {
        case 0u: (void)mutex_lock(&k, tid, mid, nondet_u32()); break;
        case 1u: (void)mutex_unlock(&k, tid, mid); /* assert owner == expected best waiter */ break;
        case 2u: (void)advance_tick(&k, nondet_u32()); break;
        case 3u: (void)check_invariants(&k); break;
    }
}
```

### E. Post-Reuse Handle ABA Assertions
Checking a closed handle immediately after `release(h1)` only tests the *idle slot* branch. Always also test stale handles **after slot reallocation**:

```text
h1 = acquire()       // occupies slot 0 (gen 1), pins old state
release(h1)          // frees slot 0
mutate_state()       // advance state so new holder sees different data
h2 = acquire()       // reuses slot 0 (gen 2)
assert(use(h1) == ERR_INVALID_HANDLE)  // must NOT silently alias h2
assert(release(h1) == ERR_INVALID_HANDLE)
```

### F. Cross-File Metadata Divergence Recovery Tests
Single-file bit-flip tests do not cover invariants spanning multiple durable files (e.g., `MANIFEST` vs. WAL segments, or index vs. data files). Add at least one negative recovery fixture where **every file independently passes magic, version, and CRC checks**, yet cross-file state contradicts:

```text
// Example: valid-CRC MANIFEST claims last_durable_lsn = 10,
// while valid-CRC WAL segment ends cleanly at lsn = 8.
assert(open_or_recover(&vfs) == ERR_CORRUPT_WAL);
```
