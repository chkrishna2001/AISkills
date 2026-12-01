# AISkills: project state

Last updated 2026-12-01 by "branch and worktree rule" session.

## Purpose & shape
- Repo of reusable AI agent skills. Remote: https://github.com/chkrishna2001/AISkills
- Default branch: `main`.
- Python, stdlib only per the installer's header. Install with `python code-diff/install.py` (options in its docstring).

## Done
- `code-diff` skill: requirement-traced code review (`WORKFLOW.md`, `SKILL.md`, engine `scripts/cdiff.py`, reviewer prompt, multi-agent installer).

## In progress
- Branch `code-diff-skill` (pushed) holds work that is ahead of `main` and not merged.

## Remaining
- Decide whether to merge `code-diff-skill` into `main`.

## Last session
- Added a "Branches and worktrees" rule to the global `~/.claude/CLAUDE.md` (outside this repo) and created this doc. No code changed, no tests run.

## Next task
- Merge `code-diff-skill` into `main`, once approved. Done when `main` contains commit 11b5f4e.

## Decisions & gotchas
- `origin/HEAD` is not set locally, so it cannot be used to detect the default branch.
