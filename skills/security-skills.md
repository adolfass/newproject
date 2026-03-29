# Security Skills for Agents

## Цель
Писать код, устойчивый к атакам, с минимальной поверхностью для эксплуатации.

---

## Ключевые принципы

### 1. Аутентификация и управление сессиями

- Используйте стандартные протоколы (OAuth2, OpenID Connect), не изобретайте своё
- Пароли: хранить только хэш с солью (bcrypt, cost factor ≥ 10)
- JWT: подписывайте, не храните секреты в самом токене, устанавливайте короткое время жизни
- MFA – обязательно для критических действий

```javascript
// ✅ Хорошо – bcrypt для хэширования
const bcrypt = require('bcrypt');
const saltRounds = 12;

const hash = await bcrypt.hash(password, saltRounds);
const isValid = await bcrypt.compare(password, hash);

// ✅ Хорошо – JWT с коротким TTL
const token = jwt.sign(
  { userId: user.id, role: user.role },
  process.env.JWT_SECRET,
  { expiresIn: '15m' }  // access token
);

// Refresh token с ротацией
const refreshToken = jwt.sign(
  { userId: user.id, type: 'refresh' },
  process.env.REFRESH_SECRET,
  { expiresIn: '7d' }
);
```

---

### 2. Авторизация

- Проверяйте права **на каждом уровне** (frontend, backend, БД)
- Frontend-проверки только для UX, не для безопасности
- Используйте policy-based access control (Casbin, OPA) или ролевую модель

```javascript
// ✅ Хорошо – middleware для проверки прав
function requireRole(...roles) {
  return (req, res, next) => {
    if (!req.user || !roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Forbidden' });
    }
    next();
  };
}

// Использование
app.delete('/users/:id',
  authenticate,
  requireRole('admin'),
  deleteUser
);

// ✅ Хорошо – проверка на уровне данных
async function getUser(userId, currentUser) {
  const user = await db.query(
    'SELECT * FROM users WHERE id = $1 AND (id = $2 OR role = $3)',
    [userId, currentUser.id, currentUser.role === 'admin' ? 'admin' : null]
  );
  return user;
}
```

---

### 3. Валидация входных данных

- Белый список – разрешайте только ожидаемые форматы
- Никогда не доверяйте `Content-Type`, `Origin`, `Referer` – они подделываются
- SQL-инъекции: параметризованные запросы или ORM
- XSS: экранирование контекстно-зависимое (HTML, JS, CSS, URL)

```javascript
// ✅ Хорошо – валидация с Zod
import { z } from 'zod';

const createUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8).regex(/[A-Z]/, 'Must contain uppercase'),
  name: z.string().min(1).max(100),
});

function createUser(req, res) {
  const result = createUserSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(400).json({ errors: result.error.errors });
  }
  // ...
}

// ✅ Хорошо – параметризованный запрос
const user = await db.query(
  'SELECT * FROM users WHERE email = $1',
  [email]  // параметризация защищает от SQL-инъекции
);

// ✅ Хорошо – санитизация HTML
import DOMPurify from 'dompurify';
const cleanHtml = DOMPurify.sanitize(userInput, {
  ALLOWED_TAGS: ['b', 'i', 'p', 'a'],
  ALLOWED_ATTR: ['href']
});
```

---

### 4. Защита от CSRF и кликджекинга

- CSRF токены в формах или `SameSite=Strict; Secure` для кук
- Заголовок `X-Frame-Options: DENY` или `CSP: frame-ancestors 'none'`

```javascript
// Express middleware для безопасности
app.use((req, res, next) => {
  // CSRF защита
  res.setHeader('X-CSRF-Token', generateCsrfToken(req.session));

  // Clickjacking защита
  res.setHeader('X-Frame-Options', 'DENY');

  // CSP
  res.setHeader('Content-Security-Policy', [
    "default-src 'self'",
    "script-src 'self'",
    "style-src 'self' 'unsafe-inline'",
    "frame-ancestors 'none'"
  ].join('; '));

  // XSS защита
  res.setHeader('X-XSS-Protection', '1; mode=block');

  // MIME sniffing защита
  res.setHeader('X-Content-Type-Options', 'nosniff');

  next();
});
```

---

### 5. Dependency safety

- Регулярно обновляйте зависимости (особенно косвенные)
- Используйте `npm audit`, `safety check`, Dependabot
- Включайте SCA (Software Composition Analysis) в CI

```bash
# Проверка уязвимостей
npm audit
pip safety check
bundle audit

# Автоматическое обновление
npx npm-check-updates -u
```

---

## Инструменты

| Категория | Инструменты |
|-----------|-------------|
| **Статический анализ** | SonarQube, Semgrep, Brakeman (Rails), ESLint security |
| **Динамический анализ** | OWASP ZAP, Burp Suite |
| **Управление секретами** | HashiCorp Vault, AWS Secrets Manager, Doppler |
| **Сканирование зависимостей** | Snyk, Dependabot, npm audit, safety |
| **WAF** | Cloudflare, AWS WAF, ModSecurity |

---

## Чек-лист

