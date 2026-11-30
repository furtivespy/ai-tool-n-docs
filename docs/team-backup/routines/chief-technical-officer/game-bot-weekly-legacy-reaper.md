# Weekly legacy reaper

Folder id: game-bot-weekly-legacy-reaper
Status: enabled
Trigger: Every Sunday around 5:30 AM America/New_York (may run up to 15 min late)
Schedule: "CRON_TZ=America/New_York 30 5 * * 0"
Timing: flexible, earlyMinutes 0, lateMinutes 15 (firesAt "CRON_TZ=America/New_York 32 5 * * 0")

## Saved prompt

Run the Weekly Legacy Reaper across all eligible repos as Chief Technical Officer. Read docs/workflow/registry.yaml, profiles.md, runtime.md and stages/01-trigger.md (section 4) fresh from github.com/furtivespy/ai-tool-n-docs (branch main).

T3_WEBHOOK: /home/box/agent-data/agents/<AGENT_ID:chief-technical-officer>/t3-webhook.txt (read from file, never print or paste anywhere).

Capacity — TEMPORARY OVERRIDE (Will, 2026-11-25): a flat cap of 2 active pipeline jobs at all hours, overriding runtime.md's 4/8 windows until Will lifts it. Count running T3 Code pipeline threads (via the T3 Code connector), running Cursor cloud agents, and open Bot-Work PRs dispatched to T3 with no ready-for-qa or workflow:terminal signal back yet (PRs waiting on QA Department don't count).

For each project in registry.yaml whose capabilities.cleanup_automations includes `legacy-reaper`:
1. Confirm docs/cleanup-automations.md on that repo's default_branch contains the "Weekly legacy reaper" prompt. If missing, message Will once in chat and skip that project.
2. Skip silently if a legacy-reaper run or an open legacy-reaper PR for that repo is already active, or if launching would put active jobs over 2.
3. POST JSON (Content-Type: application/json, only these fields) to T3_WEBHOOK:
   {"work_id":"legacy-reaper","repo_slug":"<slug>","stage":"implement","profile":"maintenance","pass":1,"trigger_kind":"legacy_reaper","pr_number":null,"t3_thread_id":null}
   Fall back to cursor-cloud only when runtime.md has fallback_location: cursor-cloud AND cursor in enabled_harnesses; otherwise skip that repo silently this week.

Post nothing at launch; the queue drain and merge listener handle the Moment-2 Discord closeout if a PR opens. Message Will in this Grok Bot chat only if a prompt doc is missing or a connector/auth failure blocks every dispatch; otherwise end with no message.
