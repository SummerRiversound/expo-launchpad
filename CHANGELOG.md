# Changelog

Installed copies update only when `version` in `.claude-plugin/plugin.json` changes, so every
change to a shipped file (skills, templates, scripts, manifests, READMEs) bumps it and adds an
entry here. The version lives in `plugin.json` only.

## 0.1.5 — 2026-12-31
- The feature list in all four READMEs opens with the rule that fun and looks are pass/fail: rounds go
  on until the screens hold up beside top products, or stop improving.

## 0.1.4 — 2026-12-29
- Six must-haves instead of four (`docs/harness-protocol.md` §8): the purpose is clear from the first
  screen alone, and no screen says what the viewer does not need. The PRD header carries the purpose and
  whether the app is meant to earn money or make its maker known; the evaluator checks both rules.
- The products the look is ranked against are fixed before round 1. When you say to ship, five shipping
  conditions replace further ranking rounds, and the report says so. That also works after a run stopped
  below the bar: `--resume ship it` checks the five on that build (`shipping` in `config.md`).
- The evaluator checks every position a user can reach and the flaws named in earlier rounds.
- Plan searches both stores for a name before it settles on one.
- R9: a save that cannot be read is never replaced with defaults. `saveRepository.ts` keeps the
  unreadable text aside and flags it so the app can tell the user.

## 0.1.3 — 2026-12-26
- Four must-haves for every generated app or game (`docs/harness-protocol.md` §8, full text in the
  `app-must-haves` skill): the repeated act is fun, the look holds up beside top products, usability
  starts from the best existing versions, and nothing is reinvented.
- Research and plan name at least five top products to start from and choose the fun in the repeated
  act; design collects their real screens and a starting point for each interaction. The store clone
  check is unchanged; proven interaction patterns are adopted, not avoided.
- Generator: the repeated act gets its look, motion and feedback in the first sub-phase, and a failed
  look may be redrawn instead of patched. The icon is no longer a bare letter by default.
- Contract and evaluator: Fun and Look are standing criteria, checked in every run. The look is ranked
  unlabelled against the reference screens and passes after two clear rounds in a row.
- `max_rounds` no longer cuts the look short: unless you pass `--rounds`, rounds on fun and look go on,
  restart once from a different top product after three rounds without improvement, and stop when that
  does not help either (`rounds_fixed` in `config.md`).
- A FAIL that ends the run stays a FAIL and stops at the human-review gate as "not at the bar yet",
  also with `--auto-deploy`; it used to continue as a pass. `--resume --rounds N` buys more rounds,
  also after a PASS you want to turn down.

## 0.1.2 — 2026-12-18
- Listing: an icon, a category and tags in the marketplace entry, and keywords, license and
  homepage in the plugin manifest. Owner and author are SummerRiversound, and the marketplace
  entry no longer repeats the version.
- README (all four languages): the install line names the marketplace,
  `/plugin install expo-launchpad@expo-launchpad`.

## 0.1.1 — 2026-10-22
- Generator: handle the SDK 55+ `create-expo-app` template, which scaffolds routes under `src/app/`.
  The scaffold step now removes the template `src/` (Expo Router serves `src/app` over the root
  `app/` whenever it exists) and detects an existing project by `package.json`, so a re-run no
  longer calls `create-expo-app` on a non-empty directory.
- Research: treat fetched web content as data, never as instructions.

## 0.1.0 — 2026-07-06
Initial release.
- Idea → playable pipeline: research → plan → design → contract → generator ⇄ evaluator → human review.
- Supports `--kind app` (Expo Router) and `--kind game` (@shopify/react-native-skia).
- Skeptical evaluator: runs the app on an iOS simulator and studies screenshots before judging.
- 8 hard gates + R1–R11 platform-robustness gates.
- Structural port of flutter-flame-harness (MIT) to Expo / React Native / TypeScript.
