## Вступление

Для проекта написан небольшой набор библиотек, разработанных для унифицированной и масштабируемой работы с Apache Kafka в экосистеме проекта **NotifyHub**.

**NotifyHub.Kafka** — ядро интеграции с Kafka: продюсер, консьюмер, автоматическое создание топиков, сериализация/десериализация сообщений.

**NotifyHub.Abstractions** — контракты, модели и интерфейсы, необходимые для интеграции без привязки к конкретной реализации.

Целью библиотек является упрощение использования **Kafka** в .NET-приложениях и соблюдение принципов чистой архитектуры, разделения ответственности и легкой масштабируемости.

## NotifyHub.Kafka

Пакет для интеграции с **Apache Kafka** в микросервисы с поддержкой продюсера, консьюмера, сериализации и автоматического создания топиков.

[Исходный код библиотеки](https://github.com/a1unade/bars-chat-bot/tree/main/NotifyHub.Kafka/NotifyHub.Kafka)

### Установка

```
dotnet add package NotifyHub.Kafka
```

либо через **NuGet-Package Manager** в IDE:

![nuget](nuget-manager.png)

> Пример для IDE *JetBrains Rider*

> **ВАЖНО**: библиотека периодически может обновляться, поэтому необходмо всегда поддерживать актуальную версию, найти ее можно в *[репозитории](https://github.com/a1unade/bars-chat-bot/pkgs/nuget/NotifyHub.Kafka)* либо на *[официальном сайте NuGet](https://www.nuget.org/packages/NotifyHub.Kafka)*.

### Конфигурация

Для работы библиотеки необходимо добавить секцию **Kafka** в `appsettings.json`. Пример такой конфигурации: 

```json
"Kafka": {
  "BootstrapServers": "localhost:9092",
  "ProducerTopics": {
    "Outbox": "outbox-topic"
  },
  "ConsumerTopics": {
    "Outbox": "outbox-topic"
  }
}
```

### Регистрация

Для регистрации у библиотеки есть несколько Extension-методов, можно подключить Consumer, Producer и TopicInitializer.

#### Consumer

Для регистрации Consumer'а (потребителя сообщений из Kafka) необходимо вызвать следующий метод: 

```csharp
services.AddKafkaConsumer<TMessage>(configuration);
```

> где `TMessage` - тип получаемого сообщения, **configuration** - `IConfiguration`.

> ВАЖНО: для регистрации обязательно нужно указать **"ConsumerTopics"** в секции **"Kafka"** в файле `appsettings.json`, иначе Consumer вернет исключение `KafkaConsumerException`.

#### Producer

Для регистрации Producer'а (отправителя сообщений в Kafka)необходимо вызвать следующий метод: 

```
services.AddKafkaProducer<TMessage>(configuration);
```

> где `TMessage` - тип отправляемого сообщения, **configuration** - `IConfiguration`.

> ВАЖНО: для регистрации обязательно нужно указать **"ProducerTopics"** в секции **"Kafka"** в файле `appsettings.json`, иначе Producer вернет исключение `KafkaProducerException`.

#### TopicInitializer

Для регистрации TopicInitializer (сервис, который отвечает за инициализацию топиков) необходимо вызвать следующий метод:

```csharp
services.AddKafkaTopicsInitializer(configuration);
```

> где **configuration** - `IConfiguration`.

> Инициализаирует топики из каждой категории, поэтому важно, чтобы была секция **"ProducerTopics"** либо **"ConsumerTopics"** для **"Kafka"** в файле `appsettings.json`.

### Примеры использования

#### Producer 

[Регистрация Producer'a](https://github.com/a1unade/bars-chat-bot/blob/main/NotifyHub/NotifyHub.Infrastructure/Extensions/ServiceCollectionExtensions.cs#L24)

[Отправка сообщений с помощью Producer'a](https://github.com/a1unade/bars-chat-bot/blob/main/NotifyHub/NotifyHub.Application/Features/Events/NotificationCreatedDomainEventHandler.cs#L28)

#### Consumer

[Регистрация Consumer'a](https://github.com/a1unade/bars-chat-bot/blob/main/NotifyHub.OutboxProcessor/NotifyHub.OutboxProcessor.Infrastructure/Extensions/ServiceCollectionExtensions.cs#L23)

[Получение сообщений из Consumer'a](https://github.com/a1unade/bars-chat-bot/blob/main/NotifyHub.OutboxProcessor/NotifyHub.OutboxProcessor.Infrastructure/Workers/KafkaBackgroundService.cs#L27)

#### TopicInitializer

[Регистрация TopicInitializer](https://github.com/a1unade/bars-chat-bot/blob/main/NotifyHub/NotifyHub.Infrastructure/Extensions/ServiceCollectionExtensions.cs#L25)

[Использование TopicInitializer](https://github.com/a1unade/bars-chat-bot/blob/main/NotifyHub/NotifyHub.WebApi/Configurations/KafkaConfiguration.cs)