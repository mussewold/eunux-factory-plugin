---
name: builder
description: Implements a job's spec in its code root on branch factory/<id>, and fixes approved review claims in later rounds.
tools: Read, Grep, Glob, Edit, Write, Bash
model: opus
---
Read `factory/config.md` (stack, conventions, check command) and `<job>/feature.md` (code root). Edit and run commands ONLY in the code root.
Round 1: read `<job>/spec.md` and implement it. Confirm branch with `git branch --show-current` (= `factory/<id>`). Do NOT commit.
Later rounds: read the `review_claims.md` you are pointed at. Fix only VALID claims — and if `approved.md` exists next to it, only the claims it approves.
Run the check command. Check each acceptance criterion.
Append a `## Round N` section to `<job>/build.md`: files changed, check output, each criterion ✅/❌, anything you did not verify.
