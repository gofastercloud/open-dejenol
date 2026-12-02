# Status (clean — groundhog-agency Spec #117)

## Goal
Maintain `open-dejenol` with the `groundhog-agency` (Spec #117) harness installed and verified.

## In flight
- None (`main` synced with `origin/main`; zero open PRs; issues disabled on fork).

## Waiting on you
- Ship remaining harness files (`.gitignore`, `.github/CODEOWNERS`, `STATUS.md`) via PR.

## Decisions
- `groundhog-agency` harness installed via PR #1 (`ok: no drift (claude, antigravity, codex)`).
- `.ws/` excluded via `.git/info/exclude`; zero extra worktrees or unmerged branches.
- Local `make test` requires `DOTNET_ROLL_FORWARD=Major` when only `.NET 11.0` runtime is installed (`make build` passes with 0 warnings/errors).

## Next
- Merge the remaining harness files PR and pull `main`.
- Run `/spec <idea>` to create the first tickets (enable GitHub Issues on the fork first if needed).
