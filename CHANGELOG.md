# Changelog

All notable changes to `prevue-mcp` are documented in this file.

## [1.3.0] - 2026-12-30

### Added
- Expanded Prevue MCP documentation and harness plugins to 62 tools and 18 skills.
- Added saved 3D views support (`list_saved_views`, `restore_saved_view`, `assign_media_to_saved_view`) and the `prevue-saved-views` skill.
- Added 6 workflow skills across all 4 harness plugin repos (`prevue-clash-to-issues`, `prevue-panorama-drive`, `prevue-qto-report`, `prevue-room-setup`, `prevue-sheet-qa`, `prevue-sun-study`).

## [1.2.0] - 2026-12-22

### Added
- Published Official MCP Registry manifest (`server.json`) under `io.github.SPACIO-TECHTONICS/prevue-mcp`.
- Added GitHub Actions OIDC publishing workflow (`.github/workflows/publish-mcp.yml`) and CI validation workflow (`.github/workflows/ci.yml`).
- Added documentation (`README.md`, `REVIEWER_GUIDE.md`, `RELEASING.md`, `CLAUDE.md`, `AGENTS.md`, `docs/tools.md`, `docs/privacy.md`).
- Added 1:1 logo assets (`assets/logo.svg`, `assets/logo-plate.svg`, `assets/logo-400.png`).
- Split client-specific plugins into dedicated repositories: `prevue-plugin-antigravity`, `prevue-plugin-codex`, `prevue-plugin-claude-code`, and `prevue-plugin-cursor`.
