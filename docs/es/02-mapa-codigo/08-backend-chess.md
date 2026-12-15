# Backend: `chess/`

## Objetivo

`src/main/java/com/angularchess/backend/chess/` contiene la lógica de ajedrez que el backend usa para validar autoritativamente los movimientos online y calcular el resultado de una partida. No contiene controladores, salas, relojes ni código de Spring.

```text
chess/
├── board/
│   ├── Board.java
│   ├── CastlingAvailability.java
│   ├── CastlingRights.java
│   ├── Fen.java
│   └── SquareUtils.java
├── model/
│   ├── DrawReason.java
│   ├── GameResult.java
│   ├── GameResultType.java
│   ├── Piece.java
│   ├── PieceColor.java
│   └── PieceType.java
└── rules/
    ├── AttackedSquares.java
    ├── DrawRules.java
    ├── GameState.java
    ├── LegalMoveFinder.java
    ├── MoveHistoryBuilder.java
    └── MoveSimulator.java
```

La separación en estos tres paquetes es equivalente a la de `src/app/core/` del frontend. Ambos entornos representan el tablero, generan jugadas legales y calculan finales, pero el backend necesita su propia implementación para no confiar en un movimiento que llegue desde el navegador.

## Uso En Una Partida Online

Cuando `InMemoryOnlineRoomService` recibe una petición de movimiento, no acepta las coordenadas directamente. Su secuencia relevante es:

```text
historial de movimientos de la sala
        ↓
MoveHistoryBuilder reconstruye GameState
        ↓
LegalMoveFinder obtiene las jugadas legales del origen
        ↓
compara origen, destino y promoción solicitada
        ↓
guarda la jugada legal generada por el backend
```

Los indicadores especiales que recibe el backend, como enroque, captura al paso o doble avance, no se aceptan como autoridad del cliente. Una vez que encuentra la coincidencia de origen, destino y promoción, conserva la instancia de `Move` que sus propias reglas han generado.

Así, el frontend puede ofrecer respuesta inmediata al jugador, pero el backend decide si una jugada pasa a formar parte del historial compartido.

## `chess/board/`

### Casillas Y Tablero

`SquareUtils` define una representación lineal de 64 casillas:

```text
índice = rank * 8 + file
```

El índice `0` corresponde a `a1` y el `63` a `h8`. También agrupa constantes usadas por el enroque, como `A1`, `H1`, `A8` y `H8`, y funciones para convertir entre índice, fila y columna.

`Board` guarda un array de `Piece` y el estado adicional necesario para las reglas:

- `enPassantTarget`, la casilla atravesada tras un doble avance de peón
- `castlingRights`, los derechos corto y largo de blancas y negras

`copy()` crea una copia independiente del tablero y de los derechos de enroque. Esto permite que `MoveSimulator` pruebe una jugada sin mutar la posición original usada para generar movimientos legales.

`updateCastlingRights()` invalida derechos cuando se mueve el rey o una torre desde su casilla inicial. También invalida el derecho correspondiente cuando una torre es capturada en `a1`, `h1`, `a8` o `h8`.

### FEN

`Fen` contiene `INITIAL_POSITION_FEN` y convierte entre tablero y notación FEN.

- `load()` carga la colocación de piezas del primer campo FEN en un `Board` existente.
- `boardToFen()` genera solo la colocación de piezas.
- `toFen()` añade turno, derechos de enroque y objetivo de captura al paso; los contadores de medio movimiento y número de jugada se mantienen en `0 1` porque el proyecto no los registra.

El FEN completo se utiliza para construir la clave de repetición de posición, no como mecanismo de persistencia de una partida completa.

### Derechos De Enroque

`CastlingRights` representa las opciones corta y larga de un color. `CastlingAvailability` agrupa un objeto de derechos para blancas y otro para negras. Ambos son mutables, pero ofrecen `copy()` para que las simulaciones no compartan referencias con la posición original.

## `chess/model/`

`model/` define los valores de dominio que no dependen de una sala concreta:

| Tipo | Responsabilidad |
| --- | --- |
| `PieceType` | Peón, caballo, alfil, torre, dama y rey. |
| `PieceColor` | Blanco o negro, con `opponent()` para alternar turno. |
| `Piece` | `record` inmutable que une tipo y color. |
| `GameResultType` | Partida en curso, jaque mate, ahogado, tiempo agotado o tablas. |
| `DrawReason` | Material insuficiente o triple repetición. |
| `GameResult` | `record` con resultado, ganador opcional y motivo de tablas opcional. |

`GameResult` proporciona métodos de fábrica como `ongoing()`, `checkmate()`, `stalemate()`, `timeout()` y `draw()`. El resultado por tiempo existe en el modelo de ajedrez, aunque el agotamiento de reloj se calcula en el servicio online, no en `GameState`.

## `chess/rules/`

### `AttackedSquares`

`AttackedSquares` calcula las casillas atacadas por un color y responde si una casilla o un rey está en jaque. Trata los ataques de peones de forma distinta de sus movimientos y recorre las direcciones de las piezas deslizantes hasta encontrar un bloqueo.

