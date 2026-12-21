# Backend: `online/controller/`

## Purpose

`src/main/java/com/angularchess/backend/online/controller/` contains the HTTP boundary for online mode. It currently contains only `OnlineRoomController`, which receives REST requests from the frontend, validates their bodies, and delegates each operation to `OnlineRoomService`.

```text
online/controller/
└── OnlineRoomController.java
```

The controller does not create rooms, validate chess rules, update clocks, or publish STOMP events. Those responsibilities belong to the online service and its collaborators.

## Controller Configuration

The class is annotated with:

| Annotation | Effect |
| --- | --- |
| `@RestController` | Serializes return values as JSON responses. |
| `@Validated` | Enables validation declared on parameters and DTOs. |
| `@RequestMapping("/api/online/rooms")` | Defines the common prefix for every endpoint. |

It receives `OnlineRoomService` through its constructor. The controller depends on the interface rather than `InMemoryOnlineRoomService`, so the room implementation can change without modifying HTTP routes.

## Endpoints

| Method and route | Body | Called service | Response |
| --- | --- | --- | --- |
| `POST /api/online/rooms` | `CreateOnlineRoomRequest` | `createRoom()` | Waiting room and host session. |
| `POST /api/online/rooms/{code}/join` | `JoinOnlineRoomRequest` | `joinRoom(code)` | Join result, room and session, or domain error. |
| `GET /api/online/rooms/{code}` | No body | `getRoom(code)` | Room snapshot or `room: null`. |
| `POST /api/online/rooms/{code}/moves` | `SubmitOnlineMoveRequest` | `submitMove(code, request)` | Move result, snapshot, or domain error. |
| `POST /api/online/rooms/{code}/rematch` | `RequestOnlineRematchRequest` | `requestRematch(code, request)` | Rematch result, snapshot, or domain error. |

The routes match those used by Angular's `OnlineRoomService`. REST carries actions that change a room; STOMP later delivers live updates to subscribed clients.

## Creating A Room

`POST /api/online/rooms` receives:

```json
{
  "settings": {
    "timeControlSettings": {
      "white": { "baseMinutes": 5, "incrementSeconds": 0 },
      "black": { "baseMinutes": 5, "incrementSeconds": 0 }
    },
    "hostSidePreference": "white"
  }
}
```

`CreateOnlineRoomRequest` requires non-null `settings` and validates its contents recursively. The controller passes it unchanged to `OnlineRoomService.createRoom()`.

The response contains the initial room snapshot and an `OnlineRoomSession` with the host's code, identifier, and side. The room code and player identifier are generated in the service, not in the controller or client.

## Joining A Room

`POST /api/online/rooms/{code}/join` receives a body with a non-blank `code` field. The controller uses the path parameter to call `joinRoom(code)`; the body field is validated but is neither compared nor passed to the service.

Therefore, in the current behavior, the route code is the effective value. The service normalizes it, checks whether the room exists, and returns one of these shapes:

```json
{ "ok": true, "room": { "...": "..." }, "session": { "...": "..." } }
```

```json
{ "ok": false, "error": "notFound" }
```

Possible join errors are `notFound`, `full`, and `finished`. They are not represented by a separate HTTP status: they are returned inside JSON with `ok: false`.

## Retrieving The Snapshot

`GET /api/online/rooms/{code}` has no request body. It delegates the route code to `getRoom(code)` and returns `GetOnlineRoomResponse`.

An existing room is returned inside `room`. If it does not exist, the response is:

```json
{ "room": null }
```

It does not return `404 Not Found`. The frontend uses this response to establish initial state before relying on STOMP updates.

## Submitting A Move

`POST /api/online/rooms/{code}/moves` receives a non-blank player identifier and a non-null `Move`. The move model validates that `from` and `to` are between `0` and `63`.

The controller does not decide whether the player belongs to the room, whether it is their turn, or whether the move is legal. It delegates the complete request to `OnlineRoomService.submitMove()`, which rebuilds the position and performs those checks.

The response uses `ok`:

- with `ok: true`, it includes the updated room snapshot
- with `ok: false`, it includes an error such as `notFound`, `finished`, `notParticipant`, `notYourTurn`, or `illegalMove`

The service publishes an accepted snapshot through STOMP; the controller does not directly interact with the broker.

## Requesting A Rematch

`POST /api/online/rooms/{code}/rematch` receives a non-blank `playerId`. The controller delegates to `requestRematch(code, request)`.

A valid request returns the snapshot, which can contain one player's rematch marker or a reset room if both players have accepted. If it fails, it responds with `ok: false` and a domain error such as `notFound`, `notParticipant`, or `notFinished`.

Again, the operation keeps `200 OK` when the JSON body represents a domain error.

## Validation And HTTP Status Codes

Every `POST` body uses `@Valid`. DTO constraints such as `@NotBlank`, `@NotNull`, and numeric limits for coordinates are checked before the controller method calls the service. A request that fails Bean Validation is treated as an HTTP request error, not as an `ok: false` business result.

The controller does not use `ResponseEntity` or assign specific HTTP statuses to service results. Therefore, create, retrieval, and success or domain-error responses for join, move, and rematch are serialized with the default `200 OK` HTTP status.

This choice simplifies the MVP contract, but the client must distinguish between:

- HTTP transport or validation errors
- successful HTTP responses with `ok: false`

## Relationship With Other Layers

```text
Angular OnlineRoomService
        │ HTTP
        ↓
OnlineRoomController
        │ delegates
        ↓
OnlineRoomService
        ├── room, player, and rule validation
        ├── in-memory repository
        └── STOMP publishing
```

The controller does not know about `OnlineRoomRepository`, `LegalMoveFinder`, or `OnlineRoomTopicPublisher`. This separation makes it possible to test HTTP routes with a stubbed `OnlineRoomService` and keep business logic outside the web layer.

## Tests

`OnlineRoomControllerTest` uses `MockMvc` with a stubbed `OnlineRoomService`. It verifies:

- room and session serialization when creating or joining
- `ok: true` and `ok: false` responses for join, moves, and rematch
- omission of null fields in error responses
- `room: null` when retrieving a missing room

The test verifies the controller's HTTP contract, but it does not run the real service implementation or publish STOMP messages.
