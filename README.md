# Online Chess Arena with AI

Chess Arena is an online chess app for rated matches, live spectating, Stockfish practice, and game review.

## Features

- **Rated play** with matchmaking by Elo and time control. The server validates moves, manages clocks, restores games after reconnect, and updates Elo once per result.
- **Stockfish practice** with six difficulty levels and a choice of side.
- **Game review** with move-by-move replay, an evaluation chart, and PGN export.
- **Player profiles** with ratings, match history, and a leaderboard. Spectators can watch live games, and admins can manage matches.
- **Original artwork** for the chessboard and pieces.

## Tech stack

Java 21, Spring Boot, Spring Security, WebSocket/STOMP, Spring Data JPA, H2, Chesslib, Stockfish, and JavaScript.
