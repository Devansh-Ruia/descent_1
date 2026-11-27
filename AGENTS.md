# Descent project guidance

Descent is a Godot 4.7 (Forward Plus, Jolt) combat prototype. Each phase tests one question about an enemy telegraphing A or B, counters (SPACE beats A, K beats B), and swings (J). `README.md` is the spec; `findings.md` records actual playtests and is cited by item number. Never invent playtest results.

## Development workflow: maker-checker

Every code change must use two separate delegated agents.

1. Delegate implementation to a Maker. In Codex, require `$maker`. The Maker reads applicable `AGENTS.md` files, makes the smallest correct change, runs relevant checks, and summarizes the changes and remaining limits. The Maker must not commit.
2. After the Maker finishes, delegate the full combat suite to an independent `godot-test-runner` (Codex: `godot_test_runner`). The runner reports output and exit status and never edits files. Testing is an explicit step; the pre-commit hook below is a backstop, not a substitute.
3. Delegate an independent review to a different Checker. In Codex, require `$checker`. The Checker is read-only and reports correctness, security, edge-case, error-handling, test, and convention issues, using the independent runner's result. The Checker pass is a read-only review of the diff against every rule in this file, run as a separate session or subagent, and it reports each violation with file and line. When the Checker cannot run git, the caller supplies the diff or pre-change snapshots.
4. If the Checker finds any Critical or Important issue, delegate fixes to a Maker. Repeat the independent test and full Checker review until the Checker returns `APPROVE`.

Never let the Maker review its own work. Never let the Checker modify files. A Checker approval is not permission to commit; see Commit discipline.

Use `tuning-sync` (Codex: `tuning_sync`) when a change touches a tuning key, default, clamp, or number quoted in README. Use `design-guard` (Codex: `design_guard`) alongside the Checker when `main.gd` changes touch the HUD, labels, posing, audio, state machine, input, or Adaptive. These reviews supplement the Checker.

## Commit discipline

- One scoped change per commit, made only when the user asks for one.
- Before committing, stage the change, show the staged diff (`git diff --cached`) and `git diff --cached --check`, then wait for an explicit go. Never push.
- Run `git config core.hooksPath tools/hooks` once on every fresh clone. `tools/hooks/pre-commit` runs the combat suite whenever the staged change touches root `project.godot`, root `tuning.json`, any file under `addons/`, or a `.gd`, `.tscn`, or `.scn` file at any depth, and blocks the commit on any failure. The suite runs on the working tree, so the same paths must have no unstaged or non-ignored untracked changes. This conservatively covers script and scene autoloads regardless of their directory; it is not a full dependency graph for other resources or native libraries outside `addons/`. Secret paths remain excluded from the queries.
- On a fresh clone, also run `& 'C:/Users/super/Documents/Godot_v4.7-stable_win64.exe/Godot_v4.7-stable_win64_console.exe' --headless --path . --import` once before the suite, so the committed `.import` sidecars get their `.godot/imported/` outputs.
- When the hook blocks on a dirty tree, stage what belongs in the commit and stash only the paths it listed, in two steps: `git stash push --keep-index -- <listed tracked paths>`, then `git stash push --include-untracked -- <listed untracked paths>`. Skip a step whose list is `none`, and never run either command without paths: an empty pathspec stashes everything, including the staged change and an uncommitted hook. Do not combine `--keep-index` and `--include-untracked` with paths (git 2.51 errors after it has already stashed the staged change), and do not run a bare `git stash -u`. After the commit, pop the stashes to restore that work, the untracked one first. Scratch files belong outside the repo.
- Never skip or disable the hook: no `--no-verify` or `-n`, and no unsetting or overriding `core.hooksPath`.

## Working rules

- Read relevant code before editing. Preserve unrelated user changes; do not add dependencies or broaden the single-script architecture without authorization.
- Never read `.env`, `.env.*`, or files under any `secrets/` directory, including through shell commands or searches.
- GDScript uses tabs, static types, and `_` prefixes for private functions. Keep code under the matching section header. `.gitattributes` normalizes text to LF.
- Put deliberately untunable knobs in the existing `const` block. Do not introduce new scripts, scenes, autoloads, input-map entries, or addons unless requested.
- Add meaningful regressions for changed mechanics or fixed bugs. For configuration or documentation changes, validate the affected formats and references instead of adding tests that only restate the edit.

## Current documentation

Use the `ctx7` CLI for questions about libraries, frameworks, SDKs, APIs, CLI tools, or cloud services, including syntax, configuration, migration, setup, and library-specific debugging. It is not needed for business-logic debugging, refactoring, code review, scripts written from scratch, or general programming concepts.

