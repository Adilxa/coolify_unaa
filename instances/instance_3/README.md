# Инстанс 3 - Новый клиент

## Конфигурация

Этот инстанс предназначен для нового клиента. Замени значения в `.env` файле на актуальные.

### Переменные окружения

```env
NEXT_PUBLIC_API_BASE_URL=https://your-new-client-domain.com
NEXT_PUBLIC_TRACKING_APP_URL=https://octo-mobile.vercel.app
NEXT_PUBLIC_DOMAIN=your-new-client-domain.com
```

## Настройка для нового клиента

1. Открой файл `.env` в этой папке
2. Замени `your-new-client-domain.com` на домен нового клиента
3. Сохрани изменения

## Использование в Coolify

1. Создай новое приложение в Coolify
2. Скопируй переменные из `.env` файла в Environment Variables
3. Deploy

## Локальное тестирование

```bash
# Скопируй .env в основной проект
cp .env ../../Unaa_instance_4/.env

# Запусти проект
cd ../../Unaa_instance_4
npm run dev
```

## Docker тестирование

```bash
# Из папки Unaa_coolify_setup
docker-compose up -d unaa-instance-3

# Проверь логи
docker-compose logs -f unaa-instance-3

# Приложение доступно на http://localhost:3003
```
