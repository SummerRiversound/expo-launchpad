# Harness Protocol

Single source of truth for the `expo-launchpad` state machine: the `config.md`/`state.md`/`contract.md`
schemas, the generator/evaluator handoff layouts, the log table schemas, and the phase transition
table. Every skill cites this document instead of restating any schema. This is the **Phase A**
slice only — idea → playable app/game, ending at a human-review pause. The Phase B seam (deploy) is
noted at the end of §7 but not implemented here.

All files below live under a generated project's `docs/harness/` directory:

```
docs/harness/
├─ config.md
├─ state.md
├─ contract.md
├─ build-log.md
├─ pipeline-log.md
├─ specs/          # research spec, PRD
├─ plans/          # design doc
├─ handoff/        # round-N-gen.md
├─ feedback/       # round-N-qa.md
└─ screenshots/    # round-N-*.png, ref-*.png (top products' screens, for comparison only)
```

## 1. config.md Schema

YAML front matter written by the orchestrator at bootstrap and updated by later skills as identity
keys are decided (`plan` fills in `app_name`/`app_slug`/`bundle_id`/`orientation`).

```yaml
app_idea: ""              # the user's one-line pitch, or "" if not yet supplied
app_name: ""              # human-readable name, set by plan
app_slug: ""              # kebab-case identifier, set by plan
bundle_id: ""             # com.<company>.<id>, set by plan
kind: app                 # app | game
engine: skia              # skia — the only supported Phase A value; game only, ignored when kind: app
                          # (rnge reserved for a future release — not implemented in Phase A)
default_language: en      # BCP-47-ish language code for generated content
orientation: portrait     # portrait | landscape
strict_mode: false
max_rounds: 3             # generator/evaluator rounds before the run stops for human review (§8 for the look)
rounds_fixed: false       # true when the user passed --rounds: then max_rounds stops everything
shipping: false           # true once the user says to ship: the five shipping conditions replace the look ranking (§8)
skip_research: false
auto_idea: false
auto_deploy: false
credentials_dir: ""       # placeholder only — Phase A never writes signing/store credentials here
# Deploy keys (ios/android signing, store metadata) are added by the future Phase B; Phase A never writes them.
```

- `bundle_id` is `com.<company>.<id>`, where `<id>` is `app_slug` with hyphens/underscores stripped,
  lowercased to `[a-z0-9]`. It must be byte-identical across `app.json` `ios.bundleIdentifier` and
  `android.package`.
- `kind: game` is the only case where `engine` is meaningful; Phase A ships `skia` only.
- No `admob` block exists in Phase A — monetization config is out of scope until Phase B.

## 2. state.md Schema

YAML front matter, read and rewritten by every skill on entry/exit. This is the only file the
orchestrator's dispatch loop consults to decide the next action.

```yaml
status: running            # running | paused | completed
current_phase: research    # research | plan | design | contract | generator | evaluator
current_round: 0           # generator/evaluator round counter, starts at 1 once generator begins
next_role: research        # the skill the orchestrator dispatches next
pause_reason: ""           # "" | rate_limit | manual_action | error
created_at: ""             # ISO 8601, set once at bootstrap
updated_at: ""             # ISO 8601, rewritten by every skill
resume_attempts: 0
checkpoint: ""             # "" | 6a | 6b | 6c — generator sub-phase re-entry marker
```

- `checkpoint` sub-phase ids are `6a`/`6b`/`6c` (not `5a`/`5b`/`5c`) and are only meaningful while
  `current_phase: generator`; a fresh round resets it to `""`.
- `pause_reason: manual_action` with `next_role: evaluator` is the human-review gate, reached after an
  evaluator PASS or a FAIL that ends the run; `--resume` clears it.

## 3. contract.md Layout

Written by the contract skill once the PRD and design doc exist; the generator refuses to start
until `## Status: AGREED` is present.

