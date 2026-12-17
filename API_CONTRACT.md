# TicketAggregator - API Contract

## 1. Общие положения

Frontend взаимодействует с сервисами Identity, Event Management и Commerce через API Gateway. Межсервисные интерфейсы не входят в данный контракт.

- Префикс маршрутов: `/api`.
- Формат данных: JSON (`application/json`); загрузка медиафайлов - `multipart/form-data`.
- Идентификаторы ресурсов: UUID. Имена полей: `camelCase`.
- Дата и время: ISO 8601, UTC.
- Денежные значения: целые числа в рублях (RUB), включая сервисный сбор.
- Коллекции: `{ "content": [...] }`, при отсутствии элементов - `{ "content": [] }`. Параметры пагинации, фильтрации и сортировки не передаются.

## 2. Авторизация

Защищённые запросы содержат заголовок `Authorization: Bearer <accessToken>`.

Токен доступа - бессрочный JWT. Роли: `PURCHASER`, `ORGANIZER`, `ADMIN`. При регистрации назначается роль `PURCHASER`. Текущий пользователь определяется через `GET /api/users/me`. Блокировка учётной записи не инвалидирует токен, но запрещает защищённые операции (`403`).

## 3. Identity

| Метод | Endpoint | Доступ | Запрос | Успешный ответ |
|---|---|---|---|---|
| POST | `/api/auth/register` | Public | `email`, `password` | `200`, `accessToken` |
| POST | `/api/auth/login` | Public | `email`, `password` | `200`, `accessToken` |
| GET | `/api/users/me` | Authenticated | - | `200`, User |
| POST | `/api/organizer` | ADMIN | `email`, `password` | `201`, User |
| PUT | `/api/user/{userId}/block` | ADMIN | `blocked: boolean` | `200`, User |

`User`: `userId`, `email`, `role`, `blocked`, `createdAt`.

## 4. Event Management

| Метод | Endpoint | Доступ | Запрос | Успешный ответ |
|---|---|---|---|---|
| GET | `/api/events` | Public | - | `200`, коллекция мероприятий |
| GET | `/api/events/{eventId}` | Public | - | `200`, мероприятие с местами |
| POST | `/api/events` | ORGANIZER | `templateId`, `startsAt`, `endsAt` | `201`, `id` |
| GET | `/api/event-templates` | ORGANIZER | - | `200`, коллекция шаблонов |
| POST | `/api/event-templates` | ORGANIZER | multipart: `data`, `images?`, `videos?` | `201`, `id` |
| GET | `/api/locations` | Public | - | `200`, коллекция площадок |
| POST | `/api/locations` | ADMIN | `name`, `address`, `description`, `seats` | `201`, `id` |

### Модели данных

- Шаблон: `templateId`, `name`, `description`, `locationId`, `images[]`, `videos[]`, `ticketPrices[]`, `createdAt`. При создании `data` содержит `name`, `description`, `locationId`, `ticketPrices[]`.
- `ticketPrices` внутри шаблона: `category`, `price`
---
- Мероприятие (список): `eventId`, `name`, `description`, `location`, `image`, `startsAt`, `endsAt`, `ticketPrices`.
- Мероприятие (детализация): `eventId`, `organizerId`, `name`, `description`, `location`, `images[]`, `videos[]`, `startsAt`, `endsAt`, `ticketPrices`, `seats[]`, `createdAt`.
- `location` внутри мероприятия: `locationId`, `name`, `address`, `description`, `seats[]`.
- `seat` внутри seats[] внутри location внутри мероприятия: `seatId`, `row`, `number`, `category`.
---
- Площадка: `locationId`, `name`, `address`, `description`, `seats[]`.
- `seat` внутри seats[] внутри площадки: `seatId`, `row`, `number`, `category`, `coordinates[]`;
- `coordinates` содержит четыре точки `{ "x": number, "y": number }` по часовой стрелке, начиная с верхнего левого угла. Начало координат - верхний левый угол схемы; X направлена вправо, Y - вниз.

## 5. Commerce

| Метод | Endpoint | Доступ | Запрос | Успешный ответ |
|---|---|---|---|---|
| POST | `/api/orders` | PURCHASER | `seatIds: UUID[]` | `201`, `id`, `payLink`, `totalPrice`, `expiresAt` |
| POST | `/api/orders/{orderId}/pay` | Владелец заказа | `paymentMethodId` | `id`, `status`, `paidAt`, `storeLink` |
| GET | `/api/tickets` | PURCHASER | - | `200`, коллекция билетов |

### Заказ и оплата

Создание заказа атомарно резервирует выбранные места на 15 минут. Количество мест не ограничено. При недоступности хотя бы одного места возвращается `409` без создания заказа и резервирования мест.

После создания заказа пользователь перенаправляется по `payLink`. После успешной оплаты и выпуска билетов пользователь перенаправляется по `storeLink`.

| Статус заказа | Условие | Статус мест |
|---|---|---|
| `PENDING_PAYMENT` | Заказ создан, оплата и выпуск не завершены | `RESERVED` |
| `PAID` | Оплата успешна, билеты выпущены | `SOLD` |
| `CANCELED` | Ошибка оплаты или истечение брони | `AVAILABLE` |

Backend определяет стоимость, доступность мест, срок бронирования и результат оплаты.

### Билет

Поля: `ticketId`, `orderId`, `event`, `seat`, `price`, `code`, `createdAt`.

- `event`: `eventId`, `name`, `startsAt`, `endsAt`, `location` (`name`, `address`).
- `seat`: `row`, `number`, `category`.
- `code`: уникальный идентификатор билета, используемый для генерации QR-кода.

## 6. Ошибки

Тело ошибки: `{ "message": "Error description" }`.

| HTTP | Значение |
|---|---|
| 400 | Некорректный запрос |
| 401 | Ошибка аутентификации |
| 402 | Ошибка оплаты |
| 403 | Доступ запрещён |
| 404 | Ресурс не найден |
| 409 | Конфликт состояния ресурса |
| 413 | Превышен размер загружаемых файлов |
| 500 | Внутренняя ошибка сервера |
