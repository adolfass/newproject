# Frontend Skills for Agents

## Цель
Фронтенд, который не раздувает bundle, не теряет данные пользователя и не просаживает производительность.

---

## Ключевые принципы

### 1. Оптимизация загрузки

- **Code splitting** – разделяйте точки входа (React.lazy, dynamic import)
- **Tree shaking** – используйте ES-модули и не импортируйте целые библиотеки
  ```javascript
  // ✅ Хорошо
  import debounce from 'lodash/debounce';

  // ❌ Плохо
  import _ from 'lodash';
  ```
- **Сжатие** – Brotli или gzip на сервере
- **Кэширование** – правильные заголовки `Cache-Control` для статики (build-hash в имени файла)

---

### 2. Безопасность

- **Content Security Policy (CSP)** – запрещайте inline-скрипты и недоверенные домены
  ```
  Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'
  ```
- **XSS защита** – всегда экранируйте данные, вставляемые в DOM
  ```javascript
  // ✅ Хорошо – React экранирует по умолчанию
  <div>{userInput}</div>

  // ❌ Плохо
  <div dangerouslySetInnerHTML={{__html: userInput}} />
  ```
- **Хранение токенов** – предпочтительно httpOnly cookies
- **CSRF** – используйте anti-CSRF токены или `SameSite=Strict` для кук

---

### 3. Надёжность и обработка ошибок

- **Глобальный обработчик ошибок** – `window.onerror` / ErrorBoundary (React)
- **Не проглатывайте ошибки** – всегда логируйте их во внешний сервис (Sentry, Crashlytics)
- **Retry механизмы** – для запросов с экспоненциальной задержкой

```javascript
async function loadUser(id) {
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    return userSchema.parse(data);
  } catch (err) {
    Sentry.captureException(err);
    showToast("Не удалось загрузить пользователя");
    return null;
  }
}
```

---

### 4. Производительность в рантайме

- **Виртуализация** длинных списков (react-window, react-virtualized)
- **Дебаунсинг/тротлинг** обработчиков (скролл, ресайз, ввод текста)
- **Избегайте анонимных функций** в пропсах – они мешают shouldComponentUpdate

```javascript
// ✅ Хорошо
const handleClick = useCallback(() => { ... }, []);
<MyComponent onClick={handleClick} />

// ❌ Плохо
<MyComponent onClick={() => doSomething()} />
```

---

## Антипаттерны

| Ошибка | Как правильно |
|--------|---------------|
| `console.log` в продакшене | Удаляйте сборщиком или используйте logger |
| Загрузка всего state в Redux | Храните только глобальное состояние |
| Индекс массива как `key` в React | Используйте уникальные ID |
| Игнорирование ошибок fetch | Всегда обрабатывайте `.catch()` |
| Прямая мутация state | Используйте immer или spread-оператор |

---

## Инструменты

| Категория | Инструменты |
|-----------|-------------|
| **Сборка** | Vite, Webpack, esbuild, Rollup |
| **Анализ бандла** | webpack-bundle-analyzer, vite-plugin-inspect |
| **Линтинг** | ESLint, Prettier, stylelint |
| **Безопасность** | eslint-plugin-security, eslint-plugin-no-unsanitized |
| **Типизация** | TypeScript, Zod, io-ts |

---

## Чек-лист

- [ ] Приложение проходит Lighthouse (Performance > 90, Best Practices > 90)
- [ ] Реализован ErrorBoundary и глобальный логгер ошибок
- [ ] CSP заголовки настроены (нет unsafe-eval, unsafe-inline)
- [ ] Все изображения оптимизированы (WebP, lazy loading)
- [ ] Отсутствуют уязвимости в зависимостях (`npm audit`)
- [ ] Bundle size < 200KB (gzipped) для основного чанка

---

## Best Practices

### 1. Ленивая загрузка компонентов
```javascript
// React
const Dashboard = React.lazy(() => import('./Dashboard'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Dashboard />
    </Suspense>
  );
}
```

### 2. Оптимизация изображений
```jsx
// ✅ Хорошо – ленивая загрузка + WebP
<img
  src="/images/hero.webp"
  alt="Hero"
  loading="lazy"
  width="800"
  height="600"
/>
```

### 3. Обработка состояния загрузки
```javascript
function UserProfile({ userId }) {
  const { data, isLoading, error } = useQuery(['user', userId], fetchUser);

  if (isLoading) return <Spinner />;
  if (error) return <Error message={error.message} />;
  if (!data) return <NotFound />;

  return <Profile user={data} />;
}
```

### 4. Доступность (a11y)
```jsx
// ✅ Хорошо
<button aria-label="Close modal" onClick={onClose}>
  <Icon name="close" />
</button>

// ❌ Плохо
<div onClick={onClose}>✕</div>
```

### 5. Управление формами
```javascript
// Используйте библиотеки: React Hook Form, Formik
// Валидация: Zod, Yup, Joi

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

function LoginForm() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(schema),
  });

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} />
      {errors.email && <span>{errors.email.message}</span>}
      <button type="submit">Login</button>
    </form>
  );
}
```