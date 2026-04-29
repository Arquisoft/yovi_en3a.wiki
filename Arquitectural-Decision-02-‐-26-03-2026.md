## Context

Originally the webapp had a single game mode implemented as `StandardBoard`, a monolithic
component that contained both the rendering logic and the entire game flow internally.
All turn management, move validation, cell state, and server communication lived inside
that one component.

When new game variants needed to be introduced (`master`, `fortune`, `tabu`, `holey`,
`whynot`, `pie`), the only path forward under that model was to duplicate the entire
`StandardBoard` for each new variant and modify it in place. This meant:

- Core game logic such as turn sequencing, bot move requests, and win condition handling
  would be copy-pasted across every variant with minor modifications.
- The hex grid rendering would be duplicated even though the visual structure is identical
  across all variants.
- Any bug fix or improvement to shared behaviour would need to be applied to every copy
  independently.
- Adding a new variant required understanding and touching the entirety of an existing
  board rather than only the rules specific to the new mode.

## Decision

Decompose the monolithic board into three distinct layers and introduce a central variant
registry.

**Shared rendering layer**: extract the hex grid into a standalone `HexGrid` component
that all variants consume. The grid itself has no knowledge of game rules.

**Shared logic layer**: extract the common game flow into `useGameLogic`, a hook that
handles turn sequencing, player and bot move requests to the backend, win condition
polling, and game state synchronisation. Variants that need different behaviour extend
or override this base hook rather than reimplementing it from scratch.

**Variant-specific layer**: each game mode provides only what makes it unique — its own
board component (which composes `HexGrid` and any mode-specific UI) and its own logic
hook (which builds on `useGameLogic` and overrides only the rules that differ).

**Registry**: a single `BOARD_MAP` in `webapp/src/game/boards/index.tsx` maps each game
type string to its board component. `GameBoard` resolves the correct variant at render
time by looking it up in this map, falling back to `standard` if the type is unknown.
Adding a new variant requires only creating its board and hook, then adding one entry
to the map.

## Consequences

### Positive

- **Logic reuse**: all variants share the base game flow from `useGameLogic`. A new
  variant only implements what is genuinely different about its rules.
- **Rendering reuse**: `HexGrid` and `HexCell` are written once and composed by every
  board, so layout and interaction behaviour are consistent across all variants.
- **Isolated changesets**: fixing a bug in turn sequencing fixes it for every variant at
  once. Adding a new variant does not risk breaking existing ones.
- **Single registration point**: the full list of supported variants is visible at a glance
  in `BOARD_MAP`. No game-type conditionals scattered across other components.
- **Shared type contract**: `BoardProps`, `GameBoardRef`, and `GameLogicOptions` defined
  in `Types.ts` enforce a consistent interface that every variant must satisfy.

### Negative

- **Abstraction overhead**: contributors adding a new variant must understand the
  three-layer structure before writing any code, whereas the old model was self-contained
  even if repetitive.
- **Hook composition constraints**: variants that deviate significantly from the standard
  flow may find `useGameLogic` difficult to extend cleanly without introducing conditional
  logic into the shared hook.

## Alternatives Considered

### One self-contained component per variant (original approach)

No shared infrastructure needed. Each variant is fully independent. Rejected because
it makes every new variant a full duplication of all existing game logic, making the
codebase grow proportionally with the number of modes and making cross-variant bug fixes
impractical.

### Single parametric board with conditional logic

One board component and one hook, with branching inside them based on the game type.
Avoids code duplication but concentrates all variant logic in one place, making the
component increasingly difficult to reason about and test as variants accumulate.
Rejected in favour of the registry approach which keeps each variant's specifics isolated.

## Related Files

| File | Role |
|---|---|
| [webapp/src/game/boards/index.tsx](webapp/src/game/boards/index.tsx) | `BOARD_MAP` registry — single source of truth for supported variants |
| [webapp/src/game/GameBoard.tsx](webapp/src/game/GameBoard.tsx) | Resolves the correct board component from the registry at render time |
| [webapp/src/game/boards/Types.ts](webapp/src/game/boards/Types.ts) | Shared contracts for all board components and logic hooks |
| [webapp/src/game/hooks/useGameLogic.ts](webapp/src/game/hooks/useGameLogic.ts) | Base logic hook providing shared game flow for all variants |
| `webapp/src/game/hooks/use*Logic.ts` | Per-variant logic hooks extending the base |
| `webapp/src/game/boards/*Board.tsx` | Per-variant board components composing `HexGrid` |
| [webapp/src/game/HexGrid.tsx](webapp/src/game/HexGrid.tsx) | Shared hex grid renderer, rule-agnostic |