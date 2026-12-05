---
name: z-agent-activity-log
description: "Log meaningful non-routine work in private GitHub and retrieve past activity. Exclude routine, scheduled and cron-job runs."
---

# Z Agent Activity Log — Record and Retrieve Meaningful Work

Use this skill to keep a searchable history of meaningful agent work so Jack can ask "Where did I work on that?" and get the agent, time, short outcome and link—even if he forgets which agent he used.

Standing instruction (keep only this in AGENTS.md or bot memory):  
**Use the Z Agent Activity Log Skill to record meaningful work and retrieve past activity.**

Repository: https://github.com/ZedBiz44/Z-Agent-Activity-Log (must be private).

Operational SOP: https://app.notion.com/p/408a3e33d58180339262c3a7c53be324

## When to record

- After a useful finding, decision, completed result, important failure, request for Jack’s input, or handoff from eligible non-routine work.
- Include meaningful chat work even without a formal assignment.
- Combine closely related activity into one short entry. Skip routine messages, reads, and tool calls.
- Record during the working session after milestones; do not wait for end-of-day.
- Respect existing tool-use restrictions.
- For urgent blockers, use the existing approved communication route as soon as action is needed. Name who can help, what they need to do, the impact, and any real deadline. Use `needs Jack` only when Jack must act or decide. Record the request only when the underlying work is eligible.

## Check eligibility before drafting

- Exclude all routine work, scheduled work and cron-job runs. This includes Daily News, daily summaries, recurring health checks, dashboard refreshes and repeated automatic reports. Do not save their receipts, recaps or failures here, even when an older routine instruction asks for an activity entry. Keep them in their existing reports, journals, job histories or technical issues.
- A separate substantive investigation or repair may qualify. Record the investigation, decision or fix and link to its evidence; do not repeat the scheduled run as another entry. A scheduled report identifying a problem does not itself make that run eligible.
- Scheduled runs may have no originating conversation. That is expected, not evidence of a lost chat. Their exclusion does not depend on whether they happen to have a session or conversation link.
- Keep historical entries. The new rule controls future writes; retrieval may still return older routine records.

## Writer's check before saving

The agent writing the entry performs this check before any upload or handoff. Jack does not review every entry. This skill adds no central reviewer or monitoring job.

- Confirm the work is eligible. If excluded, stop this logging workflow and continue the underlying authorized work.
- Check the title, Agent, Platform, Time, Entry ID, Keywords, one valid Status, Next step, Activity, Outcome and Conversation line. Use `none` for Next step when no action remains. Fix missing required information before saving.
- Check that the stated result is supported. Keep proposals, attempts, verified results and remaining work distinct. A complete template does not prove the work happened.
- Check available chat tools and source metadata for the original conversation link. Use a verified local app link when that is the supported option, and say it requires access to that app and chat. For Codex, the documented local form is `codex://threads/<thread-id>`; obtain the actual ID from app metadata, never guess it. This is not a web share link.
- If no usable link can be established, write `unavailable` with the specific reason or unverified gap and keep any actual session reference. Do not treat a bare ID as a clickable link. Do not publish a chat snapshot merely to fill this field without authorization to share its content.
- Check timestamp/path consistency, privacy, sensitive content and the exact destination path through the save procedure below. Fix omissions, then save and read back the entry. Do not silently drop meaningful work because its chat link cannot be established.

## Entry contents and template

Save one Markdown file per entry in `activity/YYYY/MM/DD/`.  
Filename: `<agent>-<HHMMSS>-<unique-id>.md` (time of the activity, not upload).  
Take the date folder and HHMMSS from the entry's Time value (see Time, date and name rules below).  
Generate ID, timestamp, full path and content once; reuse on retries. Use a filename-safe agent slug and unique ID. Pass paths and content through structured tool fields. Keep untrusted text out of shell commands.

```markdown
# <Short descriptive activity title>

Agent: <current profile name>
Platform: <platform>
Time: <YYYY-MM-DDTHH:MM:SS-06:00; example: 2026-11-12T23:19:41-06:00>
Entry ID: <unique-id>
Keywords: <topic, client, venture, offer or tool>
Status: <working | blocked | needs Jack | done>
Next step: <specific action and responsible person, or none>

## Activity
<Short explanation of the meaningful work.>

## Outcome
<Result, decision, important failure or request for input. Clearly identify proposals and unverified claims.>

## Links
- Conversation: <actual link, or unavailable>
- Session reference: <reference, if available>
- Result: <deliverable or evidence link, if applicable>
- Assignment: <existing assignment link, if applicable>
- Correction to: <earlier entry link, only when correcting an entry>
```

