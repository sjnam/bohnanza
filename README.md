# 🫘 Bohnanza

[한국어](README.ko.md)

A web app version of **Bohnanza**, the bean-farming board game. A pure game
engine that knows only the rules sits at the bottom, with a terminal client,
AI bots, an HTTP server, and a browser UI built on top of it. The whole
backend is written in Korean **GWEB** (Go WEB literate programming).

The core design principle is **separation of responsibilities**. Only the
engine knows the rules. Every other layer simply receives one player's
*masked view* from the engine, renders it, and sends back the *action* that
was chosen. So the CLI, the bots, and the web all use **the same contract**,
and nobody else's hand or the inside of the deck ever leaks past that
boundary.

## Features

- **Pure, deterministic engine** — no I/O, no global state. With a seeded
  `math/rand/v2` PCG, the same seed and the same moves always produce the
  same game.
- **Rules guarded by invariants** — coins are held as a pile of cards rather
  than an integer, so the *card conservation* invariant (exactly 154 cards,
  anywhere in the game) can be checked at every point (beans removed by a
  variant go to `Removed` instead of back into the box, so the count stays
  at 154). Thousands of random full games with 2–7 players probe the state
  machine for holes.
- **Official player-count variants** — follows the rulebook's 2–7 player
  table exactly. The 2-player *Bean Duel* is a separate turn structure with
  no trading, driven by an offer pile and fishing from the discard pile; for
  3–7 players, the removed beans, number of fields, and end condition vary
  with the player count.
- **Masked player views** — the server holds the `State` and only ever sends
  out a `View`. Other players' hands show only a card count, and the deck
  shows only its total size.
- **AI bots** — greedy bots that play by heuristics. A bot that *trades* is
  pitted against one that is identical *except for trading*, to measure in
  numbers how much trading improves play.
- **Real-time web** — SSE push + POST using only the standard library
  (`net/http`). Room codes, per-seat token authentication, resuming after a
  page reload, a free-form multi-card trade builder, player names, and chat
  for haggling over trades.
- **Literate programming** — the code is a document meant to be read. Each
  backend `.gw` file produces both Go source and a typeset PDF.

## Structure

```mermaid
graph TD
  E["engine/engine.gw — pure game engine (package engine)"]
  E --> C["cli/cli.gw — terminal client"]
  E --> B["ai/ai.gw — AI policies + arena"]
  E --> S["server/server.gw — HTTP/SSE server"]
  B --> S
  S --> W["server/web/index.html — browser UI"]
```

| File | Contents | tangle output |
| --- | --- | --- |
| `engine/engine.gw` | Pure game engine | `engine/engine.go`, `engine/engine_test.go` |
| `cli/cli.gw` | Hot-seat and bot-match terminal | `cli/cli.go` |
| `ai/ai.gw` | Bot policies and arena | `ai/ai.go`, `ai/ai_test.go` |
| `server/server.gw` | Game server | `server/server.go` |
| `server/web/index.html` | Self-contained web UI (static) | — |
| `types.gw` | Typesetting hints shared by the documents | — |

The `.gw` files pull in the shared hints with `@i types.gw`. The web UI alone
is not a literate document but a plain static file, served directly by nginx
in front (the game server focuses solely on the API).

## Requirements

- **Go 1.26 or later** — this is all you need to build right after cloning.
  The tangled output (`*.go`) is committed to the repository, so you don't
  need GWEB to build.
- **GWEB** (`gtangle`, `gweave`) — needed **only when editing** a `.gw`
  file. It turns `.gw` into Go source and TeX. After editing, regenerate the
  `.go` files with `make tangle`.
- (Only for producing the PDF documents) **LuaTeX** and `kotexgweb`

## Building and running

`make` ties tangling and running together.

| Command | What it does |
| --- | --- |
| `make` | tangle + typeset documents |
| `make tangle` | `.gw` → `.go` |
| `make test` | `go test ./...` (engine and bot tests) |
| `make arena` | measure bot strength (`go test -v ./ai`) |
| `make cli ARGS="3 1 42"` | run the CLI (players, humans, seed) |
| `make server ARGS=":8080"` | run the server (address) |
| `make doc` | typeset PDFs (LuaTeX, because they are in Korean) |
| `make clean` | delete generated files (keeps the `.gw` sources) |

### Playing against bots in the terminal

```sh
make cli ARGS="3 1 42"   # 3 players (1 human + 2 bots), seed 42
```

Humans take the low seats (starting from 0) and bots the high ones. Give `0`
as the number of humans to watch the bots play each other.

### Playing on the web

