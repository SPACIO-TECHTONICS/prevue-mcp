# Privacy Policy — Prevue MCP Server

**Effective Date:** December 21, 2026  
**Publisher:** Spacio Techtonics (`https://prevue.spaciotechtonics.info`)

## 1. Overview

The Prevue MCP Server (`https://prevue.spaciotechtonics.info/mcp`) connects compatible AI agents (such as Claude, OpenAI Codex, Google Antigravity, Cursor, and VS Code) to your authenticated Prevue 3D and BIM review session.

This policy explains what data is accessed, how it is handled, and how you can revoke access.

## 2. Authentication & Access Control

- All requests require **HTTPS** and **OAuth 2.0** authentication tied to your Prevue account (Google Sign-In).
- The MCP server does not provide guest access.
- Access tokens are scoped to your authenticated user identity and expire according to our OAuth token policy.
- You can disconnect or revoke MCP access at any time from your Prevue account or connected AI client settings.

## 3. Data Processed by MCP Tools

When you invoke a tool through your AI client, the Prevue MCP server processes only the data required to fulfill that request:

- **Project & Model Metadata:** Saved project IDs, model names, layer lists, units, bounding boxes, materials, room tags, and geometry health metrics.
- **Analysis Results:** Clash detection points, minimum clearance measurements, point-to-point distances, and quantity takeoffs computed from the active model.
- **Viewport Snapshots:** Base64 images captured from your active 3D viewport when you explicitly call `capture_viewport`.
- **Markups & Issues:** Review comments, pin coordinates, camera positions, 2D annotations, and exported BCF/PDF/IFC/DXF files created or read on your behalf.
- **Sharing Permissions:** Read or updated only when you explicitly request changes through `manage_sharing`.

## 4. Data Storage & Retention

- Prevue stores your saved projects, issues, markups, and OAuth session records in encrypted cloud infrastructure (Supabase and Cloudflare Workers KV).
- The Prevue MCP server does **not** sell your data or use your 3D models, markups, or project metadata to train AI models.
- Transient metadata caches (for example, active model metadata) are short-lived and expire automatically.

## 5. Third-Party AI Clients

When you connect an AI client (for example, Anthropic Claude, OpenAI Codex, or Google Antigravity) to Prevue MCP, tool responses returned to that client are governed by that client's own privacy policy and data retention terms.

## 6. Security

- All transport is encrypted via TLS (HTTPS).
- OAuth 2.0 authorization metadata is published at standard `.well-known` endpoints on `prevue.spaciotechtonics.info`.
- Destructive or permission-changing actions (such as deleting issues or changing project sharing) should only be performed with explicit user confirmation.

## 7. Contact

For privacy questions, data deletion requests, or security reports, contact **Spacio Techtonics** via:

- Website: [https://prevue.spaciotechtonics.info](https://prevue.spaciotechtonics.info)
- Repository Issues: [https://github.com/SPACIO-TECHTONICS/prevue-mcp/issues](https://github.com/SPACIO-TECHTONICS/prevue-mcp/issues)
