# Marketplace Reviewer Guide — Prevue 3D CAD/BIM

## Endpoints & Links
- **Streamable HTTP endpoint (canonical):** `https://prevue.spaciotechtonics.info/mcp`
- **SSE endpoint (legacy):** `https://prevue.spaciotechtonics.info/sse`
- **Documentation:** `https://github.com/SPACIO-TECHTONICS/prevue-mcp#readme`
- **Privacy Policy:** `https://prevue.spaciotechtonics.info/privacy` (also in [`docs/privacy.md`](docs/privacy.md))

## How to Test Cold Start
1. Open [https://prevue.spaciotechtonics.info](https://prevue.spaciotechtonics.info) in a desktop browser and sign in with Google.
2. Open any `.3dm`, `.ifc`, `.rvt`, or `.skp` model.
3. In your AI client (signed in with the same Google account), call:
   - `get_active_model`
   - `calculate_quantity_takeoffs` with `{ "groupBy": "layer" }`
   - `capture_viewport`
4. If no model is open in the browser, `prevue_mcp` lists your account models with clickable `https://prevue.spaciotechtonics.info/?project=<id>` links and asks you to open one to proceed.

## Security & Safety Notes
- **OAuth 2.1 + PKCE (`S256`):** Supports DCR, CIMD, rotating refresh tokens, revocation (`/oauth/revoke`), and RFC 8707 resource indicators. Pre-trusted HTTPS client domains and loopback URLs proceed directly; other HTTPS redirect URLs require explicit user trust confirmation on the consent page.
- **Rate limiting:** 50 requests / 10s per IP on API routes; 4 handshakes / 10s per IP on `/sse`.
- **Batch guardrails:** `batch_execute` blocks `unlink_model`, `navigate_home`, and nested `batch_execute` calls so destructive actions always require a direct call.
- **No stored secrets:** Credentials stay in Cloudflare Worker secrets (`MCP_OAUTH_SECRET`).
