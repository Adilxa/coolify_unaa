# 📁 Структура проекта

Визуальное представление структуры проекта Unaa с конфигурацией для Coolify.

---

## Полная структура

```
unaa_new/
│
├── Unaa_instance_4/                    # Основное приложение Next.js
│   ├── app/                            # Next.js App Router
│   ├── components/                     # React компоненты
│   │   ├── order-washing-detail/
│   │   │   └── index.tsx              # ✅ Использует переменные окружения
│   │   └── qrCode/
│   │       └── QrCodeModal.tsx        # ✅ Использует переменные окружения
│   ├── api/
│   │   └── http.ts                    # ✅ Использует переменные окружения
│   ├── public/                         # Статические файлы
│   ├── .env                           # Локальные переменные (не в git)
│   ├── .env.example                   # ✅ Шаблон переменных
│   ├── .dockerignore                  # ✅ Исключения для Docker
│   ├── .gitignore                     # ✅ Обновлен (.env добавлен)
│   ├── Dockerfile                     # ✅ Docker конфигурация
│   ├── next.config.mjs                # ✅ Standalone режим включен
│   ├── package.json                   # Зависимости
│   ├── COOLIFY_SETUP.md              # ✅ Подробная инструкция
│   └── ...
│
└── Unaa_coolify_setup/                # ✅ Конфигурации для Coolify
    ├── README.md                      # Полная инструкция по Coolify
    ├── QUICKSTART.md                  # Быстрый старт за 5 минут
    ├── PROJECT_STRUCTURE.md           # Этот файл
    ├── .env.template                  # Шаблон переменных окружения
    ├── docker-compose.yml             # Локальное тестирование инстансов
    │
    └── instances/                     # Конфигурации инстансов
        ├── instance_1/                # Клиент A (ilovefedor.store)
        │   ├── .env                   # Переменные для клиента A
        │   └── README.md              # Инструкция для инстанса 1
        │
        ├── instance_2/                # Клиент B (ilovetalgat.cfd)
        │   ├── .env                   # Переменные для клиента B
        │   └── README.md              # Инструкция для инстанса 2
        │
        └── instance_3/                # Новый клиент
            ├── .env                   # Переменные для нового клиента
            └── README.md              # Инструкция для инстанса 3
```

---

## Ключевые файлы

### В основном проекте (Unaa_instance_4)

| Файл | Описание | Статус |
|------|----------|--------|
| `.env` | Локальные переменные окружения | ✅ Создан, в .gitignore |
| `.env.example` | Шаблон переменных | ✅ Создан |
| `Dockerfile` | Docker конфигурация для production | ✅ Создан |
| `.dockerignore` | Исключения для Docker билда | ✅ Создан |
| `next.config.mjs` | Standalone режим включен | ✅ Обновлен |
| `api/http.ts` | Использует `NEXT_PUBLIC_API_BASE_URL` | ✅ Обновлен |
| `components/order-washing-detail/index.tsx` | Динамический trackingUrl | ✅ Обновлен |
| `components/qrCode/QrCodeModal.tsx` | Динамический trackingUrl | ✅ Обновлен |
| `COOLIFY_SETUP.md` | Подробная инструкция | ✅ Создан |

### В папке Coolify (Unaa_coolify_setup)

| Файл | Описание | Назначение |
|------|----------|------------|
| `README.md` | Полная документация | Подробное руководство по настройке |
| `QUICKSTART.md` | Быстрый старт | Развертывание за 5 минут |
| `PROJECT_STRUCTURE.md` | Структура проекта | Этот файл |
| `.env.template` | Шаблон переменных | Для создания новых инстансов |
| `docker-compose.yml` | Docker Compose | Локальное тестирование |
| `instances/*/env` | Конфиги инстансов | Готовые настройки для Coolify |

---

## Переменные окружения

### Обязательные переменные (NEXT_PUBLIC_*)

```env
NEXT_PUBLIC_API_BASE_URL          # Backend API URL
NEXT_PUBLIC_TRACKING_APP_URL      # Tracking app URL
NEXT_PUBLIC_DOMAIN                # Domain для QR кодов
```

### Где используются

| Файл | Переменная | Использование |
|------|-----------|---------------|
| `api/http.ts` | `NEXT_PUBLIC_API_BASE_URL` | Базовый URL для API запросов |
| `components/order-washing-detail/index.tsx` | Все три | Генерация tracking URL |
| `components/qrCode/QrCodeModal.tsx` | Все три | Генерация QR кода |

---

## Workflow развертывания

### Вариант 1: Один инстанс

```
1. Создай проект в Coolify
2. Укажи переменные из instances/instance_1/.env
3. Deploy
```

### Вариант 2: Несколько инстансов

```
1. Создай первый проект в Coolify
   → Переменные из instances/instance_1/.env
   → Домен: app1.yourdomain.com
   → Deploy

2. Создай второй проект в Coolify
   → Переменные из instances/instance_2/.env
   → Домен: app2.yourdomain.com
   → Deploy

3. Создай третий проект в Coolify
   → Переменные из instances/instance_3/.env
   → Домен: app3.yourdomain.com
   → Deploy
```

Все инстансы используют **один код**, но с **разными настройками**! 🎯

---

## Тестирование

### Локально (без Docker)

```bash
cd Unaa_instance_4
cp ../Unaa_coolify_setup/instances/instance_1/.env .env
npm run dev
```

### С Docker (один инстанс)

```bash
cd Unaa_coolify_setup
docker-compose up -d unaa-instance-1
open http://localhost:3001
```

### С Docker (все инстансы)

```bash
cd Unaa_coolify_setup
docker-compose up -d
# Instance 1: http://localhost:3001
# Instance 2: http://localhost:3002
# Instance 3: http://localhost:3003
```

---

## Что дальше?

1. **Быстрый старт:** Читай [QUICKSTART.md](./QUICKSTART.md)
2. **Подробная настройка:** Читай [README.md](./README.md)
3. **Инструкции Coolify:** Читай [../Unaa_instance_4/COOLIFY_SETUP.md](../Unaa_instance_4/COOLIFY_SETUP.md)

---

## Преимущества такой структуры

✅ **Один код** - все инстансы из одного репозитория
✅ **Изолированные настройки** - каждый инстанс со своими переменными
✅ **Легкое обновление** - один git push обновляет все
✅ **Простое тестирование** - docker-compose запускает все локально
✅ **Масштабируемость** - легко добавлять новые инстансы

---

**Готово к развертыванию!** 🚀
