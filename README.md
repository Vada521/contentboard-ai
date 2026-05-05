# Контент Борд Skills для Claude

Готовые [Claude Skills](https://docs.claude.com/en/docs/skills) для работы с [Контент Бордом](https://app.contentboard.ru) — сервисом аналитики SMM (Instagram, TikTok, YouTube, VK).

Skill'ы работают поверх **MCP-коннектора Контент Борд** — учат Claude / Cursor / Codex / любого MCP-агента **как правильно** использовать инструменты сервиса для типичных задач (анализ конкурентов, поиск идей, разбор видео).

> Note: README есть на уровне репозитория — для людей которые приходят на GitHub. Внутри самой папки skill (например `contentboard/`) README **намеренно нет** — это требование Claude Skills spec.

## Доступные skills

| Skill | Что делает | Триггер-фразы |
|-------|------------|---------------|
| [`contentboard/`](./contentboard/) | Workflow для анализа SMM-контента | "проанализируй блогера", "найди вирусные reels", "разбери видео" |

## Установка

### Claude Desktop / claude.ai

```bash
# Скачай skill
git clone https://github.com/Vada521/contentboard-ai.git
cd skills/contentboard
zip -r contentboard.zip .

# Или скачай готовый zip из Releases:
# https://github.com/Vada521/contentboard-ai/releases
```

Затем в Claude.ai → **Settings → Capabilities → Skills → Upload skill** → загрузи zip.

### Через npx (для Claude Code, Cursor, Codex)

```bash
npx skills add Vada521/contentboard-ai/contentboard
```

### Через Claude Agent SDK

См. документацию: https://docs.claude.com/en/docs/skills/api

## Зависимости

Skill **требует подключенный MCP-коннектор Контент Борд**:

```
URL: https://mcp.contentboard.ru
```

Без коннектора skill знает только что делать, но не имеет доступа к данным. Подключи коннектор через настройки Claude/Cursor/Codex.

## Лицензия

MIT — свободно для модификации и форков.

## Поддержка

- Issues: https://github.com/Vada521/contentboard-ai/issues
- Документация: https://app.contentboard.ru/integrations
- Контакт: maks.skripchenkov@yandex.ru
