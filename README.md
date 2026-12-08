# RezuMate for AI tools

The read-only `rezumate` MCP server (`packages/mcp`) plus the `rezumate-career`
skill, for every major AI CLI and coding tool.

**Most users never touch these files:** RezuMate's Settings > AI tools connects
each tool found on the computer in one click. It writes the tool's own config
with the app's runtime (no Node, nothing on PATH) and installs the skill.

| Tool | One click in the app writes | Plugin in this repo |
|---|---|---|
| Claude Code | `claude mcp add-json --scope user`, skill in `~/.claude/skills` | `rezumate/` (`.claude-plugin`), marketplace `.claude-plugin/marketplace.json` |
| Codex | `[mcp_servers.rezumate]` in `~/.codex/config.toml`, skill in `~/.agents/skills` | `rezumate/` (`.codex-plugin`), marketplace `.agents/plugins/marketplace.json` |
| Cursor | `~/.cursor/mcp.json`, skill in `~/.agents/skills` | `rezumate/` (`.cursor-plugin`), marketplace `.cursor-plugin/marketplace.json` |
| Gemini CLI | `~/.gemini/settings.json`, skill in `~/.agents/skills` | `gemini-rezumate/`, published at the root of the public repo (Gemini cannot install from a subfolder) |
| VS Code (Copilot) | `~/.copilot/mcp-config.json`, skill in `~/.agents/skills` | none needed |
| Windsurf (Devin Desktop) | `~/.config/devin/mcp_config.json` (`%APPDATA%\devin` on Windows), skill in `~/.agents/skills` | none needed |
| Claude Desktop | `claude_desktop_config.json` | none needed |

The plugins start the server with `npx -y github:redroostertech/rezumate-ai-plugins`
(Node 22.22+ and git; no npm account). People without Node use the app's
Settings > AI tools instead, which runs the server on the app's own runtime.

```
claude plugin marketplace add redroostertech/rezumate-ai-plugins && claude plugin install rezumate@rezumate
codex plugin marketplace add redroostertech/rezumate-ai-plugins && codex plugin add rezumate@rezumate
gemini extensions install https://github.com/redroostertech/rezumate-ai-plugins
```

Edit the skill only in `rezumate/skills/rezumate-career/SKILL.md`, then copy it
to `gemini-rezumate/skills/`. `packages/mcp/test/plugins.test.js` fails if the
copies differ.
