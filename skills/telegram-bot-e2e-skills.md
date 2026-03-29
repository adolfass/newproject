# Telegram Bot E2E Testing Skills for Agents

## Цель
Автоматизировать сквозное тестирование Telegram-ботов: от отправки команды до проверки ответа, включая колбэки, inline-клавиатуры и media.

---

## Когда нужны E2E тесты для бота

- **Смок-тесты критического функционала** (регистрация, оплата, получение данных)
- **Регрессия** после рефакторинга логики обработки сообщений
- **Проверка интеграции с внешними API** (платежи, CRM) через реальное поведение бота

---

## Два подхода

| Подход | Инструменты | Что тестирует | Сложность CI | Скорость |
|--------|-------------|---------------|--------------|----------|
| **Low-level API** | MTProto (gramjs, pyrogram) | Логику ответов, клавиатур, callback-запросов | Низкая | Быстро (~1-3 сек) |
| **Full E2E (UI)** | Playwright + Telegram Web | Полное поведение пользователя, UI, медиа | Высокая | Медленно (~10+ сек) |

---

## Когда использовать Low-level API (MTProto)

✅ Нужно быстро проверить 90% бизнес-логики
✅ Бот не использует сложный UI (только текст, кнопки, колбэки)
✅ CI окружение ограничено (нет поддержки Docker с браузером)

---

## Когда использовать Full E2E (Playwright)

✅ Бот отправляет медиа (фото, видео, стикеры) – нужно убедиться, что они корректно отображаются
✅ Есть асинхронные обновления (бот сам пишет через минуту)
✅ Тестирование сценариев с несколькими пользователями (чат, группа)

---

## 1. Low-level API тестирование (MTProto)

### Принцип
Вы создаёте **тестового Telegram-пользователя** и через MTProto-клиент отправляете сообщения вашему боту. Затем проверяете ответ бота.

### Инструменты
- **Node.js:** `gramjs`
- **Python:** `pyrogram`, `telethon`

### Пример на Node.js + gramjs

```javascript
import { TelegramClient } from 'gramjs';
import { StringSession } from 'gramjs/sessions';

// Настройки тестового аккаунта (хранить в secrets CI)
const apiId = process.env.TEST_USER_API_ID;
const apiHash = process.env.TEST_USER_API_HASH;
const session = new StringSession(process.env.TEST_USER_SESSION);

const client = new TelegramClient(session, apiId, apiHash, {});

await client.start({
  phoneNumber: process.env.TEST_USER_PHONE,
  password: async () => process.env.TEST_USER_2FA,
});

// Отправка команды боту
const botUsername = 'my_test_bot';
await client.sendMessage(botUsername, { message: '/start' });

// Получение ответа
const history = await client.getMessages(botUsername, { limit: 1 });
const lastMessage = history[0];
console.log(lastMessage.text);

// Проверка inline-клавиатуры
if (lastMessage.replyMarkup) {
  const button = lastMessage.replyMarkup.rows[0].buttons[0];
  await client.invoke(new Api.messages.GetBotCallbackAnswer({
    peer: botUsername,
    msgId: lastMessage.id,
    data: button.data,
  }));
}
```

### Управление сессией в CI

1. Один раз вручную запустить скрипт авторизации
2. Получить строку сессии (`StringSession`)
3. Сохранить в CI secrets
4. Использовать эту сессию для каждого запуска тестов

### Пример сценария теста (Jest)

```javascript
describe('Bot E2E (MTProto)', () => {
  it('должен ответить на /start приветствием', async () => {
    await client.sendMessage(botUsername, { message: '/start' });
    const reply = await waitForBotResponse(botUsername, client, 5000);
    expect(reply.text).toContain('Привет');
  });

  it('должен показать меню после нажатия "Каталог"', async () => {
    await client.sendMessage(botUsername, { message: '/menu' });
    const reply = await waitForBotResponse(botUsername, client);
    const button = extractButton(reply, 'Каталог');

    await client.invoke(new Api.messages.GetBotCallbackAnswer({
      peer: botUsername,
      msgId: reply.id,
      data: button.data,
    }));

    const newReply = await waitForBotResponse(botUsername, client);
    expect(newReply.text).toContain('Выберите категорию');
  });
});
```

---

## 2. Full E2E тестирование (Telegram Web + Playwright)

