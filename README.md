# Бекенд API для управління магазином

Бекенд-сервіс для управління магазином та касою, побудований на Django REST Framework, PostgreSQL та Docker Compose.

## Запуск проєкту

1. Переконайтеся, що у вас є файл `.env` зі змінними оточення (приклад у `.env.example`).
2. Запустіть контейнери у фоновому режимі:
   `docker-compose up --build -d`
3. Застосуйте міграції бази даних:
   `docker-compose exec backend python manage.py migrate`

**Перевірка збереження даних (Persistence):**
Дані не зникають після перезапуску завдяки підключеному Docker volume `postgres_data`. Ви можете зупинити систему (`docker-compose down`) і запустити знову (`docker-compose up -d`) — створені через API товари та чеки залишаться в БД.

## Документація API (Swagger / OpenAPI)

API-контракт генерується автоматично за допомогою `drf-spectacular`.
Після запуску проєкту відкрийте в браузері:
👉 **[http://localhost:8000/api/docs/](http://localhost:8000/api/docs/)**

Доступно 15 endpoint-ів для 3 сутностей (Category, Product, Order) із підтримкою всіх основних кодів відповідей (200, 201, 204, 400, 404).