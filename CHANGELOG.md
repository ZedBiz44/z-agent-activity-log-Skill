# Changelog

## 2026-10-29
- Initial skill creation from Notion skill description (Z-Agent-Activity-Log Skill Description).
- Defined record/retrieve workflow, Markdown template, save rules (direct GitHub or Hannibal handoff), and retrieval process for the private ZedBiz44/Z-Agent-Activity-Log repository.

## 2026-11-13
- Times now use Alberta Time (ABT): a fixed UTC-6 all year with no daylight saving. Removed the America/Edmonton and daylight saving rules.
- One timestamp format for every entry: `YYYY-MM-DDTHH:MM:SS-06:00`. The date folder and filename HHMMSS come from that timestamp.
- `Agent:` uses the bot's current profile name (for example Clark-AI-Tech-News, not Cooper).
