# PGxAI Andromeda

Drug interaction reference. PGxAI Andromeda is an educational reference tool for exploring published drug-drug interactions, gene-drug associations, and drug-disease interactions.

This repository is the plugin package for **PGxAI Andromeda**: it connects Claude to the PGxAI Andromeda MCP server.
It contains configuration and metadata only. The reference data and the lookup logic run on the PGxAI service.

## What you get

| Tool | What it does |
|---|---|
| `review_medication_evidence` | Looks up published drug-drug interactions, gene-drug associations and drug-disease information for the drugs, genes and terms you name, with excerpts and links to the original sources. |
| `get_condition_category` | Lists the accepted disease and population names, so a term can be matched to the exact entry the lookup accepts. |

Besides the two tools, the package carries one skill, `medication-evidence-reference`: instructions for a reference and teaching assistant for
clinicians and clinical educators (map terms first, run the lookup once, report the published findings separately from the educational
explanation, no identifying information, not medical advice).

Example prompts:

- What do published sources say about metoprolol and CYP2D6 ultrarapid metabolism? Include the source link.
- For a pharmacology lesson, check fexofenadine and hepatic impairment. Explain the result with a source link.
- What do published drug labels say about the interaction between fexofenadine and erythromycin? Include the source link.

## Install

The server is `https://app.pgx.ai/mcp/text` (streamable HTTP, no account or sign-in needed).

In Claude Code:

```
/plugin marketplace add PGxAI-Inc/pgxai-mcp-andromeda-plugin-prod
/plugin install pgxai-andromeda@pgxai
```

The plugin is defined by `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`; the server connection is in `.mcp.json`.

## Network and data

- The plugin talks to one endpoint only: `https://app.pgx.ai/mcp/text`.
- It does not run code on your machine and has no hooks, scripts or local servers.
- This is an educational reference tool. Do not enter personal information; the server refuses inputs that look like direct identifiers.
- Not medical advice. The results are published reference information, not a recommendation for any individual.

## Links

- Product: https://pgx.ai/andromeda
- Privacy policy: https://pgx.ai/andromeda/privacy
- Terms of service: https://pgx.ai/andromeda/terms
- Support: https://pgx.ai/support-help

## License

The files in this repository are released under the MIT license (see `LICENSE`). Use of the service is governed by the
terms of service above.