1. Resolve first: `npx ctx7@latest library <official-library-name> "<full user question>"`. Choose the best exact/relevant match using reputation, snippet coverage, and score. Skip resolution only if the user supplied a valid `/org/project` ID.
2. Fetch: `npx ctx7@latest docs <libraryId> "<full user question>"`. Use a versioned ID from the results for version-specific questions. Base the answer on those docs; prefer this over web search for library docs.
3. Run at most three commands per question, outside Codex's default sandbox. Never include credentials in queries. A DNS/network failure requires an outside-sandbox retry, not another sandboxed attempt. For quota failures, report the error and suggest `npx ctx7@latest login` or `CONTEXT7_API_KEY`; do not silently fall back to remembered API details.

## Commands and verification

Toolchain: Godot 4.7.stable. The `godot` shim on PATH (`C:/Users/super/bin/godot.cmd`) launches the 4.7.stable GUI build from cmd or PowerShell. Git Bash and the pre-commit hook cannot resolve `godot`, so the suite command calls the console build directly. It is copied exactly from README's Verification section.

Run the full combat regressions from the repository root:

```powershell
& 'C:/Users/super/Documents/Godot_v4.7-stable_win64.exe/Godot_v4.7-stable_win64_console.exe' --headless --path . --script tools/test_combat.gd
```

There is no single-test flag. Run the full suite without editing or commenting out test calls. PASS requires exit code 0, a `Combat regressions: N checks, 0 failures` summary, and no script errors or assertion failures, including startup `_selftest_adaptive()` assertions. Otherwise report FAIL with the output. Do not rerun a deterministic failure just to obtain a pass. After every run, report the total checks and failures. Never report a pass without a run in the current session.

For an explicitly requested diagnostic, the Maker temporarily sets `enemy_hp` to `12` in `tuning.json`, the runner appends `-- --diagnostic` to the command, and the Maker restores the shipped `9` afterward. The diagnostic asserts that it loaded 12. The runner must never change tuning.

Play by opening `project.godot` in the Godot 4.7 editor and pressing F5. R reloads `tuning.json` in game. Mechanics tests cannot establish readability or feel. Use README's Verification section for human editor checks, and report anything not actually checked as unverified.

Regenerate assets only when changing them; generated outputs are committed:

```powershell
& 'C:/Program Files/Blender Foundation/Blender 4.5/blender.exe' --background --python tools/gen_assets.py
python tools/gen_audio.py
```

Confirm a working Python interpreter before the audio command. `tools/gen_audio.py` hardcodes its SoX executable in `SOX`.

## Evidence rules

- Every claim in `findings.md` traces to a logged run, a recording, or the code.
- Quote player notes verbatim or not at all.
- Label what was inferred and what was logged.
- A designer playtest can pass the behavior half of a gate, never the read half.
- Claims about the game need evidence from the game. Scratch ports and simulations may inform a check, but they are never committed and never cited in `findings.md`.

## Architecture

All game code is in `main.gd`; `main.tscn` only attaches it. `_ready()` builds the world, HUD, camera, and audio. `_unhandled_input()` reads raw keycodes without an input map. GLBs use `ResourceLoader`; `_model_or_capsule()` and `_fallback_arena()` supply primitives when models are unavailable. WAVs load at runtime through `AudioStreamWAV.load_from_file()` without imports.

The enemy state machine is `IDLE`, `WINDUP`, `STRIKE`, `RECOVERY`, `VENGEFUL`, `ADAPT`. `_process(delta)` drives timing and posing; `_enter_*` functions handle transitions. Lock cycle values (`eff_telegraph`, `vengeful_cycle`, `eff_guard_time`, `guard_beat_factor`) on entry. Keep timing on this clock, not `Tween`, `Timer`, `await`, or signals, and use the seeded `rng` for randomness.

- Methodical is always on. `methodical_sequence` determines A/B order. `seq_index` advances when a sequence wind-up begins and never rolls back; cancelling that wind-up with J burns the step. IDLE is the guard beat before a sequence attack.
- `enemy_constraint` enables exactly one of Vengeful or Adaptive. Only the exact string `"vengeful"` selects Vengeful; other values become Adaptive.
- Adaptive buckets accepted J presses into `Signature` values GUARD, WINDUP, AFTER, or PATIENCE for a cycle with no swing. Presses only mark `adapt_seen`; weight updates happen once per cycle in `_close_cycle()` at recovery exit. `_step_weights()` and `_evict_over_capacity()` operate on parameter arrays so `_selftest_adaptive()` can check local arrays without changing live state.