### Принцип
Запускаете headless-браузер, открываете web.telegram.org, логинитесь тестовым аккаунтом, находите диалог с ботом и эмулируете действия пользователя.

### Пример (Playwright + TypeScript)

```typescript
import { test, expect } from '@playwright/test';

test('бот отвечает на /start через Telegram Web', async ({ page }) => {
  // 1. Логин (сохранение состояния для всех тестов)
  await page.goto('https://web.telegram.org/k/');

  // 2. Найти бота в списке диалогов
  await page.click(`.chatlist-item:has-text("${botUsername}")`);

  // 3. Отправить команду
  await page.fill('.input-message-input', '/start');
  await page.press('.input-message-input', 'Enter');

  // 4. Дождаться ответа
  const lastMessage = page.locator('.message:last-child');
  await expect(lastMessage).toContainText('Привет');

  // 5. Нажать inline-кнопку
  await page.click('button:has-text("Каталог")');
  await expect(page.locator('.message:last-child')).toContainText('Категории');
});
```

### Сохранение состояния (чтобы не логиниться в каждом тесте)

```typescript
// global-setup.ts
export default async function globalSetup() {
  const browser = await chromium.launch();
  const page = await browser.newPage();

  await page.goto('https://web.telegram.org/k/');
  // ... выполнить логин один раз

  await page.context().storageState({ path: 'telegram-auth.json' });
}

// в тестах:
test.use({ storageState: 'telegram-auth.json' });
```

---

## Запуск в CI

### Вариант 1: MTProto (простой)

```yaml
name: E2E Tests (MTProto)
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run test:e2e:mtproto
        env:
          TEST_USER_API_ID: ${{ secrets.TEST_USER_API_ID }}
          TEST_USER_API_HASH: ${{ secrets.TEST_USER_API_HASH }}
          TEST_USER_SESSION: ${{ secrets.TEST_USER_SESSION }}
          BOT_USERNAME: ${{ secrets.BOT_USERNAME }}
```

### Вариант 2: Playwright + Telegram Web

```yaml
name: E2E Tests (Playwright)
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: mcr.microsoft.com/playwright:v1.40.0-focal
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npm run test:e2e:web
        env:
          TEST_USER_PHONE: ${{ secrets.TEST_USER_PHONE }}
          TEST_USER_PASSWORD: ${{ secrets.TEST_USER_PASSWORD }}
```

---

## Best Practices

### Изоляция тестов
- Создайте **отдельный Telegram-аккаунт** для тестов
- Очищайте диалог с ботом перед каждым тестом

```javascript
await client.invoke(new Api.messages.DeleteHistory({
  peer: botUsername,
  maxId: 0,
  revoke: true,
}));
```

### Таймауты и retry
Telegram API может отвечать с задержкой – используйте retry logic.

### Не тестируйте через MTProto в production
Можно получить бан за флуд – используйте staging-бота.

### Параллельные тесты
- Для MTProto: используйте разных тестовых пользователей
- Для Web: только одного (Telegram Web не поддерживает несколько сессий)

---

## Антипаттерны

| Ошибка | Как правильно |
|--------|---------------|
| Использование личного аккаунта | Создайте отдельный тестовый аккаунт |
| Тесты зависят от предыдущих сообщений | Очищайте диалог перед каждым тестом |
| Нет таймаутов на ответ бота | Добавляйте waitFor с timeout 5-10 сек |
| Тесты без моков внешних API | Мокайте платежи и другие внешние вызовы |
| Запуск в production без staging | Тестируйте только на staging-боте |

---

## Чек-лист внедрения E2E тестов

- [ ] Выбран подход: MTProto (быстрый) или Playwright (полный)
- [ ] Создан тестовый Telegram-аккаунт и получены api_id/api_hash
- [ ] Написан первый смок-тест (/start -> приветствие)
- [ ] Настроен CI с необходимыми secrets
- [ ] Добавлены тесты на критический функционал (оплата, регистрация)
- [ ] Тесты запускаются автоматически на каждый pull request

---

## Инструменты

| Категория | Инструменты |
|-----------|-------------|
| **MTProto клиенты** | gramjs (Node.js), pyrogram, telethon (Python) |
| **E2E браузер** | Playwright, Puppeteer |
| **Тест-раннеры** | Jest, Mocha, pytest |
| **CI/CD** | GitHub Actions, GitLab CI |