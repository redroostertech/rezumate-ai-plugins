# RezuMate plugin for Claude Code, Codex and Cursor

One folder, three manifests: `.claude-plugin/plugin.json` (Claude Code),
`.codex-plugin/plugin.json` (Codex) and `.cursor-plugin/plugin.json` (Cursor).
All load the same `.mcp.json` (the
read-only `rezumate` MCP server) and the same skill, `skills/rezumate-career`.

The server starts with `npx -y github:redroostertech/rezumate-ai-plugins`
(Node 22.22+ and git). Without Node, use the app's Settings > AI tools.

Install, from a clone or the GitHub repo:

```
# Claude Code
claude plugin marketplace add redroostertech/rezumate-ai-plugins
claude plugin install rezumate@rezumate

# Codex
codex plugin marketplace add redroostertech/rezumate-ai-plugins
codex plugin add rezumate@rezumate
```
