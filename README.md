# Chess Arena

A Spring Boot arena for rated chess, live spectating, and Stockfish practice. One application serves the browser UI, REST API, STOMP connections, and a persistent H2 database.

## Run locally

Install JDK 21 and Node.js 20 or newer. While the feature branches are being merged, use the full checkout from the [4-parts repository](https://github.com/vanshsingla66/Online-Chess-Arena-with-AI-4-parts). The [main repository](https://github.com/Bhoomi-Varshney/Online-Chess-Arena) can run the complete app once all four folders are present.

### macOS and Linux

From the project root, run the startup script. The first run downloads the pinned Maven and Stockfish versions.

```sh
./run
```

### Windows

Install Git for Windows and Apache Maven. Open **Git Bash** in the project folder and run the Stockfish setup once. [Git for Windows](https://gitforwindows.org/) · [Maven installation](https://maven.apache.org/install.html)

```bash
./04-engine/setup-stockfish
```

Open **PowerShell** in the same folder to check Maven and start the app.

```powershell
mvn -v
mvn spring-boot:run
```

Check that `mvn -v` reports Java 21. Once the app starts, open [localhost:8080](http://localhost:8080).

Create a player account to play, or a spectator account to watch. Use two browsers, separate browser profiles, or one regular window and one private window when signing in as two players.

Set `PORT` to use another port. To seed an admin account on first startup, supply `ARENA_ADMIN_USERNAME` and `ARENA_ADMIN_PASSWORD` through the environment. The Admin screen lists games and can abort active games without changing Elo. Set `STOCKFISH_PATH` to an absolute path to use a native Stockfish installation instead of the bundled setup.

The default database is `data/arena.mv.db`. Completed matches, in-progress positions, deadlines, Elo history, and completed analysis survive a restart. Players rejoin the matchmaking queue after a server restart. Run a single application instance against this embedded database.

## Test

On macOS and Linux, use the project script.

```sh
./run test
```

On Windows, run this in PowerShell after the Stockfish setup.

```powershell
mvn test
```

The suite verifies authentication and roles, Elo idempotency, special legal moves, rating and time-control matching, STOMP events, reconnect, timeouts, draw claims, checkmate, admin aborts, six real Stockfish levels, per-position evaluations, and PGN export.

## Demo

1. Create two player accounts in separate browser sessions. Pick **1+0** on both and select **Find a match**.
2. Play a move. Open **Spectate** in a third session and watch the same game.
3. Reload the second player’s tab. The same position and remaining clock time should appear.
4. Let the current clock expire. The result and Elo change appear automatically. Open the winner’s profile to see one rating-history entry for the match.
5. Use **Start**, **Back**, **Next**, or the move list to replay it. Select **Analyze game** to load the Stockfish chart, then click a chart point to jump to that position. **Export PGN** downloads the game.
6. Open **Practice**, choose a level and side, and make a move against Stockfish.

Rated games start at 1200 Elo with K = 32. The server validates moves, applies increments, and adjudicates results. Rated draw claims cover threefold repetition and the 50-move rule. Fivefold repetition and the 75-move rule end the game automatically. The draw API accepts an optional proposed legal UCI move for a claim based on the next position.

## Four contributor areas

1. [01-accounts](https://github.com/vanshsingla66/Online-Chess-Arena-with-AI-4-parts/tree/main/01-accounts) — player and spectator registration, security, profiles, leaderboard, Elo, and rating history.
2. [02-live](https://github.com/vanshsingla66/Online-Chess-Arena-with-AI-4-parts/tree/main/02-live) — matchmaking, chess rules, match and move models, clocks, reconnect, and WebSocket routes.
3. [03-web](https://github.com/vanshsingla66/Online-Chess-Arena-with-AI-4-parts/tree/main/03-web) — browser screens, original board and pieces, game controls, spectators, admin view, and evaluation chart.
4. [04-engine](https://github.com/vanshsingla66/Online-Chess-Arena-with-AI-4-parts/tree/main/04-engine) — Stockfish setup and UCI integration, practice levels, analysis persistence, and PGN export.

### Import your folder on Windows

Run these commands in **PowerShell**. If you already cloned the main repository, open PowerShell in that checkout and skip the first two commands. Change `$part` to your assigned folder.

```powershell
git clone https://github.com/Bhoomi-Varshney/Online-Chess-Arena.git
Set-Location .\Online-Chess-Arena

$part = "01-accounts"
$branch = "feature/$part"

git fetch origin
git switch -c "$branch" origin/main
git fetch https://github.com/vanshsingla66/Online-Chess-Arena-with-AI-4-parts.git main
git restore --source=FETCH_HEAD -- "$part"
git add -- "$part"
git diff --cached --stat
git commit -m "Import $part"
git push -u origin "$branch"
```

On GitHub, open **Compare & pull request** with `main` as the base. Commit your own changes and fixes on that branch and review a teammate’s PR. If your folder has already been merged, branch from the latest `origin/main` and work on the files in that checkout.

Coordinate changes to the shared `pom.xml` and `src/` files. Live games use the accounts module, and Stockfish uses the live-game module. Run the full test suite after all four folders are present.

## Key routes

- `POST /api/matchmaking` joins with `{"timeControl":"3+2"}`. `GET` returns queue state and `DELETE` cancels it.
- `GET /api/games/{id}` returns FEN, move history, legal moves, clocks, status, and revision. On reconnect, fetch this snapshot and resubscribe.
- Connect to `/ws` with STOMP. Subscribe to `/topic/games/{id}` for snapshots. Send `{"uci":"e2e4","expectedPly":0}` to `/app/games/{id}/move`. Move errors are sent to `/user/queue/errors`.
- `GET /api/practice/levels` lists six levels. `POST /api/practice` accepts `{"level":3,"color":"WHITE"}`.
- `GET /api/games/{id}/pgn` downloads PGN. `POST /api/games/{id}/analysis` queues review for a finished game, and `GET` returns its status and evaluations.
- The browser uses session cookies and fetches `GET /api/csrf` before HTTP mutations.
