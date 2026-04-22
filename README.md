# Smash. Padel MCP Server

GCC padel venue finder, coaching tips, glossary, and leaderboards. Built for Dubai, Riyadh, Doha, Abu Dhabi, and the broader GCC padel community.

**Server URL:** https://playsmash.io/api/mcp  
**Transport:** HTTP Stream (Streamable HTTP)  
**Protocol:** MCP 2024-11-05  
**Auth:** None required  
**Category:** Sports  
**Docs:** https://playsmash.io/developers/mcp

---

## Tools

| Tool | Description |
|------|-------------|
| `search_venues` | Search padel courts and clubs by city across the GCC |
| `get_leaderboard` | Player leaderboards by city, ranked by Glicko-2 rating |
| `get_coaching_tip` | Coaching tips by shot type and player level (P1–A3) |
| `get_glossary` | Padel term definitions (bandeja, vibora, golden point, etc.) |

---

## Quick install

### Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "smash-padel": {
      "command": "npx",
      "args": ["mcp-remote", "https://playsmash.io/api/mcp"]
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add --transport http smash-padel https://playsmash.io/api/mcp
```

### Smithery

Search **"Smash. Padel"** at [smithery.ai](https://smithery.ai) and install with one click.

---

## Example usage

**Find padel courts in Dubai:**
```json
{
  "method": "tools/call",
  "params": {
    "name": "search_venues",
    "arguments": { "city": "Dubai" }
  }
}
```

**Get a coaching tip on the bandeja:**
```json
{
  "method": "tools/call",
  "params": {
    "name": "get_coaching_tip",
    "arguments": { "topic": "bandeja", "level": "P3" }
  }
}
```

**Look up a padel term:**
```json
{
  "method": "tools/call",
  "params": {
    "name": "get_glossary",
    "arguments": { "term": "vibora" }
  }
}
```

---

## Rate limits

30 requests per minute per IP. No API key required.

---

## About Smash.

Smash. is an AI padel coaching and match tracking app for GCC players. Features include SmashIQ AI video analysis, Glicko-2 match ratings, city leaderboards, and a partner finder.

Launching June 2026. Waitlist at [playsmash.io/waitlist](https://playsmash.io/waitlist).

Built by [Mulham Analytics and AI - FZCO](https://playsmash.io) — IFZA licensed, Dubai Science Park.

---

## License

MIT
