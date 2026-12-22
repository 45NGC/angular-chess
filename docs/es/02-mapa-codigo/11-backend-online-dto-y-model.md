# Backend: `online/dto/` Y `online/model/`

## Objetivo

`online/dto/` y `online/model/` definen los datos con los que trabaja el modo online. Ambos usan `record` de Java, pero cumplen papeles distintos:

| Paquete | Papel principal |
| --- | --- |
| `dto/` | Estructura una petición, respuesta REST o evento STOMP concreto. |
| `model/` | Representa el estado y conceptos del dominio: sala, jugadores, reloj, movimientos, estados y errores. |

La separación permite que el controlador y el cliente hablen en términos de operaciones, mientras que el servicio manipula el estado de la partida. En el MVP actual la frontera es parcial: varios DTOs contienen directamente tipos de `model/`, por lo que estos modelos también forman parte del contrato JSON expuesto.

## Flujo De Datos

```text
JSON REST recibido
        ↓
DTO de petición + Bean Validation
        ↓
OnlineRoomService
        ↓
model/ y repositorio de salas
        ↓
DTO de respuesta que envuelve modelo
        ↓
JSON REST o OnlineRoomUpdateEvent por STOMP
```

El frontend refleja este contrato en `src/app/interfaces/online-backend-contract.interface.ts` y `online-room.interface.ts`.

## `online/dto/`

Los DTOs no almacenan estado entre peticiones. Describen qué datos recibe o devuelve cada operación y permiten aplicar validación en el límite HTTP.

### DTOs De Petición

| DTO | Endpoint | Contenido |
| --- | --- | --- |
| `CreateOnlineRoomRequest` | `POST /api/online/rooms` | `settings` de la nueva sala. |
| `JoinOnlineRoomRequest` | `POST /{code}/join` | Código no vacío enviado por el cliente. |
| `SubmitOnlineMoveRequest` | `POST /{code}/moves` | `playerId` y el movimiento solicitado. |
| `RequestOnlineRematchRequest` | `POST /{code}/rematch` | `playerId` que solicita revancha. |

`CreateOnlineRoomRequest` usa `@NotNull @Valid` sobre `OnlineGameSettings`. `SubmitOnlineMoveRequest` exige un `playerId` no vacío y un `Move` no nulo; la validación anidada comprueba los límites de sus coordenadas. Los DTOs de unión y revancha requieren campos `code` y `playerId` no vacíos respectivamente.

El código efectivo de unión sigue siendo el parámetro de ruta. Aunque `JoinOnlineRoomRequest` contiene y valida `code`, el controlador actual delega el valor de `/{code}` al servicio.

### DTOs De Respuesta REST

| DTO | Operación | Forma de respuesta |
| --- | --- | --- |
| `CreateOnlineRoomResponse` | Crear sala | `room` y `session`, ambos obligatorios. |
| `GetOnlineRoomResponse` | Consultar sala | `room`, que puede ser `null` si no existe. |
| `JoinOnlineRoomResponse` | Unirse | `ok`, y según el resultado `room` y `session`, o `error`. |
| `SubmitOnlineMoveResponse` | Enviar movimiento | `ok`, y según el resultado `room` o `error`. |
| `RequestOnlineRematchResponse` | Pedir revancha | `ok`, y según el resultado `room` o `error`. |

Las tres respuestas con `ok` proporcionan métodos de fábrica `success()` y `failure()`. Llevan `@JsonInclude(Include.NON_NULL)`, por lo que los campos que no aplican no se serializan. Por ejemplo, un movimiento ilegal devuelve:

```json
{ "ok": false, "error": "illegalMove" }
```

en lugar de incluir `room: null`.

### Evento STOMP

`OnlineRoomUpdateEvent` envuelve un `OnlineRoom` no nulo. `StompOnlineRoomTopicPublisher` lo envía a `/topic/online/rooms/{roomCode}` después de que el servicio crea, actualiza o reinicia una sala.

El evento no describe un cambio incremental, sino un snapshot completo. Así, REST y STOMP comparten la misma representación de sala y el cliente puede reemplazar su estado local con el recibido.

## `online/model/`

`model/` contiene los conceptos que el servicio online crea, transforma y guarda en el repositorio en memoria. Sus `record` son inmutables: una actualización construye un nuevo `OnlineRoom` en lugar de modificar el existente.

### Agregado De Sala

`OnlineRoom` es el modelo central. Reúne:

