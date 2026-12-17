# Backend: `config/`

## Purpose

`src/main/java/com/angularchess/backend/config/` groups the configuration that allows the Angular frontend to communicate with the backend through REST and WebSocket/STOMP.

```text
config/
├── WebConfig.java
├── WebSocketConfig.java
└── WebSocketDestinations.java
```

It contains no chess rules or room operations. Its responsibility is to expose communication entry points and establish their prefixes and allowed origins.

## Shared Configuration

`src/main/resources/application.properties` defines:

```properties
spring.application.name=springboot-chess
app.cors.allowed-origins=http://localhost:4200
```

Both `WebConfig` and `WebSocketConfig` receive `app.cors.allowed-origins` through `@Value`. If the property is not supplied, both classes use `http://localhost:4200` as the default value.

Centralizing the origin in one property prevents REST and WebSocket from accidentally accepting different origin lists. During development, it matches the Angular server; when deploying the application, it must be replaced with the frontend's actual origin or origins.

## `WebConfig`: REST And CORS

`WebConfig` implements `WebMvcConfigurer` and registers a CORS policy for every route under `/api/**`.

| Configuration | Current value | Effect |
| --- | --- | --- |
| Routes | `/api/**` | Affects REST endpoints for online rooms. |
| Origins | `app.cors.allowed-origins` | The browser permits requests from those origins. |
| Methods | `GET`, `POST`, `OPTIONS` | Covers queries, online actions, and preflight. |
| Headers | `*` | Does not restrict headers requested by the browser. |

The frontend uses `GET` to retrieve a room snapshot and `POST` to create or join a room, submit moves, or request a rematch. `OPTIONS` allows responses to a preflight request that a browser may make before a cross-origin request.

This configuration only covers `/api/**`. It does not configure static routes, authentication, or user authorization.

## `WebSocketConfig`: STOMP

`WebSocketConfig` is annotated with `@EnableWebSocketMessageBroker`, which activates Spring's STOMP infrastructure. It implements `WebSocketMessageBrokerConfigurer` and configures two separate elements:

1. the WebSocket endpoint to which the client connects
2. the broker and STOMP destination prefixes

### Connection Endpoint

The endpoint is `/ws`:

```text
ws://{host}:8080/ws
```

`registerStompEndpoints()` registers this endpoint and applies the same `app.cors.allowed-origins` list during the handshake. This origin check is independent from the CORS policy for `/api/**`.

The configuration does not call `withSockJS()`, so the client must support native WebSocket. Angular uses `@stomp/stompjs` with `brokerURL`, not a SockJS transport.

### Broker And Prefixes

`configureMessageBroker()` enables Spring's built-in simple broker and centralizes its values in `WebSocketDestinations`:

| Constant | Value | Usage |
| --- | --- | --- |
| `STOMP_ENDPOINT` | `/ws` | WebSocket/STOMP connection URL. |
| `SIMPLE_BROKER_PREFIX` | `/topic` | Destinations clients subscribe to in order to receive events. |
| `APPLICATION_PREFIX` | `/app` | Prefix reserved for STOMP messages addressed to the application. |

The current flow only publishes toward clients:

```text
Frontend subscribes to /topic/online/rooms/{code}
        ↓
Backend updates a room
        ↓
StompOnlineRoomTopicPublisher publishes the snapshot
        ↓
Simple broker delivers OnlineRoomUpdateEvent to subscribers
```

`OnlineRoomTopics`, inside `online/websocket/`, builds the concrete `/topic/online/rooms/{roomCode}` destination. Although `/app` is configured, there are no `@MessageMapping` controllers or STOMP command messages in the current flow: creating a room, joining, moving, and requesting a rematch are performed through REST.

## Relationship With Angular

The frontend centralizes its URLs in `src/environments/environment.shared.ts`:

| Communication type | Default URL |
| --- | --- |
| REST | `http://{hostname}:8080` |
| WebSocket | `ws://{hostname}:8080/ws` |

If the page is loaded over HTTPS, the frontend automatically uses `https` for REST and `wss` for WebSocket. `OnlineRoomService` subscribes to `/topic/online/rooms/{code}` and updates the room's reactive state when it receives each `OnlineRoomUpdateEvent`.

REST remains necessary even when STOMP is connected: it provides the initial room snapshot and carries actions that modify its state. WebSocket complements those requests with live updates for both players.

## Current Limits

The configured broker is `enableSimpleBroker()`, meaning it is an in-memory broker in the current Spring Boot instance. There is no external broker or event distribution across multiple backend instances.

There is also no authentication, room-level authorization, or topic access control yet. Limiting origins reduces which pages opened in a browser can initiate the connection, but it does not replace a security policy based on identities and permissions. Routes and topics must be explicitly protected if the project adds users or is deployed in a public environment.

## Tests

`WebSocketConfigTest` starts the Spring context and verifies that `stompWebSocketHandlerMapping`, `SimpleBrokerMessageHandler`, and the `/ws` endpoint are registered.

The test confirms that STOMP infrastructure exists, but it does not cover the CORS policy or a real browser connection. Those areas would require additional integration tests if the configuration becomes more complex.
