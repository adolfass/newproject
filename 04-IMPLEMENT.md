# Этап 4: IMPLEMENT — Реализация кода

## Цель
Писать код итеративно с постоянным тестированием, ревью и проверкой безопасности.

---

## Шаг 4.1: Цикл реализации

```
┌─────────────────────────────────────────────────────────┐
│  Цикл для каждой задачи из плана                        │
│                                                         │
│  1. Написать код                                        │
│     └─ следовать скиллам (frontend, api, database...)   │
│                                                         │
│  2. Написать тесты                                      │
│     └─ следовать `testing-skills.md`                    │
│                                                         │
│  3. Запустить линтеры                                   │
│     └─ ESLint, Prettier, TypeScript                     │
│                                                         │
│  4. Запросить ревью у `code-reviewer`                   │
│     └─ следовать `code-review-skills.md`                │
│                                                         │
│  5. Запросить аудит у `security-auditor`                │
│     └─ следовать `security-skills.md`                   │
│                                                         │
│  6. Исправить замечания                                 │
│                                                         │
│  7. Закоммитить                                         │
│     └─ commit message по стандарту                      │
│                                                         │
│  8. Создать PR (если задача большая)                    │
└─────────────────────────────────────────────────────────┘
```

---

## Шаг 4.2: Принципы написания кода

### SOLID

| Принцип | Описание | Пример |
|---------|----------|--------|
| **S** — Single Responsibility | Один класс — одна ответственность | Сервис не должен делать запросы к БД напрямую |
| **O** — Open/Closed | Открыт для расширения, закрыт для изменений | Использовать интерфейсы, абстракции |
| **L** — Liskov Substitution | Подклассы заменяемы для базовых классов | Не нарушать контракты интерфейсов |
| **I** — Interface Segregation | Много маленьких интерфейсов лучше одного большого | Разделять интерфейсы по функциям |
| **D** — Dependency Inversion | Зависимость от абстракций, не от реализаций | Внедрение зависимостей через конструктор |

### DRY (Don't Repeat Yourself)

```typescript
// ❌ Плохо — дублирование кода
function getUser(id: number) {
  const query = 'SELECT * FROM users WHERE id = $1';
  return db.query(query, [id]);
}

function getOrder(id: number) {
  const query = 'SELECT * FROM orders WHERE id = $1';
  return db.query(query, [id]);
}

// ✅ Хорошо — общая функция
async function findById(table: string, id: number) {
  const query = `SELECT * FROM ${table} WHERE id = $1`;
  return db.query(query, [id]);
}
```

### KISS (Keep It Simple, Stupid)

```typescript
// ❌ Плохо — переусложнение
const result = data
  .filter(x => x.active !== false)
  .map(x => ({ ...x, name: x.name.toUpperCase() }))
  .reduce((acc, x) => ({ ...acc, [x.id]: x }), {});

// ✅ Хорошо — просто и понятно
const activeUsers = data
  .filter(user => user.active)
  .map(user => ({ ...user, name: user.name.toUpperCase() }));
```

---

## Шаг 4.3: Структура проекта

**Универсальная структура:**

```
project/
├── src/
│   ├── controllers/      # Обработчики запросов
│   ├── services/         # Бизнес-логика
│   ├── repositories/     # Доступ к БД
│   ├── models/           # Модели данных
│   ├── middleware/       # Middleware (auth, logging)
│   ├── utils/            # Утилиты
│   ├── types/            # Типы TypeScript
│   └── index.ts          # Точка входа
│
├── tests/
│   ├── unit/             # Unit-тесты
│   ├── integration/      # Интеграционные тесты
│   └── e2e/              # E2E тесты
│
├── docs/
│   ├── architecture.md   # C4 диаграммы
│   ├── adr/              # Architectural Decision Records
│   ├── api.md            # API документация
│   └── test-plan.md      # План тестирования
│
├── .github/
│   └── workflows/
│       └── ci.yml        # CI/CD пайплайн
│
├── .agent/
│   ├── rules/            # Правила для агента
│   ├── skills/           # Скиллы для агента
│   └── settings.json     # Настройки агента
│
├── AGENT.md              # Инструкции для агента
├── README.md             # Документация проекта
├── package.json          # Зависимости
├── tsconfig.json         # Настройки TypeScript
├── .eslintrc.js          # Настройки ESLint
├── .prettierrc           # Настройки Prettier
├── .env.example          # Пример переменных окружения
└── .gitignore
```

---

## Шаг 4.4: Написание тестов

### Unit-тесты