| Grupo de campos | Datos |
| --- | --- |
| Identidad y estado | `code`, `status`, `createdAt`, `startedAt`, `finishedAt`. |
| Jugadores | `whitePlayer` y `blackPlayer`. |
| Tiempo | Configuración, milisegundos de ambos colores, reloj activo y última actualización. |
| Partida | Historial `moves` y `timeoutWinner`. |
| Revancha | `whiteRequestedRematch` y `blackRequestedRematch`. |

`OnlineRoomStatus` expresa el ciclo de vida `waiting`, `ready`, `playing` y `finished`. `OnlineRoomPlayer` conserva el identificador generado, color, presencia y momento de unión. `OnlineRoomSession` contiene el mínimo que un cliente necesita conservar para volver a identificarse: código de sala, `playerId` y color.

### Configuración De Tiempo Y Colores

| Modelo | Responsabilidad |
| --- | --- |
| `OnlineGameSettings` | Configuración elegida antes de crear la sala: reloj y preferencia de color del anfitrión. |
| `TimeControl` | Un `SideTimeControl` para blancas y otro para negras. |
| `SideTimeControl` | Minutos base e incremento en segundos, ambos no negativos. |
| `HostSidePreference` | Preferencia `white`, `black` o `random`. |
| `OnlineRoomSide` | Color real `white` o `black` asignado a un jugador. |
| `OnlinePlayerPresence` | Presencia `connected` o `disconnected`. |

La preferencia del anfitrión y el color asignado son conceptos diferentes: la primera entra al crear una sala y el segundo forma parte de la sala ya creada.

### Movimientos

`Move` contiene el origen y destino, más los datos opcionales de promoción, captura al paso, enroque y doble avance. `from` y `to` se validan entre `0` y `63`.

`PromotionPiece` y `CastlingType` describen los valores especiales de un movimiento. `OnlineMoveRecord` añade a cada jugada el color que la realizó y la marca temporal `playedAt`, por lo que el historial de una sala conserva más contexto que un `Move` aislado.

El servicio no confía en los indicadores opcionales recibidos del cliente. Tras validar la jugada, guarda una copia del `Move` legal generado por las reglas del backend.

### Errores De Dominio

Los errores de negocio son enums del modelo, no excepciones HTTP:

| Enum | Valores serializados |
| --- | --- |
| `JoinOnlineRoomError` | `notFound`, `full`, `finished`. |
| `SubmitOnlineMoveError` | `notFound`, `notParticipant`, `illegalMove`, `notYourTurn`, `finished`. |
| `RequestOnlineRematchError` | `notFound`, `notParticipant`, `notFinished`. |

Los enums que cruzan JSON, incluidos estados, colores, errores, promoción y enroque, definen `@JsonValue` y `@JsonCreator`. Esto mantiene los valores de la API en minúsculas y camelCase aunque sus constantes Java estén en mayúsculas.

## Validación Y Serialización

Los modelos incluyen restricciones de Jakarta Validation, como `@NotBlank`, `@NotNull`, `@Min`, `@Max` y `@PositiveOrZero`. Estas restricciones se aplican cuando un DTO tiene `@Valid` sobre el modelo anidado.

La validación de estructura no sustituye la validación de negocio. Por ejemplo, que una coordenada esté entre `0` y `63` no significa que el movimiento sea legal, que pertenezca al jugador o que sea su turno; esas comprobaciones están en `InMemoryOnlineRoomService`.

Jackson serializa directamente los `record` del modelo incluidos en respuestas y eventos. Por ello, añadir, renombrar o cambiar el tipo de un campo de `OnlineRoom`, `Move` o sus enums puede romper tanto REST como STOMP y debe coordinarse con las interfaces TypeScript del frontend.

## Separación Actual Y Evolución

La separación actual es útil porque los DTOs expresan operaciones y resultados, mientras el modelo concentra el estado de una sala. Sin embargo, los DTOs no convierten los modelos a un esquema API independiente:

- `CreateOnlineRoomRequest` contiene `OnlineGameSettings`.
- Las respuestas devuelven directamente `OnlineRoom`, `OnlineRoomSession` y enums de error.
- `OnlineRoomUpdateEvent` envuelve directamente `OnlineRoom`.

Para el MVP esto evita mapeadores y duplicación de tipos. En una aplicación con persistencia, versiones de API o datos privados de usuario, sería razonable introducir DTOs de vista o mapeadores explícitos para evitar exponer el modelo de dominio completo.
