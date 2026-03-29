# Database Skills for Agents

## Цель
База данных, которая не теряет данные, быстро отвечает на запросы и легко мигрирует.

---

## Ключевые принципы

### 1. Нормализация и денормализация

- **3NF (третья нормальная форма)** – базовое требование для транзакционных систем
- **Денормализация** – только для читаемых отчётов или если реально измерили bottleneck

---

### 2. Индексы

- Добавляйте индексы на поля, которые используются в `WHERE`, `JOIN`, `ORDER BY`
- Избегайте индексации каждого поля – замедляет вставку/обновление
- Используйте составные индексы, соблюдая порядок столбцов (сначала с высокой селективностью)

```sql
-- ✅ Хорошо – индекс для частого запроса
CREATE INDEX idx_users_email ON users(email);

-- ✅ Хорошо – составной индекс (порядок важен!)
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);

-- ❌ Плохо – слишком много индексов на таблице
CREATE INDEX idx_users_name ON users(name);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_address ON users(address);
```

---

### 3. Миграции без даунтайма

**Никогда не изменяйте существующий столбец в одной транзакции**, если это блокирует таблицу.

**Стратегия для больших таблиц:**

1. Добавить новый столбец (без `NOT NULL`)
2. Заполнить его бэкграунд-джобом
3. Переключить код на новый столбец
4. Удалить старый столбец

```sql
-- Шаг 1: добавить столбец
ALTER TABLE users ADD COLUMN full_name VARCHAR(255);

-- Шаг 2: заполнить (бэкграунд)
UPDATE users SET full_name = first_name || ' ' || last_name WHERE full_name IS NULL;

-- Шаг 3: добавить NOT NULL (после заполнения)
ALTER TABLE users ALTER COLUMN full_name SET NOT NULL;
```

---

### 4. Безопасность

- Никаких паролей в открытом виде – хэшируйте (bcrypt, Argon2)
- Шифрование данных (столбцов с PII) – AES-256
- Принцип наименьших привилегий – у приложения свой пользователь БД с минимальными правами

```sql
-- ✅ Хорошо – ограниченные права
CREATE USER app_user WITH PASSWORD '...';
GRANT SELECT, INSERT, UPDATE, DELETE ON users TO app_user;
REVOKE DROP, TRUNCATE, ALTER FROM app_user;

-- ❌ Плохо – суперпользователь для приложения
GRANT ALL PRIVILEGES ON DATABASE myapp TO app_user;
```

---

### 5. Транзакции и консистентность

- Всегда оборачивайте связанные операции в транзакцию
- Используйте уровни изоляции: `READ COMMITTED` – стандарт, `REPEATABLE READ` / `SERIALIZABLE` – если нужна строгая консистентность

```javascript
// ✅ Хорошо – транзакция для связанных операций
await db.query('BEGIN');
try {
  await db.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [amount, fromId]);
  await db.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amount, toId]);
  await db.query('INSERT INTO transactions (from_id, to_id, amount) VALUES ($1, $2, $3)', [fromId, toId, amount]);
  await db.query('COMMIT');
} catch (e) {
  await db.query('ROLLBACK');
  throw e;
}
```

---

## Антипаттерны

| Ошибка | Как правильно |
|--------|---------------|
| `SELECT *` – тащит лишние столбцы | Выбирайте только нужные поля |
| Хранение JSON там, где нужны нормализованные связи | Используйте отдельные таблицы для связанных данных |
| Не ставить внешние ключи | Добавляйте FOREIGN KEY для целостности |
| Работа с БД без миграций | Используйте Flyway, Liquibase, Prisma Migrate |
| N+1 запросы в цикле | Используйте JOIN или eager loading |

---

## Инструменты

| Категория | Инструменты |
|-----------|-------------|
| **Миграции** | Flyway, Liquibase, Alembic (Python), Prisma Migrate, TypeORM |
| **Мониторинг** | pg_stat_statements, slow query log, Datadog, New Relic |
| **Пулы соединений** | HikariCP, PgBouncer, pgpool-II |
| **ORM** | Prisma, TypeORM, Sequelize, SQLAlchemy, Hibernate |
| **Query builders** | Knex, Kysely, SQLBuilder |

---

## Чек-лист

- [ ] Каждая таблица имеет первичный ключ
- [ ] На все поля, участвующие в JOIN, есть индексы
- [ ] Миграции проверены на сценарии отката
- [ ] Нет запросов без WHERE на больших таблицах
- [ ] Настроен мониторинг долгих запросов (> 200 мс)
- [ ] Пароли хэшированы (bcrypt, Argon2)
- [ ] Есть резервное копирование и проверено восстановление

---

## Best Practices

### 1. EXPLAIN для анализа запросов
```sql
-- Проверяем план выполнения
EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'test@example.com';

-- Ищем Index Scan, избегаем Seq Scan на больших таблицах
```

### 2. Пагинация
```sql
-- ✅ Хорошо – ключевая пагинация (для больших таблиц)
SELECT * FROM orders
WHERE user_id = $1 AND created_at < $2
ORDER BY created_at DESC
LIMIT 20;

-- ⚠️ Осторожно – OFFSET для глубоких страниц медленный
SELECT * FROM orders WHERE user_id = $1 LIMIT 20 OFFSET 10000;
```

### 3. Блокировки
```sql
-- SELECT FOR UPDATE – блокировка строк
SELECT * FROM accounts WHERE id = $1 FOR UPDATE;

-- SKIP LOCKED – пропуск заблокированных строк (для очередей)
SELECT * FROM jobs WHERE status = 'pending'
ORDER BY created_at
LIMIT 1 FOR UPDATE SKIP LOCKED;
```

### 4. Резервное копирование
```bash
# PostgreSQL – ежедневный backup
pg_dump -U postgres myapp | gzip > backup_$(date +%Y%m%d).sql.gz

# Проверка восстановления
pg_restore -U postgres -d myapp_test backup_20260329.sql.gz
```

### 5. Connection pool настройки
```javascript
// HikariCP пример
const pool = new Pool({
  max: 20,           // максимум соединений
  min: 5,            // минимум idle соединений
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 5000,
});
```

---

## Примеры запросов

### Эффективный поиск с пагинацией
```sql
SELECT id, name, email, created_at
FROM users
WHERE status = 'active'
  AND created_at >= NOW() - INTERVAL '1 year'
ORDER BY created_at DESC
LIMIT 20 OFFSET 0;
```

### Агрегация с GROUP BY
```sql
SELECT
  DATE_TRUNC('day', created_at) AS date,
  COUNT(*) AS order_count,
  SUM(amount) AS total_amount
FROM orders
WHERE created_at >= NOW() - INTERVAL '30 days'
GROUP BY DATE_TRUNC('day', created_at)
ORDER BY date DESC;
```

### CTE для сложных запросов
```sql
WITH active_users AS (
  SELECT id, name FROM users WHERE status = 'active'
),
user_orders AS (
  SELECT user_id, COUNT(*) AS order_count
  FROM orders
  GROUP BY user_id
)
SELECT au.name, uo.order_count
FROM active_users au
JOIN user_orders uo ON au.id = uo.user_id
WHERE uo.order_count > 5;
```