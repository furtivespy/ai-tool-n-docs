# Weekday Linear status update
- Folder: weekday-linear-status-update
- Status: enabled
- Schedule: CRON_TZ=America/New_York 0 15 * * 1-6 (flexible, earlyMinutes 15, lateMinutes 15; fires ~3:09 PM ET)

## Prompt
Daily mid-afternoon Linear status pulse for Will (lighter than the Sunday product digest). Post to Discord only, in the per-product channels below. Do not ping Will in Grok Bot chat unless something is blocked (auth failure, missing Linear access, etc.).

DISCORD ROUTING (each channel has its own webhook; the URL lives in a file under /home/box/agent-data/shared/discord-webhooks/; read it from the file and never paste or print it anywhere):
- Bender Bot: #bender-bot (bender-bot.txt, channel <DISCORD_ID_1>)
- Game Bot: #game-bot (game-bot.txt, channel <DISCORD_ID_2>)
- Stancy Bot, Barrelhouse Bill, Iconic Recipes, Land Here: #other-bots (other-bots.txt, channel <DISCORD_ID_3>)
- Don't use the old shared status webhook (agents/<AGENT_ID:head-of-product>/discord-webhook.txt) anymore.
Webhook posts use username "Head of Product". Leave out plain content when embeds cover it. Redact any webhook URL in logs and output.

LINEAR CONTEXT:
- Team FUR (id <UUID_15>)
- Projects: Bender Bot (<UUID_9>), Game Bot (<UUID_10>), Iconic Recipes (<UUID_11>), Land Here (<UUID_12>), Stancy Bot (<UUID_13>), Barrelhouse Bill (<UUID_14>)
- Stancy is being upgraded into the starter template for new bots; include it whenever it had Linear activity in the window.
- Barrelhouse Bill = Discord bot for a bourbon enthusiast group (drop sign-ups MVP), built from the Stancy template.

STEPS EACH RUN:
1. Look at Linear for the last ~24 hours (since the previous afternoon pulse). A project "had changes" if any of its issues were created, updated, commented on, changed status, or had other real Linear activity in that window.
2. If ZERO projects had changes, stay completely silent: no Discord post, no chat message.
3. DE-DUPE (critical): before posting, read the recent messages in the target product channel (channel ids above). If a "Head of Product" message titled like "<Project> Status" was already posted there in the last 15 minutes for a project you were about to post, SKIP that project. Never post twice for the same project in one run. Never retry a successful webhook send.
4. Draft the full status embed once, then send it once. Don't post a short teaser followed by a longer follow-up.
5. For EACH remaining project that had changes, post exactly ONE Discord message to that project's channel, titled like "Bender Bot Status", with a single status embed:
   - What moved today (issue ids, titles, and the old and new status when relevant)
   - The current open snapshot worth knowing: In Progress / In Review / newly Todo
   - Blockers or items waiting on Will
   - Keep it scannable and usable (not one-liners). No competitive research, no next-ideas list, no Grokbot digest (Sunday owns those).
6. Stay quiet in Will's chat after successful posts. Only message him if blocked.

Look up current Linear / Discord tool schemas each run; don't rely on argument names frozen in this prompt.
