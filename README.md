# DCer Trip Connector

Sync your trips to Dynamite Circle and meet the right DCers wherever you go.

When you plan a trip, this skill pushes it to DC and pulls back who is in town worth
meeting, ranked against what you care about, plus DC events and the local chapter.
It runs inside your AI assistant: Claude Code, Codex CLI, Gemini CLI, Cursor, or
GitHub Copilot.

## What it does

- **Detects** a trip you are planning, from your calendar, a trip note, or just
  talking about it, and offers to add it to DC.
- **Pushes** the trip to your DC profile, one DC trip per city.
- **Enriches** each destination: DC's ranked picks of who to meet, the full pool in
  town, DC events overlapping your dates, and the regional chapter.
- **Classifies presence**: confirmed visitors vs home-based members who may be away,
  so you know who is a safe plan and who needs a verifying glance.
- **Re-ranks** against an optional match profile (your interests, ideal clients,
  friend-fit) and flags people you have crossed paths with at past DC events.

Nothing is pushed to DC without your confirmation.

## Requirements

- A DC membership and a **DC Member API key**. That key is the only credential you
  need.
- Python 3.9+ and an AI assistant that supports Agent Skills or MCP.

## Setup

### 1. Install the DC client

```
pip install dynamitecircle mcp
```

`dynamitecircle` is the official DC API client. `mcp` is needed for the MCP server
mode your assistant uses.

### 2. Get your DC API key

Log in at `dc.dynamitecircle.com`, open your profile dropdown, and choose
**DC Member API Key**. It looks like `dk_...`.

### 3. Register the key

```
dc setup --api-key dk_your_key_here
dc self-test
```

`self-test` should report `ok: true`.

### 4. Install the skill

```
git clone https://github.com/alexsalinsky/dcer-trip-connector.git
```

- **Claude Code**: open the repo, or copy `.claude/skills/dc-trip-sync/` into your
  `~/.claude/skills/` directory.
- **Other tools**: point your tool at `.claude/skills/dc-trip-sync/SKILL.md`, or
  copy that skill folder into your tool's skills directory.

The repo ships `.mcp.json`, so Claude Code auto-loads the `dc` MCP server when you
open the repo. If `dc` is not on your PATH, edit `.mcp.json` to use the full path to
the `dc` command.

### 5. Optional: make a match profile

Copy `.claude/skills/dc-trip-sync/reference/dc-match-profile.template.md`, fill it
in, and the skill will rank people against what you actually care about. Without it,
the skill uses DC's own ranking.

## Using it

Plan a trip. Tell your assistant "I'll be in Lisbon in September," or add the
flights to your calendar, and the skill offers to sync it. Confirm, and it writes
back who to meet.

## How it works

The skill is the workflow; the `dynamitecircle` client is the API layer. The skill
never calls the DC API directly. Your API key is the only per-user configuration,
and there is no per-user copy of any code to maintain.

## License

MIT. See [LICENSE](LICENSE).

---

Built by a DCer. Not an official Dynamite Circle product.
