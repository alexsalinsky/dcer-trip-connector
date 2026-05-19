# DCer Trip Connector

This repo ships the `dc-trip-sync` Agent Skill at
`.claude/skills/dc-trip-sync/SKILL.md`.

The skill syncs a planned trip to Dynamite Circle and enriches the destination with
the DC members worth meeting, events in town, and the regional chapter. It runs on
top of the `dynamitecircle` client (the `dc` MCP server, registered in `.mcp.json`).

For Codex CLI and other agent tools: load the skill from
`.claude/skills/dc-trip-sync/SKILL.md`, or copy that folder into your tool's skills
directory. Setup and usage: see [README.md](README.md).
