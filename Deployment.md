# Развертывание

## 1. Требования окружения
- JDK 17  
- Maven 3.9+ (можно `./mvnw`)  
- Сеть к API Telegram (для бота)  
- Хранилища:  
  - Rules DB — H2 **in-memory** (миграции Liquibase применяются автоматически)  
  - Knowledge DB — H2 **file** (по умолчанию) или PostgreSQL  

## 2. Сервисы/компоненты
- REST API (рекомендации, правила, статистика)  
- Telegram-бот (команда: `/recommend <Имя Фамилия>`)  
- Кеш Caffeine (очистка: `POST /management/clear-caches`)  
- Служебное `GET /management/info` (name + version из build-info)  

---

## 3. Сборка JAR

```bash
# из корня репозитория
./mvnw clean package
# результат: target/reco-<версия>.jar (например: target/reco-0.0.2-SNAPSHOT.jar)
```

## 4. Конфигурация (переменные окружения)

Любое свойство из application.properties можно задать через переменные окружения в UPPER_SNAKE_CASE.

Основные
```bash
export SERVER_PORT=8080
export SPRING_APPLICATION_NAME=starbank-reco
```

Rules DB (H2 in-memory)
```bash
export SPRING_DATASOURCE_URL='jdbc:h2:mem:rules;DB_CLOSE_DELAY=-1'
export SPRING_DATASOURCE_DRIVER_CLASS_NAME=org.h2.Driver
export SPRING_DATASOURCE_USERNAME=sa
export SPRING_DATASOURCE_PASSWORD=
export SPRING_JPA_HIBERNATE_DDL_AUTO=none
export SPRING_LIQUIBASE_CHANGE_LOG=classpath:db/changelog/db.changelog-master.yaml
```

Knowledge DB — вариант A: H2 file (по умолчанию)
```bash
export KNOWLEDGE_DATASOURCE_URL='jdbc:h2:file:/data/transaction;MODE=PostgreSQL;DATABASE_TO_UPPER=false;IFEXISTS=TRUE;AUTO_SERVER=TRUE'
export KNOWLEDGE_DATASOURCE_DRIVER_CLASS_NAME=org.h2.Driver
export KNOWLEDGE_DATASOURCE_USERNAME=
export KNOWLEDGE_DATASOURCE_PASSWORD=
```

Если файла ещё нет — на первичный запуск временно уберите IFEXISTS=TRUE или создайте файл заранее.

Knowledge DB — вариант B: PostgreSQL
```bash
export KNOWLEDGE_DATASOURCE_URL='jdbc:postgresql://<host>:5432/<db>'
export KNOWLEDGE_DATASOURCE_DRIVER_CLASS_NAME=org.postgresql.Driver
export KNOWLEDGE_DATASOURCE_USERNAME=<user>
export KNOWLEDGE_DATASOURCE_PASSWORD=<pass>
```

Telegram-бот
```bash
export TELEGRAM_BOT_USERNAME=<bot_username_without_at>
export TELEGRAM_BOT_TOKEN=<secret_token>
```

## 5. Запуск
```bash
java -jar target/reco-0.0.2-SNAPSHOT.jar
```

Запуск с инлайновыми переменными:
```bash
SERVER_PORT=8080 \
TELEGRAM_BOT_USERNAME=starbank_reco_bot \
TELEGRAM_BOT_TOKEN=*** \
KNOWLEDGE_DATASOURCE_URL='jdbc:h2:file:/data/transaction;MODE=PostgreSQL;DATABASE_TO_UPPER=false;AUTO_SERVER=TRUE' \
java -jar target/reco-0.0.2-SNAPSHOT.jar
```

## 6. Быстрая проверка
```bash
curl http://localhost:8080/management/info
curl http://localhost:8080/rule
curl http://localhost:8080/rule/stats
curl http://localhost:8080/recommendation/<userId>
```

## 7. Очистка кеша
```bash
curl -X POST http://localhost:8080/management/clear-caches -i
# ожидаем: HTTP/1.1 204 No Content
```

## 8. Docker (опционально)
```bash
Dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/reco-*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

Сборка и запуск
```bash
docker build -t starbank-reco .

docker run --rm -p 8080:8080 \
  -e TELEGRAM_BOT_USERNAME=starbank_reco_bot \
  -e TELEGRAM_BOT_TOKEN=*** \
  -e KNOWLEDGE_DATASOURCE_URL='jdbc:h2:file:/data/transaction;MODE=PostgreSQL;DATABASE_TO_UPPER=false;AUTO_SERVER=TRUE' \
  -v /host/data:/data \
  starbank-reco
```

## 9. Частые проблемы

Бот не стартует → проверьте TELEGRAM_BOT_TOKEN и TELEGRAM_BOT_USERNAME.

H2 file не находится → проверьте путь/монтаж тома в Docker, временно уберите IFEXISTS=TRUE.

Нет рекомендаций → заполните «базу знаний» и/или добавьте динамические/статические правила.