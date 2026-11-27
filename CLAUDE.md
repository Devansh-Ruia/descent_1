@AGENTS.md

## Claude-specific guidance

Use the project subagents in `.claude/agents/`: `maker`, `checker`, `godot-test-runner`, `tuning-sync`, and `design-guard`, following the shared workflow above. Preserve their configured model choices.

Checker, Tuning Sync, and Design Guard have only Read, Grep, and Glob. Test execution belongs to `godot-test-runner`, which has shell tools but must never edit files.

`.claude/settings.json` denies Read/Edit access to `.env`, `.env.*`, and `secrets/` at every project depth. These file-tool rules do not replace the shared prohibition on reading secrets through shell commands or other tools. The file also allows the combat-suite command and an exact list of read-only git forms (`git status`, `git status --short`, `git diff` and `git diff --cached`, each also with `--stat` or `--check`, and `git log --oneline`), asks before `git commit`, and denies `git push`. The list is exact because wildcard forms could read untracked or historical files (`--no-index`, `show HEAD:<path>`) or write files (`--output`). The allowed forms still print any modified or staged tracked file, so keep secrets out of the repo. The commit and push rules match only the literal `git commit` and `git push` prefixes (`git -C . push` slips past), so AGENTS.md's never-push rule remains the real control. Allowing the suite command also auto-approves running whatever GDScript the tree holds, including add-on autoloads, so review changes before running it. Keep personal overrides in ignored `.claude/settings.local.json` or `CLAUDE.local.md`.
