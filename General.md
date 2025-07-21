## Архитектура проекта

<img src="https://github.com/a1unade/bars-chat-bot/blob/main/materials/2.png" />

## Как запускать проект

Весь проект запускается с помощью `docker-compose`. 

Чтобы полностью пересобрать проект, можно воспользоваться командами: 

```shell
docker-compose down --rmi all -v
docker-compose up --build -d
```

также были добавлены сценарии для сборки через `Makefile`:

```shell
make docker
```

```shell
make docker-rebuild
```

После выполнения команд результат должен быть примерно таким: 

<img src="https://github.com/a1unade/bars-chat-bot/blob/main/materials/1.png" />

## API Gateway

Для запросов к микросервисам настроен `API Gateway` и доступен по адресу `http://localhost:8088`

Для плейграундов у микросервисов такие адреса: 

- graphql: `http://localhost:8088/graphql`

- swagger (notification service): `http://localhost:8088/swagger/index.html`