Esta clase es utilizada tanto para rechazar jugadas que dejan al propio rey en jaque como para comprobar las casillas que atraviesa el rey durante un enroque.

### `LegalMoveFinder`

`LegalMoveFinder` genera primero movimientos pseudolegales para una pieza y después simula cada uno. Solo conserva los que no dejan al rey de ese color bajo ataque.

Gestiona las reglas especiales:

- doble avance de peón y objetivo de captura al paso
- captura al paso
- cuatro opciones de promoción
- enroque corto y largo, comprobando derechos, torre, casillas vacías y casillas seguras

El resultado es una lista de `Move` que incluye los datos derivados de la jugada especial. Por ello, el servicio online puede ignorar esos indicadores enviados por el cliente y usar los calculados en el backend.

### `MoveSimulator`

`MoveSimulator.simulate()` parte de una copia de `Board`, limpia el objetivo de captura al paso anterior y aplica el movimiento:

- elimina el peón capturado en una captura al paso
- establece un nuevo objetivo tras un doble avance
- mueve la torre durante el enroque
- sustituye el peón por la pieza elegida en una promoción

No actualiza por sí mismo el turno, los derechos de enroque ni el resultado. Esas responsabilidades pertenecen a `GameState`.

### `GameState`

`GameState` combina tablero, turno, resultado y número de apariciones de cada posición. `applyMove()` simula la jugada, actualiza derechos de enroque, alterna el turno, registra la nueva posición y recalcula el resultado.

El cálculo de resultado sigue este orden:

1. tablas por material insuficiente
2. tablas por triple repetición
3. jaque mate o ahogado si el turno no tiene movimientos legales
4. partida en curso si existe al menos un movimiento legal

La clave de repetición usa los cuatro primeros campos de FEN: colocación de piezas, turno, derechos de enroque y objetivo de captura al paso. Esto evita considerar iguales dos posiciones que visualmente parecen iguales, pero tienen derechos de enroque o captura al paso distintos.

### `DrawRules` Y `MoveHistoryBuilder`

`DrawRules.isInsufficientMaterial()` reconoce los casos soportados de material insuficiente: solo reyes, un único alfil o caballo, una pieza menor por cada lado, o solo alfiles sobre casillas del mismo color. No implementa otras reglas de tablas, como la regla de cincuenta movimientos.

`MoveHistoryBuilder.buildGameStateFromMoves()` crea el tablero inicial y aplica la lista completa de jugadas. El servicio online lo utiliza para reconstruir la posición sin tener que almacenar un tablero mutable separado en cada sala.

## Comparación Con El Frontend

La mayor parte de `chess/` tiene una contraparte en `angular-chess/src/app/core/`:

| Backend Java | Frontend TypeScript | Función compartida |
| --- | --- | --- |
| `board/Board`, `SquareUtils`, `Fen` | `board/board`, `square`, `fen` | Tablero, índice de casilla y FEN. |
| `model/Piece`, `PieceColor`, `PieceType` | `board/piece` | Representación de piezas y colores. |
| `rules/AttackedSquares` | `rules/attacked-squares` | Detección de ataques y jaque. |
| `rules/LegalMoveFinder` | `rules/legal-move-finder` | Generación y filtrado de jugadas legales. |
| `rules/MoveSimulator` | `rules/move-simulator` | Aplicación de movimientos normales y especiales. |
| `rules/GameState`, `DrawRules` | `rules/game-state`, `draw-rules` | Resultado, repetición y tablas. |
| `rules/MoveHistoryBuilder` | `rules/move-history` | Reconstrucción desde el historial. |

La duplicación es deliberada. El frontend necesita calcular selecciones y destinos legales sin esperar a la red; el backend debe volver a calcularlos para impedir que un cliente manipulado envíe una jugada inválida.

No son implementaciones idénticas y conviene mantenerlas alineadas funcionalmente:

- Java usa `enum` y `record`; TypeScript usa uniones de strings y objetos estructurales.
- El backend invalida el derecho de enroque al capturar una torre en su casilla inicial. La implementación actual de `Board.updateCastlingRights()` del frontend solo lo invalida al mover rey o torre.
- La capa Java de `chess` importa `Move`, `PromotionPiece` y `CastlingType` desde `online/model/`. Por tanto, aunque no depende de Spring ni de transporte, no está completamente aislada de la representación online. En el frontend, `Move` pertenece a `core/rules`.

Estas diferencias son puntos de atención si se modifican reglas especiales. Una prueba equivalente en ambos repositorios ayuda a detectar que la interfaz y la validación autoritativa han dejado de comportarse igual.

## Pruebas

Las pruebas de `src/test/java/com/angularchess/backend/chess/` cubren ataques, simulación, movimientos legales y resultados de partida. Incluyen casos de enroque, captura al paso, promoción, piezas clavadas, jaque mate, ahogado, material insuficiente y triple repetición.
