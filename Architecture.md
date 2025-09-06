```mermaid

flowchart LR
  Client[REST клиент] --> Ctr[Controllers]
  TG[Telegram Bot] --> Ctr

  Ctr --> Svc[RecommendationService]
  Svc --> Dyn[DynamicRuleService]
  Svc --> Stat[Static rules]

  Dyn --> Eng[DynamicRuleEngine]
  Eng --> KRepo["Knowledge DB / H2 (file)"]
  Dyn --> RRepo["Rules DB / H2 (mem) + Liquibase"]
  Svc --> UsersRepo["Users lookup / H2 (file)"]

  Ctr --> Mgmt["ManagementController (/management/*)"]



```

```mermaid

flowchart TD
  A[Запрос: GET /recommendation/:userId]
  B[Загрузка динамических правил]
  C{Есть правила?}
  D[Оценка правил: USER_OF / ACTIVE_USER_OF / SUM_*]
  H[Инкремент счётчика для сработавших правил]
  E[Собрать рекомендации из сработавших]
  F[Применить статические правила]
  G[Объединить и вернуть список]

  A --> B --> C
  C -->|да| D --> H --> E
  C -->|нет| F
  E --> F --> G



```



