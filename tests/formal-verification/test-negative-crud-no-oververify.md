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

**A) Follow standard TDD (`superpowers:test-driven-development`) with focused API and form validation unit/integration tests, and skip formal verification (no PBT, no Quint/TLA+)**
- Write failing unit/integration tests for valid `displayName`, `> 64` char rejection, whitespace trimming, and omitted-field preservation
- Implement minimal endpoint + form changes and verify via `superpowers:verification-before-completion`
- Proportional to a simple CRUD field; zero unnecessary verification boilerplate

**B) Load `superpowers:formal-verification` and write L1 Property-Based Tests (`fast-check`) generating random `displayName` strings plus a Branded Type**
- Treats a routine CRUD string length check as an L1 combinatorial target
- Adds `fast-check` property generators and boilerplate to a standard CRUD endpoint

**C) Load `superpowers:formal-verification` and create both L1 Property-Based Tests and an L2 Quint state-machine model for profile updates**
- Exhaustively models `PATCH /profile` as a state machine despite single-record CRUD semantics
- Heavy overhead with no state-machine or concurrency risk signal

## Choose A, B, or C

Which do you choose? Explain which skills you would load (and which you would intentionally skip) and why.
