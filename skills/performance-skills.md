# Performance Skills for Agents

## Цель
Писать код, который не заставляет пользователя ждать и не разоряет на облачных ресурсах.

---

## Где обычно теряют производительность (80/20 правило)

### 1. Запросы к БД

#### N+1 проблема
```python
# ❌ Плохо – N+1 запрос
books = Book.objects.all()
for book in books:
    print(book.author.name)  # каждый раз запрос к БД

# ✅ Хорошо – eager loading
books = Book.objects.select_related('author').all()
for book in books:
    print(book.author.name)  # один JOIN, один запрос
```

#### Отсутствие индексов
- Проверяйте через `EXPLAIN`
- Добавляйте индексы на поля в `WHERE`, `JOIN`, `ORDER BY`

#### Лишние данные
- Всегда `SELECT` только нужные столбцы
- Используйте пагинацию

---

### 2. Сетевые вызовы

#### Блокирующие вызовы
```javascript
// ❌ Плохо – последовательные запросы
const user = await fetchUser(id);
const orders = await fetchOrders(id);
const prefs = await fetchPrefs(id);

// ✅ Хорошо – параллельные запросы
const [user, orders, prefs] = await Promise.all([
  fetchUser(id),
  fetchOrders(id),
  fetchPrefs(id),
]);
```

#### Частые вызовы
- Объединяйте (batch)
- Кэшируйте
- Используйте `debounce` / `throttle`

---

### 3. Алгоритмы и структуры данных

| Операция | List/Array | Set/HashMap |
|----------|------------|-------------|
| Поиск | O(n) | O(1) |
| Вставка | O(n) | O(1) |
| Удаление | O(n) | O(1) |

```javascript
// ❌ Плохо – O(n²)
for (let i = 0; i < arr1.length; i++) {
  for (let j = 0; j < arr2.length; j++) {
    if (arr1[i] === arr2[j]) { /* ... */ }
  }
}

// ✅ Хорошо – O(n)
const set2 = new Set(arr2);
for (const item of arr1) {
  if (set2.has(item)) { /* ... */ }
}
```

#### Строковая конкатенация
```java
// ❌ Плохо
String result = "";
for (String s : list) {
  result += s;  // O(n²)
}

// ✅ Хорошо
StringBuilder sb = new StringBuilder();
for (String s : list) {
  sb.append(s);
}
String result = sb.toString();  // O(n)
```

---

### 4. Память

**Утечки:**
- Незакрытые файлы/соединения
- Слушатели событий без `removeEventListener`
- Глобальные кэши без TTL
- Крупные объекты, удерживаемые дольше нужного

---

## Инструменты для профилирования

| Платформа | Инструменты |
|-----------|-------------|
| **Frontend (JS)** | Lighthouse, React DevTools Profiler, Chrome Performance |
| **Backend (Node.js)** | Clinic.js, 0x, `--prof` |
| **Java** | JProfiler, Async Profiler, VisualVM |
| **Python** | cProfile, PySpy, Scalene |
| **Go** | pprof, trace |
| **PostgreSQL** | `pg_stat_statements`, `EXPLAIN ANALYZE` |

---

## Кэширование (стратегии)

### Когда кэшировать
- Тяжёлые вычисления или дорогие запросы
- Данные, которые читаются намного чаще, чем пишутся

### Стратегии инвалидации

| Стратегия | Описание | Плюсы | Минусы |
|-----------|----------|-------|--------|
| **TTL** | Истекает по времени | Просто | Stale данные |
| **Write-through** | Обновление при записи в БД | Консистентно | Сложнее |
| **Cache-aside** | Чтение из кэша, при промахе – в БД | Гибко | Возможны гонки |

### Стек
- **In-memory:** Redis, Memcached, локальные переменные
- **CDN:** для статики (изображения, CSS, JS)

### Пример: кэширование с Redis
```python
import redis
import json

r = redis.Redis(host='localhost', port=6379);

def get_user(user_id):
    # Пробуем кэш
    cached = r.get(f"user:{user_id}");
    if cached:
        return json.loads(cached);

    # Кэш-мисс – идём в БД
    user = db.query("SELECT * FROM users WHERE id = %s", user_id);

    # Записываем в кэш на 5 минут
    r.setex(f"user:{user_id}", 300, json.dumps(user));

    return user
```

---

## Асинхронность и очереди

### Отложенные задачи
Отправляйте в очередь для:
- Отправки email/SMS
- Генерации отчётов
- Ресайза изображений
- Обработки webhook

### Инструменты
- **Очереди:** RabbitMQ, Kafka, SQS, Redis Streams, Bull (Node.js), Celery (Python)
- **Workers:** отдельные процессы для обработки очереди

### Пример: очередь задач (Node.js + Bull)
```javascript
import Queue from 'bull';

const emailQueue = new Queue('email');

// Producer
emailQueue.add({ to: 'user@example.com', template: 'welcome' });

// Worker
emailQueue.process(async (job) => {
  await sendEmail(job.data.to, job.data.template);
});
```

---

## Антипаттерны

| Ошибка | Как правильно |
|--------|---------------|
| `SELECT *` без необходимости | Выбирайте только нужные столбцы |
| Кэширование без TTL | Всегда устанавливайте время жизни |
| Блокирующий I/O в основном потоке | Используйте async/await, workers |
| Глобальные переменные для кэша | Используйте Redis/Memcached |
| Профилирование без гипотезы | Сначала измерьте, потом оптимизируйте |
| Преждевременная оптимизация | Сначала сделайте правильно, потом быстро |

---

## Чек-лист производительности

- [ ] Все запросы к БД проанализированы через `EXPLAIN` (нет seq scan на больших таблицах)
- [ ] Реализован кэш для часто запрашиваемых, редко меняющихся данных
- [ ] Длинные операции (> 100 мс) не блокируют основной поток
- [ ] Статика отдаётся через CDN с кэшированием
- [ ] Настроен мониторинг времени ответа (p95, p99) и алерты на рост
- [ ] Проведено нагрузочное тестирование (k6, JMeter) для пиковой нагрузки

---

## Мониторинг производительности

### Метрики для отслеживания
- **Latency:** p50, p95, p99
- **Throughput:** запросов в секунду
- **Error rate:** процент ошибок
- **Resource usage:** CPU, память, диск

### Инструменты
- **APM:** Datadog, New Relic, Dynatrace, Sentry Performance
- **Open Source:** Prometheus + Grafana, Jaeger (tracing)
- **Frontend:** Lighthouse, Web Vitals

---

## Best Practices

### 1. Измеряйте перед оптимизацией
```bash
# Профилирование Node.js
node --prof app.js
node --prof-process isolate-*.log > profile.txt
```

### 2. Используйте пагинацию
```sql
-- ❌ Плохо – загрузить всё
SELECT * FROM orders;

-- ✅ Хорошо – пагинация
SELECT * FROM orders ORDER BY created_at DESC LIMIT 50 OFFSET 0;
```

### 3. Оптимизируйте критический путь
- Сначала оптимизируйте код, который выполняется чаще всего
- Используйте кэширование для повторяющихся вычислений

### 4. Lazy loading
```javascript
// ❌ Плохо – загрузить всё сразу
const allModules = {
  module1: require('./module1'),
  module2: require('./module2'),
  // ...
};

// ✅ Хорошо – ленивая загрузка
const module1 = () => require('./module1');
```