# Block Place

A block puzzle game: drag pieces onto the 8×8 board and fill rows or columns to clear them.

- The game is a single page: `public/index.html`. Background music is `public/music.mp3`, plus one `music-<holiday>.mp3` per holiday theme.
- Holiday themes switch on automatically for a week around each holiday (dates are in the `THEMES` table in `index.html`); players can also pick one from the Themes button.
- It can be installed to a phone home screen (icons and `manifest.webmanifest` are in `public/`).
- Every push to `main` publishes the `public/` folder to GitHub Pages via `.github/workflows/pages.yml`.

Play it at https://jasoncomeau-lab.github.io/blockplace/

To run locally, open `public/index.html` in a browser.
