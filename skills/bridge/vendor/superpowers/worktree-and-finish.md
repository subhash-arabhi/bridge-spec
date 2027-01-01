# Worktree and Finish

## Start: isolated workspace

1. **Detect existing isolation.** Compare `git rev-parse --git-dir` and `git rev-parse --git-common-dir` (resolved to absolute paths). Different, and `git rev-parse --show-superproject-working-tree` prints nothing: you are already in a worktree. Skip to step 4.
2. **Ask consent** unless the human already stated a preference. Declined: work in place on a feature branch (never main/master without consent); skip to step 4.
3. **Create.** Prefer a native worktree tool if available. Otherwise use git:
   - Directory: the human's declared preference; else existing `.worktrees/`; else existing `worktrees/`; else `.worktrees/`.
   - Project-local dir must be ignored (`git check-ignore -q .worktrees`); else add to `.gitignore` and commit first.
   - `git worktree add .worktrees/<id> -b <id>` and work there. A plan touching several repos gets a matching worktree in each, same branch name. Permission denied: tell the human and work in place.
4. **Setup:** install dependencies (`npm install`, `cargo build`, `pip install -r requirements.txt`; `poetry install` only with poetry.lock or `[tool.poetry]`).
5. **Baseline:** run the full test suite. Failing: report the failures and ask whether to proceed. Passing: report path, branch, and test count.

## Finish

In T2 this runs AFTER `openspec archive <id> -y`, so the archive commit lands on the branch.

1. **Verify:** run the full suite on the tree you will integrate. Failing: report and stop.
2. **Detect:** worktree path (`git rev-parse --show-toplevel`), and named branch or detached HEAD.
3. **Base branch:** the branch this forked from; if unsure, ask.
4. **Present exactly these options** and wait:
   1. Merge back to `<base>` locally
   2. Push and create a pull request
   3. Keep the branch as-is

   Detached HEAD: offer only push-as-new-branch-and-PR, or keep.
5. **Execute:**
   - **Merge:** in the main checkout: `git checkout <base>`, `git pull`, `git merge <branch>`, test the result. Failing: stop. Passing: clean up, then `git branch -d <branch>`.
   - **PR:** `git push -u origin <branch>`, create the PR with the forge CLI, report the URL. Keep the worktree.
   - **Keep:** report branch name and worktree path.
6. **Discard** only if explicitly asked: list branch, commits and worktree path, require the human to type `discard`, then clean up and `git branch -D <branch>`.

## Cleanup (merge or confirmed discard only)

Never-committed files exist nowhere else. Never delete them yourself by any route (`rm`, `git clean`, `git stash`, `git restore`, `worktree remove --force`); "clean up" does not cover them.

Before removing a worktree run `git -C <path> status --porcelain -uall` and `find <path>/.bridge <path>/.superpowers -mindepth 1 -maxdepth 1 -type d 2>/dev/null` (ignored scratch vanishes on removal). If either prints anything, stop: leave worktree, files and branch as they are, finish the rest, and ask: a) commit them, then remove; b) move to the main root, then remove; c) delete permanently; d) leave the worktree. No answer means d. Never choose c for them; never `git add -f` scratch.

Otherwise, from the main checkout remove only worktrees under `.worktrees/`, `worktrees/` or the declared directory: `git worktree remove <path>`, `git worktree prune`. Others belong to the host. Copy any deferred minors from the executor's final message into the PR under "Deferred items".

## Red flags

- Skipping the worktree check, the baseline or the pre-merge test run
- An un-ignored worktree directory
- Merging or discarding without the human choosing
- Force-push or `--force` removal without explicit request
