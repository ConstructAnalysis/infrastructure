# Infrastructure

Репозиторий Infrastructure содержит Docker Compose конфигурацию для локального запуска микросервисов проекта Analysis. Репозитории Auth, Input, Output, Python и Front подключены как Git submodules: Infrastructure хранит ссылки на их версии, а не копии исходников.

## Структура

```text
infrastructure/
├── docker-compose.yml
└── modules/
    ├── auth/
    ├── front/
    ├── input/
    ├── output/
    └── python/
```

В `docker-compose.yml` контексты сборки должны указывать на submodules, например `./modules/auth`, `./modules/input` и `./modules/front`.

## Требования

- Git с доступом на чтение ко всем репозиториям организации
- Docker Engine и Docker Compose v2
- Для приватных репозиториев — настроенная Git-аутентификация, например SSH-ключ

## Первый запуск

Клонируйте Infrastructure вместе со всеми submodules:

```bash
git clone --recurse-submodules git@github.com:ConstructAnalysis/infrastructure.git infrastructure
cd infrastructure
```

Если репозиторий Infrastructure уже клонирован без submodules, выполните:

```bash
git submodule update --init --recursive
```

Соберите образы и запустите приложение:

```bash
docker compose up --build -d
```

Проверьте состояние контейнеров:

```bash
docker compose ps
```

Посмотреть логи всех сервисов:

```bash
docker compose logs -f
```

Логи одного сервиса:

```bash
docker compose logs -f input-service
```

Чтобы остановить приложение:

```bash
docker compose down
```

Обычная команда `down` сохраняет данные PostgreSQL и RabbitMQ в Docker volumes.

## Сервисы и локальные адреса

| Сервис | Назначение | Адрес с компьютера |
| --- | --- | --- |
| Frontend | Веб-интерфейс | `http://localhost:3000` |
| Auth | Регистрация и вход | `http://localhost:8082` |
| Input | Приём маркетинговых данных и запуск задач | `http://localhost:8080` |
| Output | Получение результатов анализа и прогнозирования | `http://localhost:8081` |
| PostgreSQL | База данных | `localhost:5433` |
| RabbitMQ | AMQP брокер | `localhost:5673` |
| RabbitMQ Management UI | Управление брокером | `http://localhost:15672` |

Внутри Docker Compose сервисы обращаются друг к другу по именам сервисов и внутренним портам: база — `db:5432`, RabbitMQ — `rabbitmq:5672`. Порты `5433` и `5673` предназначены для доступа с хоста.

## Поток обработки

1. Frontend отправляет запросы в Auth, Input и Output.
2. Auth регистрирует пользователей и выдает JWT.
3. Input принимает маркетинговые данные, сохраняет их и публикует задачи в RabbitMQ.
4. Python-сервис обрабатывает задачи и отправляет результаты через RabbitMQ.
5. Output сохраняет результаты и предоставляет их по `requestId`.

Для защищённых запросов используйте JWT, полученный в Auth.

## Обновление сервисов

Submodule фиксирует конкретный коммит сервиса. Чтобы получить версии, на которые ссылается текущая версия Infrastructure:

```bash
git pull
git submodule update --init --recursive
```

Чтобы обновить submodules до последних коммитов их веток, выполните:

```bash
git submodule update --remote --merge
```

После этого проверьте изменения и сохраните новые ссылки в Infrastructure:

```bash
git status
git add modules
git commit -m "Update service versions"
git push
```

Команда `git submodule update --remote --merge` может обновить сразу все submodules. Если нужно обновить только один, укажите его путь, например:

```bash
git submodule update --remote --merge modules/input
```

## Переменные и локальные учетные данные

Параметры контейнеров задаются в `docker-compose.yml` и конфигурациях самих сервисов. Перед запуском проверьте, что в Compose указаны корректные адреса зависимостей:

- Spring Boot-сервисы используют `jdbc:postgresql://db:5432/...`;
- сервисы, работающие с RabbitMQ, используют `RABBITMQ_HOST=rabbitmq`;
- `JWT_SECRET` должен совпадать у Auth, Input и Output.

Значения вроде `root`, `guest` и тестовых JWT-секретов допустимы только для локальной разработки. Не используйте их в публичном или production-окружении и не коммитьте настоящие пароли и токены.

## Очистка данных

Чтобы остановить контейнеры, сохранив данные:

```bash
docker compose down
```

Чтобы также удалить volumes с данными PostgreSQL и RabbitMQ:

```bash
docker compose down --volumes
```

**Внимание:** удаление volumes безвозвратно удалит локальные данные базы и брокера.

## Устранение неполадок

### Не найдены файлы сборки или Dockerfile

Убедитесь, что все submodules загружены:

```bash
git submodule update --init --recursive
```

Проверьте, что `docker-compose.yml` ссылается на корректные каталоги, например `context: ./modules/auth`.

### Сервис не может подключиться к PostgreSQL или RabbitMQ

Внутри Compose используйте DNS-имена `db` и `rabbitmq`, а не `localhost`. `localhost` внутри контейнера указывает на сам контейнер.

Посмотрите логи зависимостей и приложения:

```bash
docker compose logs db rabbitmq
docker compose logs auth-service input-service output-service
```

### Посмотреть итоговую Compose-конфигурацию

```bash
docker compose config
```