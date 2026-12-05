# Activity Log eligibility and conversation links

Date: 2026-12-05 | Agent: Cody | Status: Source candidate validated

- Skill: z-agent-activity-log. Source update by Cody for participating agents; no installed runtime was changed.
- Purpose: keep routine and scheduled runs out of the work history, make the writer check each eligible entry, and use a supported original-chat link when available.
- Broken assumption: three entries saying Conversation unavailable were described as missing-chat examples. Victor's weekly report and Hannibal's daily summary were scheduled and had no originating conversation. Cody's manual repair had a real chat but only its ID was recorded.
- Correction: filter excluded runs first; keep historical records; check fields, evidence and available chat metadata before saving. Use a verified local Codex link with its access limitation. Do not publish a snapshot just to fill the field.
- Changed files: SKILL.md, CHANGELOG.md, evals/evals.json, evals/triggers.json and this implementation record.
- Source SOP: https://app.notion.com/p/408a3e33d58180339262c3a7c53be324
- Verification by Cody: git diff --check passed; both evaluation JSON files parsed with seven cases each. The seven behavioral cases were reviewed against the candidate instructions. No separate model evaluation was run.
- Runtime package check: copied only SKILL.md into isolated /tmp/cody-activity-log-review-20261205/z-agent-activity-log on VPS1-NEW. Ran python3 validate_skill.py <package> and python3 quick_validate.py <package>; both passed. This was validation, not an agent installation.
- Chat check: Codex app list_threads returned this chat's actual ID, 01a24815-a68e-7022-8dd8-399e126f5f73. Official commands documentation supports codex://threads/<thread-id>: https://learn.chatgpt.com/docs/reference/commands . Link construction is supported; a click-through on Jack's PC was not tested.
- Remaining work: merge/release and a separately approved pilot before wider installation; align routine-specific prompts that still demand per-run activity entries. No background reviewer, cron change or fleet deployment was added.
- Rollback: revert this source commit and restore the corresponding Notion change through page history. Historical activity entries are unchanged; corrections use new linked records.
