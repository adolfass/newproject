# Этап 5: DEPLOY — CI/CD и выпуск в production

## Цель
Автоматизировать доставку кода в production с проверками безопасности, тестами и мониторингом.

---

## Шаг 5.1: CI Пайплайн

**Создать `.github/workflows/ci.yml`:**

```yaml
name: CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: '20'
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ─────────────────────────────────────────────────────
  # 1. LINT — Проверка кода (быстрая, < 1 мин)
  # ─────────────────────────────────────────────────────
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run ESLint
        run: npm run lint
      
      - name: Check formatting
        run: npm run format:check
      
      - name: Type check
        run: npm run type-check

  # ─────────────────────────────────────────────────────
  # 2. TEST — Тестирование (средняя, < 10 мин)
  # ─────────────────────────────────────────────────────
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    needs: lint
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run unit tests
        run: npm run test:unit
        env:
          DATABASE_URL: postgres://test:test@localhost:5432/testdb
      
      - name: Run integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: postgres://test:test@localhost:5432/testdb
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/lcov.info
          fail_ci_if_error: false

  # ─────────────────────────────────────────────────────
  # 3. SECURITY — Проверка безопасности
  # ─────────────────────────────────────────────────────
  security:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    needs: test
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run npm audit
        run: npm audit --audit-level=moderate
        continue-on-error: true
      
      - name: Run SAST (Semgrep)
        uses: returntocorp/semgrep-action@v1
        with:
          config: >-
            p/security-audit
            p/secrets
            p/owasp-top-10
      
      - name: Check for secrets in code
        run: npx git-secrets --scan

  # ─────────────────────────────────────────────────────
  # 4. BUILD — Сборка и Docker
  # ─────────────────────────────────────────────────────
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    needs: [test, security]
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
    
    permissions:
      contents: read
      packages: write
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run build
        run: npm run build
      
      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
          retention-days: 7
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.ref_name }}
          cache-from: type=registry,ref=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:buildcache
          cache-to: type=registry,ref=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:buildcache,mode=max

  # ─────────────────────────────────────────────────────
  # 5. DEPLOY-STAGING — Деплой на staging
  # ─────────────────────────────────────────────────────
  deploy-staging:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    needs: build
    if: github.ref == 'refs/heads/develop'
    environment:
      name: staging
      url: https://staging.example.com
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Download build artifacts
        uses: actions/download-artifact@v4
        with:
          name: dist
          path: dist/
      
      - name: Deploy to staging
        run: |
          echo "Deploying to staging..."
          # Ваш скрипт деплоя (kubectl, ssh, etc.)
      
      - name: Wait for deployment
        run: sleep 30
      
      - name: Health check
        run: |
          curl -f https://staging.example.com/health || exit 1

  # ─────────────────────────────────────────────────────
  # 6. E2E — E2E тесты на staging
  # ─────────────────────────────────────────────────────
  e2e:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    needs: deploy-staging
    if: github.ref == 'refs/heads/develop'
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Install Playwright
        run: npx playwright install --with-deps chromium
      
      - name: Run E2E tests
        run: npm run test:e2e
        env:
          BASE_URL: https://staging.example.com
      
      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: e2e-results
          path: test-results/
          retention-days: 7

  # ─────────────────────────────────────────────────────
  # 7. DEPLOY-PRODUCTION — Деплой в production
  # ─────────────────────────────────────────────────────
  deploy-production:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    needs: [build, e2e]
    if: github.ref == 'refs/heads/main'
    environment:
      name: production
      url: https://example.com
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Download build artifacts
        uses: actions/download-artifact@v4
        with:
          name: dist
          path: dist/
      
      - name: Deploy to production
        run: |
          echo "Deploying to production..."
          # Ваш скрипт деплоя
      
      - name: Wait for deployment
        run: sleep 60
      
      - name: Health check
        run: |
          curl -f https://example.com/health || exit 1
      
      - name: Smoke tests
        run: |
          # Критические сценарии
          curl -f https://example.com/api/health
          curl -f https://example.com/api/version
```

