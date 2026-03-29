# Mock External APIs Skills for Agents

## Цель
Изолировать тесты от внешних сервисов (платёжные системы, CRM, погодные API) путём эмуляции их поведения.

---

## Когда нужно мокать внешние API

- **В unit/интеграционных тестах** – чтобы не ходить в реальную сеть
- **При разработке без доступа к API** (ещё нет ключей, API платный)
- **Для воспроизведения редких ошибок** (таймаут, 500, пустой ответ)
- **Для ускорения тестов** – сетевые вызовы медленные

---

## Инструменты

### 1. Клиентские моки (на уровне HTTP)

| Язык | Инструменты |
|------|-------------|
| **Node.js** | nock, msw (Mock Service Worker) |
| **Python** | responses, requests-mock, pytest-httpserver |
| **Java** | WireMock, MockWebServer |
| **Go** | httptest, gock |
| **Ruby** | WebMock, VCR |

### 2. Встроенные моки фреймворков

```javascript
// Jest – подмена целого модуля
jest.mock('./api', () => ({
  fetchUser: jest.fn().mockResolvedValue({ id: 1, name: 'John' }),
}));

// Sinon – stub метода
sinon.stub(api, 'fetch').returns(Promise.resolve(mockData));
```

### 3. Контейнеризированные моки (для E2E)

- **WireMock** – имитирует REST/SOAP, запускается в Docker
- **Mockoon** – десктоп + CLI для CI
- **json-server** – быстрый mock REST API
- **graphql-tools** – мок GraphQL

---

## Стратегии мокирования

### 1. Запись и воспроизведение (record & replay)

```javascript
// nock.recorder – запись реальных ответов
nock.recorder.rec();

// Первый запуск запишет ответы в файл
// Последующие – воспроизведут
```

### 2. Статические фикстуры

```javascript
// api.fixtures.js
export const mockUser = { id: 1, name: 'John' };
export const mockPaymentSuccess = { status: 'approved', transactionId: 'xyz' };

// тест
nock('https://api.payment.com')
  .post('/charge')
  .reply(200, mockPaymentSuccess);
```

### 3. Динамическое поведение

```javascript
nock('https://api.weather.com')
  .get('/forecast')
  .reply(200, (uri, body) => {
    const city = body.city;
    if (city === 'Moscow') return { temp: -10 };
    if (city === 'Dubai') return { temp: 40 };
    return { error: 'Unknown city' };
  });
```

---

## Тестирование ошибок внешних API

### Таймаут
```javascript
nock('https://api.slow.com')
  .get('/data')
  .delay(10000)
  .reply(200);
```

### 500 Internal Server Error
```javascript
nock('https://api.broken.com')
  .post('/order')
  .reply(500, { error: 'Internal server error' });
```

### Некорректный JSON
```javascript
nock('https://api.bad.com')
  .reply(200, '<html>error</html>', {
    'Content-Type': 'text/html'
  });
```

### Rate limiting (429)
```javascript
nock('https://api.limited.com')
  .get('/data')
  .reply(429, { error: 'Too many requests' }, {
    'Retry-After': '60'
  });
```

---

## Интеграция с тестами Telegram-бота

Допустим, ваш бот вызывает платёжный шлюз. В E2E тесте вы не хотите реально списывать деньги.

```javascript
// В тестовом окружении подменяем модуль оплаты
jest.mock('../services/payment', () => ({
  processPayment: jest.fn().mockResolvedValue({
    success: true,
    fakeId: 'test_123'
  }),
}));

// Теперь бот при вызове /pay не ходит в реальный API
```

---

## Пример: nock для Node.js

### Базовый пример
```javascript
import nock from 'nock';
import { fetchUser } from './api';

describe('User API', () => {
  beforeEach(() => {
    nock('https://api.example.com')
      .get('/users/1')
      .reply(200, { id: 1, name: 'John' });
  });

  afterEach(() => {
    nock.cleanAll();
  });

  it('должен получить пользователя', async () => {
    const user = await fetchUser(1);
    expect(user.name).toBe('John');
  });
});
```

### Проверка тела запроса
```javascript
nock('https://api.example.com')
  .post('/users', { name: 'John', email: 'john@example.com' })
  .reply(201, { id: 1, name: 'John' });
```

### Проверка заголовков
```javascript
nock('https://api.example.com', {
  reqheaders: {
    authorization: 'Bearer token123',
  },
})
  .get('/users/1')
  .reply(200, { id: 1, name: 'John' });
```

---

## Пример: WireMock для интеграционных тестов

### docker-compose.test.yml
```yaml
services:
  wiremock:
    image: wiremock/wiremock:latest
    ports:
      - "8080:8080"
    volumes:
      - ./wiremock/mappings:/home/wiremock/mappings
      - ./wiremock/__files:/home/wiremock/__files
```

### mappings/payment-success.json
```json
{
  "request": {
    "method": "POST",
    "url": "/api/v1/charge"
  },
  "response": {
    "status": 200,
    "jsonBody": {
      "status": "approved",
      "transactionId": "test_123"
    },
    "headers": {
      "Content-Type": "application/json"
    }
  }
}
```

---

## Пример: msw (Mock Service Worker) для браузера

```typescript
// src/mocks/handlers.ts
import { rest } from 'msw';

export const handlers = [
  rest.get('/api/users/:id', (req, res, ctx) => {
    return res(
      ctx.json({ id: req.params.id, name: 'John' })
    );
  }),
];

// src/mocks/browser.ts
import { setupWorker } from 'msw';
import { handlers } from './handlers';

export const worker = setupWorker(...handlers);

// В тестах
import { worker } from './mocks/browser';

beforeAll(() => worker.start());
afterAll(() => worker.stop());
```

---

## Антипаттерны

| Ошибка | Как правильно |
|--------|---------------|
| Моки только для успешных сценариев | Мокайте и ошибки (4xx, 5xx, таймаут) |
| Моки не сбрасываются между тестами | Используйте `nock.cleanAll()`, `mock.reset()` |
| Production-код зависит от моков | Оборачивайте внешние вызовы в адаптеры |
| Фикстуры разбросаны по проекту | Храните фикстуры рядом с тестами |
| Моки устарели и не соответствуют API | Регулярно обновляйте моки или используйте record/replay |

---

## Чек-лист мокирования

- [ ] Моки покрывают успешные и ошибочные сценарии (4xx, 5xx, таймаут)
- [ ] После тестов моки сбрасываются
- [ ] В production-коде внешние вызовы обёрнуты в адаптер
- [ ] Для E2E тестов используется WireMock-контейнер в docker-compose
- [ ] Фикстуры хранятся рядом с тестами
- [ ] Есть тесты на retry-логику при ошибках API

---

## Best Practices

### 1. Адаптер для внешних API
```typescript
// services/payment-adapter.ts
export class PaymentAdapter {
  async charge(amount: number) {
    // Реальный вызов API
    return fetch('https://api.payment.com/charge', { ... });
  }
}

// В тестах подменяем адаптер
jest.mock('./payment-adapter');
```

### 2. Фабрики для моков
```typescript
// mocks/factories.ts
export const createMockUser = (overrides = {}) => ({
  id: faker.datatype.uuid(),
  name: faker.name.firstName(),
  email: faker.internet.email(),
  ...overrides,
});

// В тесте
const user = createMockUser({ role: 'admin' });
```

### 3. Изоляция тестов
```javascript
beforeEach(() => {
  nock.cleanAll();
});

afterEach(() => {
  nock.restore();
  nock.activate();
});
```