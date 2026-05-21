# Архітектура системи (C4 Model)

## C4 Level 1: System Context
- **User (Користувач/Касир):** Взаємодіє із системою через веб-інтерфейс термінала (Frontend).
- **System (Retail Store API):** Основна система управління магазином. Обробляє запити на створення товарів, управління запасами та проведення транзакцій на касі.
- **Зв'язок:** User `[здійснює API виклики]` -> Retail Store API.

## C4 Level 2: Container
- **Container 1 (Web Client):** Клієнтська частина (Frontend на HTML/JS/CSS). Відправляє HTTP/REST запити до бекенду.
- **Container 2 (Django Backend Application):** Забезпечує бізнес-логіку, валідацію даних через DRF, автоматичну генерацію OpenAPI документації (Swagger). Написаний на Python/Django.
- **Container 3 (PostgreSQL Database):** Реляційна база даних для зберігання інформації про товари, категорії та замовлення (чеки).
- **Зв'язки:** - Web Client `[JSON/HTTPS]` -> Django Backend Application
  - Django Backend Application `[SQL/TCP]` -> PostgreSQL DB