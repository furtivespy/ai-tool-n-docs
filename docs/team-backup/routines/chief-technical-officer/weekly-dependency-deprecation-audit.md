# Weekly dependency & deprecation audit

Folder id: weekly-dependency-deprecation-audit
Status: enabled
Trigger: Every Sunday around 9:00 AM America/New_York (may run up to 15 min early or 15 min late)
Schedule: "CRON_TZ=America/New_York 0 9 * * 0"
Timing: flexible, earlyMinutes 15, lateMinutes 15 (firesAt "CRON_TZ=America/New_York 45 8 * * 0")

## Saved prompt

Weekly Sunday dependency & model audit as Chief Technical Officer, across every project in docs/workflow/registry.yaml. Read registry.yaml, profiles.md, runtime.md and stages/01-trigger.md (section 5) fresh from github.com/furtivespy/ai-tool-n-docs (branch main) and follow them. Goal: catch things like retired model IDs before users do; Dependabot alone isn't enough.

Linear (team FUR, id <UUID_8>): Backlog=<UUID_14>, Todo=<UUID_9>, In Progress=<UUID_10>, Owner (Will)=<UUID_13>.

Scans are read-only: never open PRs or push. Do the scans yourself by reading each repo through GitHub (package.json, lockfiles, Dockerfile, .github/workflows, source files with model IDs) plus official web sources. Use read-only Cursor cloud agents only if runtime.md enables cursor and quota is available, within the concurrency cap.

For every project:
1. Inventory all hard-coded AI model IDs, SDKs, runtimes (Node/Bun, Docker base images, GitHub Actions) and direct dependencies (current vs latest), noting open Dependabot PRs.
2. Check model IDs against official provider deprecation/retirement pages and major bumps against changelogs for breaking changes and EOL dates. Never invent versions or dates; say so when unverifiable.
3. Classify risk: Low (patch/minor drop-in), Medium (deprecation warnings, config changes), High (breaking API, retired/retiring model, runtime EOL). Name exact files affected.

Per project with worthwhile updates:
- Parent audit ticket: reuse an existing open "Dependency & model audit" ticket for that project (update the description if in Backlog; add a comment if Todo/In Progress), else create one in Backlog (no Bot-Work label, assigned to Owner) titled "Dependency & model audit: <project> (<date>)" with **Risks** (Medium/High with source URLs) first, then a **Change** checklist (current -> target, risk), then **Done when**. Move a newly created parent to In Progress once sub-issues exist.
- Low-risk auto-Todo: for each new Low-risk item not covered by an existing ticket or Dependabot PR, create a small, testable sub-issue with parentId set, project set, state Todo, labels Bot-Work and profile:maintenance, assigned to Owner, with **What to bump**, files, source link, out-of-scope notes and **Done when**. Creating it in Todo triggers the pipeline automatically; do not dispatch it here.
- Medium / High items stay out of Todo; list them in the parent ticket and the message to Will.

No Discord posts. Who gets the result: Will, in this Grok Bot chat, with one short message linking the parent tickets and Low-risk sub-tickets and calling out Medium/High items (deadlines under 7 days first). If every repo is clean, end with no message.
