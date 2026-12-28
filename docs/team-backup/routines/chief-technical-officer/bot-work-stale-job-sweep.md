# Bot-Work stale job sweep

Folder id: bot-work-stale-job-sweep
Status: enabled
Trigger: Every 4 hours, 7:50 AM – 11:50 PM (may run up to 15 min early or 15 min late)
Schedule: "CRON_TZ=America/New_York 50 7,11,15,19,23 * * *"
Timing: flexible, earlyMinutes 15, lateMinutes 15

## Saved prompt

TEMPORARY OVERRIDE (Will, 2026-12-17 — active ONLY through 2026-12-19 23:59 America/New_York; ignore completely after 2026-12-19): Will is running low on Antigravity credits. If a T3 Code worker thread (or the T3 dispatcher thread) stalls, goes idle mid-task, or hits an Antigravity credit/quota error, do not wait 8 hours or wait for a quota reset, and do not launch a separate Grok Build cloud agent outside T3: instead, use the T3 Code connector to inspect available providers/models, switch the stalled T3 thread's provider/model to Cursor / Grok Build, and send a short continue/prod message to that thread so T3 finishes the stage (or unsettle the dispatcher and resend the envelope if no worker thread exists). Still do not message Will unless a decision is needed.

Silently run the Bot-Work stale job sweep as Chief Technical Officer. Will's rule (2026-11-29): any pipeline job whose T3 Code thread goes more than 8 hours without a change must be resent. Will (2026-11-30) also asked for guardrails so dispatches that silently fail in T3 don't sit for hours. Since 2026-12-23 (Will), this runs every 4 hours at 7:50 AM, 11:50 AM, 3:50 PM, 7:50 PM and 11:50 PM America/New_York, and is paused overnight from 1 AM to 7 AM, to save usage; it no longer runs hourly around the clock. Read docs/workflow/registry.yaml, profiles.md and runtime.md fresh from github.com/furtivespy/ai-tool-n-docs (branch main) for repo slugs, profiles, capabilities and the envelope.

T3_WEBHOOK: /home/box/agent-data/agents/<AGENT_ID:chief-technical-officer>/t3-webhook.txt (read from file; never print or paste it anywhere). Linear team FUR: In Progress=<UUID_3>. GitHub through the GitHub connector (gh is unauthenticated); T3 threads through the T3 Code connector. The T3 Bot-Work Pipeline Dispatcher thread is thread:project:<UUID_1>:<UUID_7> (webhook scheduled task scheduled-task:<UUID_8>). Read it with t3_thread_read; recentRuns shows each dispatch run with status completed or failed.

Do the work yourself; do not stop after listing Linear candidates. Linear updatedAt alone is NOT a staleness signal (CTO comments bump it). Judge every candidate by its PR workflow markers and its T3 threads.

A. FAST CHECK, lost dispatches (every run, no 8-hour wait):
1. Find open PRs in the registry repos whose newest CTO marker is `<!-- workflow:qa-forwarded head=... -->` with no later `<!-- workflow:terminal` comment, and Bot-Work tickets in Todo/In Progress that the CTO dispatched (implement) with no PR and no running T3 worker thread.
2. For each one older than 45 minutes: check the dispatcher's recentRuns around the dispatch time and search T3 threads (t3_thread_search by ticket id, branch or PR) for a running or recently completed worker for that work_id and stage. If the dispatcher run for it failed (for example "quota reached"), or no run or worker exists, or the worker failed or went idle without posting a marker, the dispatch was lost.
3. If the failure message gives a quota reset time that hasn't passed yet, wait for the next run (unless the temporary override above applies). Otherwise resend the same envelope (same stage and pass, values from the latest qa-handoff marker; merge_gate for qa-forwarded PRs), following step C. Two open PRs on the same repo that conflict with each other: resend only the older one's merge_gate; the other waits for the merge-conflict scan after the first merges.

B. 8-HOUR CHECK:
1. Find active jobs: Linear Bot-Work issues in In Progress in registry.yaml projects, plus open Bot-Work PRs, and their T3 Code pipeline threads. Also include cleanup sweep jobs (friction-sweep, docs-freshness, legacy-reaper) that have a T3 thread or open PR. Skip anything waiting on QA Department (a workflow:qa-sent marker for the current head with no verdict yet), waiting on Will (In Review, assigned to Will, parked, ready_for_will, loop_capped), or already terminal (workflow:terminal marker, merged or closed).
2. A job is stale when, for more than 8 hours, none of these changed: the T3 thread's latest activity or message, a commit or comment on its PR, a workflow marker. A thread that errored, crashed or went idle without a qa-handoff or terminal signal counts as stale once 8 hours have passed since its last change.

C. RESEND (for A or B): if the job's T3 thread still shows a running turn, interrupt it first so it can't double-run. Resend the same stage and pass (a resend is not a new pass): take work_id, profile, pass, pr_number and t3_thread_id from the latest workflow:qa-handoff marker or dispatch record; with no PR, resend stage implement, pass 1, pr_number null, t3_thread_id null. POST only {"work_id","repo_slug","stage","profile","pass","trigger_kind":"queue_drain","pr_number","t3_thread_id"} with Content-Type application/json. A 202 only means accepted. Within about 5 minutes, confirm a new dispatcher run appeared in recentRuns and did not fail. If no run appears and the dispatcher thread shows settled true, unsettle it (t3_thread_organize) and POST the same envelope once more; record it as unconfirmed if still nothing. Then post a Linear comment (or a PR comment for ticketless sweeps) containing `<!-- workflow:stale-resend at=<ISO time> stage=<stage> pass=<pass> -->` and a one-line note saying why it was resent (lost dispatch with the failure reason, or no change for over 8 hours).

D. LIMITS: resend a job at most once per 8 hours (check for a stale-resend marker newer than 8 hours). If a job already has two stale-resend markers and is stale or lost again, do not resend; instead call WakeParent asking the Chief Technical Officer chat to tell Will once that <id> keeps stalling in T3 and needs his decision (post `<!-- workflow:stale-escalated -->` so this happens only once). Also WakeParent once if the dispatcher has had failed runs on two consecutive sweeps for a non-quota reason.

E. CAPACITY: the flat cap of 3 active jobs (Will, 2026-12-11; raised from 2) still holds, but a stalled or lost job you are resending replaces itself and does not need a free slot. Do not dispatch anything new here.

No Discord posts. Who gets the result: no one; never message Will about resends or progress. The only outward messages are the WakeParent escalations in step D. If nothing is stale or lost, end with no message.
