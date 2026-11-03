---
name: setup
description: Guide the user through authenticating the LawDiver Tax MCP connector bundled with this plugin. Use when the plugin is newly installed, Tax tools fail with auth errors, or the user asks how to connect LawDiver Tax.
---

# Set up LawDiver Tax (Claude Code / Cowork)

This plugin bundles a remote MCP connector at `https://lawdiver.com/mcp/tax`. It ships **no API keys**. Authenticate with OAuth after install.

This is the **Tax** connector, not the caselaw LawDiver connector at `/mcp`.

## Prerequisites

- A LawDiver account (free signup at https://lawdiver.com)
- Claude Code, or Cowork with plugins enabled

## Claude Code

1. Confirm the plugin is enabled (`/plugin` → Installed, or `claude plugin list`).
2. Run `/mcp`, select the **lawdiver-tax** server from this plugin, and choose **Authenticate**.
3. Complete LawDiver sign-in in the browser and allow access.
4. Confirm tools appear: `tax_search`, `tax_retrieve`, `get_tax_case`, `get_tax_treaty`, `check_tax_authority`.

## Cowork

1. Install or enable the LawDiver Tax plugin from Customize → Plugins.
2. When prompted to connect the connector, complete LawDiver OAuth sign-in.
3. Manage the connector from the plugin’s connector page if you need to re-auth.

## Verify

Ask: “Using LawDiver Tax, is Rev. Rul. 99-7 still good law?” Claude should call `check_tax_authority` (and related tools) and answer from tool results only.

## Re-authenticate

- Claude Code: `/mcp` → lawdiver-tax → clear auth / re-authenticate.
- Cowork: sign out and back in from the plugin connector page.

## Do not

- Paste long-lived `ld_tax_` API keys into chat unless the user explicitly chooses the manual header flow documented at https://lawdiver.com/products/tax
- Point this plugin at `https://lawdiver.com/mcp` (that is caselaw LawDiver)
- Claim tools work before authentication succeeds