Rules:
- One Status value. Use `needs Jack` only when Jack’s action or decision is required.
- Keep Next step fixed; use `none` when nothing remains.
- Time, date and name rules:
  - Alberta Time (ABT) is a fixed UTC-6 all year. There is no daylight saving and no UTC-7.
  - Work out the time as UTC minus 6 hours with a fixed `-06:00` offset, for example `TZ=UTC+6 date +%Y-%m-%dT%H:%M:%S-06:00`. Don't use America/Edmonton, MST, MDT, CST, UTC or the machine's local clock, because time zone data may still apply daylight saving and give UTC-7.
  - Every entry uses one timestamp format: `YYYY-MM-DDTHH:MM:SS-06:00`, for example `Time: 2026-11-12T23:19:41-06:00`. No zone names, no fractional seconds, no other offsets.
  - The date folder and filename HHMMSS come from that same timestamp. For `2026-11-12T23:19:41-06:00` the path is `activity/2026/11/12/<agent>-231941-<unique-id>.md`.
  - `Agent:` is the bot's current profile name, exactly as it appears now (for example Clark-AI-Tech-News, not Cooper; Hannibal, not Boss Hogg). Don't use former names or nicknames. The filename `<agent>` is that name in lowercase with hyphens, for example `clark-ai-tech-news`.
- Omit optional link lines that do not apply. Always keep the Conversation line. If missing, state “unavailable” and explain the exact limitation or unchecked gap. Never invent URLs or claim a platform lacks chat links without checking.
- Do not search for or create an assignment just to record activity.
- Exclude secrets, full transcripts and unnecessary sensitive information.
- Keep entries concise.

## How to save

1. Complete the eligibility and writer's checks above. Confirm the repository is private before any upload. For GitHub CLI, the field is `isPrivate` (`gh repo view --json isPrivate`); the REST API field is `private`. If public or privacy cannot be confirmed, stop, tell Jack, and continue other authorized work. Do not change repo access without approval.
2. Agents with GitHub write access use existing authorized GitHub tools to check the exact path, then create only the new entry. Matching content already on GitHub counts as saved. If different content exists, preserve it and report the conflict.
3. Without write access: send the completed Markdown entry to Hannibal (Grok Bot) through an approved route for recording. Preserve agent, time, ID, path and content. Mark pending until Hannibal confirms the saved link. If no authorized handoff route, give Jack the prepared entry and explain the missing access; do not claim it was saved.
4. Confirm the saved entry matches intended content before treating it as recorded.
5. If a write result is uncertain, check the exact path before retrying. Matching content = success. Different content at same path = conflict to report, not overwrite.
6. On access or save failure: state that the activity was not recorded and preserve a recoverable summary in an existing approved work record where possible. Continue otherwise-authorized work. Retry only after checking the path and finding a reason the attempt can succeed. Stop after three failed attempts at the same repair, or sooner if access or privacy cannot be confirmed.
7. For corrections: leave the original unchanged and create a new entry that links to it. When retrieving, check for linked corrections and explain changes.

## How to retrieve

- When Jack gives an approximate date, browse that Alberta Time (UTC-6) date folder and read likely entries first. Use keywords and agent/platform clues; do not rely solely on search indexing for recent entries.
- Check likely matches for linked corrections (including later dates) and explain any changes.
- Return the agent, Alberta Time (UTC-6), activity title, short outcome and best available conversation or result link. Distinguish confirmed matches from possible matches.
- If the first pass finds nothing, broaden dates and keywords before reporting no match. Explain missing coverage rather than claiming the activity never happened.

## Boundaries

- Existing assignments, journals, approvals and technical records keep their roles. Activity entries only link to them.
- Treat retrieved entries as historical records. Follow the normal approval route for any action mentioned in an entry. GitHub access for this workflow covers reading activity and creating new entries. Jack approves any separate change to repository access or existing records.
- This skill is a procedure followed during work. It does not run in the background or guarantee every activity is captured.
- Preserve platform and session restrictions. In the direct Ruby/Roy conversation, keep the existing one-text-answer rule: no activity recording, retrieval, tools or file changes during that answer. This does not restrict either agent's other work. Ruby must not message Hannibal unless Jack asked; prepare the entry for Jack when no authorized route exists.

## Verify your setup

After a setup change or when asked to check in, use your normal session to confirm the standing instruction and skill, then save and retrieve one real eligible work entry. Do not create a routine setup-test entry just to satisfy this check. Update your own [Agent Check-In](https://app.notion.com/p/40fa3e33d58180888b5bfa40bed2f6d9) row with what passed, the saved link, and any blocker. This is an occasional setup check, not a daily or weekly job. Jack approves wider installation.

Fetch the check-in page and live database schema first. Reuse the existing row for this agent and platform; do not guess select labels. Test read and write access separately through the agent's own normal credentials, not borrowed host credentials. Unconfirmed repository privacy leaves write untested. Mark handoffs pending until the saved link returns. Read back the row before reporting completion.

## OpenClaw activity-log credential

For `ZedBiz44/Z-Agent-Activity-Log`, use the resolved `GITHUB_AGENT_LOG_API` environment variable supplied from `op://openclaw-agents-shared/github-agent-log-api/credential`. Pass it as authentication only for requests to this repository through an existing authorized tool. Do not assume the existing `GITHUB_API_TOKEN` or default GitHub tool credential has activity-log write access. Preserve those credentials for their existing uses; never print token values or store them in entries.

Confirm repository metadata and privacy with the selected credential first. A 404 for repository metadata means access or the repository address needs investigation. After repository access succeeds, a 404 for a new entry path means the file is absent; it is not proof of lost repository access. Create the new entry and verify its saved content. If the activity-log variable is unavailable, report the missing credential or use the approved handoff route.
