# CLAUDE.md

This file provides guidance for AI coding agents working with this repository.

## Project Overview

This is the public hub and Official MCP Registry repository for the **Prevue MCP Server** (`https://prevue.spaciotechtonics.info/mcp`) by **Spacio Techtonics**.

Prevue MCP is a hosted remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server that lets AI agents review Revit (`.rvt`), Rhino (`.3dm`), SketchUp (`.skp`), IFC, DXF, DWG, and GLB models live in the user's browser session.

## Architecture

```text
AI Client (Claude, Codex, Antigravity, Cursor, VS Code)
        ↓  Streamable HTTP + OAuth 2.1 (PKCE S256)
https://prevue.spaciotechtonics.info/mcp   (hosted Cloudflare Worker)
        ↓  Real-time session bridge
Active Prevue Browser Viewer Tab (https://prevue.spaciotechtonics.info)
```

- **This repository (`prevue-mcp`)** holds the Official MCP Registry manifest (`server.json`), documentation, privacy policy, reviewer guide, and release checklist.
- **Client plugin repositories** live separately so each marketplace gets its own native root layout:
  - `prevue-plugin-antigravity`
  - `prevue-plugin-codex`
  - `prevue-plugin-claude-code`
  - `prevue-plugin-cursor`
- The hosted Cloudflare Worker source code stays in the private Prevue application repository.

## Key Files

- `server.json` — Official MCP Registry manifest (`io.github.SPACIO-TECHTONICS/prevue-mcp`).
- `README.md` — Public documentation, quick-connect snippets, and tool overview.
- `REVIEWER_GUIDE.md` — Cold-start testing steps and OAuth/security notes for marketplace reviewers.
- `RELEASING.md` — Checklist for version bumps and publishing to the Official MCP Registry.
- `docs/privacy.md` — Privacy policy for Prevue MCP.
- `docs/tools.md` — Public reference of available MCP tools.
- `assets/logo.svg` — Official 512×512 square transparent logo.

## Common Commands

```powershell
# Validate server.json parses cleanly
npm run validate

# Publish updated metadata to the Official MCP Registry
npx @modelcontextprotocol/publisher publish
```

## Guardrails

- Never commit secrets, OAuth tokens, API keys, or private Worker source code.
- Keep `server.json` version synchronized with the 4 client plugin repositories.
- Keep `notion-mcp-server/` ignored in `.gitignore` (local reference only).
