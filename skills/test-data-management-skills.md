# Test Data Management Skills for Agents

## Цель
Создавать, изолировать и очищать тестовые данные так, чтобы тесты не мешали друг другу и были детерминированными.

---

## Проблемы, которые решает TDM

- Тесты падают, потому что предыдущий тест оставил мусор в БД
- Ручное создание данных отнимает время
- Один и тот же тест работает локально, но падает в CI из-за конфликта данных
- Тесты зависят от порядка выполнения

---

## Подходы к управлению данными

### 1. Транзакционный откат (для интеграционных тестов)

```javascript
// перед каждым тестом начинаем транзакцию, после – откатываем
beforeEach(async () => {
  await db.beginTransaction();
});

afterEach(async () => {
  await db.rollback();
});
```

**Плюсы:** Очень быстро, отличная изоляция
**Минусы:** Не работает с не-ACID БД (MongoDB) или если код сам коммитит транзакции

---

### 2. Очистка таблиц между тестами

```sql
TRUNCATE TABLE users, orders, payments RESTART IDENTITY CASCADE;
```

**Плюсы:** Полная очистка
**Минусы:** Медленно на больших таблицах

---

### 3. Выделенная схема / база данных для каждого теста

Каждый тест получает уникальную схему (например, `test_<pid>_<random>`).
После теста схема удаляется.

**Инструменты:** testcontainers (создаёт новый контейнер БД на каждый тест)

```javascript
const { PostgreSqlContainer } = require('@testcontainers/postgresql');

let container, db;

beforeEach(async () => {
  container = await new PostgreSqlContainer().start();
  db = new Pool({ connectionString: container.getConnectionUri() });
  await migrate(db);
});

afterEach(async () => {
  await db.end();
  await container.stop();
});
```

---

### 4. Фикстуры и фабрики

#### Фикстуры
Статические наборы данных (JSON, SQL):

```json
// fixtures/user.json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "role": "user"
}
```

#### Фабрики
Генераторы данных с вариациями:

```javascript
// factories/userFactory.js
import { faker } from '@faker-js/faker';

export const userFactory = {
  create: (overrides = {}) => ({
    id: faker.datatype.uuid(),
    name: faker.name.firstName(),
    email: faker.internet.email(),
    role: 'user',
    createdAt: new Date(),
    ...overrides,
  }),

  admin: () => userFactory.create({ role: 'admin' }),
  banned: () => userFactory.create({ isBanned: true }),
};

// В тесте
const admin = userFactory.admin();
const bannedUser = userFactory.banned();
```

---

## Изоляция тестов при параллельном запуске

### Ключевое правило
**Никогда не используйте фиксированные ID** (например, `user_id = 1`). Генерируйте уникальные значения.

### Для БД
- Используйте SEQUENCE или UUID
- Уникальные префиксы: `test_${Date.now()}_user`

### Для файловой системы
```javascript
import { mkdtempSync } from 'fs';
import { tmpdir } from 'os';
import { join } from 'path';

const tempDir = mkdtempSync(join(tmpdir(), 'test-'));
// Использовать tempDir для тестовых файлов
```

---

## Пример: фабрики с faker

```javascript
// factories/orderFactory.js
import { faker } from '@faker-js/faker';

export const orderFactory = {
  create: (overrides = {}) => ({
    id: faker.datatype.uuid(),
    userId: faker.datatype.uuid(),
    total: faker.commerce.price(),
    status: faker.helpers.arrayElement(['pending', 'paid', 'shipped']),
    items: [],
    createdAt: faker.date.past(),
    ...overrides,
  }),

  withItems: (items = []) => {
    const order = orderFactory.create();
    return { ...order, items };
  },

  pending: () => orderFactory.create({ status: 'pending' }),
  paid: () => orderFactory.create({ status: 'paid' }),
  shipped: () => orderFactory.create({ status: 'shipped' }),
};
```

---

## Пример: использование в тестах

```javascript
import { userFactory } from './factories/userFactory';
import { orderFactory } from './factories/orderFactory';

describe('OrderService', () => {
  let service;

  beforeEach(async () => {
    await db.beginTransaction();
    service = new OrderService(db);
  });

  afterEach(async () => {
    await db.rollback();
  });

  it('должен создать заказ для пользователя', async () => {
    const user = userFactory.create();
    await db.query('INSERT INTO users (id, name, email) VALUES (?, ?, ?)',
      [user.id, user.name, user.email]);

    const order = await service.createOrder(user.id, { total: 100 });

    expect(order.userId).toBe(user.id);
    expect(order.total).toBe(100);
  });

  it('должен вернуть ошибку для несуществующего пользователя', async () => {
    const fakeUserId = userFactory.create().id;

    await expect(service.createOrder(fakeUserId, { total: 100 }))
      .rejects.toThrow('User not found');
  });
});
```

---

## Очистка данных после E2E тестов Telegram-бота

```javascript
// Очистка диалога с ботом через MTProto
await client.invoke(new Api.messages.DeleteHistory({
  peer: botUsername,
  maxId: 0,
  revoke: true,
}));
```

---

## Антипаттерны

| Ошибка | Как правильно |
|--------|---------------|
| Фиксированные ID в тестах (`user_id = 1`) | Генерируйте уникальные ID |
| Тесты зависят от порядка выполнения | Каждый тест должен создавать свои данные |
| Общие данные между тестами | Изолируйте данные для каждого теста |
| Секреты в фикстурах | Используйте .env.test для чувствительных данных |
| Нет очистки после E2E тестов | Удаляйте созданные сообщения, пользователей |

---

## Чек-лист управления тестовыми данными

- [ ] Тесты не зависят от порядка выполнения
- [ ] Для каждого теста данные создаются заново (или откатываются)
- [ ] Используются фабрики, а не копипаста объектов
- [ ] Секретные данные (пароли, токены) не попадают в фикстуры
- [ ] После E2E тестов выполняется очистка
- [ ] Уникальные идентификаторы генерируются, а не берутся из фикстур

---

## Инструменты

| Категория | Инструменты |
|-----------|-------------|
| **Фабрики** | factory_boy (Python), rosie (JS), fixture-factory (Java) |
| **Генерация данных** | @faker-js/faker, gofakeit, bogus |
| **Изоляция БД** | testcontainers, Docker, pg_isready |
| **Миграции** | Flyway, Liquibase, Prisma Migrate, Alembic |
| **Фикстуры** | pytest fixtures, Jest beforeEach |

---

## Best Practices

### 1. Минимальные данные для теста
```javascript
// ❌ Плохо – создаём лишние поля
const user = userFactory.create({
  id: '123',
  name: 'John',
  email: 'john@example.com',
  role: 'user',
  isBanned: false,
  createdAt: new Date(),
  updatedAt: new Date(),
});

// ✅ Хорошо – только необходимое
const user = userFactory.create({ name: 'John' });
```

### 2. Явные зависимости
```javascript
// ❌ Плохо – неявная зависимость
const order = await service.createOrder('user-123', data);

// ✅ Хорошо – явное создание зависимостей
const user = userFactory.create();
await createUser(user);
const order = await service.createOrder(user.id, data);
```

### 3. Очистка в правильном порядке
```javascript
afterEach(async () => {
  // Сначала дочерние таблицы
  await db.query('DELETE FROM order_items');
  await db.query('DELETE FROM orders');
  await db.query('DELETE FROM users');
});
```