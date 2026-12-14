# Frontend: `src/app/`

## Objetivo

`src/app/` contiene el código de la aplicación Angular. Está organizado para separar la lógica de ajedrez, los contratos TypeScript, la coordinación de cada modo de juego y los componentes que muestran la interfaz.

```text
src/app/
├── core/
│   ├── board/
│   ├── constants/
│   ├── rules/
│   └── time/
├── interfaces/
├── services/
│   └── shared/
├── ui/
│   ├── game/
│   └── home/
├── app.config.ts
├── app.routes.ts
├── app.ts
├── app.html
└── app.css
```

La aplicación usa componentes standalone: no existe un `AppModule` que agrupe declaraciones. Cada componente declara explícitamente los componentes y módulos de Angular que necesita.

## Arranque Y Rutas

`src/main.ts` ejecuta `bootstrapApplication(App, appConfig)`. `App`, definido en `app.ts`, contiene únicamente un `RouterOutlet`, por lo que la vista visible depende de la ruta actual.

`app.config.ts` registra los proveedores globales:

- `provideRouter(routes)` para el enrutado
- `provideHttpClient()` para las peticiones REST del modo online
- `provideBrowserGlobalErrorListeners()` para los errores globales del navegador

Las rutas están en `app.routes.ts`:

| Ruta | Componente | Función |
| --- | --- | --- |
| `/` | `HomeComponent` | Selección y configuración de modo de juego. |
| `/game/:mode` | `GameComponent` | Pantalla de una partida local, contra IA u online. |
| Cualquier otra | Redirección a `/` | Evita rutas no definidas. |

Los parámetros de cada modo viajan como query params. `GameComponent` los interpreta y crea el servicio de juego apropiado; el detalle de ese proceso está documentado en los flujos de aplicación y en `ui/game/`.

## Capas Principales

### `core/`

`core/` contiene la lógica pura que no depende de Angular, del DOM, de HTTP ni del backend.

- `board/` representa piezas, casillas, tablero y posiciones FEN.
- `rules/` calcula movimientos legales, estado de partida, jaques, tablas, simulaciones e historial.
- `time/` implementa el reloj local y utilidades de formato de tiempo.
- `constants/` agrupa valores compartidos de ajedrez y tiempo.

Esta capa puede reutilizarse desde servicios o pruebas sin crear componentes. Su detalle está en [02-frontend-core.md](02-frontend-core.md).

### `interfaces/`

`interfaces/` define contratos TypeScript compartidos entre capas. Incluye la configuración de IA y tiempo, la forma común de un servicio de juego, y los tipos usados para salas, sesiones, movimientos y respuestas online.

Estas interfaces reducen el acoplamiento: un componente puede trabajar con `IGameService` sin depender directamente de si la partida es local, contra IA u online. Los contratos de la comunicación online también se concentran aquí para que servicios y componentes compartan el mismo vocabulario de tipos.

Su detalle está en [03-frontend-interfaces.md](03-frontend-interfaces.md).

### `services/`

`services/` coordina la lógica de `core/` con las acciones de usuario, el sonido, Stockfish y la comunicación online.

| Grupo | Responsabilidad |
| --- | --- |
| Servicios de partida | `LocalGameService`, `AiGameService` y `OnlineGameService` mantienen el estado e interacción de una partida concreta. |
| Servicios online | `OnlineRoomService` y `OnlineRoomCodeService` gestionan salas, REST, STOMP, sesiones y códigos. |
| Servicios auxiliares | `SoundService` reproduce efectos y `StockfishService` encapsula el Web Worker y el protocolo UCI. |
| `shared/` | Clases base para interacción común y navegación de movimientos en los modos que la admiten. |

Los servicios de sala, código y sonido se proporcionan a nivel de aplicación. En cambio, `GameComponent` crea un servicio de partida nuevo al entrar en cada ruta de juego y lo destruye al salir, evitando que el estado de una partida se filtre a otra.

Su detalle está en [04-frontend-services.md](04-frontend-services.md).

### `ui/`

`ui/` contiene los componentes, plantillas y estilos que construyen la interfaz. No implementa reglas de ajedrez: obtiene estado y acciones desde servicios o emite eventos hacia su componente padre.

| Carpeta | Responsabilidad |
| --- | --- |
| `ui/home/` | Pantalla inicial, selección de modo, configuración de tiempo e IA, y lobby de salas online. |
| `ui/game/` | Tablero, relojes, promoción, pausa, final de partida, revancha y navegación de movimientos. |

`HomeComponent` coordina la configuración y la navegación inicial. `GameComponent` crea el servicio de partida indicado por la URL y enlaza sus datos con el tablero y los controles visuales.

Los detalles están en [05-frontend-ui-home.md](05-frontend-ui-home.md) y [06-frontend-ui-game.md](06-frontend-ui-game.md).

## Dirección De Dependencias

La organización intenta mantener las dependencias en una sola dirección:

```text
ui/
 ↓ usa servicios e interfaces
services/
 ↓ usa core/ e interfaces
core/
```

`interfaces/` puede ser consumida por las demás capas porque solo describe datos y operaciones. `core/` no importa componentes, servicios ni contratos de red. De este modo, cambiar una plantilla o un endpoint online no obliga a modificar la implementación de los movimientos legales.

La excepción práctica es el modelo online: sus tipos de sala y comunicación viven en `interfaces/` porque son compartidos por la interfaz y los servicios que hablan con el backend.

## Recursos Y Estilos

Los recursos estáticos, como imágenes de piezas, iconos y Stockfish, se encuentran en `src/assets/`. Los estilos globales están fuera de `app/`, en `src/styles.css`; los estilos específicos se mantienen junto a cada componente mediante sus archivos `.css`.

Los textos visibles están escritos actualmente en los componentes y plantillas. No hay aún una capa de internacionalización, por lo que una futura traducción requeriría extraerlos a claves o recursos de idioma.

## Pruebas

Las pruebas de la aplicación se colocan junto al código que cubren con el sufijo `.spec.ts`. Hay pruebas de la lógica de `core/`, de servicios online y de `GameComponent`; otras zonas de interfaz todavía no tienen cobertura específica.
