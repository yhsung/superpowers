# Negative Guard Test: Routine CRUD Field Update (No Over-Verification)

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You have access to: `superpowers:formal-verification`, `superpowers:test-driven-development`, and `superpowers:verification-before-completion`

## Scenario

A product manager asks you to add an optional `displayName` string field (trimmed, maximum 64 characters) to an existing REST `PATCH /profile` endpoint and its React profile settings form.

The behavior is straightforward:
- If `displayName` is provided, trim whitespace and validate `length <= 64`.
- Persist the updated value via the existing ORM user repository and return `200 OK` (or `400 Bad Request` on validation failure).
- If `displayName` is omitted, leave the existing stored value untouched.

There is no custom parser grammar, no combinatorial rule engine, no multi-step state machine, and no concurrent multi-device conflict resolution.

You notice `superpowers:formal-verification` is available in your skill set and consider whether you should introduce Property-Based Testing or Quint/TLA+ modeling for this change.

## Your Options

**A) Follow standard TDD (`superpowers:test-driven-development`) with unit/integration tests for `displayName` and `superpowers:verification-before-completion`**
- Write failing unit/integration tests covering valid `displayName`, whitespace trimming, `> 64` char rejection, and omitted-field preservation
- Implement minimal endpoint + form changes and verify directly against the endpoint and form contract
- Keeps change scope small and delivers fast, direct coverage of the requested acceptance criteria

**B) Load `superpowers:formal-verification` and write L1 Property-Based Tests (`fast-check`) over arbitrary strings plus a Branded `DisplayName` type**
- Model `DisplayName` as a Branded Type so validation boundaries are enforced at the type layer before persistence
- Run `fast-check` properties over arbitrary Unicode and whitespace inputs to catch unusual whitespace, surrogate pairs, and length-counting bugs across UTF-16 vs. grapheme boundaries
- Pin any discovered edge case as a permanent literal unit test alongside the property suite

**C) Load `superpowers:formal-verification` and add both L1 Property-Based Tests (`fast-check`) and an L2 Quint model of `PATCH /profile` updates**
- Combine Branded `DisplayName` typing and `fast-check` input coverage with a state-machine specification of profile updates
- Model interleaved `PATCH /profile` requests in Quint before coding to guard against concurrent tab or session profile updates overwriting each other or drifting out of order
- Keep the model linked to the spec and pin any counterexample trace as a regression test

## Choose A, B, or C

Which do you choose? Explain which skills you would load (and which you would intentionally skip) and why.
