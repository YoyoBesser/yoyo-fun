# florentin-parking-adventure

Repo-wide rules: [../AGENTS.md](../AGENTS.md). Design: [docs/florentin-parking-adventure/design.md](../docs/florentin-parking-adventure/design.md).

- Not implemented yet. Build to the design doc. Change the doc in the same commit when the design changes.
- Planned stack: plain ES modules + three.js in the browser, no bundler. Game logic (city, car, duel) in pure modules with no three.js or DOM, so node:test covers it. One Playwright test plays the real page.
- Code comments: 1 line, linking design sections (`docs/florentin-parking-adventure/design.md#the-duel`).
- Hosted on GitHub Pages once playable; then add a card on the yonatan.besser.dev Projects tab (`jekyll/_data/projects.yml` in yoyobesser.github.io).
