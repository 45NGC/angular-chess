# Frontend: `src/app/`

## Purpose

`src/app/` contains the Angular application code. It is organized to separate chess logic, TypeScript contracts, coordination for each game mode, and the components that display the interface.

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

The application uses standalone components: there is no `AppModule` grouping declarations. Each component explicitly declares the Angular components and modules it needs.

## Startup And Routes

`src/main.ts` runs `bootstrapApplication(App, appConfig)`. `App`, defined in `app.ts`, only contains a `RouterOutlet`, so the visible view depends on the current route.

`app.config.ts` registers global providers:

- `provideRouter(routes)` for routing
- `provideHttpClient()` for online-mode REST requests
- `provideBrowserGlobalErrorListeners()` for browser-wide errors

Routes are defined in `app.routes.ts`:

| Route | Component | Purpose |
| --- | --- | --- |
| `/` | `HomeComponent` | Game-mode selection and configuration. |
| `/game/:mode` | `GameComponent` | Screen for a local, game-vs-AI, or online game. |
| Any other | Redirect to `/` | Prevents undefined routes. |

Each mode's parameters are passed as query params. `GameComponent` interprets them and creates the appropriate game service; that process is detailed in the application flows and in `ui/game/`.

## Main Layers

### `core/`

`core/` contains pure logic that does not depend on Angular, the DOM, HTTP, or the backend.

- `board/` represents pieces, squares, the board, and FEN positions.
- `rules/` calculates legal moves, game state, checks, draws, simulations, and history.
- `time/` implements the local clock and time-formatting utilities.
- `constants/` groups shared chess and time values.

This layer can be reused from services or tests without creating components. Its detail is documented in [02-frontend-core.md](02-frontend-core.md).

### `interfaces/`

`interfaces/` defines TypeScript contracts shared between layers. It includes AI and time configuration, the common shape of a game service, and the types used for online rooms, sessions, moves, and responses.

These interfaces reduce coupling: a component can work with `IGameService` without depending on whether the game is local, against AI, or online. Online communication contracts are also kept here so services and components share the same type vocabulary.

Its detail is documented in [03-frontend-interfaces.md](03-frontend-interfaces.md).

### `services/`

`services/` coordinates `core/` logic with user actions, sound, Stockfish, and online communication.

| Group | Responsibility |
| --- | --- |
| Game services | `LocalGameService`, `AiGameService`, and `OnlineGameService` maintain the state and interaction of one specific game. |
| Online services | `OnlineRoomService` and `OnlineRoomCodeService` manage rooms, REST, STOMP, sessions, and codes. |
| Auxiliary services | `SoundService` plays effects and `StockfishService` encapsulates the Web Worker and UCI protocol. |
| `shared/` | Base classes for common interaction and move navigation in modes that support it. |

Room, code, and sound services are provided for the whole application. In contrast, `GameComponent` creates a new game service when entering each game route and destroys it when leaving, preventing one game's state from leaking into another.

Its detail is documented in [04-frontend-services.md](04-frontend-services.md).

### `ui/`

`ui/` contains the components, templates, and styles that build the interface. It does not implement chess rules: it receives state and actions from services or emits events to its parent component.

| Folder | Responsibility |
| --- | --- |
| `ui/home/` | Home screen, mode selection, time and AI configuration, and the online-room lobby. |
| `ui/game/` | Board, clocks, promotion, pause, game over, rematch, and move navigation. |

`HomeComponent` coordinates configuration and initial navigation. `GameComponent` creates the game service indicated by the URL and binds its data to the board and visual controls.

Details are documented in [05-frontend-ui-home.md](05-frontend-ui-home.md) and [06-frontend-ui-game.md](06-frontend-ui-game.md).

## Dependency Direction

The organization aims to keep dependencies in one direction:

```text
ui/
 ↓ uses services and interfaces
services/
 ↓ uses core/ and interfaces
core/
```

`interfaces/` can be consumed by the other layers because it only describes data and operations. `core/` does not import components, services, or network contracts. As a result, changing a template or an online endpoint does not require modifying the legal-move implementation.

The practical exception is the online model: its room and communication types live in `interfaces/` because they are shared by the interface and the services that communicate with the backend.

## Assets And Styles

Static resources, such as piece images, icons, and Stockfish, are located in `src/assets/`. Global styles are outside `app/`, in `src/styles.css`; component-specific styles are kept alongside each component in their `.css` files.

Visible text is currently written directly in components and templates. There is no internationalization layer yet, so a future translation would require extracting it into language keys or resources.

## Tests

Application tests are placed alongside the code they cover with the `.spec.ts` suffix. There are tests for `core/` logic, online services, and `GameComponent`; other interface areas do not yet have specific coverage.
