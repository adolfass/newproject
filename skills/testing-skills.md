# Testing Skills for Agents

## Цель
Писать тесты, которые быстро выявляют регрессии и служат живой документацией.

---

## Пирамида тестов (снизу вверх)

| Уровень | Доля | Описание |
|---------|------|----------|
| **Unit-тесты** | 70% | Изолированные, быстрые, мокают внешние зависимости |
| **Интеграционные тесты** | 20% | Проверяют взаимодействие с БД, API, файловой системой |
| **E2E тесты** | 10% | Проверяют критический пользовательский сценарий |

---

## Принципы хороших unit-тестов

### FIRST
- **Fast** – один тест должен выполняться < 0.1 с
- **Independent** – тесты не зависят друг от друга (порядок не важен)
- **Repeatable** – дают одинаковый результат при каждом запуске
- **Self-validating** – возвращают только pass/fail (без ручной проверки)
- **Timely** – пишутся до или вместе с кодом (TDD)

### Структура (AAA)
```javascript
// Arrange
const user = new User('John');
const repository = new MockUserRepository();

// Act
const result = userService.register(repository, user);

// Assert
expect(result.success).toBe(true);
expect(repository.save).toHaveBeenCalledWith(user);
```

---

## Что мокать, а что нет

### Мокать:
- HTTP-запросы
- Таймеры
- Случайность (Math.random, генерация ID)
- Файловую систему
- Очереди сообщений

### Не мокать:
- Простые структуры данных
- Валидаторы
- Утилиты без побочных эффектов
- Реальную БД в памяти (SQLite, H2) для тестов репозиториев

---

## TDD цикл (Red – Green – Refactor)

1. **Red** – Написать тест, который падает
2. **Green** – Написать минимальный код, чтобы тест прошёл
3. **Refactor** – Улучшить код без изменения поведения

---

## Покрытие кода

- **Цель:** 80%+ для критических модулей
- **Метрики:** line coverage, branch coverage
- **Инструменты:** Istanbul, JaCoCo, Coverage.py

> ⚠️ **Важно:** Качество тестов важнее количества. Не пишите тесты только для повышения покрытия.

---

## Пример: тест с моками (Python + pytest)

```python
from unittest.mock import Mock

def test_send_email():
    mailer = Mock()
    notifier = Notifier(mailer)

    notifier.send_welcome("user@example.com")

    mailer.send.assert_called_once_with(
        to="user@example.com",
        subject="Welcome",
        body=Mock(any=True)
    )
```

---

## Пример: тест на Node.js (Jest)

```javascript
describe('UserService', () => {
  let mockRepository;
  let service;

  beforeEach(() => {
    mockRepository = {
      findById: jest.fn(),
      save: jest.fn(),
    };
    service = new UserService(mockRepository);
  });

  it('должен вернуть пользователя по ID', async () => {
    mockRepository.findById.mockResolvedValue({ id: 1, name: 'John' });

    const result = await service.getUser(1);

    expect(result.name).toBe('John');
    expect(mockRepository.findById).toHaveBeenCalledWith(1);
  });

  it('должен выбросить ошибку, если пользователь не найден', async () => {
    mockRepository.findById.mockResolvedValue(null);

    await expect(service.getUser(999)).rejects.toThrow('User not found');
  });
});
```

---

## Антипаттерны

| Ошибка | Как правильно |
|--------|---------------|
| Тесты зависят от порядка выполнения | Каждый тест должен быть изолирован |
| Использование `sleep()` в тестах | Мокайте таймеры или используйте async/await |
| Тесты ходят в реальную сеть | Мокайте HTTP-запросы (nock, responses) |
| Проверка только счастливого пути | Тестируйте ошибки и краевые случаи |
| Тесты с фиксированными датами | Используйте freezeTime или мокайте Date |
| Один тест на всю функцию | Разбивайте на несколько тестов по сценариям |

---

## Чек-лист перед мержем

- [ ] Все unit-тесты проходят локально
- [ ] Добавлены тесты для новых путей (счастливый + несчастливый)
- [ ] Нет тестов, которые зависят от внешних сетевых вызовов
- [ ] Тесты не используют sleep или таймауты (используйте моки времени)
- [ ] Покрытие не упало более чем на 2% (если есть гейт в CI)
- [ ] Тесты читаемы и понятны без комментариев

---

## Инструменты

| Язык | Unit-тесты | Моки | Покрытие |
|------|------------|------|----------|
| JavaScript | Jest, Mocha | Jest, Sinon | Istanbul, c8 |
| Python | pytest, unittest | unittest.mock, pytest-mock | Coverage.py, pytest-cov |
| Java | JUnit, TestNG | Mockito, MockK | JaCoCo |
| Go | testing | gomock, mockify | go test -cover |
| Ruby | RSpec, Minitest | RSpec mocks, Mocha | SimpleCov |