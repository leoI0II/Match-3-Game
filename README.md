# Match-3 Game

A tile-matching puzzle game built with **Java** and **libGDX**.

## About

A personal project focused on clean software architecture as much as on the game itself. The goal is a match-3 game with an anime-inspired setting, where matched elements power character abilities against enemies.

## Design goals

- **Strict separation of concerns** — the game logic knows nothing about rendering. The board is a pure model that validates moves and emits an ordered list of events (`Matched`, `Fell`, `Spawned`, ...); any view replays them however it likes.
- **Testable core** — no static state, no framework dependencies in the model. Piece generation goes through an injectable interface, so tests are fully deterministic.
- **Data-driven levels** — board geometry, goals, move limits and cell overlays live in external files, not in code. Layouts are reusable templates shared across levels.
- **Swappable views** — libGDX is the target renderer, but the model runs equally well under a terminal view or a plain unit test.

## Tech

- Java
- libGDX
- Gradle

## Status

Early development.
