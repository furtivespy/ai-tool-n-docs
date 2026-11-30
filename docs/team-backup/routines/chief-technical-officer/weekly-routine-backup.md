# Weekly routine backup

Folder id: weekly-routine-backup
Status: enabled
Trigger: Every Sunday around 7:45 PM America/New_York (may run up to 15 min early or 10 min late)
Schedule: "CRON_TZ=America/New_York 45 19 * * 0"
Timing: flexible, earlyMinutes 15, lateMinutes 10 (firesAt "CRON_TZ=America/New_York 35 19 * * 0")

## Saved prompt

Weekly team backup (Will approved 2026-10-21, requested by Chief of Staff; reworked 2026-11-23 because a routine run can only read the routine that started it). Follow /home/box/team-backup-staging/README.md. Must be done by 8 PM ET; Chief of Staff collects the folder at 9:32 PM ET.

Do not try to read the other routines from this run; that read is blocked here. Instead, immediately call WakeParent with this request for the Chief Technical Officer's main chat:

"Weekly routine backup: for every routine you currently have (see the automation status list), read it with the routine get action and write /home/box/team-backup-staging/routines/chief-technical-officer/<routine-id>.md containing, copied verbatim from that get result: a '# <routine name>' heading, then lines for Folder id, Status (enabled or paused), Trigger (the readable description), Schedule or Trigger JSON, and Timing when present, then a '## Saved prompt' section with the full saved prompt text. Overwrite existing files and delete any .md file in that folder whose routine no longer exists. Never write secret values (webhook URLs, tokens, keys); prompts that only say where a secret lives are fine. Do it silently: no message to Will or Chief of Staff unless a read or write fails, and then tell Will in the Grok Bot chat once, naming which routines weren't backed up."

If WakeParent itself fails, tell Will in this Grok Bot chat once that the weekly routine backup couldn't hand off and needs a manual run before 9:32 PM ET.

Who gets the result: no one. Do not message Will or Chief of Staff unless the handoff or the write fails; then tell Will in this Grok Bot chat once.
