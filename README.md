# Настройка Unaa в Coolify

Эта папка содержит конфигурации для развертывания приложения Unaa через Coolify.

## Структура проекта

```
Unaa_coolify_setup/
├── README.md                    # Этот файл
├── .env.template               # Шаблон переменных окружения
├── instances/                  # Конфигурации для разных инстансов
│   ├── instance_1/
│   │   └── .env               # Переменные для инстанса 1
│   ├── instance_2/
│   │   └── .env               # Переменные для инстанса 2
│   └── instance_3/
│       └── .env               # Переменные для инстанса 3
└── docker-compose.yml         # Docker Compose для локального тестирования
```

---

## Как настроить новый инстанс в Coolify

### Шаг 1: Создание проекта в Coolify

1. Войди в панель Coolify
2. Нажми **"New Resource"** → **"Application"**
3. Выбери **"Public Repository"** или подключи свой Git репозиторий
4. Укажи URL репозитория: `https://github.com/your-username/unaa-project.git`
5. Выбери branch: `master` (или `main`)

### Шаг 2: Настройка Build Settings

В разделе **Build Settings** укажи:

**Build Pack:** `nixpacks` (автоматически определит Next.js)

Или выбери **Dockerfile** если используешь кастомный:
- **Dockerfile Location:** `./Dockerfile`
- **Context:** `/`

**Port:** `3000`

**Команды:**
- **Install Command:** `npm install` (обычно не требуется, определяется автоматически)
- **Build Command:** `npm run build` (обычно не требуется)
- **Start Command:** `npm run start` (обычно не требуется)

### Шаг 3: Добавление переменных окружения

В разделе **Environment Variables** добавь следующие переменные:

#### Для инстанса 1 (например, клиент A):
```env
NEXT_PUBLIC_API_BASE_URL=https://client-a-api.com
NEXT_PUBLIC_TRACKING_APP_URL=https://octo-mobile.vercel.app
NEXT_PUBLIC_DOMAIN=client-a-api.com
```

#### Для инстанса 2 (например, клиент B):
```env
NEXT_PUBLIC_API_BASE_URL=https://client-b-api.com
NEXT_PUBLIC_TRACKING_APP_URL=https://octo-mobile.vercel.app
NEXT_PUBLIC_DOMAIN=client-b-api.com
```

#### Для инстанса 3 (например, клиент C):
```env
NEXT_PUBLIC_API_BASE_URL=https://client-c-api.com
NEXT_PUBLIC_TRACKING_APP_URL=https://octo-mobile.vercel.app
NEXT_PUBLIC_DOMAIN=client-c-api.com
```

### Шаг 4: Настройка домена

1. Перейди в раздел **Domains**
2. Добавь свой домен (например: `app-client-a.yourdomain.com`)
3. Coolify автоматически настроит SSL через Let's Encrypt

### Шаг 5: Deploy

1. Нажми **"Deploy"**
2. Дождись завершения билда
3. Проверь логи на наличие ошибок
4. Открой приложение по домену

---

## Описание переменных окружения

| Переменная | Описание | Пример значения |
|-----------|----------|----------------|
| `NEXT_PUBLIC_API_BASE_URL` | Backend API URL | `https://api.example.com` |
| `NEXT_PUBLIC_TRACKING_APP_URL` | URL мобильного приложения для отслеживания | `https://octo-mobile.vercel.app` |
| `NEXT_PUBLIC_DOMAIN` | Доменное имя для tracking URL | `api.example.com` |

---

## Управление несколькими инстансами

### Вариант 1: Один репозиторий - несколько приложений в Coolify

Создай в Coolify несколько приложений, каждое с разными переменными окружения:

- **App 1:** `unaa-client-a` → переменные из `instances/instance_1/.env`
- **App 2:** `unaa-client-b` → переменные из `instances/instance_2/.env`
- **App 3:** `unaa-client-c` → переменные из `instances/instance_3/.env`

**Преимущества:**
- Один код для всех клиентов
- Легко обновлять все инстансы одновременно
- Каждый инстанс работает независимо

### Вариант 2: Один инстанс - изменение переменных через Coolify

Если тебе нужно поменять конфигурацию:

1. Зайди в нужное приложение в Coolify
2. Перейди в **Environment Variables**
3. Измени нужные переменные
4. Нажми **"Restart"** или **"Redeploy"**

---

## Тестирование локально с Docker

Перед деплоем в Coolify можешь протестировать локально:

```bash
# Скопируй нужный .env файл
cp instances/instance_1/.env ../Unaa_instance_4/.env

# Перейди в папку проекта
cd ../Unaa_instance_4

# Собери и запусти Docker контейнер
docker build -t unaa-app .
docker run -p 3000:3000 --env-file .env unaa-app

# Или используй docker-compose из этой папки
cd ../Unaa_coolify_setup
docker-compose up
```

---

## Troubleshooting

### Проблема: Переменные окружения не применяются

**Решение:**
1. Убедись что переменные начинаются с `NEXT_PUBLIC_`
2. После изменения переменных нажми **"Redeploy"** (не просто Restart)
3. Проверь логи билда - переменные должны подставляться во время сборки

### Проблема: Приложение не стартует

**Решение:**
1. Проверь логи в Coolify
2. Убедись что порт 3000 указан правильно
3. Проверь что команда старта: `npm run start` или `node server.js`

### Проблема: 404 при переходе на URL

**Решение:**
1. Убедись что домен правильно настроен
2. Проверь что SSL сертификат выдан
3. Проверь DNS записи

---

## Полезные команды

```bash
# Проверить текущие переменные окружения в контейнере
docker exec <container_id> env | grep NEXT_PUBLIC

# Посмотреть логи контейнера
docker logs <container_id> -f

# Перезапустить приложение в Coolify (через CLI)
coolify deploy <app-id>
```

---

## Контакты и поддержка

Если возникли проблемы:
1. Проверь логи в Coolify
2. Посмотри документацию: https://coolify.io/docs
3. Проверь файл `COOLIFY_SETUP.md` в основном проекте

---

**Важно:** После изменения переменных окружения всегда делай **Redeploy**, а не просто Restart!
