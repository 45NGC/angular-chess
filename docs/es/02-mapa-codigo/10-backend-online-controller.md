# Backend: `online/controller/`

## Objetivo

`src/main/java/com/angularchess/backend/online/controller/` contiene el límite HTTP del modo online. Actualmente solo tiene `OnlineRoomController`, que recibe las peticiones REST del frontend, valida sus cuerpos y delega cada operación en `OnlineRoomService`.

```text
online/controller/
└── OnlineRoomController.java
```

El controlador no crea salas, no valida reglas de ajedrez, no modifica relojes y no publica eventos STOMP. Esas responsabilidades pertenecen al servicio online y a sus colaboradores.

## Configuración Del Controlador

La clase está anotada con:

| Anotación | Efecto |
| --- | --- |
| `@RestController` | Serializa los valores de retorno como respuestas JSON. |
| `@Validated` | Activa la validación declarada en parámetros y DTOs. |
| `@RequestMapping("/api/online/rooms")` | Define el prefijo común de todos los endpoints. |

Recibe `OnlineRoomService` por constructor. El controlador depende de la interfaz, no de `InMemoryOnlineRoomService`, por lo que la implementación de salas puede cambiar sin modificar las rutas HTTP.

## Endpoints

| Método y ruta | Cuerpo | Servicio llamado | Respuesta |
| --- | --- | --- | --- |
| `POST /api/online/rooms` | `CreateOnlineRoomRequest` | `createRoom()` | Sala en espera y sesión del anfitrión. |
| `POST /api/online/rooms/{code}/join` | `JoinOnlineRoomRequest` | `joinRoom(code)` | Resultado de unión, sala y sesión, o error de dominio. |
| `GET /api/online/rooms/{code}` | Sin cuerpo | `getRoom(code)` | Snapshot de sala o `room: null`. |
| `POST /api/online/rooms/{code}/moves` | `SubmitOnlineMoveRequest` | `submitMove(code, request)` | Resultado de movimiento, snapshot o error de dominio. |
| `POST /api/online/rooms/{code}/rematch` | `RequestOnlineRematchRequest` | `requestRematch(code, request)` | Resultado de revancha, snapshot o error de dominio. |

Las rutas coinciden con las que usa `OnlineRoomService` en Angular. REST transporta las acciones que cambian una sala; STOMP entrega después las actualizaciones en vivo a los clientes suscritos.

## Crear Una Sala

`POST /api/online/rooms` recibe:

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

`CreateOnlineRoomRequest` exige `settings` no nulo y valida su contenido de forma anidada. El controlador lo pasa sin transformarlo a `OnlineRoomService.createRoom()`.

La respuesta contiene el snapshot inicial de la sala y una `OnlineRoomSession` con el código, identificador y color del anfitrión. El código de sala y el identificador del jugador se generan en el servicio, no en el controlador ni en el cliente.

## Unirse A Una Sala

`POST /api/online/rooms/{code}/join` recibe un cuerpo con un campo `code` no vacío. El controlador usa el parámetro de ruta para llamar a `joinRoom(code)`; el campo del cuerpo se valida, pero no se compara ni se pasa al servicio.

Por tanto, en el comportamiento actual el código de la ruta es el valor efectivo. El servicio lo normaliza, comprueba si existe la sala y devuelve una respuesta con una de estas formas:

```json
{ "ok": true, "room": { "...": "..." }, "session": { "...": "..." } }
```

```json
{ "ok": false, "error": "notFound" }
```

Los errores posibles de unión son `notFound`, `full` y `finished`. No se representan con un código HTTP distinto: se devuelven dentro de un JSON con `ok: false`.

## Consultar El Snapshot

`GET /api/online/rooms/{code}` no tiene cuerpo de petición. Delega el código de ruta en `getRoom(code)` y devuelve `GetOnlineRoomResponse`.

Una sala existente se devuelve dentro de `room`. Si no existe, la respuesta es:

```json
{ "room": null }
```

No devuelve `404 Not Found`. El frontend utiliza esta respuesta para establecer el estado inicial antes de depender de las actualizaciones STOMP.

## Enviar Un Movimiento

`POST /api/online/rooms/{code}/moves` recibe un identificador de jugador no vacío y un `Move` no nulo. El modelo de movimiento valida que `from` y `to` estén entre `0` y `63`.

El controlador no decide si pertenece al jugador, si es su turno ni si la jugada es legal. Delega la petición completa en `OnlineRoomService.submitMove()`, que reconstruye la posición y realiza esas comprobaciones.

La respuesta usa `ok`:

- con `ok: true`, incluye el snapshot actualizado de la sala
- con `ok: false`, incluye un error como `notFound`, `finished`, `notParticipant`, `notYourTurn` o `illegalMove`

El servicio publica el snapshot aceptado por STOMP; el controlador no interactúa directamente con el broker.

## Solicitar Revancha

`POST /api/online/rooms/{code}/rematch` recibe un `playerId` no vacío. El controlador delega en `requestRematch(code, request)`.

Una petición válida devuelve el snapshot, que puede contener el marcador de revancha de un jugador o una sala reiniciada si ambos han aceptado. Si falla, responde con `ok: false` y un error de dominio como `notFound`, `notParticipant` o `notFinished`.

De nuevo, la operación conserva `200 OK` cuando el cuerpo JSON representa un error de negocio.

## Validación Y Códigos HTTP

Todos los cuerpos de los endpoints `POST` usan `@Valid`. Las restricciones de los DTOs, como `@NotBlank`, `@NotNull` y límites numéricos de coordenadas, se comprueban antes de que el método del controlador llame al servicio. Una petición que no cumple Bean Validation se trata como error de petición HTTP, no como un resultado de negocio `ok: false`.

El controlador no usa `ResponseEntity` ni asigna códigos HTTP específicos para los resultados del servicio. Por ello, crear, consultar y las respuestas de éxito o error de dominio de unión, movimiento y revancha se serializan con el estado HTTP por defecto `200 OK`.

Esta elección simplifica el contrato del MVP, pero el cliente debe distinguir entre:

- errores de transporte o validación HTTP
- respuestas HTTP correctas con `ok: false`

## Relación Con Otras Capas

```text
Angular OnlineRoomService
        │ HTTP
        ↓
OnlineRoomController
        │ delega
        ↓
OnlineRoomService
        ├── validación de sala, jugador y reglas
        ├── repositorio en memoria
        └── publicación STOMP
```

El controlador no conoce `OnlineRoomRepository`, `LegalMoveFinder` ni `OnlineRoomTopicPublisher`. Esta separación permite probar las rutas HTTP con un `OnlineRoomService` simulado y mantener la lógica de negocio fuera de la capa web.

## Pruebas

`OnlineRoomControllerTest` usa `MockMvc` con una implementación simulada de `OnlineRoomService`. Comprueba:

- serialización de la sala y sesión al crear o unirse
- respuestas `ok: true` y `ok: false` para unión, movimientos y revancha
- omisión de campos nulos en las respuestas de error
- retorno de `room: null` al consultar una sala inexistente

La prueba verifica el contrato HTTP del controlador, pero no ejecuta la implementación real del servicio ni publica mensajes STOMP.
