# Инстанс 2 - Клиент B (ilovetalgat.cfd)

## Конфигурация

Этот инстанс настроен для клиента B с доменом `ilovetalgat.cfd`.

### Переменные окружения

```env
NEXT_PUBLIC_API_BASE_URL=https://ilovetalgat.cfd
NEXT_PUBLIC_TRACKING_APP_URL=https://octo-mobile.vercel.app
NEXT_PUBLIC_DOMAIN=ilovetalgat.cfd
```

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
docker-compose up -d unaa-instance-2

# Проверь логи
docker-compose logs -f unaa-instance-2

# Приложение доступно на http://localhost:3002
```
