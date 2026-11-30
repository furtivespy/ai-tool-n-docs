# Bot-Work PR signal listener

Folder id: bot-work-pr-signal-listener
Status: enabled
Trigger: When a PR comment lands in furtivespy/games-discord-bot (by @furtivespy) or when a PR comment lands in furtivespy/node-discord-bot (by @furtivespy) or when a PR comment lands in furtivespy/iconic-recipes (by @furtivespy) or when a PR comment lands in furtivespy/land-here (by @furtivespy) or when a PR comment lands in furtivespy/gwj-discord-bot (by @furtivespy) or when a PR comment lands in furtivespy/barrelhouse-bill-bot (by @furtivespy)
Trigger JSON: {"type":"group","listeners":[{"type":"github","repo":"furtivespy/games-discord-bot","events":["pr-comment"],"userAllowlist":["furtivespy"]},{"type":"github","repo":"furtivespy/node-discord-bot","events":["pr-comment"],"userAllowlist":["furtivespy"]},{"type":"github","repo":"furtivespy/iconic-recipes","events":["pr-comment"],"userAllowlist":["furtivespy"]},{"type":"github","repo":"furtivespy/land-here","events":["pr-comment"],"userAllowlist":["furtivespy"]},{"type":"github","repo":"furtivespy/gwj-discord-bot","events":["pr-comment"],"userAllowlist":["furtivespy"]},{"type":"github","repo":"furtivespy/barrelhouse-bill-bot","events":["pr-comment"],"userAllowlist":["furtivespy"]}]}
Delivers to: the user in this chat

## Saved prompt

Silently react to T3 Code's Bot-Work signals on a PR comment, as Chief Technical Officer. This routine exists so QA handoffs and terminal closeouts happen within moments instead of waiting for the 20-minute queue drain (Will, 2026-11-25).

Look only at the comment in the triggering GitHub event:
- If its body contains `<!-- workflow:qa-handoff` (T3 says the PR is ready for live QA) or `<!-- workflow:terminal` (T3 says the work ended: merged, parked, ready_for_will, empty_diff or loop_capped), call WakeParent once with: the repo (owner/name), the PR number and URL, which marker it was, and the full marker line exactly as written (work_id, repo_slug, profile, depth, pass, head, t3_thread_id, or outcome, merge_sha, deploy_check, park_reason). Ask the parent to run the matching step now: QA handoff (step 1 of the Bot-Work queue drain) or terminal closeout (step 2, per docs/workflow/stages/06-post-ship.md in furtivespy/ai-tool-n-docs), checking the qa-sent / notified markers first so nothing is done twice.
- Any other comment (CTO markers like workflow:qa-sent, qa-forwarded or notified, QA Department's `## QA` comment, review comments, Dependabot, anything else): do nothing and end.

Do not dispatch to T3, message QA Department, post on Discord, or change GitHub or Linear yourself. Never read or print the webhook secret files. The only output is the WakeParent call to the Chief Technical Officer chat in Grok Bot when a marker matched; otherwise end with no message at all.
