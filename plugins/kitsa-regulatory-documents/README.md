# Kitsa Regulatory Documents

Review draft clinical trial protocols, protocol synopses and other regulatory documents with an AI coding agent. The plugin adds one skill and needs no account, server or installation beyond the plugin itself.

## Skill

**`review-regulatory-document`**: give the agent a draft and, optionally, the sponsor's brief, an approved synopsis or a template. The agent:

1. classifies each source by its role (current-study authority, template or prior example, supporting evidence, proposal);
2. lists every explicit requirement from the current-study sources, with where it is stated;
3. runs four separate checks: **sponsor fidelity**, **scientific and operational soundness**, **internal consistency** and **finished language**;
4. reports each finding with its severity, evidence and one actionable resolution;
5. gives a verdict on the draft as supplied: **REVISION REQUIRED** or **NO CRITICAL OR MAJOR FINDINGS**.

The review is read-only: the skill never edits your files. It writes a Markdown report only when you ask for one. It is a content review, not regulatory approval or formatting certification.

Example prompts:

- "Review this protocol synopsis against the sponsor's brief."
- "Check this draft protocol for inconsistencies and open items."
- "Review this regulatory document using this template."

## Data

This plugin has no Kitsa server connection and sends nothing to Kitsa. Your agent and its model provider process the documents you review, under your own configured settings. The skill limits any public web search to general topics, and never searches with document text, sponsor names or compound codes.

## Support

Questions, problems or security concerns: **support@kitsa.com**.

## License

[MIT](LICENSE)
