## Context

The webapp currently supports 7 game variants: `standard`, `master`, `fortune`, `tabu`,
`holey`, `whynot`, and `pie`. Each variant has two moving parts:

- A **board component** that renders the grid and handles cell interaction
- A **logic hook** that manages turn flow, move validation, and server communication
  for that specific variant

At the moment, `GameBoard` resolves which component to render via `BOARD_MAP`, a plain
record defined in `webapp/src/game/boards/index.tsx`. Only the board component is
registered there. The corresponding logic hook is coupled inside each board component
individually, so adding a new variant requires touching several files: creating the board,
creating the hook, importing both, and registering in `BOARD_MAP`. There is no single
source of truth that ties a variant's visual and behavioural pieces together.

## Decision

Extend `BOARD_MAP` into a **variant registry** that co-locates, for each game type, both
the board component and its logic hook. Each entry in the registry is a self-contained
strategy object that fully describes one variant.

Adding a new game variant from this point forward requires only creating the board component
and the logic hook, then adding a single entry to the registry. No other file needs to
change.

## Consequences

### Positive

- **Single registration point**: the full definition of a variant lives in one place.
  No scattered imports across `GameBoard`, `GameScreen`, or other orchestrating components.
- **Open/closed principle**: the system is open to extension without modifying existing
  logic. Adding a new variant does not touch any existing board or hook.
- **Discoverability**: a developer can look at the registry and immediately know every
  supported variant and where to find its implementation.
- **Consistent interface**: `BoardProps`, `GameBoardRef`, and `GameLogicOptions` serve as
  the common contract that every strategy must satisfy, making correctness enforceable
  with TypeScript.

### Negative

- **Requires interface normalisation**: logic hooks currently have slightly different
  signatures. A migration step is needed to align them before they can all sit behind
  the same type.
- **Slightly more indirection**: instead of importing a board directly, consumers go
  through the registry. Minor readability cost that the registry's discoverability more
  than offsets.

## Alternatives Considered

### Keep `BOARD_MAP` as-is and let each board import its own hook internally

This is the current approach. It works but leaks variant-selection logic into the board
components themselves and makes the relationship between a board and its hook implicit.
Rejected because it does not scale cleanly as more variants are added.

### Dynamic imports per variant

The registry could lazy-load each variant to reduce the initial bundle size. Viable future
enhancement, but orthogonal to the strategy pattern itself and can be layered on top
without changing the interface.

## Related Files

| File | Role |
|---|---|
| [webapp/src/game/boards/index.tsx](webapp/src/game/boards/index.tsx) | Current `BOARD_MAP` → becomes the variant registry |
| [webapp/src/game/GameBoard.tsx](webapp/src/game/GameBoard.tsx) | Consumes the registry to resolve board component and logic hook |
| [webapp/src/game/boards/Types.ts](webapp/src/game/boards/Types.ts) | Shared contracts: `BoardProps`, `GameBoardRef`, `GameLogicOptions` |
| `webapp/src/game/hooks/use*Logic.ts` | One logic hook per variant; need a normalised return type |
| `webapp/src/game/boards/*Board.tsx` | One board component per variant |