# Этап 2: DESIGN — Архитектура и планирование

## Цель
Спроектировать архитектуру решения до написания кода. Задокументировать ключевые решения. Создать план реализации.

---

## Шаг 2.1: C4 Модель архитектуры

**Создать файл `docs/architecture.md`:**

```markdown
# Архитектура системы

## 1. Context Diagram (Уровень 1)

```mermaid
graph TB
    User[Пользователь] --> Frontend
    Frontend --> API[Backend API]
    API --> DB[(База данных)]
    API --> External[Внешние сервисы]
```

**Описание:**
- **User:** [кто использует]
- **Frontend:** [технологии]
- **API:** [основные эндпоинты]
- **DB:** [тип БД]
- **External:** [внешние зависимости]

## 2. Container Diagram (Уровень 2)

```mermaid
graph TB
    subgraph Client
        Web[Web App]
        Mobile[Mobile App]
    end
    
    subgraph Server
        API[API Gateway]
        Auth[Auth Service]
        Core[Core Service]
    end
    
    subgraph Data
        PG[(PostgreSQL)]
        Redis[(Redis)]
    end
    
    Web --> API
    Mobile --> API
    API --> Auth
    API --> Core
    Auth --> PG
    Core --> PG
    Core --> Redis
```

## 3. Component Diagram (Уровень 3)

[Для каждого сервиса — диаграмма компонентов]

## 4. Code Diagram (Уровень 4)

[Только для критически важных классов/модулей]
```

**Когда использовать C4:**

| Уровень | Когда |
|---------|-------|
| Context | Всегда (для понимания системы в целом) |
| Container | Для новых проектов или крупных изменений |
| Component | Для сложных сервисов с множеством модулей |
| Code | Только для критически важных алгоритмов |

---

## Шаг 2.2: ADR (Architectural Decision Records)

**Создать `docs/adr/ADR-001-<название>.md`:**

```markdown
# ADR-001: [Название решения]

## Дата
2026-03-29

## Статус
[Предложено | Принято | Отклонено | Устарело]

## Контекст
[Описание проблемы или ситуации, которая требует решения]

## Решение
[Чёткая формулировка принятого решения]

## Альтернативы
| Вариант | Плюсы | Минусы | Почему не выбран |
|---------|-------|--------|------------------|
| [Вариант A] | ... | ... | ... |
| [Вариант B] | ... | ... | ... |

## Последствия

### Положительные
- [последствие 1]
- [последствие 2]

### Отрицательные
- [последствие 1]
- [последствие 2]

### Риски
- [риск 1]
- [риск 2]

## Ссылки
- [ссылка на документацию]
- [ссылка на issue]
```

**Примеры ADR:**

| Номер | Тема |
|-------|------|
| ADR-001 | Выбор базы данных (PostgreSQL vs MongoDB) |
| ADR-002 | Выбор фреймворка (Express vs Fastify) |
| ADR-003 | Стратегия кэширования (Redis vs in-memory) |
| ADR-004 | Аутентификация (JWT vs сессии) |
| ADR-005 | Монолит vs микросервисы |

---

## Шаг 2.3: DFD (Data Flow Diagram)

**Добавить в `docs/architecture.md`:**

```mermaid
graph LR
    User -->|Запрос| API
    API -->|Валидация| Validator
    Validator -->|OK| Service
    Validator -->|Error| API
    Service -->|Чтение| DB
    Service -->|Кэш| Redis
    Service -->|Ответ| API
    API -->|JSON| User
```

**Или текстовый формат:**

```
Поток данных:

1. Пользователь → API Gateway: HTTP POST /orders
2. API Gateway → Validator: валидация схемы
3. Validator → Order Service: данные заказа
4. Order Service → Database: сохранение заказа
5. Order Service → Payment Service: оплата
6. Payment Service → External API: платёжный шлюз
7. Payment Service → Order Service: результат
8. Order Service → API Gateway: ответ
9. API Gateway → Пользователь: JSON ответ
```

---

## Шаг 2.4: Sequence Diagram (для сложных сценариев)

**Добавить в `docs/architecture.md`:**

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant S as Service
    participant D as Database
    participant E as External API
    
    U->>A: POST /orders
    A->>S: createOrder(data)
    S->>D: INSERT INTO orders
    D-->>S: order_id
    S->>E: chargePayment(order_id, amount)
    E-->>S: {status: 'success'}
    S->>D: UPDATE orders SET status='paid'
    S-->>A: {order, status}
    A-->>U: 201 Created
```

**Когда использовать:**

- Асинхронные операции
- Взаимодействие с внешними API
- Сложные цепочки вызовов
- Обработка ошибок в потоке

---

## Шаг 2.5: API Design (если есть API)

**Создать `docs/api.md` или `openapi.yaml`:**

```yaml
openapi: 3.0.0
info:
  title: Project API
  version: 1.0.0

paths:
  /users:
    get:
      summary: List users
      parameters:
        - name: limit
          in: query
          schema: { type: integer, default: 20 }
        - name: offset
          in: query
          schema: { type: integer, default: 0 }
      responses:
        200:
          description: List of users
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items: { $ref: '#/components/schemas/User' }
                  pagination: { $ref: '#/components/schemas/Pagination' }
        401: { description: Unauthorized }
        403: { description: Forbidden }

components:
  schemas:
    User:
      type: object
      properties:
        id: { type: integer }
        name: { type: string }
        email: { type: string, format: email }
        createdAt: { type: string, format: date-time }
    
    Pagination:
      type: object
      properties:
        total: { type: integer }
        limit: { type: integer }
        offset: { type: integer }
        hasMore: { type: boolean }
