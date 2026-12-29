---
name: expo-launchpad-resume
description: "Resume a paused expo-launchpad run — finalize the evaluator's human-review gate as completed, start another round when the user raised max_rounds after a FAIL, check the shipping conditions when the user said to ship, or restore status: running and redispatch the orchestrator."
argument-hint: ""
allowed-tools: [Read, Write, Edit, Bash, Skill]
---

# expo-launchpad-resume

Resume handler for the expo-launchpad pipeline. Reads `docs/harness/state.md`, decides whether the
paused run is the Phase A terminal human-review gate or an ordinary pause, and either finalizes the
run as `completed`, starts another round, or restores `status: running` and re-enters the
orchestrator's dispatch loop.

All file schemas (`state.md`, `pipeline-log.md`) and the state transition rules are defined in
`docs/harness-protocol.md` — refer to §2 (`state.md` schema) and §7 (Phase Transition Table,
including the Phase B seam note) as the single source of truth. Do not redefine schemas here.

`docs/harness/` lives at the **workspace root** — the directory the pipeline was invoked from —
for the entire pipeline, never inside the generated `<app_slug>/` project. This skill reads and
writes `docs/harness/state.md` and `docs/harness/pipeline-log.md` relative to the current working
directory (the invocation dir), the same convention used by every other phase skill.

---

## Input

Read `docs/harness/state.md`. If it does not exist, abort with:

```
Nothing to resume — no state.md found. Run without --resume to start a new pipeline.
```

Extract per the schema in `docs/harness-protocol.md` §2: `status`, `current_phase`,
`current_round`, `next_role`, `pause_reason`, `resume_attempts`, `checkpoint`, `created_at`,
`updated_at`.

- If `status: running` — print `expo-launchpad-resume: pipeline is already running (next_role:
  <next_role>). No resume needed.` and exit.
- If `status: completed` — print `expo-launchpad-resume: pipeline is already completed. Nothing to
  resume.` and exit.
- If `status` is anything other than `paused`/`running`/`completed`, abort with:
  `expo-launchpad-resume: unexpected status "<value>" in state.md — inspect docs/harness/state.md
  manually.`

Otherwise (`status: paused`), continue below.

---

## Which pause is this?

Per `docs/harness-protocol.md` §7, the evaluator's human-review gate (a PASS unless `auto_deploy`, or
a FAIL that ends the run) is the **only** place in Phase A that pauses the pipeline for a human to
approve finished work — `expo-launchpad-evaluator` writes this exact combination there:
`current_phase: evaluator`, `next_role: evaluator`, `pause_reason: manual_action`. The other
`pause_reason: manual_action` writes in this pipeline from research's unresolved clone-avoidance
check, plan's unresolved clone signal, design's missing PRD, and contract's missing PRD/design doc
leave `current_phase` at that skill's own phase, never `evaluator`, so those cases never collide.
Generator's missing-prior-round-feedback abort is different: `current_phase` can be **stale at
`evaluator`** there (carried over from the prior FAIL write), so `current_phase` alone cannot be
trusted to tell that abort apart from the terminal case. The field that actually disambiguates is
`next_role`, which stays `generator` on this abort versus `evaluator` at the terminal gate.

- **Terminal case** — `pause_reason: manual_action` AND `next_role: evaluator` (with
  `current_phase: evaluator`): the evaluator's human-review gate. Read `max_rounds` from
  `docs/harness/config.md` and `## Verdict` from `docs/harness/feedback/round-<current_round>-qa.md`:
  - Verdict FAIL and `max_rounds` > `current_round` — the user raised the budget (the
    orchestrator has already rewritten a PASS the user turned down as a FAIL). Handle per
    **Another round** below.
  - Verdict FAIL and `shipping: true` in `config.md`, and that file's `Look` row does not say "shipping
    conditions" — the user said to ship. Handle per **Shipping check** below.
  - Anything else — handle per **Terminal case** below.
- **Otherwise** — any other paused state (a manual_action pause recorded by research/plan/design/
  contract/generator, or the `rate_limit`/`error` values reserved by the §2 schema): the pipeline
  just needs to pick back up where it left off. Handle per **Otherwise** below.

---

## Another round: the user raised max_rounds after a FAIL

Use a single **Edit** call on `state.md` — the same write the evaluator makes on an ordinary FAIL:

```yaml
status: running
next_role: generator
current_round: <previous_value + 1>
checkpoint: ""
pause_reason: ""
resume_attempts: <previous_value + 1>
updated_at: "<ISO-8601 UTC now>"
```

