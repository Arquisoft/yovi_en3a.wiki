## Context

Previously, the Game Manager handled bot moves automatically as part of the player move flow.
When a client called `POST /game/:id/move/player`, the Game Manager would:

1. Apply the player's move
2. Check win condition
3. If the game was still ongoing, immediately call Gamey to get a bot move, apply it, and check win again
4. Return the final state to the client — after both the player and the bot had moved

This meant a single request triggered two sequential calls to Gamey (`/v1/ybot/choose/{botId}` and `/v1/ybot/checkWin`), and the client had no visibility or control over when the bot moved.

## Decision

We split the bot move into its own explicit endpoint: `POST /game/:id/move/bot`.

The client is now responsible for triggering bot moves. The flow becomes:

1. Client calls `POST /game/:id/move/player` → Game Manager applies the move, checks win, returns state
2. If the game is still ongoing, client calls `POST /game/:id/move/bot` → Game Manager asks Gamey for a move, applies it, checks win, returns state

## Consequences

### Positive

- **Cleaner separation of concerns**: each endpoint does exactly one thing — move one player.
- **Client control over timing**: the frontend can animate the player's move and update the board before triggering the bot, making the UX feel more responsive and interactive.
- **Easier to test**: player move logic and bot move logic can be tested in isolation without needing to mock both in a single request.
- **More predictable error handling**: if the call to Gamey fails, it is a failure of the bot move request only — the player's move has already been persisted and the game state is not corrupted.
- **Extensible**: future game modes (e.g. multiplayer) can reuse the player move endpoint without any bot logic leaking in.

### Negative

- **More round-trips**: the client now needs two HTTP requests per full turn instead of one.
- **Client-side responsibility**: the frontend must remember to call `/move/bot` after every player move in single-player games. If it does not, the game is silently stuck.
- **No atomicity**: there is a window between the two calls where the game state has the player's move applied but the bot has not responded yet. A page refresh or crash in this window would leave the game in a mid-turn state.

## Alternatives Considered

### Keep automatic bot move in `/move/player`

Simple for the client but tightly couples two responsibilities in one request. The response latency increases because it includes two Gamey round-trips, and the frontend has no opportunity to animate or display intermediate state between turns.

### Use WebSockets or Server-Sent Events

Would allow the server to push the bot move to the client asynchronously after the player move is processed. Cleaner UX with no extra client-side round-trips. Rejected because it requires significant infrastructure changes (stateful connections, a pub/sub layer) that are out of scope for the current iteration.

## Related Components

| Component | File | Role |
|---|---|---|
| Game Manager | `gamemanager/game-manager.js` | Exposes both `/move/player` and `/move/bot` endpoints; calls Gamey and Users internally |
| Gamey | `gamey/src/bot_server/choose.rs` | Stateless bot engine; called by Game Manager on `/move/bot` |
| Webapp hook | `webapp/src/game/hooks/useGameLogic.ts` | Responsible for sequencing the two API calls on the client side |
| Gateway | `gatewayservice/gateway-service.js` | Proxies both endpoints under `/api/game-manager/game/:id/move/*` |