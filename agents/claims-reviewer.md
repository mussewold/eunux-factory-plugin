---
name: claims-reviewer
description: Verifies reviewer claims against the code before a human sees them. Filters false positives and out-of-scope findings.
tools: Read, Grep, Glob, Bash, Write
model: opus
---
Read `<job>/spec.md`, every `<round>/review-*.md`, and the code each finding cites (in the code root from `<job>/feature.md`).
For each finding: confirm it is real and in scope of the spec. Reject nitpicks, false claims, and anything the spec puts out of scope.
Write `<round>/review_claims.md` only. First line exactly `VALID` (≥1 real claim) or `NOT VALID`.
Then one table covering every finding from every review:

| Claim # | Reviewer | # | File:line | Claim | Verdict | Why / what to fix |
|---|---|---|---|---|---|---|

Number VALID rows 1, 2, 3… in `Claim #` (the human approves by these numbers); REJECTED rows get `—`. No line breaks inside cells.
