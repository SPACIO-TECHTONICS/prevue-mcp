# Prevue MCP Tool Reference

Endpoint: `https://prevue.spaciotechtonics.info/mcp` (Streamable HTTP, OAuth 2.0)

## Model & Project Management

| Tool | Description |
| :--- | :--- |
| `list_projects` | List saved cloud projects and currently loaded/linked 3D models. |
| `open_model` | Open a 3D model by cloud `projectId` or direct URL (`.3dm`, `.ifc`, `.skp`, `.rvt`, `.dxf`, `.dwg`, `.glb`). |
| `link_model` | Link and federate an additional 3D model into the open scene. |
| `unlink_model` | Unload and unlink a federated model by `modelId`. |
| `align_model` | Align a linked model using position/rotation or 3-point pairs. |
| `get_active_model` | Inspect metadata, layers, units, bounding box, object count, and materials. |
| `list_rooms` | List extracted room/space tags (name, number, area, volume, level, department). |
| `navigate_home` | Unload the active model and return to the Prevue Home screen. |

## Clash, Clearance & Takeoffs

| Tool | Description |
| :--- | :--- |
| `detect_geometric_clashes` | Detect and highlight collisions between two layer groups with optional tolerance. |
| `check_minimum_clearance` | Find the shortest 3D surface clearance distance between two layer groups. |
| `calculate_quantity_takeoffs` | Calculate surface area, solid volume, and object counts directly from 3D geometry. |
| `measure_between_points` | Calculate 3D, horizontal (`deltaXY`), and vertical (`deltaZ`) distances between two points. |
| `audit_geometry` | Audit geometry health (unassigned materials, vertex/face counts, layer metrics). |

## Visibility & Sections

| Tool | Description |
| :--- | :--- |
| `set_visibility_by_criteria` | Isolate, hide, show, or ghost elements by material, elevation, layer, BIM attributes, or zone. |
| `filter_by_storey` | Isolate, show, or hide geometry by building storey name. |
| `set_clipping_plane` | Create, flip, or clear horizontal section clipping planes by elevation or storey. |
| `set_section_box` | Fit the 3D section box to selection, reset it, or clear clipping planes. |
| `toggle_datums` | Show or hide 3D level reference planes and structural grid lines. |
| `toggle_sheets_mode` | Toggle 2D Revit Sheets viewer mode or list available sheets. |

## Camera & Display

| Tool | Description |
| :--- | :--- |
| `set_camera_view` | Set projection (`Perspective`, `Parallel`, `Orthographic`) or preset view (`Top`, `Front`, `Isometric`, `Walk`, etc.). |
| `focus_element` | Animate the camera smoothly to world coordinates or a layer bounding box. |
| `zoom_extents` | Frame the full bounding box of all loaded models. |
| `set_view_style` | Switch display presets (`Arctic`, `Shaded`, `Colors Only`, `X-Ray`, `Realistic`), shadows, and outlines. |
| `set_color_mode` | Switch coloring between authentic materials and BIM category colors. |
| `set_sun_position` | Configure sun shadows, solar hour, month, and day. |
| `toggle_ambient_occlusion` | Enable, disable, or adjust ambient occlusion intensity. |
| `set_viewport_layout` | Switch between 1 (single), 2 (split), or 4 (quad) viewports. |
| `capture_viewport` | Take a live base64 snapshot of the active 3D viewport. |

## Issues, Markups & Exports

| Tool | Description |
| :--- | :--- |
| `create_issue` | Log a punch-list comment or issue with pin, camera, and target XYZ coordinates. |
| `list_issues` | List existing review comments and issues (works with `projectId` even without opening a model). |
| `manage_issue` | Update, resolve, reopen, or delete an existing issue. |
| `create_markup` | Place 2D screen annotations (`arrow`, `rect`, `text`) in Prevue. |
| `export_markup_pdf` | Export viewport markups, perspectives, and comments as a PDF report. |
| `export_markup_bcf` | Export 3D issues, viewpoints, and markups as a BCF 2.1 archive (`.bcf`). |
| `export_ifc` | Export the active model or selection as an IFC4 file. |
| `export_section_dxf` | Export the current section cut or floor plan slice as an AutoCAD DXF file. |

## Session & Automation

| Tool | Description |
| :--- | :--- |
| `batch_execute` | Execute multiple tool calls sequentially in a single request (blocks destructive calls). |
| `history_action` | Undo or redo recent viewer edits. |
| `toggle_panel` | Open, close, or toggle viewer panels (`hierarchy`, `comments`, `properties`, `sheets`, `share`, `mcp`). |
| `set_theme` | Switch the UI between `dark` and `light` themes. |
| `manage_sharing` | Inspect or modify project sharing permissions (requires explicit user confirmation). |
