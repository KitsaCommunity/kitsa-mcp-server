# Kitsa Site Selection

Find, research and compare clinical trial sites for site selection and feasibility research, using Kitsa's public clinical research site directory.

## What it includes

**Tools.** The plugin connects your agent to Kitsa's public MCP server at **`https://mcp.kitsa.com/mcp`**. It has no other network destination.

| Tool | What it does |
|---|---|
| `search_clinical_research_sites` | Finds sites by keywords and filters (location, condition, therapeutic area, phase, population, modality) |
| `get_clinical_research_site` | Returns a site's public profile, with the source of every fact |
| `list_site_trials` | Returns a site's ClinicalTrials.gov trial history, one page at a time |
| `compare_clinical_research_sites` | Returns 2–5 site profiles side by side |

Every tool is read-only and anonymous, and covers public data only. No account or API key is needed.

**Skills.**

| Skill | Use it for |
|---|---|
| `site-shortlist` | Turning study criteria into a cited shortlist of candidate sites |
| `site-due-diligence` | One site in depth: profile, trial history, evidence gaps and a feasibility questionnaire |

## Example prompts

- "Shortlist clinical research sites in Texas with experience in Phase 3 type 2 diabetes trials."
- "Do due diligence on the site at https://kitsa.com/s/site-ks-29b9d179: its trial history, evidence gaps and the feasibility questions I should send it."
- "Compare the top three sites in Boston for a Phase 2 rheumatoid arthritis study and tell me what's still unknown about each."

## Connecting the tools

- **Claude Code, Codex, Copilot CLI, Grok Build (desktop app, formerly Cursor, and CLI), Antigravity** discover the Kitsa server through the plugin's configuration.
- **Claude.ai and Cowork** require a separate connection to **Kitsa** under **Connectors** on the plugin's page. Until you connect, the skills load but the tools don't.

## Limits

The server allows about 10 tool calls per minute and 250 per day for each user. The skills are written to stay within these limits.

## Data and privacy

This plugin is intended for adult clinical research professionals. Keep personal and patient information out of requests.

Your agent sends search terms, filters and site identifiers to `mcp.kitsa.com`. Kitsa retains request records, including search terms and filters, for up to six months. See the [Kitsa privacy policy](https://kitsa.com/privacy-policy) for details and the [Kitsa MCP setup guide](https://kitsa.com/mcp#setup) for connection instructions and example prompts.

Site facts come from public sources and from AI inference over historical trial records, and each one is labelled with its source. Historical experience doesn't establish a site's current capacity, recruitment or suitability for a protocol. Verify during feasibility.

## Support

For questions or security concerns, email [contact@kitsa.com](mailto:contact@kitsa.com).

## License

MIT
