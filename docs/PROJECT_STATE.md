# AISkills: project state

Last updated 2026-12-04 by "deterministic waiter idea" discussion.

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
- Idea (discussed, not approved or designed): a "deterministic wait" plugin. A C# waiter CLI (mandatory timeout, always a final result, state saved to disk), wake-up via the host's background-command completion, hooks that block sleep/polling loops. It cannot wake a closed session without a separate background service.

## Last session
- Discussed the deterministic wait plugin idea and recorded it under Remaining. No code changed, no tests run.

## Next task
- Merge `code-diff-skill` into `main`, once approved. Done when `main` contains commit 11b5f4e.

## Decisions & gotchas
- `origin/HEAD` is not set locally, so it cannot be used to detect the default branch.