Leave `current_phase` and `created_at` unchanged. Append the `resume` row and redispatch exactly as in
**Otherwise**, steps 2 and 3.

---

## Shipping check: the user said to ship after a FAIL

No ranking round opens. Use a single **Edit** call on `state.md`:

```yaml
status: running
next_role: evaluator
pause_reason: ""
resume_attempts: <previous_value + 1>
updated_at: "<ISO-8601 UTC now>"
```

Leave `current_phase`, `current_round`, `created_at` and `checkpoint` unchanged. Append the `resume` row
and redispatch exactly as in **Otherwise**, steps 2 and 3. The evaluator runs every gate and
criterion again, with the five shipping conditions of `docs/harness-protocol.md` §8 in place of Fun and the
look ranking, and rewrites this round's feedback file.

---

## Terminal case: finalize as completed

Phase A ends at idea → playable build; it has no deploy skills (no admob/build/store submission)
yet, per `docs/harness-protocol.md` §7's Phase B seam note. So a resume of the human-review gate
does not dispatch a next phase — it finalizes the run.

This skill's `allowed-tools` does not include `AskUserQuestion`, so it does not re-prompt for
approval. `expo-launchpad-evaluator` already told the user, at pause time, to inspect
`docs/harness/screenshots/` and `docs/harness/feedback/round-<N>-qa.md` and only run
`--resume`/`expo-launchpad-resume` "when satisfied" — the user's explicit invocation of this skill
**is** that approval. Print:

```
expo-launchpad-resume: treating this --resume invocation as your approval of the build reviewed at
the evaluator's human-review gate (per the prompt printed when it paused). Finalizing the run as
completed.
```

If the verdict on record is FAIL, the user is taking a build that is not at the bar yet. That is their
call, but the build did not pass: use the FAIL wording in steps 2 and 3, and leave the verdict alone.

### 1. Update state.md

Use a single **Edit** call:

```yaml
status: completed
next_role: ""
pause_reason: ""
resume_attempts: <previous_value + 1>
updated_at: "<ISO-8601 UTC now>"
```

Leave `current_phase`, `current_round`, `created_at`, and `checkpoint` unchanged. `next_role` is
cleared for the same reason the evaluator clears it on its `auto_deploy` completion path:
`completed` is terminal regardless of what `next_role` holds.

### 2. Append to pipeline-log.md

Append one row per the schema in `docs/harness-protocol.md` §6:

```
| <ISO-8601 UTC now> | evaluator | complete | resume_attempts=<new_value>; finalized via --resume (post-PASS human review) |
```

After a FAIL, end the row with `finalized via --resume (accepted below the bar)` instead.

### 3. Print a completion summary

```
expo-launchpad pipeline complete.
The build passed QA and has been approved. See docs/harness/feedback/ for the full QA record.
```

When the `Look` row says "shipping conditions", write "passed QA on the shipping conditions" instead of
"passed QA". After a FAIL, print instead:

```
expo-launchpad pipeline closed at your request.
The build is not at the bar yet. Still weakest: <from the last feedback file>.
```

Do not dispatch any skill in this branch — there is nothing left to run.

---

## Otherwise: restore running and redispatch

### 1. Update state.md

Use a single **Edit** call:

```yaml
status: running
pause_reason: ""
resume_attempts: <previous_value + 1>
updated_at: "<ISO-8601 UTC now>"
```

Leave `current_phase`, `current_round`, `next_role`, `created_at`, and `checkpoint` unchanged —
`next_role` still points at whichever phase skill needs to (re)run; that skill is responsible for
picking up from wherever it left off.

Both `status: running` and `pause_reason: ""` must be written in the same `Edit` call.

### 2. Append to pipeline-log.md

Append one row per the schema in `docs/harness-protocol.md` §6:

```
| <ISO-8601 UTC now> | <current_phase> | resume | resume_attempts=<new_value>; was paused (pause_reason=<value>) |
```

### 3. Redispatch

Delegate back to the orchestrator so it re-reads `next_role` and continues the dispatch loop:

```
Skill("expo-launchpad")
```

Never dispatch before `state.md` has been successfully updated to `status: running` with
`pause_reason: ""` — dispatch is the last step.

---

## Error handling

- If `state.md` becomes unreadable mid-execution (e.g. concurrent write), abort immediately and do
  not write partial state changes.
- If the `Edit` call to `state.md` fails, abort and do not append to `pipeline-log.md` or dispatch
  anything.
- `expo-launchpad`'s own dispatch loop validates `next_role` against the known role set and reports
  an "unknown next_role" error if it is invalid — this skill does not duplicate that check.
