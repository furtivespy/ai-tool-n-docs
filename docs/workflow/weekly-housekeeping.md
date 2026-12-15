# Weekly Housekeeping (`t3-local`)

Repo-agnostic maintenance that runs locally on `t3-local` every **Sunday at 06:00** (every 7 days) via a T3 Code scheduled task — separate from CTO's per-repo PR sweeps in [stages/01-trigger.md](stages/01-trigger.md).

Add new cross-repo or workstation-level cleanup items here; the scheduled task reads this file fresh on every run.

## Rules

- **No PRs, no code edits, no force-deletes.** Never remove anything with uncommitted changes, unpushed commits, or an active/unsettled T3 thread.
- **Safety grace period:** Only clean up items whose associated PR/branch has been merged or closed for at least **7 days** (or clearly orphaned stale worktrees with no active thread and no unmerged work).
- **Idempotent & quiet:** Report a concise summary (removed, skipped with reason, and any auth/scope errors) at the end of the run. Settle the thread via `t3_thread_organize(action: "settle")` when everything succeeds cleanly; leave unsettled if a permission/auth blocker needs owner attention.

---

## Task 1: Clean Up Old Git Worktrees

1. **Build the active-thread allowlist:**
   - Call `t3_thread_list(allProjects: true)` (paginating if needed) and collect every `worktreePath` attached to any thread that is **running, unsettled (`settled: false`), or snoozed**, plus the bound thread of any enabled scheduled task (e.g., `Bot-Work Pipeline Dispatcher`).
   - Normalize paths before comparing. Never touch any worktree in this allowlist.

2. **Scan repos:**
   - Resolve the projects root from `T3_PROJECTS_ROOT` (from [runtime.md](runtime.md); fallback to the parent directory of this repo).
   - Inspect every repo listed in [registry.yaml](registry.yaml) (`local_dir`) plus `ai-tool-n-docs`.
   - For each repo, run `git worktree list --porcelain` and `git worktree prune`.

3. **Evaluate each non-main worktree:**
   Skip the main checkout and any path in the active-thread allowlist. Remove a linked worktree **only** when **all** of these hold:
   - Working tree is clean (`git -C <path> status --porcelain` is empty).
   - No unpushed commits (`git -C <path> log @{u}..HEAD` is empty, or its branch is already an ancestor of `origin/<default_branch>`).
   - Either:
     - Its branch is merged into `origin/<default_branch>` (`git merge-base --is-ancestor <head> origin/<default_branch>`), **or**
     - Its GitHub PR (`gh pr list --repo <github_repo> --head <branch> --state all --json state,closedAt,mergedAt`) is `MERGED` or `CLOSED` and was closed/merged at least **7 days** ago.
   - If the branch has no PR and is not merged, skip it and note it in the summary.

4. **Remove & prune:**
   - Run `git worktree remove <path>` (never `--force`).
   - After removing eligible worktrees for a repo, run `git worktree prune` and delete the now-unused local branch if it was merged (`git branch -d <branch>`, never `-D`).

---

## Task 2: Delete PR-Only Screenshots on `uploads.sh`

Remove `uploads.sh` objects attached **only** to merged or closed pull requests so storage stays lean without touching issue attachments, galleries/standalone links, or open PRs.

1. **Discover PR attachments:**
   - Use the `uploads` MCP `find_files` tool with `filters: { "gh.kind": "pull" }` (follow `cursor` until all pages are read).
   - Do **not** touch `gh.kind=issue`, standalone `screenshots/...` / `f/...` keys, or any object without `gh.kind=pull`.
   - Also check `find_files` with `filters: { "gh.status": "staged" }` for orphaned staged branch uploads whose branch no longer exists on the remote and whose PR (if any) is `MERGED` or `CLOSED` for at least 7 days.

2. **Verify PR state on GitHub:**
   - Group matching objects by `(gh.repo, gh.number)` (skip any object missing `gh.repo` or `gh.number`).
   - For each `(repo, number)`, check `gh pr view <number> --repo <repo> --json state,mergedAt,closedAt`.
   - **Skip** any PR whose state is `OPEN`.
   - Eligible for deletion **only** when state is `MERGED` or `CLOSED` **and** `mergedAt` / `closedAt` is at least **7 days** old.

3. **Delete eligible objects:**
   - Call `uploads` MCP `delete` on each eligible key.
   - If `delete` returns `403` / `insufficient_scope` (e.g., an object uploaded by a different token/bot when the local token lacks `files:delete`), stop retrying that token's objects, note the missing `files:delete` scope in the summary, and leave the thread unsettled so the owner can update the token.
   - After deleting one or more objects, call `uploads` MCP `reconcile` (if supported) or report updated `usage`.
