# Jira в Docker

Локальный тестовый запуск Jira Software 9.17.5 и MySQL 8. Нужны Docker и Docker Compose.

## Запуск

```sh
git clone https://github.com/AliyarTalybov-cell/Jira.git
cd Jira
cp .env.example .env
```

Откройте `.env` и укажите разные пароли `MYSQL_PASSWORD` и `MYSQL_ROOT_PASSWORD`. Затем загрузите образы и запустите контейнеры:

```sh
docker compose pull
docker compose up -d
```

Откройте http://localhost:8080. При первоначальной настройке выберите MySQL и укажите:

| Параметр | Значение |
| --- | --- |
| Сервер | `mysql` |
| Порт | `3306` |
| База | `jira` |
| Пользователь | `jira` |
| Пароль | значение `MYSQL_PASSWORD` из `.env` |

## Управление

```sh
docker compose ps
docker compose logs -f jira
docker compose stop
docker compose start
```

Данные Jira и MySQL сохраняются в Docker-томах и не входят в репозиторий. Перед переносом сделайте резервные копии базы и тома Jira. В конфигурации порт Jira доступен только на локальном компьютере.

Используется сторонний образ haxqer с Java-агентом. Для работы требуется подходящая лицензия Atlassian. Инструкция адаптирована из [haxqer/only-for-test](https://github.com/haxqer/only-for-test) под конфигурацию этого репозитория.

## Команда агента для лицензии

Команда из инструкции автора запускает сторонний агент для генерации лицензии. Замените контактные данные, организацию и `ТВОЙ_SERVER_ID` на Server ID вашей Jira:

```sh
docker compose exec jira java -jar /var/agent/atlassian-agent.jar \
  -d -p jira \
  -m Hello@world.com -n Hello@world.com \
  -o your-org \
  -s ТВОЙ_SERVER_ID
```

Server ID Jira и Confluence могут различаться: используйте идентификатор именно этой установки.
