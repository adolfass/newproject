# Error Handling & Observability Skills for Agents

## Цель
Ни одна ошибка не должна остаться незамеченной. Приложение должно мягко падать для пользователя, но громко кричать разработчикам.

---

## Ключевые принципы

### 1. Никогда не глотай исключения

```javascript
// ❌ Плохо
try {
  await api.buyPremium();
} catch (e) {
  console.log(e); // пользователь не увидит, аналитика не получит
}

// ✅ Хорошо
try {
  await api.buyPremium();
} catch (e) {
  showSnackbar("Оплата не прошла, попробуйте позже");
  Sentry.captureException(e);   // нефатальный репорт
  logger.error({ userId, error: e }, 'Payment failed');
}
```

---

### 2. Логируй контекст (Breadcrumbs)

Перед опасной операцией добавляйте хлебные крошки:

```javascript
logger.info({ userId, amount }, 'Starting payment');
logger.debug({ paymentMethod: 'card' }, 'Payment method selected');

try {
  await processPayment();
  logger.info({ userId }, 'Payment completed');
} catch (e) {
  logger.error({ userId, error: e }, 'Payment failed');
  Sentry.captureException(e);
}
```

---

### 3. Разное поведение для Debug и Release

```javascript
// Debug: fail-fast
if (process.env.NODE_ENV === 'development') {
  throw new Error('Invalid user data');
}

// Production: graceful degradation
if (process.env.NODE_ENV === 'production') {
  Sentry.captureException(new Error('Invalid user data'));
  showDefaultUI();
}
```

---

### 4. Мониторинг состояния

- **Health checks** – эндпоинт `/health` для проверки БД, кэша, внешних API
- **Метрики** – количество ошибок по типам, latency, частота ретраев
- **Alerting** – при росте числа нефатальных ошибок > порога

---

## Глобальные обработчики ошибок

### Node.js
```javascript
// Необработанные Promise
process.on('unhandledRejection', (reason, promise) => {
  logger.error({ reason, promise }, 'Unhandled Rejection');
  Sentry.captureException(reason);
});

// Необработанные исключения
process.on('uncaughtException', (error) => {
  logger.fatal({ error }, 'Uncaught Exception');
  Sentry.captureException(error);
  process.exit(1);
});
```

### Browser
```javascript
// Глобальные ошибки
window.addEventListener('error', (event) => {
  Sentry.captureException(event.error);
  showFallbackUI();
});

// Ошибки Promise
window.addEventListener('unhandledrejection', (event) => {
  Sentry.captureException(event.reason);
});
```

### React Error Boundary
```javascript
class ErrorBoundary extends React.Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    Sentry.captureException(error, { extra: errorInfo });
    logger.error({ error, errorInfo }, 'React error boundary caught');
  }

  render() {
    if (this.state.hasError) {
      return <FallbackUI error={this.state.error} />;
    }
    return this.props.children;
  }
}
```

---

## Уровни логирования

| Уровень | Когда использовать |
|---------|-------------------|
| **FATAL** | Приложение не может продолжать работу |
| **ERROR** | Операция не выполнилась, требуется вмешательство |
| **WARN** | Нечто неожиданное, но приложение продолжает работу |
| **INFO** | Важные события (вход пользователя, завершение операции) |
| **DEBUG** | Детали для отладки (значения переменных, SQL-запросы) |
| **TRACE** | Полная трассировка выполнения |

---

## Инструменты

| Категория | Инструменты |
|-----------|-------------|
| **Crash & error reporting** | Sentry, Firebase Crashlytics, Bugsnag, Rollbar |
| **Логирование** | Winston, Pino, Bunyan, Zap (Go), Log4j (Java) |
| **ELK стек** | Elasticsearch, Logstash, Kibana |
| **Альтернативы** | Loki + Grafana, Datadog, Splunk |
| **Трассировка** | OpenTelemetry, Jaeger, Zipkin |
| **Метрики** | Prometheus, StatsD, Datadog Metrics |

---

## Формат логов (JSON)

```json
{
  "timestamp": "2026-03-29T12:00:00Z",
  "level": "ERROR",
  "service": "payment-service",
  "traceId": "abc123",
  "spanId": "def456",
  "userId": "user_789",
  "message": "Payment failed",
  "error": {
    "name": "PaymentError",
    "message": "Insufficient funds",
    "stack": "..."
  },
  "context": {
    "amount": 99.99,
    "currency": "USD",
    "paymentMethod": "card"
  }
}
```

---

## Чек-лист для проекта

- [ ] Каждый catch либо обрабатывает ошибку для пользователя, либо пробрасывает дальше
- [ ] Все ошибки логируются во внешний сервис (Sentry, Crashlytics)
- [ ] Добавлены Breadcrumbs перед критическими действиями
- [ ] Есть дашборд с нефатальными ошибками
- [ ] Настроены алерты на рост числа ошибок
- [ ] В тестовой среде ошибки падают (fail-fast), а не проглатываются
- [ ] Логи структурированы (JSON) и содержат traceId

---

## Best Practices

### 1. Не логируйте чувствительные данные
```javascript
// ❌ Плохо
logger.info({ password, creditCard }, 'User input');

// ✅ Хорошо
logger.info({ userId, action: 'login_attempt' }, 'User input');
```

### 2. Используйте корреляционные ID
```javascript
// Для отслеживания запроса через все сервисы
const traceId = uuid();
logger.child({ traceId });
```

### 3. Rate limiting для логов
```javascript
// Не спамьте логами при циклических ошибках
const logOnce = _.once(() => {
  logger.error('Rate limit exceeded');
});
```

### 4. Sampling для высоконагруженных систем
```javascript
// Логируйте только 10% запросов для DEBUG
if (Math.random() < 0.1) {
  logger.debug({ ... }, 'High volume debug');
}
```

### 5. Health check эндпоинт
```javascript
app.get('/health', async (req, res) => {
  const checks = {
    database: await checkDatabase(),
    redis: await checkRedis(),
    externalApi: await checkExternalApi(),
  };

  const allHealthy = Object.values(checks).every(c => c.status === 'healthy');

  res.status(allHealthy ? 200 : 503).json({
    status: allHealthy ? 'healthy' : 'degraded',
    checks,
  });
});
```