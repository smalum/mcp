# Smalum MCP для Cursor

Удалённый MCP-сервер [Smalum](https://smalum.ru): облачные диаграммы (BPMN, DFD, Hierarchical Structure, Infrastructure, UML, Mermaid и др.) через агента Cursor.

Нужен тариф **PRO** (или временный gift MCP). Подключение — **OAuth** (ключ в конфиг не копируется). Ручной `sm_mcp_…` из кабинета остаётся запасным путём.

## Установка

1. **Marketplace:** Customize → Install **Smalum** → Connect → вход Smalum → Разрешить.
2. **Deeplink `.ru`:** [добавить MCP](cursor://anysphere.cursor-deeplink/mcp/install?name=smalum&config=eyJ1cmwiOiJodHRwczovL21jcC5zbWFsdW0ucnUvbWNwIn0%3D)  
   **`.io`:** [добавить MCP](cursor://anysphere.cursor-deeplink/mcp/install?name=smalum&config=eyJ1cmwiOiJodHRwczovL21jcC5zbWFsdW0uaW8vbWNwIn0%3D)
3. Вручную в `~/.cursor/mcp.json` только URL: `https://mcp.smalum.ru/mcp` (без Bearer).

Кабинет: [app.smalum.ru/account#account-mcp](https://app.smalum.ru/account#account-mcp).

## Пример промпта

```text
Добавь mcp smalum.ru
```

или после подключения:

```text
Через Smalum MCP создай папку demo и BPMN «оформление заказа». Верни editor url.
```

## Лицензия

MIT — [LICENSE](LICENSE).
