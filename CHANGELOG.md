# Changelog

## 2026-12-05
- Exclude routine work, scheduled work and cron-job runs before drafting. Keep operational records in their existing homes and preserve historical entries.
- Make the writing agent responsible for eligibility, required fields, evidence, conversation-link checks and saved-content verification. This adds no central review job.
- Use verified local Codex chat links when available. Explain a real limitation when unavailable; do not publish a chat snapshot just to fill the field.
- Clarify that scheduled runs may have no originating conversation and that Agent-Check-In is an occasional setup check using eligible work.
- Add focused evaluation cases for these rules. Broader installation remains a separate rollout.

## 2026-10-29
- Initial skill creation from Notion skill description (Z-Agent-Activity-Log Skill Description).
- Defined record/retrieve workflow, Markdown template, save rules (direct GitHub or Hannibal handoff), and retrieval process for the private ZedBiz44/Z-Agent-Activity-Log repository.

## 2026-11-13
- Times now use Alberta Time (ABT): a fixed UTC-6 all year with no daylight saving. Removed the America/Edmonton and daylight saving rules.
- One timestamp format for every entry: `YYYY-MM-DDTHH:MM:SS-06:00`. The date folder and filename HHMMSS come from that timestamp.
- `Agent:` uses the bot's current profile name (for example Clark-AI-Tech-News, not Cooper).
