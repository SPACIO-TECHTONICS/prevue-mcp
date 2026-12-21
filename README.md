# Prevue MCP Server — BIM & 3D Model Review for AI Agents

Official Model Context Protocol (MCP) server and agent plugin for **[Prevue](https://prevue.spaciotechtonics.info)** by **Spacio Techtonics**.

Connect **Claude**, **OpenAI Codex**, **Google Antigravity**, **Cursor**, and **VS Code** to review **Revit (`.rvt`)**, **Rhino (`.3dm`)**, **SketchUp (`.skp`)**, **IFC (`.ifc`)**, **DXF**, **DWG**, and **GLB** models directly inside your browser session.

- **Remote Endpoint:** `https://prevue.spaciotechtonics.info/mcp`
- **Authentication:** OAuth 2.0 over HTTPS (no API keys to paste)
- **License:** GPL-3.0 (see [LICENSE](LICENSE))

---

## Quick Install

### Google Antigravity (`agy`)
```powershell
agy plugin install https://github.com/SpacioTechTonics/prevue-mcp
```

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

## Security & Privacy

- All connections use HTTPS and OAuth 2.0 authentication.
- Tool calls act only on your authenticated Prevue account and active browser viewer session.

---

## License

This repository (plugin manifests, documentation, and skills) is licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for details.
