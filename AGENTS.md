# AGENTS.md

This file provides guidance for AI coding agents (Antigravity, OpenAI Codex, Claude Code, Cursor) working in `prevue-mcp`.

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
- The hosted Cloudflare Worker source code stays private in the Prevue application repository.

## Key Files

- `server.json` — Official MCP Registry manifest (`io.github.SPACIO-TECHTONICS/prevue-mcp`).
- `README.md` — Public documentation, quick-connect snippets, and tool overview.
- `REVIEWER_GUIDE.md` — Cold-start testing steps and OAuth/security notes for marketplace reviewers.
- `RELEASING.md` — Checklist for version bumps and publishing to the Official MCP Registry.
- `docs/privacy.md` — Privacy policy for Prevue MCP.
- `docs/tools.md` — Public reference of available MCP tools.
- `assets/logo.svg` — Official 512×512 square transparent logo.
- `package.json` — Repository metadata and `validate` script.

## Common Commands

```powershell
# Validate server.json parses cleanly
npm run validate

# Tag and push to trigger automated GitHub Actions OIDC publish
git tag v1.2.0
git push origin v1.2.0

# Publish manually (if needed)
npx @modelcontextprotocol/publisher publish
```

## Versioning & Release Rule

**Always bump the version every time you push a commit to `main`:**
1. Update `version` in both `server.json` and `package.json` using semantic versioning (`MAJOR.MINOR.PATCH`).
2. Commit and push the change to `main`.
3. Create and push the matching version tag to trigger `.github/workflows/publish-mcp.yml`:
   ```powershell
   git tag v<X.Y.Z>
   git push origin v<X.Y.Z>
   ```
4. Sync the matching version in the 4 client plugin repositories when tool definitions or metadata change.

## Rules & Guardrails

- Never commit secrets, OAuth tokens, API keys, or private Worker source code.
- Do not add client-specific plugin manifests (`.mcp.json`, `plugin.json`, `mcp_config.json`, `.codex-plugin/`, `.claude-plugin/`, `.cursor-plugin/`) to this repository — put them in the matching `prevue-plugin-*` repository.
- Keep `server.json` version synchronized with the 4 client plugin repositories.
- Keep `notion-mcp-server/` ignored in `.gitignore` (local reference only).
- Update `docs/tools.md` and `README.md` whenever Prevue MCP tools change.
