# Prevue MCP Server — BIM & 3D Model Review for AI Agents

Official remote Model Context Protocol (MCP) server hub and registry metadata for **[Prevue](https://prevue.spaciotechtonics.info)** by **Spacio Techtonics**.

Prevue MCP is a **hosted remote MCP server** using **OAuth 2.0 over HTTPS**. No local server setup, Docker container, or API key is required.

- **Version:** `v1.2.0`
- **Registry ID:** `io.github.SPACIO-TECHTONICS/prevue-mcp`
- **Streamable HTTP Endpoint (canonical):** `https://prevue.spaciotechtonics.info/mcp`
- **Documentation:** `https://prevue.spaciotechtonics.info/docs`
- **Privacy Policy:** `https://prevue.spaciotechtonics.info/privacy` ([docs/privacy.md](docs/privacy.md))
- **Reviewer Guide:** [REVIEWER_GUIDE.md](REVIEWER_GUIDE.md)
- **Tool Reference:** [docs/tools.md](docs/tools.md)
- **Release Guide:** [RELEASING.md](RELEASING.md)
- **License:** GPL-3.0 (see [LICENSE](LICENSE))

---

## Official Client Plugins

| Client | Repository |
| :--- | :--- |
| **Google Antigravity (AGY)** | [SPACIO-TECHTONICS/prevue-plugin-antigravity](https://github.com/SPACIO-TECHTONICS/prevue-plugin-antigravity) |
| **OpenAI Codex** | [SPACIO-TECHTONICS/prevue-plugin-codex](https://github.com/SPACIO-TECHTONICS/prevue-plugin-codex) |
| **Claude Code** | [SPACIO-TECHTONICS/prevue-plugin-claude-code](https://github.com/SPACIO-TECHTONICS/prevue-plugin-claude-code) |
| **Cursor** | [SPACIO-TECHTONICS/prevue-plugin-cursor](https://github.com/SPACIO-TECHTONICS/prevue-plugin-cursor) |

---

## Quick Connect

### VS Code / GitHub Copilot (`.vscode/mcp.json`)
```json
{
  "servers": {
    "prevue_mcp": {
      "type": "http",
      "url": "https://prevue.spaciotechtonics.info/mcp"
    }
  }
}
```

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "prevue_mcp": {
      "url": "https://prevue.spaciotechtonics.info/mcp"
    }
  }
}
```

### Claude / OpenAI Codex
Add `https://prevue.spaciotechtonics.info/mcp` as a remote MCP connector and complete the OAuth 2.0 sign-in prompt.

---

## Capabilities

Supported formats: **Revit (`.rvt`)**, **Rhino (`.3dm`)**, **SketchUp (`.skp`)**, **IFC (`.ifc`)**, **DXF**, **DWG**, and **GLB**.

| Category | Tools |
| :--- | :--- |
| **Model & Project Management** | `list_projects`, `open_model`, `link_model`, `unlink_model`, `align_model`, `get_active_model`, `list_rooms`, `navigate_home` |
| **Clash, Clearance & Takeoffs** | `detect_geometric_clashes`, `check_minimum_clearance`, `calculate_quantity_takeoffs`, `measure_between_points`, `audit_geometry` |
| **Visibility & Sections** | `set_visibility_by_criteria`, `filter_by_storey`, `set_clipping_plane`, `set_section_box`, `toggle_datums`, `toggle_sheets_mode` |
| **Camera & Display** | `set_camera_view`, `focus_element`, `zoom_extents`, `set_view_style`, `set_color_mode`, `set_sun_position`, `toggle_ambient_occlusion`, `set_viewport_layout`, `capture_viewport` |
| **Issues, Markups & Exports** | `create_issue`, `list_issues`, `manage_issue`, `create_markup`, `export_markup_pdf`, `export_markup_bcf`, `export_ifc`, `export_section_dxf` |
| **Session & Automation** | `batch_execute`, `history_action`, `toggle_panel`, `set_theme`, `manage_sharing` |

---

## Example Prompts

- *"Inspect the active model and report total object count, units, rooms, and unassigned materials."*
- *"Run clash detection between `Structure` and `MEP` layers with a `0.05` m tolerance."*
- *"Find the minimum headroom clearance between `Stair` and `Beam` layers."*
- *"Calculate concrete and slab quantity takeoffs without needing BIM metadata."*
- *"Isolate Level 1, cut a section plane there, and capture a viewport snapshot."*
- *"Export all current review markups and viewpoints as a BCF 2.1 archive."*

---

## License

This repository (registry manifest, documentation, and templates) is licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for details.
