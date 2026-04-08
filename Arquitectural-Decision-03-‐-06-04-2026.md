# ADR-03: Optimistic UI with flushSync for Game Board Rendering
---

## Context

During a game, the player clicks a cell on the board. The frontend needs to send the move to the backend (game-manager), wait for the bot response, and update the board. Without any optimization, the cell would only be painted after the full round-trip to the server, making the game feel slow and unresponsive.

---

## Decision

We use an **Optimistic UI** pattern combined with React's `flushSync` to immediately paint the player's selected cell before the server confirms the move.

**Responsibilities:**
- Paint the selected cell instantly on player click, before server confirmation
- Send the move to the backend and await the response
- Roll back the UI if the server rejects the move
- Parse and paint the bot's response move from the updated layout

---

## Communication Flow

    Player clicks cell
           │
           ▼
    flushSync → cell painted instantly (optimistic render)
           │
           ▼
    POST /api/game-manager/game/:id/move
           │
           ├──► Server rejects → deselect cell (rollback)
           │
           └──► Server accepts → parse bot move from updated layout → paint bot cell

---

## Alternatives Considered

| Alternative | Reason Discarded |
|---|---|
| Wait for server confirmation before painting | Noticeable UI lag on every move, degrades the game experience |

---

## Consequences

| Type | Description |
|---|---|
| Positive | The game feels instantaneous and responsive for the player |
| Positive | In case of server error, the UI correctly rolls back the optimistic update |
| Negative | Overuse of `flushSync` in other parts of the app could degrade performance |