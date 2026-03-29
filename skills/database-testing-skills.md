# Database Testing Skills for Agents

## Цель
Тестировать код, работающий с базой данных, без боли: быстро, изолированно и надёжно.

---

## Что нужно тестировать в работе с БД

- Репозитории (CRUD операции)
- Миграции (применяются ли они корректно)
- Триггеры, хранимые процедуры
- Транзакционная целостность
- Индексы и производительность запросов

---

## Инструменты для тестирования БД

### 1. In-memory базы данных (быстро, но не всегда совместимы)

| СУБД | In-memory опция | Ограничения |
|------|-----------------|-------------|
| **SQLite** | Встроенная | Не полная совместимость с PostgreSQL |
| **H2** | Для Java | Ограниченная совместимость |
| **PostgreSQL** | Через testcontainers | Требует Docker |

**Рекомендация:** используйте реальную БД в контейнере (`testcontainers`), если нужна полная совместимость.

---

### 2. Контейнеризированная БД (для CI)

```yaml
# docker-compose.test.yml
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: testdb
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
    ports:
      - "5432:5432"
    tmpfs: /var/lib/postgresql/data  # данные в памяти, быстрее
```

---

### 3. Подходы к заполнению БД перед тестами

| Подход | Скорость | Изоляция |
|--------|----------|----------|
| **Транзакция с rollback** | Очень быстро | Отличная |
| **Recreate schema (DROP/CREATE)** | Медленно | Полная |
| **Truncate tables** | Средне | Средняя |
| **Database snapshots** | Быстро | Требует поддержки СУБД |

---

## Пример: тестирование репозитория с реальной БД

### Node.js + Jest + testcontainers

```javascript
const { PostgreSqlContainer } = require('@testcontainers/postgresql');
const { Pool } = require('pg');
const UserRepository = require('../src/UserRepository');

describe('UserRepository', () => {
  let container, pool, repository;

  beforeAll(async () => {
    container = await new PostgreSqlContainer()
      .withDatabase('testdb')
      .withUsername('test')
      .withPassword('test')
      .start();

    pool = new Pool({ connectionString: container.getConnectionUri() });
    await migrate(pool); // накатить миграции
    repository = new UserRepository(pool);
  });

  afterAll(async () => {
    await pool.end();
    await container.stop();
  });

  beforeEach(async () => {
    // Очистка перед каждым тестом
    await pool.query('TRUNCATE TABLE users RESTART IDENTITY CASCADE');
  });

  it('должен создать пользователя', async () => {
    const user = await repository.create({
      name: 'Alice',
      email: 'alice@example.com'
    });

    expect(user.id).toBeDefined();
    expect(user.name).toBe('Alice');
  });

  it('должен найти пользователя по ID', async () => {
    const created = await repository.create({
      name: 'Bob',
      email: 'bob@example.com'
    });

    const found = await repository.findById(created.id);

    expect(found.name).toBe('Bob');
  });

  it('должен вернуть null, если пользователь не найден', async () => {
    const found = await repository.findById('non-existent-id');
    expect(found).toBeNull();
  });
});
```

---

### Python + pytest + testcontainers

```python
import pytest
from testcontainers.postgres import PostgresContainer
from sqlalchemy import create_engine
from repository import UserRepository

@pytest.fixture(scope='module')
def db_container():
    with PostgresContainer('postgres:15') as postgres:
        yield postgres

@pytest.fixture(scope='module')
def engine(db_container):
    url = db_container.get_connection_url()
    engine = create_engine(url)
    migrate(engine)  # накатить миграции
    return engine

@pytest.fixture
def session(engine):
    connection = engine.connect()
    transaction = connection.begin()
    yield connection
    transaction.rollback()
    connection.close()

def test_create_user(session):
    repo = UserRepository(session)
    user = repo.create(name='Alice', email='alice@example.com')

    assert user.id is not None
    assert user.name == 'Alice'
```

---

## Тестирование миграций

### Пример: тестирование миграций на Node.js

```javascript
describe('Database Migrations', () => {
  let container, pool;

  beforeAll(async () => {
    container = await new PostgreSqlContainer().start();
    pool = new Pool({ connectionString: container.getConnectionUri() });
  });

  afterAll(async () => {
    await pool.end();
    await container.stop();
  });

  it('должна успешно применить все миграции', async () => {
    const { execSync } = require('child_process');

    // Накатываем миграции
    const result = execSync('npm run db:migrate', {
      env: { ...process.env, DATABASE_URL: container.getConnectionUri() }
    });

    expect(result.toString()).toContain('Migration completed');
  });

  it('должна откатить миграцию 002_add_email', async () => {
    // Накатываем до миграции 002
    await migrator.up('002_add_email.sql');

    // Вставляем тестовые данные
    await pool.query(`INSERT INTO users (email) VALUES ('test@example.com')`);

    // Откатываем миграцию
    await migrator.down('002_add_email.sql');

    // Проверяем, что столбец email больше не существует
    await expect(pool.query(`SELECT email FROM users`))
      .rejects.toThrow(/column "email" does not exist/);
  });
});
```