```typescript
// src/services/payment.service.test.ts
import { PaymentService } from './payment.service';
import { MockPaymentGateway } from '../mocks/payment.gateway.mock';

describe('PaymentService', () => {
  let service: PaymentService;
  let mockGateway: MockPaymentGateway;

  beforeEach(() => {
    mockGateway = new MockPaymentGateway();
    service = new PaymentService(mockGateway);
  });

  it('должен успешно обработать платеж', async () => {
    const result = await service.processPayment({
      userId: 1,
      amount: 100,
    });

    expect(result.success).toBe(true);
    expect(result.transactionId).toBeDefined();
  });

  it('должен выбросить ошибку при недостатке средств', async () => {
    mockGateway.setBalance(50);

    await expect(
      service.processPayment({ userId: 1, amount: 100 })
    ).rejects.toThrow('Insufficient funds');
  });
});
```

### Интеграционные тесты

```typescript
// tests/integration/payment.integration.test.ts
import { PostgreSqlContainer } from '@testcontainers/postgresql';
import { PaymentRepository } from '../../src/repositories/payment.repository';

describe('PaymentRepository Integration', () => {
  let container: PostgreSqlContainer;
  let repository: PaymentRepository;

  beforeAll(async () => {
    container = await new PostgreSqlContainer().start();
    const db = createPool(container.getConnectionUri());
    await runMigrations(db);
    repository = new PaymentRepository(db);
  });

  afterAll(async () => {
    await container.stop();
  });

  it('должен сохранить платеж в БД', async () => {
    const payment = await repository.create({
      userId: 1,
      amount: 100,
      status: 'pending',
    });

    expect(payment.id).toBeDefined();
    const found = await repository.findById(payment.id);
    expect(found?.amount).toBe(100);
  });
});
```

---

## Шаг 4.5: Ревью кода

**Вызов `code-reviewer`:**

```markdown
@code-reviewer

**Задача:** Ревью кода для PR #42 — Payment Service

**Файлы:**
- `src/services/payment.service.ts`
- `src/repositories/payment.repository.ts`
- `tests/unit/payment.service.test.ts`

**Чек-лист ревью:**

### 1. Корректность и логика
- [ ] Код соответствует требованиям
- [ ] Обработаны крайние случаи (null, пустые данные)
- [ ] Нет логических ошибок

### 2. Безопасность
- [ ] Нет SQL инъекций (параметризованные запросы)
- [ ] Нет hardcoded секретов
- [ ] Валидация входных данных

### 3. Производительность
- [ ] Нет N+1 запросов
- [ ] Алгоритмическая сложность оптимальна
- [ ] Нет утечек памяти

### 4. Читаемость
- [ ] Понятные имена переменных
- [ ] Функции < 30 строк
- [ ] Комментарии объясняют «почему», не «что»

### 5. Тестирование
- [ ] Unit-тесты покрывают новую логику
- [ ] Тесты изолированы (моки внешних зависимостей)

**Скилл:** `code-review-skills.md`

**Дедлайн:** до конца дня
```

---

## Шаг 4.6: Аудит безопасности

**Вызов `security-auditor`:**

```markdown
@security-auditor

**Задача:** Аудит безопасности для Payment Service

**Файлы:**
- `src/services/payment.service.ts`
- `src/handlers/payment.handler.ts`
- `src/middleware/auth.middleware.ts`

**Чек-лист аудита:**

### OWASP Top 10 проверка

- [ ] **A01: Broken Access Control** — проверка прав доступа
- [ ] **A02: Cryptographic Failures** — шифрование данных
- [ ] **A03: Injection** — SQL, XSS, command injection
- [ ] **A04: Insecure Design** — безопасный дизайн
- [ ] **A05: Security Misconfiguration** — настройки безопасности
- [ ] **A06: Vulnerable Components** — уязвимости в зависимостях
- [ ] **A07: Authentication Failures** — аутентификация
- [ ] **A08: Software and Data Integrity Failures** — целостность
- [ ] **A09: Security Logging and Monitoring Failures** — логирование
- [ ] **A10: Server-Side Request Forgery (SSRF)** — SSRF защита

**Скилл:** `security-skills.md`

**Действия:**
1. Статический анализ кода
2. Проверка зависимостей (`npm audit`)
3. Проверка на секреты в коде
4. Отчёт с критичностью уязвимостей
```

---

## Шаг 4.7: Коммиты и PR

### Commit Message Standard

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Типы:**

