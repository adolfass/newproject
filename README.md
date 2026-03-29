# Agent Skills Template

🤖 Готовый шаблон для разработки проектов с использованием AI-агентов

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 🚀 Быстрый старт

### 1. Скопируйте шаблон

```bash
git clone https://github.com/adolfass/newproject.git my-project
cd my-project
```

### 2. Заполните PROJECT_BRIEF.md

Опишите ваш проект в файле `PROJECT_BRIEF.md`:
- Основная идея
- Тип проекта (бот, web, API, мобильное)
- Ключевой функционал
- Технические предпочтения
- Ограничения и сроки

### 3. Запустите агента

Дайте агенту инструкцию:

> "Прочитай PROJECT_BRIEF.md, затем следуй START.md"

Агент автоматически пройдёт весь workflow:
1. **RESEARCH** — сбор информации
2. **DESIGN** — архитектура
3. **PLAN** — планирование
4. **IMPLEMENT** — реализация
5. **DEPLOY** — деплой

---

## 📁 Структура

```
my-project/
├── PROJECT_BRIEF.md    # 🔴 Заполнить пользователем
├── START.md            # 🔴 Агент начинает отсюда
├── README.md           # Этот файл
├── LICENSE             # MIT License
├── .gitignore          # Git ignore
│
├── 01-RESEARCH.md      # Этап 1
├── 02-DESIGN.md        # Этап 2
├── 03-PLAN.md          # Этап 3
├── 04-IMPLEMENT.md     # Этап 4
├── 05-DEPLOY.md        # Этап 5
│
└── skills/             # 16 скиллов для агентов
    ├── api-design-skills.md
    ├── frontend-skills.md
    ├── security-skills.md
    ├── testing-skills.md
    ├── ci-cd-skills.md
    └── ... (ещё 11 файлов)
```

---

## 🛠️ Скиллы

### Основные
- **API Design** — REST, GraphQL, OpenAPI
- **Frontend** — React, Vue, оптимизация
- **Database** — БД, миграции, индексы
- **Security** — OWASP Top 10, JWT, bcrypt
- **Error Handling** — логирование, мониторинг

### Дополнительные
- **Code Review** — ревью кода
- **Testing** — unit, integration, E2E
- **CI/CD** — GitHub Actions, Docker
- **Documentation** — README, ADR, C4
- **Performance** — кэширование, оптимизация

### Специализированные
- **Telegram Bot E2E** — тесты для ботов
- **Mock External APIs** — моки для тестов
- **Test Data Management** — фабрики, фикстуры
- **Database Testing** — testcontainers
- **Agent Configuration** — настройка агента

---

## 📊 Workflow

```
PROJECT_BRIEF.md → START.md → RESEARCH → DESIGN → PLAN → IMPLEMENT → DEPLOY
```

Каждый этап подробно описан в соответствующем файле:

| Этап | Файл | Результат |
|------|------|-----------|
| RESEARCH | `01-RESEARCH.md` | Понимание проекта, стек, вопросы |
| DESIGN | `02-DESIGN.md` | C4 диаграммы, ADR, API spec |
| PLAN | `03-PLAN.md` | Декомпозиция, оценка, риски |
| IMPLEMENT | `04-IMPLEMENT.md` | Код, тесты, ревью, security audit |
| DEPLOY | `05-DEPLOY.md` | CI/CD, Docker, production |

---

## 📚 Документация

- [`README.md`](README.md) — полная документация шаблона
- [`START.md`](START.md) — инструкция для агента
- [`PROJECT_BRIEF.md`](PROJECT_BRIEF.md) — шаблон описания проекта
- [`skills/`](skills/) — все скиллы

---

## 🔐 Безопасность

Шаблон включает best practices по безопасности:

- ✅ Секреты в `.env` (не в коде)
- ✅ Валидация всех входных данных
- ✅ Параметризованные запросы к БД
- ✅ Rate limiting
- ✅ OWASP Top 10 защита
- ✅ Security audit на каждом этапе

---

## 🤝 Вклад

1. Fork репозиторий
2. Создай ветку (`git checkout -b feature/amazing-feature`)
3. Закоммить изменения (`git commit -m 'Add amazing feature'`)
4. Запушь (`git push origin feature/amazing-feature`)
5. Открой Pull Request

---

## 📄 Лицензия

MIT — см. [LICENSE](LICENSE) файл.

---

## 📬 Контакты

- **GitHub:** [@adolfass](https://github.com/adolfass)
- **Issues:** [Сообщить о проблеме](https://github.com/adolfass/newproject/issues)

---

**Версия:** 1.0  
**Последнее обновление:** 2026-03-29
