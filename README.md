# Warmkite plugin

One install gives Claude the Warmkite skill (finding warm LinkedIn leads from buying signals and
writing the outreach) and the Warmkite MCP server (`https://api.warmkite.com/mcp`).

## Install

Claude Code:

```
/plugin marketplace add aravindc26/warmkite-plugin
/plugin install warmkite@warmkite
```

Then run `/mcp`, pick **warmkite** and sign in to Warmkite in the browser.

Cloud sessions and scheduled tasks: add the plugin on your claude.ai account
(https://claude.ai/customize/plugins), then start a new session. A plugin installed only on your
computer does not carry over to cloud runs.

## What's inside

- `.claude-plugin/marketplace.json`: the marketplace (this repo), listing one plugin.
- `plugins/warmkite/.claude-plugin/plugin.json`: the plugin.
- `plugins/warmkite/.mcp.json`: the Warmkite MCP server. It signs in with Warmkite's OAuth
  (the same sign-in as claude.ai), so no key is pasted into a file.
- `plugins/warmkite/skills/warmkite/SKILL.md`: the skill.
