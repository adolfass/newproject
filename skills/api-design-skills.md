# API Design Skills for Agents

## Цель
Создавать API, которые легко расширять, сложно сломать и приятно использовать.

---

## Ключевые принципы

### 1. Ресурсная ориентированность (для REST)

- Используйте существительные, а не глаголы: `/users` вместо `/getUsers`
- HTTP методы:
  - `GET` – чтение
  - `POST` – создание
  - `PUT`/`PATCH` – обновление
  - `DELETE` – удаление
- Коды ответов:
  - `200` OK
  - `201` Created
  - `400` Bad Request
  - `401` Unauthorized
  - `403` Forbidden
  - `404` Not Found
  - `422` Unprocessable Entity
  - `429` Too Many Requests
  - `500` Internal Error

---

### 2. Безопасность по умолчанию

- Всегда валидируйте и санируйте входные данные
- Используйте параметризованные запросы или ORM для защиты от SQL-инъекций
- Реализуйте rate limiting и аутентификацию (OAuth2, JWT с коротким TTL)

---

### 3. Гибкость и обратная совместимость

- Версионируйте API через URL (`/v1/users`) или заголовок `Accept`
- Никогда не удаляйте и не меняйте сигнатуру публичного поля без деприкации (как минимум на 2 мажорные версии)
- Используйте `enum` строки, а не целые числа – проще расширять

---

### 4. Документация и контракты

- OpenAPI (Swagger) для REST
- Protobuf для gRPC
- Schema Definition Language для GraphQL
- Генерируйте клиентские SDK и моки из спецификации

---

## Антипаттерны

| Ошибка | Как правильно |
|--------|---------------|
| Возвращать `200 OK` с телом `{"error": "..."}` | Используйте соответствующие коды ошибок (4xx, 5xx) |
| Использовать GET для изменения состояния | GET только для чтения, изменение через POST/PUT/DELETE |
| Прокидывать stack trace клиенту | Возвращайте безопасные сообщения об ошибках |
| Хранить JWT в localStorage | Используйте httpOnly cookies |

---

## Инструменты

| Категория | Инструменты |
|-----------|-------------|
| **Валидация** | JSON Schema, Pydantic, Joi, Zod |
| **Документация** | Swagger UI, ReDoc, GraphQL Playground |
| **Тестирование** | Postman/Newman, Pact (consumer-driven contracts) |
| **Rate Limiting** | express-rate-limit, redis, nginx limit_req |

---

## Пример (REST + OpenAPI)

```yaml
openapi: 3.0.0
info:
  title: User API
  version: 1.0.0

paths:
  /users/{id}:
    get:
      summary: Get user by ID
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: integer }
      responses:
        200:
          description: User object
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        404:
          description: Not found

  /users:
    post:
      summary: Create user
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [name, email]
              properties:
                name: { type: string }
                email: { type: string, format: email }
      responses:
        201:
          description: User created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'

components:
  schemas:
    User:
      type: object
      properties:
        id: { type: integer }
        name: { type: string }
        email: { type: string }
        createdAt: { type: string, format: date-time }
```

---

## Формат ошибок

Единый формат для всех ошибок:

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid input data",
  "details": [
    {
      "field": "email",
      "message": "Must be a valid email address"
    }
  ]
}
```

---

## Пагинация

Поддерживайте пагинацию для списков:

```http
GET /users?limit=20&offset=0
```

Ответ:
```json
{
  "data": [...],
  "pagination": {
    "total": 150,
    "limit": 20,
    "offset": 0,
    "hasMore": true
  }
}
```

---

## Чек-лист перед сдачей API

- [ ] Все эндпоинты покрыты валидацией
- [ ] Реализована пагинация для списков
- [ ] Ошибки возвращаются в едином формате
- [ ] Есть rate limiter (минимум на публичных эндпоинтах)
- [ ] Написаны интеграционные тесты на успешные и ошибочные сценарии
- [ ] API документация актуальна и доступна
- [ ] Версионирование настроено

---

## Best Practices

### 1. Используйте множественное число для ресурсов
```
✅ /users
❌ /user
```

### 2. Вложенные ресурсы
```
✅ /users/123/orders
❌ /userOrders?userId=123
```

### 3. Фильтрация и сортировка
```
GET /users?role=admin&sort=-createdAt&fields=id,name,email
```

### 4. Идемпотентность
Для важных операций (оплата, создание заказа) поддерживайте `Idempotency-Key`:

```http
POST /orders
Idempotency-Key: abc123
```

### 5. HATEOAS (опционально)
```json
{
  "id": 123,
  "name": "John",
  "_links": {
    "self": { "href": "/users/123" },
    "orders": { "href": "/users/123/orders" }
  }
}
```