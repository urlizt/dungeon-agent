# [The Agent's Dungeon](https://urlizt.github.io/dungeon-agent/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

A mobile-first, browser-based learning game about keeping AI agents safe. This
prototype uses plain HTML, CSS, and JavaScript; it has no build step, backend,
account, or personal-information requirement.

**Purpose & audience:** The game introduces AI-agent safety through short,
interactive scenarios. It’s for anyone curious about how AI agents can help and
where risks arise; no technical background is needed.

**Project status:** This is a playable static prototype. Some artwork remains
placeholder, and the game is still in development.

## Prototype & Landing page
Open [Landing Page with instructions](https://urlizt.github.io/dungeon-agent/)

Open [Prototype Live on Github Pages](https://urlizt.github.io/dungeon-agent/play.html)

![Enter the Dungeon](assets/enter-the-dungeon.png)


## Run locally

Open `play.html` in a browser to go straight to the game.
Open `index.html` in a browser, or serve this folder with any static file
server. For example, if Python 3 is installed:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000> for the game or
<http://localhost:8000/site/> for the standalone marketing site. Stop the
server with Ctrl+C.

## Project structure

- `index.html` — standalone marketing landing page for the game, styled by `css/landing.css`.
- `play.html` — accessible single-page app shell and asset references.
- `css/landing.css` — landing page layout, visual design, and responsive styles.
- `css/styles.css` — mobile-first game layout and components.
- `css/theme-terminal.css` and `css/theme-pixel.css` — separate visual themes selected by the shared game state.
- `js/game.js` — in-memory state, screen navigation, and d12 flow.
- `js/questions.js` — the three scenarios, choices, outcomes, and feedback.
- `js/ui.js` — accessible screen rendering and interactions.
- `assets/` — replaceable UX placeholder artwork.

## Replacing placeholder artwork

Replace files in `assets/` with final artwork, updating references in
`play.html` or stylesheets if filenames or formats change. Use descriptive
alternative text for informative images and empty alternative text for
decorative ones. Replace placeholder fonts with appropriately licensed fonts.

The project is static and can be deployed to any host that serves HTML, CSS,
JavaScript, and image files. No server-side configuration is required.
The marketing site can also be deployed independently by publishing the
contents of `site/`; its **Play now** links currently point to the GitHub Pages
game URL.

## Contributing

Pull requests that add or improve scenarios in [`js/questions.js`](js/questions.js)
are welcome.

## Feedback

The ending screen includes a **Take Survey** link that opens the anonymous
feedback form in a new tab:
[Microsoft Forms — The Agent's Dungeon feedback](https://forms.cloud.microsoft/r/AuA3b4idLL).