```markdown
# Contract

## Mandatory Hard Gates

1. `tsc --noEmit` and `expo lint` return zero errors.
2. `jest` — all tests pass.
3. No TODO, stub, or placeholder in app/game logic (grep-checkable).
4. All tuning constants centralized in `config/gameConfig.ts` (game) / `config/appConfig.ts` (app) — no
   magic numbers in feature code.
5. Content (levels/enemies/screen data) is defined as data, not hardcoded.
6. Localization complete for all configured locales — no missing i18n keys.
7. Core loop/flow works end to end (game: start→play→win/lose→restart; app: the primary journey).
8. Runs on a simulator with zero crashes and zero console errors.

## Platform-Robustness Gates

See `docs/app-gotchas.md` R1–R11 for the full pattern set (audio, haptics, lifecycle, performance,
persistence, accessibility, build/platform). Each robustness gate listed there applies here as a
contract obligation.

## Functional Criteria

<5–10 criteria derived from the PRD, each verifiable by a specific command, screenshot, or named
file+test. Two of them are always the Fun and Look criteria (§8).>

## Status: AGREED
```

The **8 Mandatory Hard Gates** above are the verbatim block every other skill (contract, generator,
evaluator) copies or cites — do not restate them with different wording elsewhere.

## 4. handoff/round-N-gen.md

Written by the generator at the end of every round, one file per round (`round-1-gen.md`,
`round-2-gen.md`, ...).

```markdown
# Round <N> — Generator Handoff

## What Was Built

<summary of scaffolding/features/UI added this round>

## Contract Self-Assessment

| Criterion | Status | Evidence |
|---|---|---|
| Hard Gate 1 (tsc/lint) | ✅/❌ | <command output ref> |
| ... | | |

## Test Results

- `tsc --noEmit`: <pass/fail summary>
- `expo lint`: <pass/fail summary>
- `jest`: <pass/fail summary, test count>

## Environment

- `node`: <version>
- `expo`: <version>
- `npx expo --version`: <version>

## Known Issues

<anything the generator flags as unresolved or deferred, if any>
```

## 5. feedback/round-N-qa.md

Written by the evaluator at the end of every round, one file per round (`round-1-qa.md`,
`round-2-qa.md`, ...).

```markdown
# Round <N> — QA Feedback

## Verdict

PASS | FAIL

## Evidence

| Check | Result | Screenshot |
|---|---|---|
| Core loop / primary journey | ✅/❌ | docs/harness/screenshots/round-<N>-<name>.png |
| Fun (§8) | ✅/❌ + what happened | docs/harness/screenshots/round-<N>-<name>.png |
| Starting points (§8) | ✅/❌ + rows that miss | docs/harness/screenshots/round-<N>-<name>.png |
| Purpose and words (§8) | ✅/❌ + how many of five matched, screens with needless text | docs/harness/screenshots/round-<N>-<name>.png |
| Look (§8) | clear/not clear + our rank, or "shipping conditions" + each result | docs/harness/screenshots/round-<N>-<name>.png |
| ... | | |

## Failed Criteria

<only present when Verdict is FAIL — the exact list of contract criteria that failed, each with a
one-line reason, for the next generator round to fix. On a FAIL that ends the run the first line reads
"Not at the bar yet", with what is still weakest and where to resume.>
```

## 6. Log Table Schemas

Two append-only tables, both under `docs/harness/`.

**`build-log.md`** — one row per generator/evaluator round.

| round | phase | timestamp | result | notes |
|---|---|---|---|---|
| 1 | generator | <ISO 8601> | handoff | <short note> |
| 1 | evaluator | <ISO 8601> | PASS/FAIL | <short note> |

**`pipeline-log.md`** — one row per phase transition (every skill appends on exit).

| timestamp | phase | event | next_role |
|---|---|---|---|
| <ISO 8601> | research | complete | plan |
| <ISO 8601> | contract | AGREED | generator |

## 7. Phase Transition Table

Phase A slice — the full set of transitions the orchestrator's dispatch loop drives:

| current_phase | event | → next_role |
|---|---|---|
| (init) | bootstrap | research |
| research | complete | plan |
| plan | complete | design |
| design | complete | contract |
| contract | AGREED | generator (current_round=1) |
| generator | handoff | evaluator |
| evaluator | PASS | paused (manual_action) unless `auto_deploy` |
| evaluator | FAIL (current_round < max_rounds) | generator (current_round+1) |
| evaluator | FAIL at or past max_rounds, `rounds_fixed: false`, `shipping: false`, only §8 criteria failed, not stuck twice (§8) | generator (current_round+1) |
| evaluator | any other FAIL at or past max_rounds | same human-review gate, whatever `auto_deploy` says; the verdict stays FAIL |
| human-review gate | resume after PASS, or after FAIL with `max_rounds` unchanged | none — status=completed |
| human-review gate | resume after FAIL with `max_rounds` raised above `current_round` (a PASS the user turns down is first rewritten as a FAIL) | generator (current_round+1) |
| human-review gate | the user says to ship after a FAIL (`shipping: true`) | evaluator, same round: every gate and criterion, with the shipping conditions in place of Fun and the look ranking |
| evaluator | FAIL while `shipping: true`, `rounds_fixed: false`, fewer than three FAILs in a row since the word to ship | generator (current_round+1), then the shipping conditions again |
| any | rate_limit | paused (rate_limit) |

