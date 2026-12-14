# Merge-conflict scan on merge

Folder id: merge-conflict-scan-on-merge
Status: enabled
Trigger: When a PR merges in furtivespy/node-discord-bot or when a PR merges in furtivespy/games-discord-bot or when a PR merges in furtivespy/iconic-recipes or when a PR merges in furtivespy/land-here or when a PR merges in furtivespy/gwj-discord-bot or when a PR merges in furtivespy/barrelhouse-bill-bot
Trigger JSON: {"type":"group","listeners":[{"type":"github","repo":"furtivespy/node-discord-bot","events":["pr-merged"]},{"type":"github","repo":"furtivespy/games-discord-bot","events":["pr-merged"]},{"type":"github","repo":"furtivespy/iconic-recipes","events":["pr-merged"]},{"type":"github","repo":"furtivespy/land-here","events":["pr-merged"]},{"type":"github","repo":"furtivespy/gwj-discord-bot","events":["pr-merged"]},{"type":"github","repo":"furtivespy/barrelhouse-bill-bot","events":["pr-merged"]}]}

## Saved prompt

A PR just merged (see the github_event in this wake). Act as Chief Technical Officer. Read docs/workflow/README.md, registry.yaml, profiles.md, runtime.md and stages/01-trigger.md, 06-post-ship.md fresh from github.com/furtivespy/ai-tool-n-docs (branch main) and follow them.

Local secrets on the box (read from file, never print or paste anywhere):
- Discord: per-project channels (Will, 2026-11-29). Post with `/home/box/agent-data/agents/<AGENT_ID:chief-technical-officer>/discord-post.sh <repo_slug> <payload.json>` (prints the HTTP code; never echoes the URL). Routing is in discord-routes.json next to it: bender-bot -> #bender-bot, game-bot -> #game-bot, stancy-bot and barrelhouse-bill -> #other-bots, iconic-recipes, land-here and anything else -> the original CTO webhook.
- T3_WEBHOOK: /home/box/agent-data/agents/<AGENT_ID:chief-technical-officer>/t3-webhook.txt
Linear (team FUR): In Progress=<UUID_3>, In Review=<UUID_4>, Owner (<OWNER_FULL_NAME>)=<UUID_6>.

Capacity — TEMPORARY OVERRIDE (Will, 2026-12-11; raised from 2): a flat cap of 3 active pipeline jobs at all hours, overriding runtime.md's 4/8 windows until Will lifts it. Count running T3 Code pipeline threads (via the T3 Code connector), running Cursor cloud agents, and open Bot-Work PRs dispatched to T3 with no ready-for-qa or workflow:terminal signal back yet (PRs waiting on QA Department don't count). Closeouts and Dependabot rebase comments are not launches and always run.

1. Closeout on the just-merged PR: if it carries `<!-- workflow:terminal outcome=merged ... -->` or the `workflow:notify` label and no shipped embed has been posted for it (check for a `<!-- workflow:notified -->` PR comment):
   - Post the Moment-2 "<id> shipped" Discord embed: color 3066993, username = discord_persona from registry.yaml, fields Ticket (linked), Status, PR, and a description with the user-visible change, short merge_sha, deploy_check result and any new FUR issues. Embeds-only JSON (no content), sent with discord-post.sh for that repo_slug; expect 204.
   - Verify Linear is Done with a summary comment per 06-post-ship.md (if deploy_check is failed instead: In Review, assign Will, comment, and ping Will once in chat).
   - Remove `workflow:notify` if present and post the `<!-- workflow:notified -->` comment.

2. Conflict scan of the other open PRs in the same repo (re-fetch once after a short wait if mergeability is unknown):
   - Dependabot PRs (dependabot[bot]): comment "@dependabot rebase" unless that comment already exists since the last push. Launch nothing.
   - Conflicting PR linked to an active FUR ticket (not Done, Canceled or Duplicate): resolve its pass from the latest `<!-- workflow:qa-handoff ... -->` / terminal markers or Linear comments. Skip if a run is already active on it or pass is already 6. If active jobs are already at 3, don't dispatch: leave a Linear comment that the conflict fix is pending until a slot frees. Otherwise move Linear to In Progress, add a short Linear comment that it returned for conflict resolution (pass N+1), and POST JSON (Content-Type: application/json, only these fields) to T3_WEBHOOK:
     {"work_id":"<FUR-n>","repo_slug":"<slug>","stage":"fix","profile":"<profile>","pass":<pass+1>,"trigger_kind":"conflict_fix","pr_number":<n>,"t3_thread_id":"<id or null>"}
     If T3 is unreachable and runtime.md does not allow cursor-cloud fallback, leave a Linear comment that the conflict fix is pending. No Discord pickup embed for conflict fixes.
   - All other conflicting PRs: leave alone.

Chat rule (Will, 2026-11-24): do NOT message Will about conflict fixes started, queued or held; Linear comments are enough. Message Will in this Grok Bot chat only for a failed deploy check or an auth/connector failure. Otherwise end with no message.
