[[Home]] · Chess Project Launches: Board, AI, and a Server in 48 Hours

# Week of Feb 14–15: Chess Project Launches — Board, AI, and a Server in 48 Hours

[Chess](https://brennan.games/chess/) | [GitHub](https://github.com/bh679/chess-client)

## From Zero to Playable Chess App in a Weekend

The Chess project made its first commit on February 14. By the end of the weekend, it was a fully playable chess application: interactive board, Stockfish AI, time controls, game history, and a server-side database.

→ Full launch details on the [Chess Development Blog](/bh679/chess-project/wiki/Blog:-Chess-Project-Launches)

## Interactive Board, Full Rules, and Touch Support on Day One

The core board shipped with drag-and-drop, click-to-move, and full touch support. Check, checkmate, stalemate, and pawn promotion all implemented from scratch. Fischer Random (Chess960) randomised back rank shuffling included.

## Stockfish AI With ELO Configuration

AI opponents via the Stockfish WASM engine with configurable ELO per side. The AI makes time-aware decisions — depth adjusts dynamically based on remaining clock time.

## SQLite Backend and Game History From the Start

Games persist in a server-side SQLite REST API from day one, with local-first caching and background server sync. The game browser lets you filter and replay any past game.

---
**Try it:** [brennan.games/chess](https://brennan.games/chess/)
Share this with chess enthusiasts and developers building browser-based board games.