| Тип | Описание |
|-----|----------|
| `feat` | Новая функциональность |
| `fix` | Исправление бага |
| `docs` | Изменения в документации |
| `style` | Форматирование, отступы (не влияет на логику) |
| `refactor` | Рефакторинг без изменений функциональности |
| `test` | Добавление тестов |
| `chore` | Изменения в сборке, зависимостях, конфиге |

**Примеры:**

```bash
feat(payment): добавить обработку платежей через Stripe

- Реализован PaymentService для работы со Stripe
- Добавлен PaymentRepository для сохранения транзакций
- Написаны unit-тесты на основную логику

Closes #42

---

fix(auth): исправить утечку токенов в логах

- Удалено логирование JWT токенов
- Добавлена маска для чувствительных данных

---

test(payment): добавить интеграционные тесты для PaymentRepository

- Тесты с реальной БД через testcontainers
- Проверка CRUD операций
```

### Pull Request Template

```markdown
## Описание

[Краткое описание изменений]

## Тип изменений

- [ ] 🎉 Новая функциональность (`feat`)
- [ ] 🐛 Исправление бага (`fix`)
- [ ] 📝 Документация (`docs`)
- [ ] ♻️ Рефакторинг (`refactor`)
- [ ] ✅ Тесты (`test`)
- [ ] ⚙️ Конфигурация/сборка (`chore`)

## Чек-лист

- [ ] Код следует принципам SOLID/KISS/DRY
- [ ] Написаны тесты для новой логики
- [ ] Пройдено ревью кода
- [ ] Пройден security audit
- [ ] Нет уязвимостей в зависимостях
- [ ] Документация обновлена

## Скриншоты (если применимо)

[скриншоты]

## Связанные задачи

Closes #42
```

---

## Шаг 4.8: Безопасность кода

### Хранение секретов

```typescript
// ❌ Плохо — секрет в коде
const JWT_SECRET = 'super-secret-key-123';
const API_KEY = 'sk-1234567890';

// ✅ Хорошо — из переменных окружения
const JWT_SECRET = process.env.JWT_SECRET;
const API_KEY = process.env.API_KEY;

// ✅ Лучше — с валидацией
import { z } from 'zod';

const envSchema = z.object({
  JWT_SECRET: z.string().min(32),
  API_KEY: z.string().startsWith('sk-'),
  NODE_ENV: z.enum(['development', 'production', 'test']),
});

const env = envSchema.parse(process.env);
```

### Валидация входных данных

```typescript
// ❌ Плохо — нет валидации
app.post('/users', async (req, res) => {
  const { name, email } = req.body;
  await db.query('INSERT INTO users (name, email) VALUES ($1, $2)', [name, email]);
});

// ✅ Хорошо — валидация с Zod
import { z } from 'zod';

const createUserSchema = z.object({
  name: z.string().min(1).max(100),
  email: z.string().email(),
  age: z.number().int().positive().optional(),
});

app.post('/users', async (req, res) => {
  const result = createUserSchema.safeParse(req.body);
  
  if (!result.success) {
    return res.status(400).json({
      error: 'Validation error',
      details: result.error.errors,
    });
  }

  await db.query('INSERT INTO users (name, email) VALUES ($1, $2)', [
    result.data.name,
    result.data.email,
  ]);
  
  res.status(201).json({ success: true });
});
```

---

## Чек-лист IMPLEMENT

- [ ] Код следует принципам SOLID/KISS/DRY
- [ ] Написаны unit-тесты (>80% покрытие критических путей)
- [ ] Написаны интеграционные тесты
- [ ] Пройдено ревью кода (`code-reviewer`)
- [ ] Пройден security audit (`security-auditor`)
- [ ] Нет уязвимостей в зависимостях
- [ ] Секреты в `.env`, не в коде
- [ ] Commit messages по стандарту
- [ ] PR создан с описанием

---

## Переход к следующему этапу

**Когда IMPLEMENT завершён:**

1. Весь код написан
2. Все тесты зелёные
3. Ревью и audit пройдены
4. PR замержен

**Следующий документ:** `05-DEPLOY.md`

---

## Важные напоминания

⚠️ **НЕ коммитить секреты:**
- Проверять `.gitignore`
- Использовать `.env.example` для перечня переменных

⚠️ **ВСЕГДА писать тесты:**
- Нет тестов = нет функциональности
- Покрытие > 80% для критических путей

⚠️ **Требовать ревью:**
- Никакого кода без ревью
- Security audit обязателен

⚠️ **НЕ добавлять CO-AUTOR в коммиты**
