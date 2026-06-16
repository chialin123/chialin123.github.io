# AGENTS.md

Single-file children's educational game site (`games.html`). Zero dependencies, no build/test/lint commands exist — just open in a browser.

## Key files

- `games.html` — the entire app (HTML+CSS+JS). Entry point.
- `README.md` — full feature docs, customization guide, game parameters.
- `AGENTS.md` — this file.

## Screen architecture

Each screen is a `<div class="screen">` inside `#app`. Show/hide via toggling `active` class:

- `menuScreen` — main menu + learning theme cards + reflection entry. Uses `screen-scroll`.
- `racingScreen`, `memoryScreen`, `hideScreen` — three games. Use `screen` (centered, no scroll).
- `reflectionScreen` — learning reflection with animated emojis. Uses `screen-scroll`.

Adding a game: clone a `.screen` div, add a case in `showGame()`, add a menu button.

## Win overlay pattern

All games share the same win flow: a `.win-overlay` (absolute, full-screen, `z-index: 10`) containing a `.win-box` with "再玩一次" and "回到首頁" buttons. Toggled via `.win-overlay.show`. Always call `launchFireworks()` alongside.

## Conventions

- Traditional Chinese (zh-TW) throughout.
- Footer credit `製作人:幼三丙.陳佳琳.81410318` — must remain present on every screen.
- Game-over buttons always say **「再玩一次」** (restart game) and **「回到首頁」** (call `showMenu()`).