---

## Шаг 5.2: Dockerfile (Multi-stage build)

**Создать `Dockerfile`:**

```dockerfile
# ─────────────────────────────────────────────────────
# Stage 1: Builder
# ─────────────────────────────────────────────────────
FROM node:20-alpine AS builder

WORKDIR /app

# Копируем package files
COPY package*.json ./
COPY package-lock.json ./

# Устанавливаем зависимости
RUN npm ci

# Копируем исходный код
COPY . .

# Собираем проект
RUN npm run build

# ─────────────────────────────────────────────────────
# Stage 2: Production
# ─────────────────────────────────────────────────────
FROM node:20-alpine AS production

WORKDIR /app

# Создаём не-root пользователя
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Копируем только необходимое из builder
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/dist ./dist

# Устанавливаем только production зависимости
RUN npm ci --only=production && \
    npm cache clean --force

# Копируем файлы для не-root пользователя
RUN chown -R nodejs:nodejs /app

USER nodejs

# Открываем порт
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node dist/healthcheck.js

# Запуск приложения
CMD ["node", "dist/index.js"]
```

---

## Шаг 5.3: Docker Compose (для локальной разработки)

**Создать `docker-compose.yml`:**

```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgres://user:pass@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    healthcheck:
      test: ["CMD", "node", "dist/healthcheck.js"]
      interval: 30s
      timeout: 3s
      retries: 3

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=myapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
  redis_data:
```

---

## Шаг 5.4: Стратегии деплоя

### Blue-Green Deploy

```
┌─────────────┐         ┌─────────────┐
│   Blue      │         │    Green    │
│  (v1.0.0)   │         │  (v1.1.0)   │
│  production │         │   staging   │
└─────────────┘         └─────────────┘
       │                       │
       └──────────┬────────────┘
                  │
           Load Balancer
                  │
       ┌──────────┴────────────┐
       │                       │
       ▼                       ▼
   100% трафика           0% трафика

# После тестирования Green
       │                       │
       └──────────┬────────────┘
                  │
           Load Balancer
                  │
       ┌──────────┴────────────┐
       │                       │
       ▼                       ▼
   0% трафика            100% трафика
```

### Canary Deploy

```
Версия 1.0.0 (Blue) — 90% трафика
Версия 1.1.0 (Green) — 10% трафика

# Если ошибок нет, постепенно увеличиваем:
# 10% → 25% → 50% → 75% → 100%
```

### Rolling Update

```
Pod 1: v1.0.0 → v1.1.0
Pod 2: v1.0.0 → v1.1.0
Pod 3: v1.0.0 → v1.1.0

# Поочерёдное обновление подов без простоя
```

---

## Шаг 5.5: Post-deploy проверки

### Smoke Tests

**Создать `tests/smoke/smoke.test.ts`:**

```typescript
import fetch from 'node-fetch';

const BASE_URL = process.env.BASE_URL || 'https://example.com';

describe('Smoke Tests', () => {
  it('должен вернуть 200 на health check', async () => {
    const response = await fetch(`${BASE_URL}/health`);
    expect(response.status).toBe(200);
  });

  it('должен вернуть версию приложения', async () => {
    const response = await fetch(`${BASE_URL}/api/version`);
    const data = await response.json();
    expect(data.version).toBeDefined();
  });

  it('должен ответить на критический эндпоинт', async () => {
    const response = await fetch(`${BASE_URL}/api/users`, {
      headers: { Authorization: `Bearer ${process.env.TEST_TOKEN}` },
    });
    expect([200, 401]).toContain(response.status);
  });
});
```

### Monitoring Setup

**Создать `docs/monitoring.md`:**