```

**Чек-лист API Design:**

- [ ] Все эндпоинты используют существительные (`/users`, не `/getUsers`)
- [ ] HTTP методы соответствуют действиям (GET/POST/PUT/DELETE)
- [ ] Коды ответов стандартные (200/201/400/401/403/404/500)
- [ ] Ошибки в едином формате (`{code, message, details}`)
- [ ] Есть пагинация для списков
- [ ] Валидация входных данных (Zod, Joi, Pydantic)
- [ ] Rate limiting на публичных эндпоинтах
- [ ] Аутентификация через заголовок (Bearer token)

---

## Шаг 2.6: План тестирования

**Создать `docs/test-plan.md`:**

```markdown
# План тестирования

## 1. Unit-тесты

### Что тестировать:
- [ ] Сервисы (бизнес-логика)
- [ ] Утилиты (хелперы, валидаторы)
- [ ] Контроллеры (обработка запросов)

### Что мокать:
- [ ] HTTP запросы (nock, responses)
- [ ] Базу данных (репозитории)
- [ ] Таймеры (setTimeout, setInterval)
- [ ] Случайность (Math.random, UUID)

### Инструменты:
- Jest / Mocha / pytest
- nock / responses / WireMock

## 2. Интеграционные тесты

### Что тестировать:
- [ ] Репозитории (реальная БД в контейнере)
- [ ] Внешние API (мок через WireMock)
- [ ] Очереди сообщений

### Инструменты:
- testcontainers
- Docker Compose

## 3. E2E тесты

### Критические сценарии:
1. [Сценарий 1: Регистрация пользователя]
2. [Сценарий 2: Создание заказа]
3. [Сценарий 3: Оплата]

### Инструменты:
- Playwright / Cypress (для web)
- MTProto (для Telegram ботов)

## 4. Тесты безопасности

### Что проверять:
- [ ] SQL инъекции
- [ ] XSS уязвимости
- [ ] CSRF защита
- [ ] Rate limiting

### Инструменты:
- OWASP ZAP
- npm audit / pip safety
```

---

## Шаг 2.7: Выбор технологий

**Таблица решений:**

| Компонент | Варианты | Выбор | Обоснование |
|-----------|----------|-------|-------------|
| **Backend** | Express, Fastify, NestJS | [выбор] | [почему] |
| **Frontend** | React, Vue, Svelte | [выбор] | [почему] |
| **Database** | PostgreSQL, MongoDB, MySQL | [выбор] | [почему] |
| **Cache** | Redis, Memcached | [выбор] | [почему] |
| **Queue** | RabbitMQ, Kafka, Bull | [выбор] | [почему] |
| **Auth** | JWT, сессии, OAuth2 | [выбор] | [почему] |

**Для каждого решения создать ADR.**

---

## Шаг 2.8: Согласование с пользователем

**Шаблон сообщения:**

```markdown
## Этап DESIGN завершён

Я спроектировал архитектуру решения.

### 📄 Созданные документы:

1. **docs/architecture.md** — C4 диаграммы, DFD, Sequence
2. **docs/adr/** — Архитектурные решения:
   - ADR-001: [название]
   - ADR-002: [название]
3. **docs/api.md** — API контракты (если есть API)
4. **docs/test-plan.md** — План тестирования

### 🔑 Ключевые решения:

| Решение | Варианты | Выбор |
|---------|----------|-------|
| Backend | Express vs Fastify | Express (проще, достаточно для задачи) |
| Database | PostgreSQL vs MongoDB | PostgreSQL (нужны транзакции) |
| Cache | Redis vs in-memory | Redis (для production) |

### ⚠️ Риски:

1. [Риск 1] — [как минимизировать]
2. [Риск 2] — [как минимизировать]

### ❓ Вопросы перед началом IMPLEMENT:

1. Устраивает ли выбранная архитектура?
2. Есть ли предпочтения по технологиям?
3. Нужно ли учесть существующие ограничения?

**После подтверждения я перейду к этапу PLAN.**
```

---

## Чек-лист DESIGN

- [ ] Создана `docs/architecture.md` с C4 диаграммами
- [ ] Созданы ADR для ключевых решений
- [ ] Спроектированы API контракты (если есть API)
- [ ] Создан DFD для потоков данных
- [ ] Созданы Sequence Diagram для сложных сценариев
- [ ] Создан `docs/test-plan.md`
- [ ] Выбраны технологии с обоснованием
- [ ] План согласован с пользователем

---

## Переход к следующему этапу

**Когда DESIGN завершён:**

1. Архитектура задокументирована
2. Ключевые решения согласованы
3. Пользователь подтвердил план

**Следующий документ:** `03-PLAN.md`

---

## Инструменты для DESIGN

| Задача | Инструмент |
|--------|------------|
| Диаграммы | Mermaid (в Markdown), PlantUML |
| API спецификация | OpenAPI (Swagger), GraphQL Schema |
| ADR | Шаблоны в `docs/adr/` |
| Прототипирование | Excalidraw, Draw.io |

---

## Важные напоминания

⚠️ **НЕ начинать IMPLEMENT до согласования DESIGN:**
- Сначала получите подтверждение от пользователя
- Исправьте замечания по архитектуре

⚠️ **Документируйте все ключевые решения:**
- Каждый ADR — это история проекта
- Через 6 месяцев вы поблагодарите себя

⚠️ **Используйте простые решения:**
- KISS > Over-engineering
- Избегайте микросервисов без необходимости
