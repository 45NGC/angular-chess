# Backend: `config/`

## Objetivo

`src/main/java/com/angularchess/backend/config/` reúne la configuración que permite al frontend Angular comunicarse con el backend mediante REST y WebSocket/STOMP.

```text
config/
├── WebConfig.java
├── WebSocketConfig.java
└── WebSocketDestinations.java
```

No contiene reglas de ajedrez ni operaciones de salas. Su responsabilidad es abrir los puntos de comunicación y establecer sus prefijos y orígenes permitidos.

## Configuración Compartida

`src/main/resources/application.properties` define:

```properties
spring.application.name=springboot-chess
app.cors.allowed-origins=http://localhost:4200
```

Tanto `WebConfig` como `WebSocketConfig` reciben `app.cors.allowed-origins` mediante `@Value`. Si la propiedad no se proporciona, ambas clases usan `http://localhost:4200` como valor por defecto.

Centralizar el origen en una propiedad evita que REST y WebSocket acepten listas de orígenes distintas por accidente. En desarrollo, corresponde al servidor de Angular; al desplegar la aplicación, debe sustituirse por el origen o los orígenes reales del frontend.

## `WebConfig`: REST Y CORS

`WebConfig` implementa `WebMvcConfigurer` y registra una política CORS para todas las rutas bajo `/api/**`.

| Configuración | Valor actual | Efecto |
| --- | --- | --- |
| Rutas | `/api/**` | Afecta a los endpoints REST de salas online. |
| Orígenes | `app.cors.allowed-origins` | El navegador permite peticiones desde esos orígenes. |
| Métodos | `GET`, `POST`, `OPTIONS` | Cubre consultas, acciones online y preflight. |
| Cabeceras | `*` | No restringe las cabeceras solicitadas por el navegador. |

El frontend usa `GET` para obtener el snapshot de una sala y `POST` para crearla, unirse, enviar movimientos o solicitar revancha. `OPTIONS` permite responder al preflight que un navegador puede realizar antes de una petición cross-origin.

Esta configuración solo cubre `/api/**`. No configura rutas estáticas, autenticación ni autorización de usuarios.

## `WebSocketConfig`: STOMP

`WebSocketConfig` está anotada con `@EnableWebSocketMessageBroker`, lo que activa la infraestructura STOMP de Spring. Implementa `WebSocketMessageBrokerConfigurer` y configura dos elementos diferentes:

1. el endpoint WebSocket al que se conecta el cliente
2. el broker y los prefijos de los destinos STOMP

### Endpoint De Conexión

El endpoint es `/ws`:

```text
ws://{host}:8080/ws
```

`registerStompEndpoints()` registra ese endpoint y aplica la misma lista `app.cors.allowed-origins` durante el handshake. Esta comprobación de origen es independiente de la política CORS de `/api/**`.

La configuración no llama a `withSockJS()`, por lo que el cliente debe soportar WebSocket nativo. Angular usa `@stomp/stompjs` con `brokerURL`, no un transporte SockJS.

### Broker Y Prefijos

`configureMessageBroker()` habilita el broker simple integrado de Spring y centraliza sus valores en `WebSocketDestinations`:

| Constante | Valor | Uso |
| --- | --- | --- |
| `STOMP_ENDPOINT` | `/ws` | URL de conexión WebSocket/STOMP. |
| `SIMPLE_BROKER_PREFIX` | `/topic` | Destinos a los que los clientes se suscriben para recibir eventos. |
| `APPLICATION_PREFIX` | `/app` | Prefijo reservado para mensajes STOMP dirigidos a la aplicación. |

El flujo actual es solo de publicación hacia el cliente:

```text
Frontend se suscribe a /topic/online/rooms/{code}
        ↓
Backend actualiza una sala
        ↓
StompOnlineRoomTopicPublisher publica el snapshot
        ↓
Broker simple entrega OnlineRoomUpdateEvent a suscriptores
```

`OnlineRoomTopics`, dentro de `online/websocket/`, construye el destino concreto `/topic/online/rooms/{roomCode}`. Aunque `/app` está configurado, no hay controladores `@MessageMapping` ni mensajes STOMP de comando en el flujo actual: crear sala, unirse, mover y pedir revancha se realizan por REST.

## Relación Con Angular

El frontend concentra sus URLs en `src/environments/environment.shared.ts`:

| Tipo de comunicación | URL por defecto |
| --- | --- |
| REST | `http://{hostname}:8080` |
| WebSocket | `ws://{hostname}:8080/ws` |

Si la página se carga bajo HTTPS, el frontend usa automáticamente `https` para REST y `wss` para WebSocket. `OnlineRoomService` se suscribe a `/topic/online/rooms/{code}` y actualiza el estado reactivo de la sala al recibir cada `OnlineRoomUpdateEvent`.

REST sigue siendo necesario aunque STOMP esté conectado: proporciona el snapshot inicial de una sala y transporta las acciones que modifican su estado. WebSocket complementa esas peticiones con actualizaciones en vivo para los dos jugadores.

## Límites Actuales

El broker configurado es `enableSimpleBroker()`, es decir, un broker en memoria de la instancia actual de Spring Boot. No hay un broker externo ni distribución de eventos entre varias instancias del backend.

Tampoco existe todavía autenticación, autorización por sala o control de acceso a topics. Limitar orígenes reduce qué páginas abiertas en un navegador pueden iniciar la conexión, pero no sustituye una política de seguridad basada en identidad y permisos. Las rutas y los topics deben protegerse explícitamente si el proyecto incorpora usuarios o se despliega en un entorno público.

## Pruebas

`WebSocketConfigTest` arranca el contexto de Spring y verifica que se registran el mapping `stompWebSocketHandlerMapping`, el `SimpleBrokerMessageHandler` y el endpoint `/ws`.

La prueba confirma que la infraestructura STOMP existe, pero no cubre la política CORS ni una conexión real desde el navegador. Esas áreas requerirían pruebas de integración adicionales si la configuración se vuelve más compleja.