> Phase B seam: on the human-review resume, a future Phase B dispatches `build`; Phase A instead goes
> evaluator-PASS → paused → (resume) → **status=completed via a terminal note** (no retro skill). The
> resume after PASS simply marks the run `completed` in Phase A — there is no deploy phase to hand off
> to yet.

## 8. Must-Haves

Six rules every generated app or game is held to, ahead of its other quality rules. The full text
is the skill
[`app-must-haves`](https://github.com/SummerRiversound/awesome-claude-harness/blob/main/plugins/harness-skills/skills/app-must-haves/SKILL.md);
use it when it is installed. When it is not, this section is enough.

1. **Fun** — the act the user repeats most is fun in itself: something fun happens within the first
   ten seconds, and something is still different the tenth time.
2. **Look** — nothing reads as a prototype, a mockup or AI-made; it is redone until it holds up
   beside the real screens of the top products.
3. **Usability** — every interaction starts from the best existing version, mixed from several top
   products, never from a guess.
4. **No reinvented wheel** — start level with the best that exists, maintained libraries included,
   improve on it, then add the app's own.
5. **Purpose** — it is clear at a glance what the app is for: from the first screen alone, four of
   five fresh reviewers write what it is and why someone would use it, matching the PRD's purpose line.
6. **No needless words** — no explanation of the obvious, reassurance or apology ("example",
   "prototype"). What law or a store requires, safety, consent, price, errors and the next step stay.
   Nothing claims a feature or a number that does not exist.

How the pipeline applies them:

- Fun and Look are two standing Functional Criteria in every `contract.md`. Usability and the
  starting points live in the design doc's `## References` table. The purpose line sits in the PRD
  header and is not reworded to match what reviewers wrote. Purpose and words are checked in the
  evaluator's Step 10 and need no criterion of their own.
- **The products the look is ranked against are fixed in the design doc before round 1.** They are not
  swapped for stronger ones between rounds.
- **A round's look is clear** when a fresh reviewer, ranking our screens mixed unlabelled with the
  reference screens, does not put ours last and does not call it a prototype, a mockup or AI-made.
  The Look criterion passes after **two clear rounds in a row**.
- **`max_rounds` does not cap these rules.** It ends functional rounds, and it ends everything when
  the user set it (`rounds_fixed: true`). Otherwise, when only §8 criteria still fail, the rounds go
  on, and this ends them: three rounds in a row without improvement restart the look from a
  different top product, once. If the restarted direction also goes three rounds without
  improvement, the look is **stuck twice** and the run stops for the user to decide: a pause, never a
  pass. An improvement beats the best of that direction so far: a better rank, fewer remarks, or fewer
  failed §8 criteria.
- **When the user says to ship**, no new ranking round opens. The best round so far passes the Look
  criterion once five conditions hold: four of five fresh reviewers say what it is and why; at most one
  of five calls it a prototype or AI-made; no broken, money, privacy or data-loss flaw is left; all
  tests pass; no needless text remains. If one does not hold, the next round fixes what failed and checks
  the five again; three FAILs in a row, whatever failed, stop the run
  (with `rounds_fixed: true` it goes on to `max_rounds`). It is reported as shipped on these
  conditions, not as top-tier. The word to ship is recorded as `shipping: true` in `config.md`; it does
  not cover paying or submitting to a store.
- An AI ranking is a filter for weak spots. It never stands in for the user's own look at the app.
- A run that stops short goes to the human-review gate as "not at the bar yet", never as a PASS.
- No betting and no paid random draws. An effect never delays a frequent action. Reduced motion and
  mute are followed.
- These rules never loosen R1–R11, accessibility, privacy, licences, cost or the store clone check.
  In a company, team or client repo, that repo's own design and rules come first.
