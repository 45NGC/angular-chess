# Backend: `online/dto/` And `online/model/`

## Purpose

`online/dto/` and `online/model/` define the data used by online mode. Both use Java `record` types, but they serve different roles:

| Package | Main role |
| --- | --- |
| `dto/` | Structures one specific REST request, response, or STOMP event. |
| `model/` | Represents domain state and concepts: room, players, clock, moves, statuses, and errors. |

The separation lets the controller and client communicate in terms of operations while the service manipulates game state. In the current MVP, the boundary is partial: several DTOs directly contain `model/` types, so those models are also part of the exposed JSON contract.

## Data Flow

```text
Incoming REST JSON
        ↓
Request DTO + Bean Validation
        ↓
OnlineRoomService
        ↓
model/ and room repository
        ↓
Response DTO wrapping model
        ↓
REST JSON or OnlineRoomUpdateEvent through STOMP
```

The frontend reflects this contract in `src/app/interfaces/online-backend-contract.interface.ts` and `online-room.interface.ts`.

## `online/dto/`

DTOs do not store state between requests. They describe the data received or returned by each operation and make it possible to apply validation at the HTTP boundary.

### Request DTOs

| DTO | Endpoint | Contents |
| --- | --- | --- |
| `CreateOnlineRoomRequest` | `POST /api/online/rooms` | Settings for the new room. |
| `JoinOnlineRoomRequest` | `POST /{code}/join` | Non-blank code sent by the client. |
| `SubmitOnlineMoveRequest` | `POST /{code}/moves` | `playerId` and requested move. |
| `RequestOnlineRematchRequest` | `POST /{code}/rematch` | `playerId` requesting a rematch. |

`CreateOnlineRoomRequest` uses `@NotNull @Valid` on `OnlineGameSettings`. `SubmitOnlineMoveRequest` requires a non-blank `playerId` and a non-null `Move`; nested validation checks its coordinate limits. Join and rematch DTOs require non-blank `code` and `playerId` fields respectively.

The effective join code remains the route parameter. Although `JoinOnlineRoomRequest` contains and validates `code`, the current controller delegates the `/{code}` value to the service.

### REST Response DTOs

| DTO | Operation | Response shape |
| --- | --- | --- |
| `CreateOnlineRoomResponse` | Create room | Required `room` and `session`. |
| `GetOnlineRoomResponse` | Retrieve room | `room`, which may be `null` when it does not exist. |
| `JoinOnlineRoomResponse` | Join | `ok`, then either `room` and `session`, or `error`. |
| `SubmitOnlineMoveResponse` | Submit move | `ok`, then either `room` or `error`. |
| `RequestOnlineRematchResponse` | Request rematch | `ok`, then either `room` or `error`. |

The three responses with `ok` provide `success()` and `failure()` factory methods. They use `@JsonInclude(Include.NON_NULL)`, so non-applicable fields are not serialized. For example, an illegal move returns:

```json
{ "ok": false, "error": "illegalMove" }
```

instead of including `room: null`.

### STOMP Event

`OnlineRoomUpdateEvent` wraps a non-null `OnlineRoom`. `StompOnlineRoomTopicPublisher` sends it to `/topic/online/rooms/{roomCode}` after the service creates, updates, or resets a room.

The event does not describe an incremental change; it contains a complete snapshot. Thus, REST and STOMP share the same room representation and the client can replace its local state with the received state.

## `online/model/`

`model/` contains the concepts that the online service creates, transforms, and stores in the in-memory repository. Its `record` types are immutable: an update constructs a new `OnlineRoom` instead of modifying the existing one.

### Room Aggregate

`OnlineRoom` is the central model. It groups:

| Field group | Data |
| --- | --- |
| Identity and status | `code`, `status`, `createdAt`, `startedAt`, `finishedAt`. |
| Players | `whitePlayer` and `blackPlayer`. |
| Time | Settings, both colors' milliseconds, active clock, and last update. |
| Game | `moves` history and `timeoutWinner`. |
| Rematch | `whiteRequestedRematch` and `blackRequestedRematch`. |

`OnlineRoomStatus` expresses the lifecycle `waiting`, `ready`, `playing`, and `finished`. `OnlineRoomPlayer` keeps the generated identifier, side, presence, and joined time. `OnlineRoomSession` contains the minimum a client needs to retain in order to identify itself again: room code, `playerId`, and side.

### Time And Side Configuration

| Model | Responsibility |
| --- | --- |
| `OnlineGameSettings` | Configuration selected before creating a room: clock and host side preference. |
| `TimeControl` | One `SideTimeControl` for white and one for black. |
| `SideTimeControl` | Base minutes and increment seconds, both non-negative. |
| `HostSidePreference` | `white`, `black`, or `random` preference. |
| `OnlineRoomSide` | Actual `white` or `black` side assigned to a player. |
| `OnlinePlayerPresence` | `connected` or `disconnected` presence. |

The host preference and assigned side are different concepts: the first enters when creating a room, while the second is part of an already-created room.

### Moves

`Move` contains origin and destination, plus optional promotion, en passant, castling, and double-push data. `from` and `to` are validated between `0` and `63`.

`PromotionPiece` and `CastlingType` describe special move values. `OnlineMoveRecord` adds the side that made each move and the `playedAt` timestamp, so a room history retains more context than an isolated `Move`.

The service does not trust optional flags received from the client. After validating the move, it stores a copy of the legal `Move` generated by backend rules.

### Domain Errors

Business errors are model enums, not HTTP exceptions:

| Enum | Serialized values |
| --- | --- |
| `JoinOnlineRoomError` | `notFound`, `full`, `finished`. |
| `SubmitOnlineMoveError` | `notFound`, `notParticipant`, `illegalMove`, `notYourTurn`, `finished`. |
| `RequestOnlineRematchError` | `notFound`, `notParticipant`, `notFinished`. |

Enums that cross JSON, including statuses, sides, errors, promotion, and castling, define `@JsonValue` and `@JsonCreator`. This keeps API values lowercase and camelCase even though their Java constants are uppercase.

## Validation And Serialization

Models include Jakarta Validation constraints such as `@NotBlank`, `@NotNull`, `@Min`, `@Max`, and `@PositiveOrZero`. These constraints apply when a DTO uses `@Valid` on a nested model.

Structural validation does not replace business validation. For example, a coordinate between `0` and `63` does not mean the move is legal, belongs to the player, or is their turn; those checks belong to `InMemoryOnlineRoomService`.

Jackson directly serializes model records included in responses and events. Therefore, adding, renaming, or changing the type of a field in `OnlineRoom`, `Move`, or their enums can break both REST and STOMP, and must be coordinated with the frontend's TypeScript interfaces.

## Current Separation And Evolution

The current separation is useful because DTOs express operations and results while the model concentrates room state. However, DTOs do not map models to an independent API schema:

- `CreateOnlineRoomRequest` contains `OnlineGameSettings`.
- Responses directly return `OnlineRoom`, `OnlineRoomSession`, and error enums.
- `OnlineRoomUpdateEvent` directly wraps `OnlineRoom`.

For the MVP, this avoids mappers and duplicated types. In an application with persistence, API versions, or private user data, it would be reasonable to introduce view DTOs or explicit mappers to avoid exposing the complete domain model.
