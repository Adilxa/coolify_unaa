# 🚀 Быстрый старт с Coolify

Краткое руководство по развертыванию Unaa в Coolify за 5 минут.

---

## Шаг 1: Подготовка репозитория

Убедись что код залит в Git репозиторий:

```bash
cd ../Unaa_instance_4
git add .
git commit -m "Add Coolify configuration"
git push origin master
```

---

## Шаг 2: Создание приложения в Coolify

1. Открой панель Coolify
2. Нажми **"+ New"** → **"Application"**
3. Выбери **"Public Repository"** или подключи свой Git
4. Вставь URL репозитория
5. Выбери branch: `master`

---

## Шаг 3: Настройка Build

### Автоматический способ (Рекомендуется)

Coolify автоматически определит Next.js проект через Nixpacks.

**Просто укажи:**
- **Port:** `3000`

### Кастомный Dockerfile (Опционально)

Если хочешь использовать свой Dockerfile:
- **Build Pack:** Dockerfile
- **Dockerfile Location:** `./Dockerfile`
- **Port:** `3000`

---

## Шаг 4: Добавь переменные окружения

Перейди в **Environment Variables** и добавь:

### Для инстанса 1:
```
NEXT_PUBLIC_API_BASE_URL=https://ilovefedor.store
NEXT_PUBLIC_TRACKING_APP_URL=https://octo-mobile.vercel.app
NEXT_PUBLIC_DOMAIN=ilovefedor.store
```

### Для инстанса 2:
```
NEXT_PUBLIC_API_BASE_URL=https://ilovetalgat.cfd
NEXT_PUBLIC_TRACKING_APP_URL=https://octo-mobile.vercel.app
NEXT_PUBLIC_DOMAIN=ilovetalgat.cfd
```

💡 **Совет:** Скопируй значения из файлов `instances/instance_X/.env`

---

## Шаг 5: Настрой домен

1. Перейди в **Domains**
2. Добавь домен (например: `app.yourdomain.com`)
3. Coolify автоматически настроит SSL

---

## Шаг 6: Deploy! 🎉

1. Нажми **"Deploy"**
2. Дождись завершения (обычно 2-5 минут)
3. Проверь логи на наличие ошибок
4. Открой приложение по домену

---

## Несколько инстансов

Чтобы создать второй инстанс:

1. Создай **новое приложение** в Coolify (повтори Шаг 2)
2. Используй **те же настройки билда**
3. Добавь **другие переменные окружения** (из `instance_2/.env`)
4. Настрой **другой домен**
5. Deploy

Каждый инстанс будет работать независимо с разными настройками! 🎯

---

## Проверка работы

После деплоя проверь:

✅ Приложение открывается по домену
✅ SSL работает (зеленый замочек)
✅ QR коды генерируются с правильным `trackingUrl`
✅ API запросы идут на правильный `BASE_URL`

### Проверка переменных окружения

Открой DevTools → Console:
```javascript
console.log(process.env.NEXT_PUBLIC_API_BASE_URL)
console.log(process.env.NEXT_PUBLIC_DOMAIN)
```

---

## Обновление приложения

После изменения кода:

```bash
git add .
git commit -m "Update features"
git push origin master
```

В Coolify нажми **"Redeploy"** или настрой **Auto Deploy** при push в Git.

---

## Изменение конфигурации

Если нужно изменить переменные:

1. Зайди в приложение в Coolify
2. **Environment Variables** → измени значения
3. **Redeploy** (важно именно Redeploy, не Restart!)

---

## Локальное тестирование с Docker

Перед деплоем протестируй локально:

```bash
cd Unaa_coolify_setup

# Запусти все инстансы
docker-compose up -d

# Или только один
docker-compose up -d unaa-instance-1

# Проверь
# Instance 1: http://localhost:3001
# Instance 2: http://localhost:3002
# Instance 3: http://localhost:3003
```

---

## Помощь

**Проблемы с билдом?**
- Проверь логи в Coolify
- Убедись что все переменные указаны правильно
- Попробуй Redeploy

**Нужна подробная инструкция?**
- Читай [README.md](./README.md)
- Смотри [../Unaa_instance_4/COOLIFY_SETUP.md](../Unaa_instance_4/COOLIFY_SETUP.md)

---

**Готово!** 🎊 Твое приложение развернуто в Coolify!
