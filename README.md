# BotArena

[![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/enl784819-commits/botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/enl784819-commits/botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)


A complete, playable browser app where two autonomous bot strategies duel over
30 sealed-bid delivery orders — with deterministic replays, a round-robin
leaderboard, and a version-comparison screen. Static files only, no network
requests, no build step.

## Open it

Open `game/index.html` in desktop Chrome (or any modern browser / phone).
That is all — everything runs from the single file.

## The discipline: sealed-bid delivery orders

- A duel has exactly **30 delivery orders**. Each needs 1–5 capacity units and
  has a price ceiling of 8–28 points.
- Each bot starts with **24 capacity units**.
- On every order both bots see the order size, the price ceiling, and their own
  remaining capacity, then submit one hidden integer bid, or pass.
- A bid is valid only if it is **above cost** (3 points per capacity unit),
  **not above the ceiling**, and the bot has enough capacity left.
- The **lowest valid bid wins**; equal bids go to seat 1 (fixed seat priority).
- The winner spends the capacity and earns **bid − cost**.
- The same 30 orders are played **twice with seats swapped**; higher total
  score wins, equal totals draw.

## Screens

1. **Arena** — pick bot A, bot B and a seed; play order by order (play / pause /
   step / back) with bids, winner, capacity and running score visible.
2. **Replay** — reopen any duel from its seed, scrub every order, see why each
   order was won or lost. Seed and duel-log hash are shown.
3. **Leaderboard** — round-robin of all built-in bots (each pair, both seat
   orders): wins / draws / losses, league points (3/1/0), average score.
4. **Compare versions** — run version X and Y against the same three opponents
   on identical seeds; see the points/score difference and every order whose
   result changed.
5. **Developer** — bot interface, JSON export/import of a full duel log
   (import re-runs the duel and verifies the hash).

## Determinism

Same seed + same two bots ⇒ byte-identical duel log. The replay screen shows
the seed and a short hash of the log; exported JSON re-imports and verifies.

## Bot interface

A bot is a JavaScript function receiving only the visible state and returning
an integer bid, or `null` to pass:

```js
function myBot(state) {
  // state: { size, ceiling, cost, myCapacity, oppCapacity,
  //          myScore, oppScore, ordersLeft, leg, seat, rng }
  if (state.myCapacity < state.size) return null; // pass
  return Math.min(state.ceiling, state.cost + 2);
}
```

`state.rng` is a seeded PRNG (deterministic per seed/bot/leg/order), so even
"random" bots replay exactly. Invalid bids (≤ cost, > ceiling, not enough
capacity) are treated as a pass.

## Add a bot

Add one entry to the `BOTS` array in `game/index.html`:

```js
{ id: "mybot", name: "MyBot", tag: "What it does", fn: myBot }
```

It immediately appears in every picker, the leaderboard and comparisons.
Built-ins: Sprint (volume), Marge (margin), Taktik v1/v2 (adaptive),
Zufall-fix (seeded random), Wall (only fat orders).

## Build / kit

`main.ts` (Node 22, no dependencies) copies `game/` and `screenshots/` and
writes `dossier.json` to `/output` (or `./output` when run locally):

```sh
node --experimental-strip-types main.ts   # or: npx tsx main.ts
```

## License

MIT — see `LICENSE`.
