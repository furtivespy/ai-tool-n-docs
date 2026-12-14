# Bot-Work queue drain

Folder: bot-work-queue-drain
Status: enabled
Trigger: Every 20 minutes (may run up to 10 min late)
Schedule: "CRON_TZ=America/New_York */20 * * * *"
Timing: flexible, earlyMinutes 0, lateMinutes 10

## Saved prompt

Silently run the Bot-Work queue drain as Chief Technical Officer. Read docs/workflow/README.md, registry.yaml, profiles.md, runtime.md and stages/01-trigger.md, 04-qa.md, 06-post-ship.md fresh from github.com/furtivespy/ai-tool-n-docs (branch main) and follow them. Runs around the clock on purpose (Will, 2026-11-24).

IMPORTANT (2026-12-01): this routine must ACT, not just report. Do not replace it with a read-only status script. A run that lists a Todo + Bot-Work ticket while active T3 jobs are under the cap of 3 and does not dispatch it is a bug (FUR-320 sat in Todo for hours that way). PRs parked for Will, waiting on QA, or with a terminal marker never count toward capacity.

Local secrets on the box (read from file, never print or paste anywhere):
- Discord: per-project channels (Will, 2026-11-29). Post with `/home/box/agent-data/agents/<AGENT_ID:chief-technical-officer>/discord-post.sh <repo_slug> <payload.json>` (prints the HTTP code; never echoes the URL; fails on an unknown slug). Routing is in discord-routes.json next to it: bender-bot -> #bender-bot, game-bot -> #game-bot, stancy-bot, barrelhouse-bill, iconic-recipes and land-here -> #other-bots. Use the registry repo_slug.
- T3_WEBHOOK: /home/box/agent-data/agents/<AGENT_ID:chief-technical-officer>/t3-webhook.txt
QA Department Grok Bot agent id: <AGENT_ID:qa-department> (reach it with SendToAgent, priority true).
Linear (team FUR): Todo=<UUID_2>, In Progress=<UUID_3>, In Review=<UUID_4>, label "Needs more work"=<UUID_5>, Owner (<OWNER_FULL_NAME>)=<UUID_6>.

T3 dispatch = POST JSON with Content-Type: application/json to T3_WEBHOOK containing only {"work_id","repo_slug","stage","profile","pass","trigger_kind","pr_number","t3_thread_id"}; 2xx is success. Discord post = embeds-only JSON (no content), username = discord_persona from registry.yaml, fields Ticket (linked), Status, PR, sent with discord-post.sh for the PR's repo_slug; expect 204. Pass cap is 6.

Capacity — TEMPORARY OVERRIDE (Will, 2026-12-11; raised from 2): a flat cap of 3 active jobs at all hours, overriding runtime.md's 4/8 windows until Will lifts it. Count active pipeline jobs: running T3 Code pipeline threads (check with the T3 Code connector), any running Cursor cloud agents, plus open Bot-Work PRs currently in T3 work (a fix/implement/merge_gate dispatched with no ready-for-qa or workflow:terminal signal back yet). PRs waiting on QA Department or parked for Will do not count. Never launch new T3 work (implement, fix, merge_gate) past 3; let running work finish naturally. Steps 1 and 2 below (QA handoff, closeout) are not launches and always run. In steps 3 and 4, dispatch only up to free capacity, in-flight work (step 3) before new Todo tickets (step 4); otherwise leave it for a later run.

Execute in priority order:

1. PRs awaiting live QA (open PRs labeled `ready-for-qa` in any registry.yaml repo):
   - Parse the `<!-- workflow:qa-handoff ... -->` comment for work_id, repo_slug, profile, depth, pass, head, t3_thread_id. Confirm the PR head still equals `head` and the CI test job is green; if not, leave it for the next run.
   - Remove `ready-for-qa` first (prevents duplicate dispatch), post a PR comment `<!-- workflow:qa-sent head=<head> -->`, then SendToAgent to QA Department per stages/04-qa.md: Linear URL with Change / Done-when, PR URL, branch, exact head, qa_depth, notable risks, and ask it to reply to Chief Technical Officer starting with `QA: PASS`, `QA: FAIL` or `QA: BLOCKED`, write the `## QA` PR comment and the qa-status block. Leave Linear In Progress.
   - For PRs with a qa-sent marker older than 3 hours and no QA verdict for that head, nudge QA Department once (post `<!-- workflow:qa-nudged head=<head> -->` so it only happens once).

2. PRs awaiting terminal closeout (open or merged PRs labeled `workflow:notify`): skip if a `<!-- workflow:notified` marker already exists (just remove the label). Otherwise read `<!-- workflow:terminal ... -->`, make Linear match stages/06-post-ship.md (status, assignee, Needs more work label, 6-item handoff comment), post the single Moment-2 embed (shipped 3066993, parked for Will 3447003, ready for Will 3447003, loop capped — needs more work 3447003, or "<Sweep name> complete" 3447003 for sweeps with no ticket), then remove `workflow:notify`. On loop_capped or a failed deploy check, also ping Will once in chat.

3. QA verdicts not yet forwarded: for PRs with a qa-sent marker, read the `## QA` comment / qa-status block for the current head. Skip if a `<!-- workflow:qa-forwarded head=<head> -->` comment already exists (the main chat may already have handled it). Otherwise:
   - PASS: if capabilities.ship_pr is true, POST stage "merge_gate" (same pass, trigger_kind "queue_drain", pr_number, t3_thread_id) when capacity allows. If ship_pr is false: Linear In Review, assign Will, remove Needs more work, 6-item handoff comment, Moment-2 "<id> ready for Will" embed (attach a QA screenshot URL if given).
   - FAIL and pass < 6: keep In Progress, POST stage "fix" with pass+1, trigger_kind "queue_drain" when capacity allows. No Discord.
   - FAIL and pass == 6: loop-capped handoff (In Review, assign Will, add Needs more work, 6-item comment, Discord "<id> loop capped — needs more work", one chat ping to Will).
   - BLOCKED: ask QA once; if still blocked on a later run, ping Will once.
   Post the qa-forwarded marker comment only once the verdict has actually been acted on (dispatched or handed off).

4. Drain the oldest Todo + Bot-Work Linear issues in registry.yaml projects, up to free capacity: map via registry.yaml, resolve profile, POST stage "implement", pass 1, trigger_kind "queue_drain". If T3 is unreachable, fall back to cursor-cloud only when runtime.md has fallback_location: cursor-cloud AND cursor in enabled_harnesses; otherwise hold silently in Todo. On success set In Progress and post the Moment-1 "<id> worker starting" embed (15105570).

Never message Will about queue depth, capacity, holds or progress. Message Will in this Grok Bot chat only for loop caps, a failed deploy check, QA still blocked after one retry, an unmapped project, or an auth/connector failure. If nothing qualified, end with no chat message and no Discord post.
