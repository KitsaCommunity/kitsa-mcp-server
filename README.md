# Kitsa agent plugins

Kitsa plugins for AI coding agents. Each plugin bundles skills and a connection to Kitsa's MCP server.

| Plugin | What it does |
|---|---|
| [`kitsa-site-selection`](plugins/kitsa-site-selection/README.md) | Find, research and compare clinical trial sites, using Kitsa's public site directory (`https://mcp.kitsa.com/mcp`) |

## Install

The marketplace name is **`kitsa`**, so each plugin installs as `<plugin>@kitsa`.

**Claude Code**

```bash
claude plugin marketplace add kitsapublic/kitsa-mcp-server
claude plugin install kitsa-site-selection@kitsa
```

**OpenAI Codex**

```bash
codex plugin marketplace add kitsapublic/kitsa-mcp-server
codex plugin add kitsa-site-selection@kitsa
```

**VS Code / GitHub Copilot:** clone this repository, run **Chat: Install Plugin from Source**, and select the local `plugins/kitsa-site-selection` folder. The repository root holds only the marketplace catalogues.

**Google Antigravity:** clone this repository, then install the plugin folder:

```bash
agy plugin install ./plugins/kitsa-site-selection
```

**Other agents.** In any MCP client that supports remote servers (Windsurf, OpenCode, Cline, Amp and others), add a remote **Streamable HTTP** server named `kitsa` with the URL `https://mcp.kitsa.com/mcp`. No authentication is needed. To get the skills as well, copy the folders under `plugins/kitsa-site-selection/skills/` into your agent's skills folder (for example `.agents/skills/`).

## Repository layout

Each plugin folder holds one shared `skills/` folder plus a small manifest for each agent family:

| File | Read by |
|---|---|
| `plugin.json`, `mcp.json` | Agent Plugins standard (VS Code/Copilot, Kiro, Codex) |
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude Code |
| `.codex-plugin/plugin.json` | OpenAI Codex |
| `.cursor-plugin/plugin.json` | Cursor and the Grok Build editor |
| `.grok-plugin/plugin.json` | Grok Build CLI |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | Google Antigravity |

The MCP server URL appears in three files (`mcp.json`, `.mcp.json` and `mcp_config.json`), because each agent family spells the entry differently. Change all three together.

## Releasing a change

Bump `version` in **every** `plugin.json` of the plugin, and in its entry in `.claude-plugin/marketplace.json`. Keep the numbers identical.

## License

[MIT](LICENSE)