The web UI is served by nginx in front, so to play in a browser, start it as
described in [Running with Docker](#running-with-docker) below. `make server`
is a bare server that opens only the game API without the static files (for
curl and testing).

After `docker compose up --build`, open `http://localhost:8080` and:

1. Set a **name**, the **number of players**, the **number of bots**
   (optional), and a **seed** (optional), then *Create new game*. A room
   code is generated.
2. Give the room code to your friends; they enter the room with *Join* on
   the same screen.
3. Legal moves appear as buttons, and free-form trades are proposed by
   picking several cards with *Build trade*. Haggle in the **chat** next to
   it, and check the **Bean-o-meter table** to see how many cards make how
   many coins.
4. Beans **fly** from place to place — from hand to field, from the deck to
   the face-up area, and between two players when they trade. Harvested
   fields flash and coins float up. Combined with the bots' half-second
   pause, you can follow with your eyes what just happened. If *reduce
   motion* is enabled in your operating system, nothing moves
   (`prefers-reduced-motion`).
5. Click **🔇 Sound** in the header to turn sound on (off by default; the
   setting is saved). There are no sound files — short tones are synthesized
   on the spot, so the page still uses no external resources at all. The
   most useful one is the **your turn** alert. Since bots pause half a
   second at a time, one round takes several seconds, so you can look away
   and still know. Trade offers chime *only when they are addressed to
   you*.
6. To just watch without taking a seat, choose *Spectate*. You can attach
   even when the room is full or the game is in full swing, and any number
   of spectators can join. **Spectators cannot see anyone's hand** — they
   see only public information such as fields, coins, hand sizes, and
   face-up cards (so that a spectator can't leak hands to players). They can
   chat, and a 👁 appears next to their name.

## Running with Docker

**nginx** stands in front and serves static files (the web UI and, in the
future, images) directly, passing only the dynamic API (SSE, actions, chat,
and so on) to the **Go server** behind it. The service is exposed on host
port **8080**.

```sh
docker compose up --build
```

Open: `http://localhost:8080`

- **nginx** — listens on 8080 and serves `server/web` as its static root. A
  static file is served directly if it exists and otherwise handed to the
  app (`try_files … @app`), so the configuration needs no changes when API
  routes are added. Buffering is turned off only for the SSE stream, to keep
  real-time push working.
- **app** — the Go server (8080 inside the container, not exposed to the
  host). It builds the tangled `.go` files as they are, so GWEB is not
  needed inside the image.

To add static files such as images, put them under `server/web/` and nginx
serves them right away. If you edited a `.gw` file, update the `.go` files
with `make tangle` and rebuild.

## Server API

Tokens are never put in URLs. Actions and views identify the caller with an
`Authorization: Bearer <token>` header, and the stream with a cookie
(`bz_token`), because SSE's `EventSource` cannot send headers.

| Method and path | What it does |
| --- | --- |
| `POST /games?players=&bots=&seed=` | new game → room code |
| `POST /games/{code}/join?name=` | take an empty seat → seat number + token |
| `POST /games/{code}/watch?name=` | spectate without a seat → token (seat number `-1`) |
| `GET /stream` | subscribe to my view via SSE |
| `POST /action` | send an action (JSON) |
| `POST /chat` | send a line of chat to the room |
| `GET /view` | fetch my view once |
| `GET /catalog` | bean catalog (names, counts, Bean-o-meters) |

## How well do the bots play?

`make arena` pits the bots against each other over hundreds of games and
reports win rates and average scores. There are four policies — `Random`
(the baseline floor), `Greedy` (v2, trades), `Cautious` (v2 with trading
removed), and `Strategist` (v3, weighs trades by their value).

Measurement pushed the bots one step further. **v2 raised its score by
trading, but not its win rate** — its average score beat the non-trading bot
(1.67 vs. 1.43), yet its win rate did not exceed the fair share of 25%.
Trading is *positive-sum*: the beans I hand over fatten the receiver too, so
everyone's absolute score went up together and no *gap* remained.

**v3 aims at that gap.** Using the Bean-o-meter, it measures "how many coins
is this one bean worth to that player," and then ① gives beans to the
opponent who benefits least, ② doubles the penalty for helping the leader,
and ③ refuses losing trades altogether. Seated alone among v2 bots (with the
v2 in the same seat as the baseline):

| | v2 baseline | v3 | |
| --- | --- | --- | --- |
| 3-player win rate | 29.3% | **44.8%** | +15.5pp |
| 4-player win rate | 19.3% | **27.5%** | +8.2pp |
| 3-player score margin | −0.05 | **+1.32** | |

**With five or more players, v3's edge disappears.** Measured over 1500
games each, it is +0.4pp for 5 players, +0.9pp for 6, and +0.9pp for 7 —
within 1σ of the difference (≈1.3pp). With more players, each round of
drawing takes as many cards as there are players, so the deck dries up
quickly and each player gets only a few turns; the average score in a
7-player game is around 1 point. When the game is decided by whether a
single field happens to ripen, there is no room for a keen eye for trades to
make a difference. Asserting a nonexistent edge in a test would only make a
flaky test, so `TestStrategistBeatsGreedy` asserts only for 3 and 4 players.

The bots **pause for half a second** between moves (`botPause`). Previously,
dozens of moves from three or four bots poured out in a single batch, making
the game look as if it teleported. The server runs the bots in a separate
goroutine, and **never sleeps while holding the room mutex** — otherwise chat
and joining would block, and the janitor would stall while holding the hub
lock. `go test -race ./server` guards that invariant. A bots-only CLI game
(`cli 3 0 42`) has no one watching, so it finishes immediately without
pauses.

v3 wins **even though its absolute score is actually lower** (9.0 vs. 9.6),
by widening the gap to its opponents. That comes at a price: when v3 bots
play only each other, they all decline losing trades and the scores of the
whole table collapse (in a 3-player game, all v2 gives 9.7 points, all v3
gives 4.4 — close to the 3.9 of bots that never trade). *Strong* and *fun*
are different things, and the tests record that distinction in numbers. The
CLI and the server seat v3.

## Game rules (summary)

- There are **11 kinds of beans, 154 cards** (from the common Coffee Bean
  with 24 cards to the rare Cocoa Bean with 4). Each bean has a
  *Bean-o-meter*, an exchange table: how many coins you get for harvesting
  how many of that bean.
- **You may not rearrange your hand.** You always take cards from the front
  to plant them.
- **Only one kind of bean per field.** These two constraints make trading —
  "passing beans you don't want to someone else" — the heart of the game.
- A turn flows **plant → trade → plant received beans → draw**. In the
  trading phase, two cards from the deck are turned face up, and the active
  player haggles with the others over exchanges.
- The game ends when the deck runs out. All fields are harvested, and the
  player with the most coins wins.

### Official variants by player count

The rules differ by player count. The engine's single `Variant` value holds
this whole table.

| | Removed beans | Fields | Buying a field | Draw | End |
| --- | --- | --- | --- | --- | --- |
| **2 players** (Bean Duel) | Garden Bean, Cocoa Bean (144 cards) | 3 | not allowed | active player draws 2 | **1st** deck exhaustion |
| **3 players** | Cocoa Bean (150 cards) | 3 | not allowed | everyone draws 1 | 2nd deck exhaustion |
| **4–5 players** | Coffee Bean (130 cards) | 2 | 3rd for 3 coins | everyone draws 1 | 3rd deck exhaustion |
| **6–7 players** | Cocoa Bean, Garden Bean (144 cards) | 2 | 3rd for 3 coins | everyone draws 1 | 3rd deck exhaustion |

The "everyone draws 1" rule defines the character of these variants. The more
players there are, the faster the deck dries up, and your hand grows *even
when it isn't your turn*. Since you plant only one or two cards on your own
turn, trading is the only way to relieve the overflow — the design pushes
harder toward trading as the player count grows.

That is why **the per-player score drops sharply as the player count
grows.** In 7-player games, it is common for the winner to have just one or
two coins. This is not a bug — playing a 3-player and a 7-player game with
the same seed gives *the same total number of coins across the table*. The
deck and the Bean-o-meters are unchanged, so the total number of coins that
can come out is unchanged too; more players just split it more finely.

The **2-player Bean Duel** has a different turn structure altogether. There
is no trading at all; instead, a turn goes like this:

1. **Received offer** — plant or discard the beans your opponent left for
   you on their last turn.
2. **Plant** — plant 1–2 cards from the front of your hand, and you may
   discard one card from *anywhere* in your hand.
3. **Draw and split** — turn over 3 cards from the deck. If the top of the
   discard pile is the same bean as one of them, pull it up as well, and
   repeat until no more match (the thicker the discard pile, the more you
   can sweep up at once). Plant only what you want; **the beans you leave
   become your opponent's step 1.**
4. **Draw** — draw 2 cards.

(Card counts and variant rules follow the Rio Grande/Amigo revised edition
exactly. The Wax Bean's Bean-o-meter also uses the revised values
`4,8,11,13` — the old edition had `4,7,9,11`.)
