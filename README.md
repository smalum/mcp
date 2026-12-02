# Smalum MCP for Cursor

Remote [Model Context Protocol](https://modelcontextprotocol.io/) server for [Smalum](https://smalum.io) — hybrid diagram editor (text + canvas). Install this plugin, sign in with OAuth, then ask the agent to create or edit cloud diagrams.

**Requires** an active **Smalum PRO** plan (or a temporary MCP gift). Auth is **OAuth** (no API key in `mcp.json`). Manual bearer from the account page remains available as a fallback.

## Install

### Cursor Marketplace (preferred)

1. Open **Customize → Plugins / MCP** (or browse [cursor.com/marketplace](https://cursor.com/marketplace)).
2. Find **Smalum** → **Install** / **Add to Cursor**.
3. When Cursor prompts, **Connect** → sign in at Smalum → **Allow**.

### One-click deeplink

- Zone `.io` (this plugin default):  
  [Add Smalum MCP (.io)](cursor://anysphere.cursor-deeplink/mcp/install?name=smalum&config=eyJ1cmwiOiJodHRwczovL21jcC5zbWFsdW0uaW8vbWNwIn0%3D)
- Zone `.ru`:  
  [Add Smalum MCP (.ru)](cursor://anysphere.cursor-deeplink/mcp/install?name=smalum&config=eyJ1cmwiOiJodHRwczovL21jcC5zbWFsdW0ucnUvbWNwIn0%3D)

Zones do not redirect between each other. Use the zone where your account lives.

### Manual `mcp.json`

Global `~/.cursor/mcp.json` or project `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "smalum": {
      "url": "https://mcp.smalum.io/mcp"
    }
  }
}
```

For `.ru` use `https://mcp.smalum.ru/mcp`. Do **not** put a bearer token here when using OAuth.

## After connect

Try prompts like:

- `Through Smalum MCP: list_workspaces, then create a BPMN diagram for order fulfillment. Return the editor URL.`
- `Пакет диаграмм в облаке Smalum: mkdir architecture, C4 context + DFD level 0. Сначала pick_role.`

Account MCP page: `https://app.smalum.io/account#account-mcp` (or `app.smalum.ru`).

## What this plugin is

| Included | Not included |
|----------|----------------|
| Cursor Plugin manifest + remote MCP URL | Smalum SPA / parser source |
| OAuth remote HTTP MCP | Local stdio server |
| MIT license, logo, install docs | Secrets / API keys |

Product docs: [https://docs.smalum.io](https://docs.smalum.io).

## Local smoke (developers)

```bash
mkdir -p ~/.cursor/plugins/local
cp -R . ~/.cursor/plugins/local/smalum
# Developer: Reload Window → Customize → enable Smalum → Connect → OAuth
```

## License

MIT — see [LICENSE](LICENSE).
