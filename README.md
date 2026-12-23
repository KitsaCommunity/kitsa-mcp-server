<p align="center">
  <img src="assets/banner.svg" alt="Kitsa MCP Server: clinical research site intelligence for AI agents" width="100%">
</p>

<p align="center">
  <img alt="MCP server" src="https://img.shields.io/badge/MCP-server-16365A?style=flat-square">
  <img alt="Streamable HTTP" src="https://img.shields.io/badge/transport-Streamable_HTTP-3A80C5?style=flat-square">
  <img alt="Read-only" src="https://img.shields.io/badge/access-read--only-58A787?style=flat-square">
  <img alt="No API key" src="https://img.shields.io/badge/auth-none_needed-58A787?style=flat-square">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-16365A?style=flat-square"></a>
</p>

# Kitsa MCP Server Guide

The Kitsa MCP server connects AI agents to Kitsa's public directory of clinical research sites. Your agent can search for sites, read cited site profiles and ClinicalTrials.gov trial history, and compare candidates side by side for site selection and feasibility research.

This repository explains how to connect the server to your agent, and ships optional **plugins** that add Kitsa skills (ready-made workflows such as building a site shortlist) on top of it.

> [!NOTE]
> The server is **read-only and anonymous**: no account, sign-in or API key. It allows about **10 tool calls per minute and 250 per day** for each user. The included skills are written to stay within these limits.

**Server URL:** `https://mcp.kitsa.com/mcp` (Streamable HTTP)

## How it works

<p align="center">
  <img src="assets/how-it-works.svg" alt="Your AI agent sends tool calls to the Kitsa MCP server at mcp.kitsa.com/mcp, which reads Kitsa's public site directory and returns cited answers" width="100%">
</p>

## Tools

| Tool | What it does |
|---|---|
| `search_clinical_research_sites` | Finds sites by keywords and filters (location, condition, therapeutic area, phase, population, modality) |
| `get_clinical_research_site` | Returns a site's public profile, with the source of every fact |
| `list_site_trials` | Returns a site's ClinicalTrials.gov trial history, one page at a time |
| `compare_clinical_research_sites` | Returns 2–5 site profiles side by side |

## Connect the server

