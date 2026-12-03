# 🫘 Bohnanza

[한국어](README.ko.md)

The bean-trading card game **Bohnanza** for 2–7 players, playable in the
browser or the terminal, with friends or against bots. The backend is written
in Go as literate programs, using **GWEB**. The UI and the program
documentation are in Korean.

## Play

**In the browser** (requires Docker):

```sh
docker compose up --build
```

Open `http://localhost:8080`, create a game (*새 게임 만들기*), and share the
room code. Friends enter it to join (*참가*) or watch (*관전*).

**In the terminal** (requires Go 1.26+):

```sh
go run ./cli 3 1 42   # 3 players, 1 of them human, seed 42
```

## Rules in brief

- Plant beans from the front of your hand, which you may never reorder.
- Each field holds only one kind of bean, so trade away the ones you can't use.
- Harvest fields for coins. When the game ends, the most coins wins.

Setup and end conditions follow the official rules for each player count. The
2-player game has no trading.

## Code

| Path | Contents |
| --- | --- |
| `engine/` | Game rules, with no I/O |
| `ai/` | Bots |
| `cli/` | Terminal client |
| `server/` | HTTP server and web UI |

Only the engine knows the rules. The clients and bots see just what their
player may see, and send back actions.

## Development

The `.go` files are generated from the `.gw` sources, so edit the `.gw` files.
This requires GWEB (`gtangle`, `gweave`).

| Command | What it does |
| --- | --- |
| `make tangle` | Regenerate the `.go` files |
| `make test` | Run the tests |
| `make arena` | Measure bot strength |
| `make doc` | Typeset the PDFs (requires LuaTeX and `kotexgweb`) |
