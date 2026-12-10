# LawDiver Tax — Claude plugin

Federal tax law research for Claude: search and read the Internal Revenue Code, Treasury regulations, IRS guidance, the Internal Revenue Manual, IRS forms, Tax Court and federal tax caselaw, and U.S. tax treaties, with checks for revoked or superseded IRS guidance.

Official Claude Code / Cowork plugin for [LawDiver Tax](https://lawdiver.com/products/tax). This repository is the **public Claude plugin package** for the Tax vertical. It is separate from caselaw LawDiver (`lawdiver/lawdiver-claude-plugin`) and from OpenAI / ChatGPT surfaces.

## What you can ask

- "Is Rev. Rul. 99-7 still good law?"
- "Show IRC § 162(m) as it read in 2017 and redline it against the current version"
- "Find Tax Court cases on the § 183 hobby-loss factors"
- "Which treaty article governs U.S.–UK pension distributions?"
- "Get Form 8938 with its instructions"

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

## Install

**claude.ai:** follow the step-by-step guide at https://lawdiver.com/connectors/connect-claude-tax — add the connector, sign in to LawDiver, and click Allow.

**Claude Code / Cowork plugin:** install from the Plugins UI when listed, or test locally:

```bash
claude --plugin-dir .
```

Then run `/mcp`, authenticate **lawdiver-tax**, and try:

> Using LawDiver Tax, is Rev. Rul. 99-7 still good law?

## Authentication

- **Preferred (claude.ai):** OAuth through the connector (no key paste).
- **Claude Code / other clients:** `ld_tax_` API key — see https://lawdiver.com/products/tax

Create an account at https://lawdiver.com if you do not already have one.

## Documentation

- Product: https://lawdiver.com/products/tax
- Claude Tax MCP setup: https://lawdiver.com/connectors/connect-claude-tax
- ChatGPT Tax setup: https://lawdiver.com/connectors/connect-chatgpt-tax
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
