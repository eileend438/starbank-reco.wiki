# API

## Быстрый обзор
- `GET /recommendation/{userId}` — рекомендации пользователю
- `GET /rule` — список динамических правил
- `POST /rule` — создать правило
- `DELETE /rule/{productId}` — удалить правило
- `GET /rule/stats` — статистика правил
- `POST /management/clear-caches` — сброс кэшей
- `GET /management/info` — имя и версия сервиса

> Базовый URL: `http://localhost:8080`

---

## Примеры

### Рекомендации
```bash
curl http://localhost:8080/recommendation/7e04b5a2-a235-4b41-8b64-12ab3c4d5e6f
Ответ:
{
  "data": [
    { "name": "Invest 500+", "productId": "INV-500", "text": "Вложитесь от 500 у.е." }
  ]
}
Список правил
curl http://localhost:8080/rule
Ответ:
{
  "data": [
    {
      "id": "13bf9c7a-1a1c-4df7-8821-0bd0da3e7e11",
      "productId": "INV-500",
      "productName": "Invest 500+",
      "productText": "Вложитесь от 500 у.е.",
      "ruleJson": "[{\"type\":\"USER_OF\",\"arg\":\"DEBIT\"},{\"type\":\"ACTIVE_USER_OF\",\"arg\":\"SAVING\"}]",
      "createdAt": "2025-09-04T19:10:00Z"
    }
  ]
}
Создать правило
curl -X POST http://localhost:8080/rule \
  -H "Content-Type: application/json" \
  -d '{
    "productId": "INV-500",
    "productName": "Invest 500+",
    "productText": "Вложитесь от 500 у.е.",
    "ruleJson": "[{\"type\":\"USER_OF\",\"arg\":\"DEBIT\"},{\"type\":\"ACTIVE_USER_OF\",\"arg\":\"SAVING\"}]"
  }'
Успех: 201 Created + объект правила. Ошибки: 400 Bad Request (невалидный JSON и т.п.).

Удалить правило
curl -X DELETE http://localhost:8080/rule/INV-500 -i
Успех: 204 No Content. Если нет такого productId — 404 Not Found.

Статистика правил
curl http://localhost:8080/rule/stats
Ответ:
{
  "stats": [
    { "rule_id": "13bf9c7a-1a1c-4df7-8821-0bd0da3e7e11", "count": 12 }
  ]
}
Сброс кэшей
curl -X POST http://localhost:8080/management/clear-caches -i
Успех: 204 No Content.

Информация о сервисе
curl http://localhost:8080/management/info
Ответ:
{ "name": "starbank-reco", "version": "0.0.2-SNAPSHOT" }
Ошибки (единый формат)
{ "error": "invalid_request", "message": "userId must be a valid UUID" }
Telegram Bot
Команда:
/recommend <Имя Фамилия>

Поведение:

точное совпадение имени → приветствие + список продуктов;

0 или >1 совпадений → «Пользователь не найден».