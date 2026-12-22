# Releasing Prevue MCP

Follow this checklist when publishing a new version of the Prevue MCP specification or tool list.

## 1. Update `server.json`
1. Bump `version` in `server.json` using semantic versioning (`MAJOR.MINOR.PATCH`).
2. Confirm `remotes[0].url` points to `https://prevue.spaciotechtonics.info/mcp`.
3. Update `README.md` if tools were added, removed, or renamed.

## 2. Publish to the Official MCP Registry
```powershell
npx @modelcontextprotocol/publisher publish
```

## 3. Sync Client Plugin Repositories
Update the `version` and tool descriptions (if changed) in each plugin repository:
- `prevue-plugin-antigravity`
- `prevue-plugin-codex`
- `prevue-plugin-claude-code`
- `prevue-plugin-cursor`

## 4. Verify Endpoint
- Confirm `https://prevue.spaciotechtonics.info/mcp` responds and accepts authenticated requests.
