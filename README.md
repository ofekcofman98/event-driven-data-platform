# Event-Driven Data Platform

An order-processing backend built from two .NET 8 services that communicate asynchronously through Kafka.

- **CartService** (producer) validates orders, stores them in memory and publishes `OrderCreated` and `OrderUpdated` events.
- **OrderService** (consumer) handles the events, calculates shipping cost and exposes the processed orders over REST.

```
Client -> CartService (REST) -> Kafka topic "orders.topic" -> OrderService -> REST queries
                                        |
                                 Schema Registry (Avro)
```

## Tech stack

C#, .NET 8, ASP.NET Core, Kafka, Avro, Confluent Schema Registry, Docker Compose, xUnit, Moq

## Design

- **Ordering:** messages are keyed by order ID, so all events of one order go to the same partition and are read in order.
- **Schema:** the event envelope is serialized with Avro through Schema Registry. The payload inside it is JSON.
- **Validation:** each request, order and item passes a chain of small validators (Chain of Responsibility) before an event is published.
- **Event handlers:** the consumer picks a handler by event type. Handlers are registered automatically, so a new event type needs only a new handler class.
- **Offsets:** auto-commit is off. The consumer commits after each message; a message that fails is logged and skipped so it does not block the ones after it.

## Run

Requires Docker. Start CartService first, because it creates the shared network and the Kafka broker.

```bash
docker compose -f docker-compose.cartservice.yml up -d --build
docker compose -f docker-compose.orderservice.yml up -d --build
```

## API

| Service | Method | URL | Body |
|---|---|---|---|
| CartService | POST | `http://localhost:8080/create-order` | `{"orderId": "1234", "numOfItems": 3}` |
| CartService | PUT | `http://localhost:8080/update-order` | `{"orderId": "1234", "status": "Confirmed"}` |
| OrderService | GET | `http://localhost:8081/order-details?orderId=1234` | |
| OrderService | GET | `http://localhost:8081/getAllOrderIdsFromTopic?topicName=orders.topic` | |

Order statuses: `New`, `Pending`, `Paid`, `Confirmed`, `Shipped`, `Cancelled`.

CartService generates the order items at random, so a request needs only an ID and the number of items.

## Tests

```bash
dotnet test CartService.Tests
dotnet test OrderService.Tests
```
