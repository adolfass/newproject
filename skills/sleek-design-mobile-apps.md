# Sleek Design Mobile Apps Skill

## Описание

Навык для дизайна мобильных приложений с помощью AI-инструмента Sleek. Позволяет создавать проекты, генерировать экраны и управлять дизайном через REST API.

**Сайт:** https://sleek.design

---

## Требования

- Аккаунт Sleek Pro или выше
- API-ключ в переменной окружения `SLEEK_API_KEY`
- Сетевой доступ только к `https://sleek.design`

---

## Получение API-ключа

1. Перейдите на https://sleek.design/dashboard/api-keys
2. Создайте ключ с нужными scopes (полное значение показывается один раз)
3. Сохраните в `SLEEK_API_KEY`

### Scopes ключа

| Scope | Описание |
|-------|----------|
| `projects:read` | Чтение проектов |
| `projects:write` | Создание/удаление проектов |
| `components:read` | Чтение компонентов |
| `chats:read` | Статус чатов |
| `chats:write` | Отправка сообщений чату |
| `screenshots` | Скриншоты компонентов |

---

## Базовая информация об API

- **Base URL:** `https://sleek.design`
- **Auth:** `Authorization: Bearer $SLEEK_API_KEY`
- **Content-Type:** `application/json`
- **CORS:** Включён на всех `/api/v1/*`

---

## Все эндпоинты

| Method | Path | Scope | Описание |
|--------|------|-------|----------|
| `GET` | `/api/v1/projects` | `projects:read` | Список проектов |
| `POST` | `/api/v1/projects` | `projects:write` | Создать проект |
| `GET` | `/api/v1/projects/:id` | `projects:read` | Получить проект |
| `DELETE` | `/api/v1/projects/:id` | `projects:write` | Удалить проект |
| `GET` | `/api/v1/projects/:id/components` | `components:read` | Список компонентов |
| `GET` | `/api/v1/projects/:id/components/:componentId` | `components:read` | Получить компонент |
| `POST` | `/api/v1/projects/:id/chat/messages` | `chats:write` | Отправить сообщение чату |
| `GET` | `/api/v1/projects/:id/chat/runs/:runId` | `chats:read` | Статус выполнения |
| `POST` | `/api/v1/screenshots` | `screenshots` | Скриншот компонента |

---

## Эндпоинты

### Проекты

#### Список проектов
```http
GET /api/v1/projects?limit=50&offset=0
Authorization: Bearer $SLEEK_API_KEY
```

Ответ `200`:
```json
{
  "data": [
    {
      "id": "proj_abc",
      "name": "My App",
      "slug": "my-app",
      "createdAt": "2026-01-01T00:00:00Z",
      "updatedAt": "..."
    }
  ],
  "pagination": {
    "total": 12,
    "limit": 50,
    "offset": 0
  }
}
```

#### Создать проект
```http
POST /api/v1/projects
Authorization: Bearer $SLEEK_API_KEY
Content-Type: application/json

{
  "name": "My New App"
}
```

#### Получить / Удалить проект
```http
GET /api/v1/projects/:projectId
DELETE /api/v1/projects/:projectId → 204 No Content
```

---

### Компоненты

#### Список компонентов
```http
GET /api/v1/projects/:projectId/components?limit=50&offset=0
Authorization: Bearer $SLEEK_API_KEY
```

Ответ `200`:
```json
{
  "data": [
    {
      "id": "cmp_xyz",
      "name": "Hero Section",
      "activeVersion": 3,
      "versions": [{
        "id": "ver_001",
        "version": 1,
        "code": "...",
        "createdAt": "..."
      }],
      "createdAt": "...",
      "updatedAt": "..."
    }
  ],
  "pagination": {
    "total": 5,
    "limit": 50,
    "offset": 0
  }
}
```

#### Получить компонент
```http
GET /api/v1/projects/:projectId/components/:componentId
Authorization: Bearer $SLEEK_API_KEY
```

---

### Чат — Отправить сообщение

Основное действие для генерации экранов.

```http
POST /api/v1/projects/:projectId/chat/messages?wait=false
Authorization: Bearer $SLEEK_API_KEY
Content-Type: application/json

{
  "message": {
    "text": "Add a pricing section with three tiers"
  },
  "imageUrls": ["https://example.com/ref.png"],
  "target": {
    "screenId": "scr_abc"
  }
}
```

| Поле | Обязательно | Описание |
|------|-------------|----------|
| `message.text` | Да | Текст запроса (мин. 1 символ) |
| `imageUrls` | Нет | HTTPS URL для визуального контекста |
| `target.screenId` | Нет | ID экрана для редактирования |
| `?wait=true/false` | Нет | Синхронный режим (по умолчанию false) |
| `idempotency-key` | Нет | Заголовок для безопасных повторных отправок |

#### Ответ — async (wait=false)
Status `202 Accepted`:
```json
{
  "data": {
    "runId": "run_111",
    "status": "queued",
    "statusUrl": "/api/v1/projects/proj_abc/chat/runs/run_111"
  }
}
```

#### Ответ — sync (wait=true)
Блокирует до **300 секунд**:
```json
{
  "data": {
    "runId": "run_111",
    "status": "completed",
    "result": {
      "assistantText": "I added a pricing section with...",
      "operations": [
        {
          "type": "screen_created",
          "screenId": "scr_xyz",
          "screenName": "Pricing",
          "componentId": "cmp_xyz"
        }
      ]
    }
  }
}
```

---

### Чат — Проверка статуса

```http
GET /api/v1/projects/:projectId/chat/runs/:runId
Authorization: Bearer $SLEEK_API_KEY
```

**Жизненный цикл статуса:** `queued` → `running` → `completed | failed`

**Polling:** начните с интервала 2с, после 10с увеличьте до 5с, таймаут через 5 минут.

---

### Скриншоты

```http
POST /api/v1/screenshots
Authorization: Bearer $SLEEK_API_KEY
Content-Type: application/json

{
  "componentIds": ["cmp_xyz", "cmp_abc"],
  "projectId": "proj_abc",
  "format": "png",
  "scale": 2,
  "gap": 40,
  "padding": 40,
  "background": "transparent"
}
```

| Поле | По умолчанию | Описание |
|------|--------------|----------|
| `format` | `png` | `png` или `webp` |
| `scale` | `2` | 1–3 (device pixel ratio) |
| `gap` | `40` | Пиксели между компонентами |
| `padding` | `40` | Отступы со всех сторон |
| `background` | `transparent` | Любой CSS цвет |
| `showDots` | `false` | Точечная сетка на фоне |

Ответ: бинарные данные `image/png` или `image/webp`.

---

## Ошибки

### HTTP ошибки API

| HTTP | Code | Описание |
|------|------|----------|
|