---

## Тестирование транзакционной целостности

```javascript
describe('Transaction Integrity', () => {
  it('должен откатить транзакцию при ошибке', async () => {
    const initialCount = await pool.query('SELECT COUNT(*) FROM users');

    try {
      await pool.query('BEGIN');
      await pool.query("INSERT INTO users (name) VALUES ('Alice')");
      // Намеренная ошибка
      await pool.query("INSERT INTO nonexistent_table VALUES (1)");
      await pool.query('COMMIT');
    } catch (e) {
      await pool.query('ROLLBACK');
    }

    const finalCount = await pool.query('SELECT COUNT(*) FROM users');
    expect(finalCount.rows[0].count).toBe(initialCount.rows[0].count);
  });

  it('должен закоммитить транзакцию при успехе', async () => {
    await pool.query('BEGIN');
    await pool.query("INSERT INTO users (name) VALUES ('Bob')");
    await pool.query('COMMIT');

    const result = await pool.query("SELECT name FROM users WHERE name = 'Bob'");
    expect(result.rows.length).toBe(1);
  });
});
```

---

## Тестирование индексов и производительности

```javascript
describe('Index Performance', () => {
  it('должен использовать индекс для поиска по email', async () => {
    // Создаём тестовые данные
    for (let i = 0; i < 10000; i++) {
      await pool.query('INSERT INTO users (name, email) VALUES ($1, $2)',
        [`User${i}`, `user${i}@example.com`]);
    }

    // Проверяем план выполнения
    const explain = await pool.query(`
      EXPLAIN ANALYZE
      SELECT * FROM users WHERE email = 'user5000@example.com'
    `);

    const plan = explain.rows[0]['QUERY PLAN'];
    expect(plan).toContain('Index Scan'); // Должен использовать индекс
    expect(plan).not.toContain('Seq Scan'); // Не должен быть полный скан
  });
});
```

---

## Антипаттерны

| Ошибка | Как правильно |
|--------|---------------|
| Использование production-БД для тестов | Отдельная test-БД в контейнере |
| Запуск тестов в общей схеме разработчиков | Изолированная схема на тест |
| Ожидание конкретных ID (`user_id = 1`) | Используйте возвращённые из БД значения |
| Игнорирование сброса последовательностей | `RESTART IDENTITY` при очистке |
| Тесты без очистки данных | `TRUNCATE` или транзакционный откат |
| Мокирование БД в тестах репозиториев | Используйте реальную БД (в памяти или контейнере) |

---

## Чек-лист тестирования БД

- [ ] Каждый тест изолирован (транзакция или отдельная схема)
- [ ] Для миграций написаны проверки (up и down)
- [ ] В CI используется контейнер с чистой БД для каждого запуска
- [ ] Тесты репозиториев не мокают саму БД
- [ ] Покрыты критичные запросы (особенно с JOIN и подзапросами)
- [ ] Настроена очистка данных между тестами
- [ ] Тесты на транзакционную целостность проходят

---

## Best Practices

### 1. Используйте testcontainers для CI
```javascript
// Гарантирует одинаковую БД локально и в CI
const container = await new PostgreSqlContainer()
  .withDatabase('testdb')
  .start();
```

### 2. Фикстуры для тестовых данных
```javascript
const fixtures = {
  users: [
    { name: 'Alice', email: 'alice@example.com' },
    { name: 'Bob', email: 'bob@example.com' },
  ],
};

beforeEach(async () => {
  for (const user of fixtures.users) {
    await pool.query('INSERT INTO users (name, email) VALUES ($1, $2)',
      [user.name, user.email]);
  }
});
```

### 3. Быстрая очистка
```sql
-- Быстрее чем DELETE
TRUNCATE TABLE users, orders, payments RESTART IDENTITY CASCADE;
```

### 4. Параллельные тесты с изоляцией
```javascript
// Уникальная схема для каждого теста
const schemaName = `test_${process.pid}_${Date.now()}`;
await pool.query(`CREATE SCHEMA ${schemaName}`);
// ... тесты ...
await pool.query(`DROP SCHEMA ${schemaName} CASCADE`);
```

---

## Инструменты

| Язык | Инструменты |
|------|-------------|
| **Node.js** | testcontainers, pg-mem, sqlite3 |
| **Python** | testcontainers, pytest-postgresql, sqlite3 |
| **Java** | Testcontainers, H2, DBUnit |
| **Go** | testcontainers-go, sqlmock |
| **Ruby** | database_cleaner, testcontainers |