- [ ] Все эндпоинты, кроме публичных, требуют аутентификации
- [ ] Нет hardcoded секретов в коде (используются переменные окружения)
- [ ] Реализован лимит попыток входа (brute-force защита)
- [ ] Логируются все неудачные попытки доступа
- [ ] Проведена проверка зависимостей на известные уязвимости
- [ ] Пароли хэшированы с bcrypt/Argon2
- [ ] HTTPS используется везде (HSTS заголовок)

---

## OWASP Top 10 защита

### A01: Broken Access Control
```javascript
// ✅ Проверяйте права на каждый ресурс
async function getDocument(docId, user) {
  const doc = await db.query(
    'SELECT * FROM documents WHERE id = $1 AND owner_id = $2',
    [docId, user.id]
  );
  if (!doc) throw new ForbiddenError();
  return doc;
}
```

### A02: Cryptographic Failures
```javascript
// ✅ Используйте TLS везде
// ✅ Хэшируйте пароли (bcrypt, Argon2)
// ✅ Шифруйте чувствительные данные
const crypto = require('crypto');

function encrypt(text, key) {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  return { iv: iv.toString('hex'), encrypted };
}
```

### A03: Injection
```javascript
// ✅ Параметризованные запросы
await db.query('SELECT * FROM users WHERE id = $1', [userId]);

// ✅ Валидация входных данных
const schema = z.object({ id: z.number().int().positive() });
```

### A04: Insecure Design
```javascript
// ✅ Rate limiting
import rateLimit from 'express-rate-limit';

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 минут
  max: 5, // 5 попыток
  message: 'Too many login attempts',
});

app.post('/login', loginLimiter, loginHandler);
```

### A05: Security Misconfiguration
```javascript
// ✅ Безопасные заголовки
app.use(helmet());

// ✅ Отключение детальных ошибок в production
if (process.env.NODE_ENV === 'production') {
  app.use((err, req, res, next) => {
    logger.error(err);
    res.status(500).json({ error: 'Internal server error' });
  });
}
```

### A06: Vulnerable Components
```bash
# ✅ Регулярное обновление
npm audit fix
npx npm-check-updates -u

# ✅ CI проверка
npx audit-ci --moderate
```

### A07: Authentication Failures
```javascript
// ✅ MFA для критических действий
async function requireMFA(req, res, next) {
  if (!req.user.mfaVerified) {
    return res.status(403).json({
      error: 'MFA required',
      mfaRequired: true
    });
  }
  next();
}

// ✅ Блокировка после неудачных попыток
const loginAttempts = new Map();

function checkLoginAttempts(userId) {
  const attempts = loginAttempts.get(userId) || 0;
  if (attempts >= 5) {
    throw new Error('Account locked');
  }
}
```

### A08: Software and Data Integrity Failures
```javascript
// ✅ Проверка целостности данных
const crypto = require('crypto');

function verifySignature(data, signature, publicKey) {
  const verifier = crypto.createVerify('SHA256');
  verifier.update(data);
  verifier.end();
  return verifier.verify(publicKey, signature, 'base64');
}
```

### A09: Security Logging and Monitoring Failures
```javascript
// ✅ Логирование всех попыток доступа
logger.info({
  userId,
  ip: req.ip,
  action: 'login_attempt',
  success: true
}, 'User login');

// ✅ Алерты на подозрительную активность
if (loginAttempts.get(userId) > 10) {
  alertSecurityTeam(`Brute force detected for user ${userId}`);
}
```

### A10: Server-Side Request Forgery (SSRF)
```javascript
// ✅ Валидация URL перед запросом
import http from 'http';
import https from 'https';
import { URL } from 'url';

function isSafeUrl(urlString) {
  const url = new URL(urlString);
  const ip = net.isIP(url.hostname);

  // Блокировка внутренних IP
  if (ip === 4) {
    const [a, b] = url.hostname.split('.').map(Number);
    if (a === 10 || (a === 172 && b >= 16 && b <= 31) || (a === 192 && b === 168)) {
      return false;
    }
  }

  // Разрешать только http/https
  return ['http:', 'https:'].includes(url.protocol);
}

async function fetchUrl(urlString) {
  if (!isSafeUrl(urlString)) {
    throw new Error('Unsafe URL');
  }
  // ...
}
```

---

## Best Practices

### 1. Хранение секретов
```bash
# ✅ Хорошо – переменные окружения
DATABASE_URL=postgres://user:pass@localhost/db
JWT_SECRET=your-secret-key

// В коде
const dbUrl = process.env.DATABASE_URL;
const jwtSecret = process.env.JWT_SECRET;

// ❌ Плохо – хардкод
const JWT_SECRET = 'super-secret-key';
```

### 2. Secure headers
```javascript
import helmet from 'helmet';
app.use(helmet());
```

### 3. Rate limiting
```javascript
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  message: 'Too many requests',
});

app.use('/api/', limiter);
```

### 4. Input sanitization
```javascript
import validator from 'validator';

// Escape HTML
const safe = validator.escape(userInput);

// Validate email
const isEmail = validator.isEmail(userInput);

// Normalize URL
const normalized = validator.normalizeEmail(userInput);
```