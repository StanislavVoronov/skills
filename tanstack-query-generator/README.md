# TanStack Query Generator

Навык генерирует TypeScript-типы, функции запросов и хуки TanStack Query из OpenAPI YAML и использует HTTP-клиент проекта.

## Пример промпта

```text
Сгенерируй TypeScript-типы, функции запросов и хуки TanStack Query по `openapi.yml`. Используй `import { api } from '@demo/api'`. Сохрани результат в `src/requests/`.
```

В своём проекте подставь путь к схеме и пакет, из которого импортируется `api`. Если папка не указана, навык использует `src/requests/`.

Если навык доступен в проекте, Codex может выбрать его по описанию задачи. Для явного запуска добавь `$tanstack-query-generator` первой строкой.
