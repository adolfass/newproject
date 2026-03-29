# CI/CD Skills for Agents

## Цель
Автоматизировать проверки, сборку, тестирование и деплой так, чтобы каждый коммит мог безопасно отправиться в production.

---

## Обязательные стадии пайплайна

### 1. Проверка кода (быстрая, < 1 мин)
- `lint` – линтер кода
- `format` – проверка форматирования
- `type check` – TypeScript, mypy, pyright
- `security scan` – npm audit, safety, gosec

### 2. Тестирование (средняя, < 10 мин)
- `unit tests` – с моками
- `integration tests` – с лёгкой БД, контейнерами
- `report coverage` – отправка в Codecov/Coveralls

### 3. Сборка и упаковка
- `build` – компиляция, бандлинг
- `docker build` – если приложение контейнеризировано
- `push to registry` – Docker Hub, GHCR, ECR

### 4. Деплой (по средам)
- `deploy staging` – после каждого коммита в основную ветку
- `smoke tests on staging` – базовые проверки (health check, критический сценарий)
- `deploy production` – вручную или после успешного тестирования на staging

---

## Стратегии деплоя без даунтайма

| Стратегия | Плюсы | Минусы |
|-----------|-------|--------|
| **Blue-Green** | Мгновенный откат, нет даунтайма | Нужно 2 окружения, стоимость |
| **Canary** | Постепенный rollout, снижение риска | Сложнее мониторинг, нужен трафик-сплиттер |
| **Feature Flags** | Отключение фичи без деплоя | Технический долг (флаги надо убирать) |
| **Rolling Update** | Нет простоя, экономия ресурсов | Временная неконсистентность версий |

---

## CI-триггеры

| Событие | Действие |
|---------|----------|
| `push` на любую ветку | Запуск lint + unit tests |
| `pull_request` (синхронизация) | Интеграционные тесты + сборка |
| `push` в `main`/`master` | Деплой на staging + e2e тесты |
| `release` тег | Деплой в production |

---

## Инструменты

| Категория | Инструменты |
|-----------|-------------|
| **CI платформы** | GitHub Actions, GitLab CI, Jenkins, CircleCI, Buildkite |
| **CD платформы** | ArgoCD, Spinnaker, Flux, Tekton |
| **Кэширование** | actions/cache, Gradle cache, npm cache |
| **Контейнеры** | Docker, Podman, Kaniko (для CI) |
| **Оркестрация** | Kubernetes, Docker Compose, Nomad |

---

## Пример: GitHub Actions workflow

```yaml
name: CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm test -- --coverage
      - uses: codecov/codecov-action@v3
        with:
          files: ./coverage/lcov.info

  build:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  deploy-staging:
    needs: build
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
      - name: Deploy to staging
        run: |
          echo "Deploying to staging..."
          # ваш скрипт деплоя

  deploy-production:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
      - name: Deploy to production
        run: |
          echo "Deploying to production..."
          # ваш скрипт деплоя
```

---

## Пример: Docker + CI

```yaml
# .github/workflows/docker.yml
name: Docker Build & Push

on:
  push:
    tags: ['v*']

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            myapp:${{ github.ref_name }}
            myapp:latest
          cache-from: type=registry,ref=myapp:buildcache
          cache-to: type=registry,ref=myapp:buildcache,mode=max
```

---

## Антипаттерны

| Ошибка | Как правильно |
|--------|---------------|
| Пайплайн выполняется > 30 минут | Параллельте задачи, кэшируйте зависимости |
| Секреты в коде или логах | Используйте secrets manager, маскируйте вывод |
| Деплой без тестов на staging | Всегда тестируйте на staging перед production |
| Нет отката | Имейте план rollback (previous image, backup БД) |
| Ручные шаги в пайплайне | Автоматизируйте всё, что можно |
| Игнорирование упавших сборок | Исправляйте немедленно, не накапливайте |

---

## Чек-лист настройки CI/CD

- [ ] Пайплайн зелёный для нового коммита
- [ ] Время выполнения полного пайплайна < 15 минут
- [ ] Настроены уведомления о падениях (Slack, e-mail)
- [ ] Есть возможность отката к предыдущей версии
- [ ] Секреты хранятся в безопасном хранилище (GitHub Secrets, Vault)
- [ ] Production деплоится только из тегированного коммита или после ручного подтверждения
- [ ] Артефакты сборки сохраняются (docker images, бинарники)
- [ ] Есть health check после деплоя

---

## Best Practices

### Кэширование
```yaml
# Кэш зависимостей npm
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-npm-

# Кэш Docker слоёв
- uses: docker/setup-buildx-action@v3
  with:
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

### Параллелизация тестов
```yaml
test:
  strategy:
    matrix:
      node: [18, 20]
      os: [ubuntu-latest, macos-latest]
  runs-on: ${{ matrix.os }}
```

### Environment Protection
```yaml
deploy-production:
  environment:
    name: production
    url: https://myapp.com
```