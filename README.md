#  Как работать с репозиторием финального задания

## Что нужно сделать

Настроить запуск проекта Kittygram в контейнерах и CI/CD с помощью GitHub Actions

## Как проверить работу с помощью автотестов

В корне репозитория создайте файл tests.yml со следующим содержимым:
```yaml
repo_owner: ваш_логин_на_гитхабе
kittygram_domain: полная ссылка (https://доменное_имя) на ваш проект Kittygram
taski_domain: полная ссылка (https://доменное_имя) на ваш проект Taski
dockerhub_username: ваш_логин_на_докерхабе
```

Скопируйте содержимое файла `.github/workflows/main.yml` в файл `kittygram_workflow.yml` в корневой директории проекта.

Для локального запуска тестов создайте виртуальное окружение, установите в него зависимости из backend/requirements.txt и запустите в корневой директории проекта `pytest`.

## Чек-лист для проверки перед отправкой задания

- Проект Taski доступен по доменному имени, указанному в `tests.yml`.
- Проект Kittygram доступен по доменному имени, указанному в `tests.yml`.
- Пуш в ветку main запускает тестирование и деплой Kittygram, а после успешного деплоя вам приходит сообщение в телеграм.
- В корне проекта есть файл `kittygram_workflow.yml`.

## Локальный запуск

Скопируйте .env.example в .env и задайте свои DJANGO_SECRET_KEY и
POSTGRES_PASSWORD. Остальные параметры подходят для локального запуска.

    docker compose up --build -d
    docker compose exec backend python manage.py test
    docker compose exec backend python manage.py createsuperuser

Приложение доступно на http://127.0.0.1:9000, если порт не изменён в .env.
Команда docker compose down останавливает сервисы, сохраняя данные в томах.

## GitHub Actions и сервер

В переменных репозитория укажите DOCKERHUB_USERNAME, SSH_HOST и SSH_USER.
В секретах GitHub Actions задайте DOCKERHUB_TOKEN, SSH_KEY,
SSH_KNOWN_HOSTS, TELEGRAM_TOKEN и TELEGRAM_CHAT_ID. Для SSH используйте
отдельный ключ и заранее проверенную запись хоста. Не добавляйте секреты
в файлы репозитория.

Для деплоя используется каталог ~/kittygram на Linux-сервере. В нём
должен находиться .env с тем же DOCKERHUB_USERNAME, доменом Kittygram
в DJANGO_ALLOWED_HOSTS, соответствующим HTTPS-адресом в
DJANGO_CSRF_TRUSTED_ORIGINS и параметрами базы данных. В Nginx на хосте
направьте запросы домена Kittygram на 127.0.0.1:9000. Передавайте Host
и X-Forwarded-Proto. Настройте TLS для Kittygram и Taski на одном сервере.

GitHub Actions проверяет бэкенд и фронтенд и собирает три образа.
Пуш в main публикует образы при заданном DOCKERHUB_USERNAME. Если
указаны SSH_HOST и SSH_USER, после публикации запускается деплой
и отправляется уведомление в Telegram.

Для проверки внешнего деплоя заполните tests.yml по образцу
tests.yml.example реальными данными и запустите pytest из корня
репозитория с переменными из .env. Тестам нужны доступные HTTPS-сервисы
и публичные образы Docker Hub.