```markdown
# Мониторинг

## Метрики для отслеживания

### Application Metrics
- **Request rate** — запросов в секунду
- **Error rate** — процент ошибок (должен быть < 1%)
- **Latency** — p50, p95, p99 (цель: p99 < 500ms)
- **Throughput** — обработанных запросов в секунду

### Infrastructure Metrics
- **CPU usage** — должен быть < 70%
- **Memory usage** — должен быть < 80%
- **Disk usage** — должен быть < 85%
- **Network I/O** — входящий/исходящий трафик

### Business Metrics
- **Active users** — пользователей онлайн
- **Conversion rate** — конверсия в целевое действие
- **Revenue** — выручка в реальном времени

## Алерты

| Метрика | Порог | Действие |
|---------|-------|----------|
| Error rate | > 5% за 5 мин | PagerDuty |
| Latency p99 | > 1000ms за 10 мин | Slack |
| CPU usage | > 90% за 5 мин | Slack |
| Memory usage | > 95% за 5 мин | PagerDuty |
| Disk usage | > 90% | Slack |

## Дашборды

- **Grafana** — основные метрики
- **Kibana** — логи
- **Jaeger** — трассировка
```

---

## Шаг 5.6: Откат (Rollback)

**План отката:**

```bash
# 1. Остановить деплой
kubectl rollout pause deployment/app

# 2. Откатиться к предыдущей версии
kubectl rollout undo deployment/app

# 3. Или откат к конкретной ревизии
kubectl rollout undo deployment/app --to-revision=3

# 4. Проверить статус
kubectl rollout status deployment/app

# 5. Уведомить команду
# Отправить сообщение в Slack/Telegram
```

**Создать `.github/workflows/rollback.yml`:**

```yaml
name: Rollback

on:
  workflow_dispatch:
    inputs:
      target_version:
        description: 'Version to rollback to'
        required: true
        default: 'previous'

jobs:
  rollback:
    runs-on: ubuntu-latest
    environment: production
    
    steps:
      - name: Rollback to previous version
        run: |
          echo "Rolling back to ${{ github.event.inputs.target_version }}..."
          # Ваш скрипт отката
```

---

## Чек-лист DEPLOY

- [ ] CI пайплайн зелёный (все стадии пройдены)
- [ ] Security scan пройден (нет критических уязвимостей)
- [ ] Docker образ оптимизирован (multi-stage, < 200MB)
- [ ] Деплой на staging успешен
- [ ] E2E тесты на staging пройдены
- [ ] Production деплой согласован
- [ ] Smoke tests после деплоя пройдены
- [ ] Мониторинг настроен (дашборды, метрики)
- [ ] Алерты настроены (Slack, PagerDuty)
- [ ] План отката готов

---

## Важные напоминания

⚠️ **НЕ деплоить в пятницу вечером:**
- Деплой в начале недели (Вт-Чт)
- Оставить время на фикс если что-то пойдёт не так

⚠️ **ВСЕГДА делать smoke tests после деплоя:**
- Health check
- Критические сценарии
- Проверка интеграций

⚠️ **Иметь план отката:**
- Знать как откатиться
- Протестировать откат заранее

⚠️ **Мониторить после деплоя:**
- Следить за метриками 1-2 часа
- Быть готовым к откату

---

## Завершение workflow

**После успешного деплоя:**

1. ✅ Все этапы workflow завершены (RESEARCH → DESIGN → PLAN → IMPLEMENT → DEPLOY)
2. ✅ Код в production
3. ✅ Мониторинг настроен
4. ✅ Документация обновлена

**Создать `docs/post-mortem.md` (если были проблемы):**

```markdown
# Post-Mortem: [Дата] — [Описание инцидента]

## Хронология
- [время] — началось развёртывание
- [время] — обнаружена проблема
- [время] — начат откат
- [время] — сервис восстановлен

## Причина
[корневая причина]

## Последствия
- [время простоя]
- [затронутые пользователи]
- [потери]

## Уроки
- [что улучшить]
- [что добавить]

## Action Items
- [ ] [задача 1]
- [ ] [задача 2]
```

---

**Workflow завершён. Готов к новому проекту!**
