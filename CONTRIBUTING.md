# Contributing to PewPlay

Thanks for helping make PewPlay better. This guide applies to every repository in the organization that does not have its own `CONTRIBUTING.md`.

## Reporting a problem

Open an issue in the repository of the game (or of the site builder, [pewplay](https://github.com/pewplay/pewplay)) and include:

- the page address, for example `https://www.pewplay.com/sudoku/`;
- your device and browser, for example "iPhone 15, Safari" or "Windows, Chrome";
- what you did, what you expected and what happened instead;
- a screenshot, if it helps.

## Adding a game

1. Create a repository from [pewplay-game-template](https://github.com/pewplay/pewplay-game-template). The repository name becomes the game's address.
2. Create the `preview` branch and work there.
3. Build the game and fill in `game.json`, `preview.png`, `cover.png` and `screenshots/`, following the template README.
4. Push `preview`: the game appears on the preview site. The direct link is in the summary of the repository's *PewPlay* action.
5. When it is ready, remove `"draft": true` from `game.json` and merge `preview` into `main`.

## Requirements for games

- Static files only: HTML, CSS, JavaScript, images, audio, fonts, WebGL or WebAssembly. No server code or databases.
- Commit the final, built files: PewPlay does not run `npm install` or build steps.
- Use relative paths (`src="game.js"`, not `src="/game.js"`): the game is served from `/<repository>/play/`.
- The game must work on desktop, tablet and phone, with keyboard, mouse and touch.
- All visible text in English.
- Prefix `localStorage` keys with the game name (`"my-game:best"`), because all games share the same domain.
- No trackers, ads or third-party social scripts inside the game.
- Individual files under 25 MB (Cloudflare Pages limit).

## Changing the site

The site lives in [pewplay](https://github.com/pewplay/pewplay). Open a pull request against its `preview` branch; after review it is merged into `main`.
