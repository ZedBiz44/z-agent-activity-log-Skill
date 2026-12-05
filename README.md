# Z Agent Activity Log Skill

## Purpose

ZedBiz maintains the [runtime skill](SKILL.md) here. The [Notion SOP](https://app.notion.com/p/408a3e33d58180339262c3a7c53be324) defines the operating procedure. Activity entries belong in the separate private [Z-Agent-Activity-Log](https://github.com/ZedBiz44/Z-Agent-Activity-Log) repository.

Install only the runtime skill in a folder named `z-agent-activity-log`. The changelog and evaluation files support maintenance. Validate and test one installed copy before wider rollout.

## When to use

Use this skill to record meaningful non-routine work or retrieve past activity. Do not use it to save routine reports, scheduled runs or cron receipts. Existing operational reports and journals keep those records.

## Source, validation and installation

SKILL.md is the authoritative runtime instruction. The Notion SOP is the maintained human procedure. Install only SKILL.md from the approved source commit in a folder named z-agent-activity-log. Validate the repository and clean package with Z AI Skill Developer's validate_skill.py and the target platform's official validator. Test one agent before wider rollout.

Keep secrets out of this repository. Confirm the activity destination is private before writes. Jack's approval controls wider installation, access changes and sharing chat snapshots. Existing session and platform safeguards remain in force.
