<div align="center">

<a href="https://www.pewplay.com/"><img src="banner.png" alt="PewPlay – free browser games. No downloads. No sign-ups. Just play." width="100%"></a>

**[Play now](https://www.pewplay.com/)** · **[All categories](https://www.pewplay.com/categories/)** · **[Make a game](https://github.com/pewplay/pewplay-game-template)** · **[Contact](mailto:contact@pewplay.com)**

</div>

## About

PewPlay is an open-source arcade of free HTML5 games that run directly in the browser. There is nothing to install and no account to create: open a game and play, on desktop, tablet or phone.

Every game lives in its own repository in this organization. The site is generated automatically from those repositories and published on Cloudflare Pages, so adding or updating a game is just a `git push`.

## How it works

| Branch | Published to |
|---|---|
| `preview` | preview site, for checking changes before release |
| `main` | [www.pewplay.com](https://www.pewplay.com/) |

1. The **[pewplay](https://github.com/pewplay/pewplay)** builder finds every repository in the organization that contains a `game.json`.
2. It creates a page for each game with its description, controls, screenshots and FAQ, plus category pages, search, a sitemap and structured data for search engines.
3. A push to a game or to the builder rebuilds the site: the `preview` branches update the preview site, and a merge into `main` updates the public site.

## Add a game

1. Create a repository from **[pewplay-game-template](https://github.com/pewplay/pewplay-game-template)**. The repository name becomes the address: `space-invaders` → `pewplay.com/space-invaders/`.
2. Work on the `preview` branch: build the game with plain HTML, CSS and JavaScript, and fill in `game.json`, `preview.png`, `cover.png` and `screenshots/`.
3. Push `preview` and check the game on the preview site.
4. Merge `preview` into `main` to publish it.

The full guide is in [CONTRIBUTING.md](https://github.com/pewplay/.github/blob/main/CONTRIBUTING.md) and in the template's README.

## Repositories

| Repository | Description |
|---|---|
| **[pewplay](https://github.com/pewplay/pewplay)** | Site builder and deployment |
| **[pewplay-game-template](https://github.com/pewplay/pewplay-game-template)** | Starting point for new games, with every `game.json` field documented |
| Game repositories | One per game, each playable on its own and on PewPlay |

## Contact

- Website: [www.pewplay.com](https://www.pewplay.com/)
- Email: [contact@pewplay.com](mailto:contact@pewplay.com)
- Found a bug in a game? Open an issue in that game's repository.
