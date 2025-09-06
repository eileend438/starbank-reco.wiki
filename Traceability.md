# Трекер задач

## Куда смотреть
- Проектная доска: [Project Board](https://github.com/eileend438/starbank-reco/projects)
- Список задач (Issues): https://github.com/eileend438/starbank-reco/issues  
- Pull Requests: https://github.com/eileend438/starbank-reco/pulls

---

## Политика именования задач
<Тип>: <кратко что делаем>

Примеры:

feature: GET /recommendation/{userId}

feature: Telegram-бот: /recommend <name>

chore: Liquibase миграции для dynamic_rule/rule_stat

docs: OpenAPI + страницы Wiki


**Рекомендуемые лейблы:**  
`type:feature`, `type:bug`, `type:chore`, `area:api`, `area:bot`, `area:rules`, `area:infra`, `priority:high`, `good first issue`, `docs`.

---

## Рабочий процесс (workflow)

```mermaid
flowchart LR
  B[Backlog] --> R[Ready]
  R --> IP[In Progress]
  IP --> RV[Review/PR]
  RV --> DN[Done]
  IP --> BL[Blocked]
  BL --> IP
```

Backlog — идея сформулирована.

Ready — критерии приёмки понятны, есть оценка.

In Progress — ведётся разработка.

Review/PR — открыт PR, проходит ревью/CI.

Done — смёржено в main, проверено вручную.

Blocked — ждём внешнюю зависимость/решение.

Таблица соответствия: Требование → Задачи/PR → Статус
User Stories
| ID   | Требование | Issue | PR | Статус |
|------|------------|----------|-------|--------|
| USR-1 | GET /recommendation/{userId} — получить рекомендации | #?? | #PR?? | Done/… |
| USR-2 | Управление правилами: POST/GET/DELETE /rule | #?? | #PR?? | Done/… |
| USR-3 | Телеграм-бот `/recommend <Имя Фамилия>` | #?? | #PR?? | Done/… |
| USR-4 | Статистика GET /rule/stats и сброс POST /management/clear-caches | #?? | #PR?? | Done/… |
| USR-5 | Информация о сервисе GET /management/info | #?? | #PR?? | Done/… |


Нефункциональные требования (NFR)
| ID   | Требование | Issue | PR | Статус |
|------|------------|----------|-------|--------|
| NFR-1 |Производительность: RPS ≥ 50, p95 < 300 мс	| #?? |	#PR??	|…|
| NFR-2	| Надёжность API: корректные коды/сообщения ошибок |	#??	| #PR??	|…|
|NFR-3	|Тестирование: юнит/интеграционные тесты, CI	|#??	| #PR??	|…|
|NFR-4	|Данные: Liquibase-миграции, отдельная БД правил	|#??	| #PR??	|…|
|NFR-5	|Кеширование: Caffeine/Spring Cache + ручной сброс	| #??	|#PR??	|…|
|NFR-6	|Документация: OpenAPI/Swagger, Wiki, README	|#??	|#PR??	|…|


Шаблон задачи (Issue template)

### Кратко
Что именно нужно сделать?

### Обоснование
Ссылка на требование: USR-?/NFR-?

### Критерии приёмки
- [ ] …
- [ ] …

### Разбиение (опционально)
- [ ] Подзадача 1
- [ ] Подзадача 2

### Проверка
Как будем проверять (curl, UI, логи)?
Definition of Done (DoD)
Функциональность соответствует USR/NFR и критериям приёмки.

Есть тесты (зелёные).

OpenAPI/Swagger актуален, Wiki/README обновлены при необходимости.

Линтер/CI зелёные, PR смёржен, задача перенесена в Done.

При необходимости добавлены метрики/логи.

Журнал изменений (опционально)
Вести короткий список релевантных изменений по релизам (версии из /management/info).