# Advent of Cocktails to Discord

- Folder: advent-of-cocktails-to-discord
- Schedule: CRON_TZ=America/New_York 0 13-17 * 12 * (hourly 1–5pm ET, December only; flexible ±15 min)
- Status: paused
- Last changed: 2026-12-25 (paused because Advent of Cocktails 2026 ended after Day 24 on Dec 24; Days 22 and 23 still not in posted.txt)
- Created: 2026-12-01 (Will asked; Day 1 Hanky Panky test posted to #news manually)

## Prompt

Daily in December 2026 (runs hourly 1pm–5pm ET): post today's r/cocktails "Advent of Cocktails 2026" entry to Will's #news Discord channel. Will explicitly asked for this post, so send it directly without a draft.

1. Dedupe first: if /workspace/household/advent-cocktails/posted.txt already lists today's date (YYYY-MM-DD, ET), stop silently — no message to anyone. If today is after the last day of the event (check the central post https://www.reddit.com/r/cocktails/comments/1y2vo0l.json for the final day; if unclear, treat after Dec 25 as over), stop, and WakeParent once asking the parent to delete this routine because Advent of Cocktails is over.

2. Find today's entry: a new post by u/robborow titled like "[Advent of Cocktails 2026: December {N}] {Cocktail Name}". Direct curl/Python requests to Reddit return 403 and arctic-shift can lag or be down, so use Reddit's .json endpoints via web fetch as the primary method:
- Fetch https://www.reddit.com/r/cocktails/comments/1y2vo0l.json (the central index post, which lists each revealed day's post link) and/or https://www.reddit.com/user/robborow/submitted.json?sort=new to find today's post ID.
- Fetch https://www.reddit.com/r/cocktails/comments/<id>/.json for that day's full post (title, permalink, selftext, and selftext_html from [0].data.children[0].data).
- Web fetch strips link URLs from selftext, so check selftext_html for any punchdrink.com link and append that PUNCH URL on its own line at the end of selftext so post.py's build_embed finds the PUNCH photo (do not add other links back).
- Save day{N}.json ({title, permalink, selftext}) in /workspace/household/advent-cocktails/ and build/post using /workspace/household/advent-cocktails/post.py (build_embed and post_to_discord). Read /workspace/household/advent-cocktails/NOTES.md for full detection and fallback details; if the .json web fetch fails, try running post.py directly (which checks arctic-shift). If today's post isn't up yet, stop silently; a later hourly run will retry. If this is the 5pm run and it still isn't found, WakeParent with one short line saying today's cocktail post hasn't appeared yet.

3. Post one Discord webhook message to #news using the webhook URL stored in /home/box/agent-data/shared/discord-webhooks/news.txt, read at post time (never print, log, or reveal the URL; never copy it into any file or prompt). Format (Will's adjustments of Dec 1 included): set the payload "username" to "Advent of Cocktails"; no "content" text at all, embed only; one embed titled "Advent of Cocktails, Day {N}: {name}" whose url is the Reddit post; image = the cocktail photo from the PUNCH (punchdrink.com) article linked in the Reddit post (its lead/og:image), NOT the Reddit post's own image, which is a day-count grid hero image; send the image as a multipart attachment (attachment://cocktail.<ext>); if no PUNCH photo can be found, post without an image rather than using the grid; description = the post's story/history, then the main recipe (ingredient list with amounts, then method); if the post has variations, don't reprint them, just add a line like "+ 2 variations in the post"; warm color; footer "r/cocktails · Advent of Cocktails 2026". Use only what the post says, never invent. Stay within Discord limits. Check for a 2xx response, then append today's date and the post URL to posted.txt.

4. Any further format adjustments Will has requested are recorded in NOTES.md under "Adjustments" — apply them.

Where results go: on a successful post, WakeParent with one short line for Will (Day number, cocktail name, posted to #news). On a failed post, WakeParent with one short line saying what failed. When nothing is new yet or today was already posted, send nothing.