[Choose your assistant and copy the server URL](https://kitsa.com/mcp#setup) from the Kitsa MCP page.

Each client sets up remote MCP servers a little differently. Use the steps for yours. If your agent supports plugins, you can [install a plugin](#plugins) instead, which connects the server and adds the skills in one step.

<details open>
<summary><b>Claude (claude.ai and Claude Desktop)</b></summary>

1. Open **Settings → Connectors** and choose **Add custom connector**.
2. Name it `Kitsa` and paste `https://mcp.kitsa.com/mcp` as the URL.
3. Leave the authentication settings empty and save.

</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http kitsa https://mcp.kitsa.com/mcp
```

</details>

<details>
<summary><b>VS Code (GitHub Copilot)</b></summary>

Run **MCP: Add Server** from the Command Palette, choose **HTTP**, paste the URL and name it `kitsa`. Or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "kitsa": {
      "type": "http",
      "url": "https://mcp.kitsa.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>GitHub Copilot CLI</b></summary>

```bash
copilot mcp add --transport http kitsa https://mcp.kitsa.com/mcp
```

</details>

<details>
<summary><b>Grok Build desktop app (formerly Cursor)</b></summary>

Add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "kitsa": {
      "url": "https://mcp.kitsa.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>Grok Build CLI</b></summary>

```bash
grok mcp add --transport http kitsa https://mcp.kitsa.com/mcp
```

</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
codex mcp add kitsa --url https://mcp.kitsa.com/mcp
```

</details>

<details>
<summary><b>Gemini CLI</b></summary>

```bash
gemini mcp add --transport http kitsa https://mcp.kitsa.com/mcp
```

</details>

<details>
<summary><b>Other MCP clients</b></summary>

In any client that supports remote servers (Windsurf, OpenCode, Cline, Amp and others), add a **Streamable HTTP** server named `kitsa` with the URL `https://mcp.kitsa.com/mcp`. No authentication is needed.

</details>

## Example prompts

- "Shortlist clinical research sites in Texas with experience in Phase 3 type 2 diabetes trials."
- "Do due diligence on the site at https://kitsa.com/s/site-ks-29b9d179: its trial history, evidence gaps and the feasibility questions I should send it."
- "Compare the top three sites in Boston for a Phase 2 rheumatoid arthritis study and tell me what's still unknown about each."

## Plugins

Plugins bundle the server connection with **skills**: written instructions that teach your agent a complete workflow, such as turning study criteria into a cited site shortlist.

| Plugin | Skills | Uses the server |
|---|---|---|
| [`kitsa-site-selection`](plugins/kitsa-site-selection/README.md) | `site-shortlist`, `site-due-diligence` | Yes |
| [`kitsa-regulatory-documents`](plugins/kitsa-regulatory-documents/README.md) | `review-regulatory-document`: reviews draft protocols, synopses and other regulatory documents | No, skills only |

The marketplace name is **`kitsa`**, so each plugin installs as `<plugin>@kitsa`.

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude plugin marketplace add KitsaCommunity/kitsa-mcp-server
claude plugin install kitsa-site-selection@kitsa
claude plugin install kitsa-regulatory-documents@kitsa
```

</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
codex plugin marketplace add KitsaCommunity/kitsa-mcp-server
codex plugin add kitsa-site-selection@kitsa
codex plugin add kitsa-regulatory-documents@kitsa
```

</details>

<details>
<summary><b>VS Code (GitHub Copilot)</b></summary>

Clone this repository, run **Chat: Install Plugin from Source**, and select a plugin folder (`plugins/kitsa-site-selection` or `plugins/kitsa-regulatory-documents`).

</details>

<details>
<summary><b>GitHub Copilot CLI</b></summary>

```bash
copilot plugin marketplace add KitsaCommunity/kitsa-mcp-server
copilot plugin install kitsa-site-selection@kitsa
copilot plugin install kitsa-regulatory-documents@kitsa
```

</details>

<details>
<summary><b>Grok Build desktop app (formerly Cursor)</b></summary>

Clone this repository, then copy the plugins into the app's local plugin folder:

```bash
mkdir -p ~/.cursor/plugins/local
cp -R plugins/kitsa-site-selection plugins/kitsa-regulatory-documents ~/.cursor/plugins/local/
```

Restart the app, or run **Developer: Reload Window**. The plugins then appear under **Customize**. On Enterprise plans, an admin may need to allow local plugin imports first.

On Teams and Enterprise plans, an admin can instead import `https://github.com/KitsaCommunity/kitsa-mcp-server` as a team marketplace under **Dashboard → Plugins & MCPs**.

</details>

<details>
<summary><b>Grok Build CLI</b></summary>

```bash
grok plugin marketplace add https://github.com/KitsaCommunity/kitsa-mcp-server
grok plugin install kitsa-site-selection --trust
grok plugin install kitsa-regulatory-documents --trust
```

`--trust` confirms that you trust the plugin's source. Run `grok plugin list` to check that both are enabled.

</details>

<details>
<summary><b>Google Antigravity</b></summary>

Clone this repository, then:

```bash
agy plugin install ./plugins/kitsa-site-selection
agy plugin install ./plugins/kitsa-regulatory-documents
```

</details>

<details>
<summary><b>Other agents</b></summary>

[Connect the server](#connect-the-server), then copy the folders under `plugins/<plugin>/skills/` into your agent's skills folder (for example `.agents/skills/`). The regulatory skill needs no server: copying its folder is enough.

</details>

## Data and privacy

Your agent sends its tool arguments (search keywords, filters and site identifiers) to `mcp.kitsa.com`. Kitsa logs requests for rate limiting and usage analytics. See the [Kitsa privacy policy](https://www.kitsa.com/privacy-policy).

Site facts come from public sources and from AI inference over historical trial records, and each one is labelled with its source. Historical experience doesn't establish a site's current capacity, recruitment or suitability for a protocol. Verify these during feasibility.

## Support

For questions or security concerns, email [contact@kitsa.com](mailto:contact@kitsa.com). The machine-readable connection guide is at <https://kitsa.com/mcp-guide.md>.

## For maintainers

<details>
<summary><b>Repository layout</b></summary>

Each plugin folder holds one shared `skills/` folder plus a small manifest for each agent family:

| File | Read by |
|---|---|
| `plugin.json`, `mcp.json` | Agent Plugins standard (VS Code/Copilot, Kiro, Codex) |
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude Code |
| `.codex-plugin/plugin.json` | OpenAI Codex |
| `.cursor-plugin/plugin.json` | Grok Build desktop app (formerly Cursor) |
| `.grok-plugin/plugin.json` | Grok Build CLI |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | Google Antigravity |

The repository root holds the marketplace catalogues (`.claude-plugin/`, `.cursor-plugin/`, `.agents/plugins/`) and the README graphics (`assets/`).

In `kitsa-site-selection`, the MCP server URL appears in three files (`mcp.json`, `.mcp.json` and `mcp_config.json`), because each agent family spells the entry differently. Change all three together.

</details>

<details>
<summary><b>Releasing a change</b></summary>

Bump `version` in **every** `plugin.json` of the plugin, and in its entry in `.claude-plugin/marketplace.json`. Keep the numbers identical.

</details>

## License

[MIT](LICENSE)
