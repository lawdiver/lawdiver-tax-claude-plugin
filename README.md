# LawDiver Tax — Claude plugin

Official Claude Code / Cowork plugin for [LawDiver Tax](https://lawdiver.com/products/tax): federal tax research over IRC, Treas. regs, IRS guidance, Tax Court, forms, and treaties.

This repository is the **public Claude plugin package** for the Tax vertical. It is separate from caselaw LawDiver (`lawdiver/lawdiver-claude-plugin`) and from OpenAI / ChatGPT surfaces.

## What’s included

| Component | Purpose |
|---|---|
| Remote MCP (`https://lawdiver.com/mcp/tax`) | Five tools: `tax_search`, `tax_retrieve`, `get_tax_case`, `get_tax_treaty`, `check_tax_authority` |
| Skills | `setup`, `tax-research` |

### Tool map (same as REST `/api/v1/tax/*`)

| MCP tool | Job |
|---|---|
| `tax_search` | Search Code, regs, IRS guidance, forms, IRM (not cases, not treaties). Default limit 20, max 200. Blurbs per hit. |
| `tax_retrieve` | Open one non-case item. Year defaults to latest held. Forms: `includeInstructions`. |
| `get_tax_case` | Tax caselaw search / retrieve / good-law / citing cases / IRS context. |
| `get_tax_treaty` | Treaty search or retrieve (with implementing-legislation links). |
| `check_tax_authority` | Batch-check IRS guidance cites (not IRC/regs). |

## Install (after directory listing)

Once published in Anthropic’s plugin directory / community marketplace, install from Claude Code or Cowork using the in-product Plugins UI, then authenticate LawDiver Tax via `/mcp` (OAuth).

Until then, test locally:

```bash
claude --plugin-dir .
```

Then run `/mcp`, authenticate **lawdiver-tax**, and try:

> Using LawDiver Tax, is Rev. Rul. 99-7 still good law?

## Authentication

- **Preferred:** OAuth through `/mcp/tax` after enabling the plugin (no key paste).
- **Manual (Claude Code / other clients):** `ld_tax_` API key — see https://lawdiver.com/products/tax

Create an account at https://lawdiver.com if you do not already have one.

## Documentation

- Product / MCP setup: https://lawdiver.com/products/tax
- REST Tax API: https://lawdiver.com/products/tax-api
- Integration examples: https://github.com/lawdiver/LawDiver-tax-api
- Privacy: https://lawdiver.com/privacy
- Terms: https://lawdiver.com/terms

## Privacy

LawDiver processes tax-research queries you send through the MCP tools under our [Privacy Policy](https://lawdiver.com/privacy). The plugin itself stores no API keys and does not run local binaries beyond Claude’s MCP client connecting to `https://lawdiver.com/mcp/tax`.

## License

MIT — see [LICENSE](./LICENSE).

## Validate

```bash
claude plugin validate .
```
