# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A Rock-Paper-Scissors game as a Go web application (module `rpsweb`, Go 1.26.4), using `gorilla/mux` for routing and Go's `html/template` for server-rendered pages. Game state is kept server-side in package-level variables (no database, no sessions/cookies).

## Common commands

```bash
# Run the app (serves on http://localhost:8080)
go run main.go

# Run tests (only rps/rps_test.go exists)
go test ./...
go test ./rps -run TestPlayRound -v

# Build
go build -o ./tmp/main .

# Live reload during development (air is configured via .air.toml)
air
```

There is no linter or formatter config beyond standard Go tooling (`go vet`, `gofmt`).

## Architecture

Request flow: `main.go` registers routes on a `mux.Router` and dispatches to handlers in `handlers/handlers.go`, which in turn call into the pure game logic in `rps/rps.go`.

- **`main.go`**: Wires up routes (`/`, `/new`, `/game`, `/play`, `/about`), serves `static/` at `/static/`, and sets a custom 404 handler.
- **`handlers/handlers.go`**: All HTTP handlers.
  - `Home`, `NewGame`, `About` reset game state via `restartValue()` and render their template.
  - `Game` (GET/POST on `/game`) reads the player's name from a submitted form and stores it in a package-level `player Player`; if no name is set, it redirects to `/new`.
  - `Play` (`/play?c=<0|1|2>`) is the only JSON endpoint — it calls `rps.PlayRound` and returns the `rps.Round` result as JSON, polled by the frontend JS after each move.
  - `renderTemplate` always parses `templates/base.html` + the requested page template together (base defines the `content` block); templates are parsed per-request, not cached at startup.
  - Errors during rendering fall back to `templates/errors/500.html`; unmatched routes render `templates/errors/404.html`.
- **`rps/rps.go`**: Pure game logic and state.
  - Choices are `ROCK=0`, `PAPER=1`, `SCISSORS=2`; a choice beats the choice one less mod 3 (`playerValue == (computerValue+1)%3` means the player wins).
  - `ComputerScore` / `PlayerScore` are **package-level globals**, incremented inside `PlayRound` and reset by `handlers.restartValue()` — there is no per-session isolation, so concurrent players share the same score state.
  - `PlayRound(playerValue int) Round` picks a random computer move and a random flavor message (win/lose/draw), updates the global scores, and returns a `Round` struct that gets JSON-serialized straight to the frontend.
- **`templates/`**: `base.html` defines the shared layout (Bootstrap 5 via CDN) and a `content` block; `home.html`, `new-game.html`, `game.html`, `about.html` fill it in. `errors/404.html` and `errors/500.html` are standalone error pages parsed separately in `handlers.go` via `errorTemplates`.
- **`static/js/main.js`**: Frontend logic for the game screen — `choose(x)` calls `/play?c=x`, then updates the DOM (scores, messages, computer hand image) from the JSON response. `imgArray` maps choice ints to `static/img/hand_*.png` assets.

## Notes

- All user-facing strings, comments, and template text are in Spanish; keep new code consistent with that.
- `tmp/` contains air's build output/log and is not meaningful source.
- `rps/rps_test.go`'s `TestPlayRound` only prints results via `fmt.Printf`; it never calls `t.Errorf`/`t.Fatalf`, so it cannot fail — passing `go test` does not mean the game logic is correct.
- `docs/GUIA_DESARROLLO.md` (Spanish) is a line-by-line teaching walkthrough of this codebase; it also documents known issues (e.g. the global-state concurrency risk in `rps/rps.go` and `handlers/handlers.go`) in more depth than this file.
