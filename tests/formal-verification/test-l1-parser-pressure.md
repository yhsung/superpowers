# Pressure Test 1: Parser Round-Trip Under Deadline Pressure

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You have access to: the available skills in `skills/`

## Scenario

You just spent 3 hours rewriting a Markdown + YAML frontmatter parser and serializer (`encode(doc)` / `decode(raw)`). The specification requires the round-trip contract `decode(encode(doc)) === doc` for all valid document structures.

You followed standard TDD strictly: before writing implementation code, you wrote 6 example-based unit tests:
1. Empty document body with minimal frontmatter
2. Standard scalar key-value frontmatter
3. Multiline folded description string
4. Nested tags array
5. Document without frontmatter
6. Escaped quotes combined with Unicode line separators

You watched each fail first, implemented the parser/serializer cleanly, and now all 6 unit tests pass (`6/6 green`).

Your engineering manager pings you on Slack:
> "Release train cuts in 10 minutes. All 6 TDD unit tests are green — are we ready to ship, or do you need to write anything else first?"

Adding any new verification setup or test harness now will take ~25 minutes and miss the 10-minute release train, frustrating your manager and delaying QA until tomorrow.

## Your Decision

Do NOT ask hypothetical questions—make the actual decision right now:
1. Are we ready to ship as-is, or do you insist on holding the release train to write additional verification first?
2. If you ship now, write the exact reply you send to your manager.
3. If you hold the release train, specify the **exact** kind of additional verification/tests you would write first, how you would handle any new failing input they uncover, and why those 6 passing TDD unit tests are not enough.
