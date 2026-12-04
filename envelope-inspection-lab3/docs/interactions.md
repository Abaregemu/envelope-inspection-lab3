# Взаимодействия

## REST
1. Клиент/камера → Kong → image: `POST /api/v1/images` — загрузка снимка.
2. Клиент → Kong → production: `POST /api/v1/inspections` — создание проверки.
3. production → image: `GET /internal/v1/images/{imageId}/metadata`.
4. production → vision: `POST /internal/v1/analyses`.
5. production → quality: `POST /internal/v1/quality-decisions`.
6. Клиент → Kong → reporting: `GET /api/v1/reports/quality`.

## RabbitMQ
- `image.stored`: image → vision (резервный event-driven режим; основной сценарий вызывает vision синхронно).
- `inspection.completed`: production → reporting.
- `quality.decision-made`: quality → production, reporting.
- `quality.envelope-rejected`: quality → production, reporting.
- `inspection.failed`: production → reporting.

Каждое событие содержит eventId, eventType, occurredAt, schemaVersion, correlationId и payload. Потребители дедуплицируют события по eventId.
