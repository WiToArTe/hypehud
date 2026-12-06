<p align="center"><img src="docs/img/logo.svg" width="96" alt="HypeHUD logo"></p>

<h1 align="center">HypeHUD for UEFN</h1>

<p align="center"><b>Visual UI editor + MCP server for Unreal Editor for Fortnite.</b><br>
Design HUDs, menus, shops and buttons for your Fortnite island and send them to UEFN in one click as real Widget Blueprints with Verse fields — by hand or with your AI.</p>

<p align="center">
  <a href="https://hypehud.com/descargar/"><b>Download for Windows (free)</b></a> ·
  <a href="https://hypehud.com/">Website</a> ·
  <a href="https://hypehud.com/guides/how-to-make-ui-in-uefn/">How to make UI in UEFN</a> ·
  <a href="https://hypehud.com/guides/uefn-ui-with-ai/">UEFN UI with AI</a>
</p>

![HypeHUD editor with a Fortnite-style shop](docs/img/editor-tienda.webp)

## What it does

- **Visual editor for UEFN UI**: layers (shapes, texts, images, groups, buttons) on a 1920×1080 artboard, Fortnite-style templates and an icon library.
- **Send to UEFN**: bakes the art to PNG and builds, inside your open UEFN project, the **Widget Blueprint**, its textures and **reusable button widgets** (hover/pressed states, sounds, controller and keyboard input).
- **Verse fields out of the box**: bind texts (`message`), images (`texture`), visibility (`logic`) and button clicks (events), then show it from Verse with `GetPlayerUI[Player].AddWidget(WBP_Name{})`.
- **Safe re-exports**: sending a design again updates the same Widget Blueprint, so your Verse keeps compiling.
- **No plugins in your island**: talks to UEFN through unreal-mcp, which ships with UEFN.
- **Your AI designs with you**: a local MCP server lets Claude Code, OpenAI Codex, Gemini CLI, Cursor or VS Code create, render and export UEFN UI.
- **Team mode**: real-time collaboration and cloud designs (Premium).

![In-game HUD made with HypeHUD](docs/img/hud-mochila.webp)

## MCP server (for AI assistants)

When the HypeHUD desktop app is running it serves MCP over HTTP at `http://127.0.0.1:9310/mcp` under the name **`hypehud`**.

| Client | Setup |
|---|---|
| Claude Code | `claude mcp add --scope user --transport http hypehud http://127.0.0.1:9310/mcp` |
| OpenAI Codex | `codex mcp add hypehud --url http://127.0.0.1:9310/mcp` |
| Gemini CLI | `gemini mcp add --scope user --transport http hypehud http://127.0.0.1:9310/mcp` |
| Cursor | `~/.cursor/mcp.json` → `{ "mcpServers": { "hypehud": { "url": "http://127.0.0.1:9310/mcp" } } }` |
| VS Code (Copilot) | `.vscode/mcp.json` → `{ "servers": { "hypehud": { "type": "http", "url": "http://127.0.0.1:9310/mcp" } } }` |

### Tools

| Tool | What it does |
|---|---|
| `hypehud_list_designs` / `hypehud_get_design` | List designs and read a design's layer tree |
| `hypehud_get_selection` | What the user has open and selected in the editor |
| `hypehud_create_design` / `hypehud_set_artboard` | Create a design, change its name, size or UEFN folder |
| `hypehud_add_layers` / `hypehud_update_layers` / `hypehud_delete_layers` | Build and edit layers (with presets, nested children and Verse bindings) |
| `hypehud_duplicate_layers` / `hypehud_reorder_layer` | Duplicate layers and change their Z order |
| `hypehud_render` | Render a PNG of the design so the AI can look at it |
| `hypehud_list_presets` / `hypehud_list_icons` | Templates and icon library |
| `hypehud_import_image` / `hypehud_list_assets` | Import images (path, URL or base64) |
| `hypehud_uefn_status` | Check that UEFN is open with unreal-mcp |
| `hypehud_export` / `hypehud_export_status` | Export to UEFN as a Widget Blueprint and follow its progress |

Example prompts: *"Make a Fortnite-style shop with 6 item cards, a coins counter and a close button, then send it to UEFN"*, *"Create a HUD with a health bar, a round timer and a kill feed"*.

## Plans

- **Free**: the whole editor, 2 sends to UEFN and 50 AI actions per day, 1 device.
- **Premium** (€9.50/month or €95/year, VAT included): no practical daily caps, cloud designs, team mode, community templates, 2 devices.

Accounts have no passwords: you sign in with a code sent to your email.

## Requirements

Windows 10/11 and UEFN with unreal-mcp enabled (Edit > Editor Preferences > Model Context Protocol).

---

HypeHUD is a closed-source desktop app; this repository holds its public documentation. Issues and feature requests are welcome here.
HypeHUD is not affiliated with Epic Games. Fortnite and Unreal Editor for Fortnite are trademarks of Epic Games, Inc.