`_reset_fight()` (death or FIGHT WON) restores HP and clears the rage window but keeps `seq_index` and all Adaptive memory. Only `_load_tuning()` (R) restarts the sequence and clears Adaptive. `_load_tuning()` resets defaults before overlaying guarded `_num()`/`_str()` values with floors or clamps; missing files, malformed JSON, and wrong types must fall back without crashing.

## Tuning synchronization

Values live in `tuning.json`, and `main.gd` holds the fallback default for each (with the deliberate mismatches noted below). Before changing a shipped value or default, grep for every copy and every test pin, then change them together:

- `tuning.json`: shipped value.
- `main.gd`: declaration, `_load_tuning()` reset, parsing floor/clamp, and applicable HUD text.
- `README.md`: Tuning JSON, key list and count, fallback defaults, and narrative arithmetic.
- `tools/test_combat.gd`: shipped-value assertions, including `_test_default_counter_hit()` and `_diagnostic()`, which load real tuning.

`windup_color_amount` and `windup_lean_amount` intentionally default to `1.0` in code but ship as `0.0` and `2.0`. Dated findings can correctly describe older tuning; do not rewrite history to match the current build.

## Test harness

`tools/test_combat.gd` extends `SceneTree`. `_fresh()` creates a `main.gd` node, disables processing, nulls audio streams, and fixes the RNG seed. Tests call `game._process(dt)` directly and inject keys with `_press(KEY_...)`; `_windup()`, `_counter()`, and `_finish_cycle()` step through cycles. Register new test functions in `_run()` and make assertions specific enough to fail on the regression. Never change the RNG seed `20260917` in `tools/test_combat.gd`.

## Design invariants

These protect the experiments even when mechanics tests pass:

- The HUD must not reveal the sequence, its position, the next attack, adapted signatures, or weights. Adaptive may show `active: N/M`. Show tuned `methodical_reset_time`, never compressed `eff_guard_time`; show only the live constraint's keys with the same block height.
- Reveal A/B only during recovery, never during wind-up. HIT, WHIFF, and FIGHT WON carry no letter. A whiff during RECOVERY or ADAPT must not overwrite that cycle's reveal.
- Cues must read from pose alone at `windup_color_amount` 0.0 and on the capsule fallback. A/B use `rotation.x` and B's squash; the guard beat uses `rotation.z`; Vengeful uses `scale.y` and `position.x`; Adaptive lifts `position.y`. Do not reuse a cue's channel or add `rotation.y`. A/B share telegraph timing, counter window, strike speed, and commit point.
- Adaptive reads only accepted J presses, never counters. Recovery lockout and terminal holds reject input before spending recovery or marking a bucket. An adapted swing still costs `player_attack_recovery`; adapted PATIENCE scales the guard pose and idle jitter together. Vengeful and Adaptive never run together.
- One counter attempt per cycle; a recovery-blocked counter is not consumed. Mashing J does not extend lockout. A guard-beat hit consumes no sequence step; retaliation is an off-sequence coin flip without a guard beat.
- Audio is one wind-up cue plus one hit cue on a loss. A win is silent. Preserve the reset scopes above.

## Agent configuration

If Godot Agent Skills 1.0.3 is installed (user-level for both clients as `godot-agent-skills@godot-agent-skills`, marketplace pinned to `756c7c4a02b6c6128c26164e68252e2e4abdfad8`; not part of this repo), use its Godot 4.7 API lookup and verification helpers with Descent's executable above, passed explicitly or through a process-local `GODOT_EXE`. Keep this project in GDScript and follow the existing Maker, test runner, and Checker workflow.

Installation, connection repair, and tests remain explicit actions. Reuse existing Context7 access. Plugin availability does not authorize unrelated edits, bypass secret-file restrictions, or replace independent review.

Codex project configuration lives in `.codex/config.toml`; native roles are standalone `.codex/agents/*.toml` files. They inherit the parent's model, reasoning, sandbox, approvals, provider, and MCP configuration. Read-only role instructions are a behavioral contract, not a separate read-only sandbox. Project configuration requires project trust.

Claude roles live in `.claude/agents/`. `agents/maker.md` and `agents/checker.md` are legacy mirrors, not native Codex autodiscovery files. Keep each mirror byte-identical to its corresponding Claude definition if it changes. Keep shared configuration trackable; `.claude/settings.local.json` and `CLAUDE.local.md` are ignored local overrides.
