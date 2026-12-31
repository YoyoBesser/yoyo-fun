# AGENTS.md

Fun projects: games and toys. One folder per project.

Follows [yoyo-repo-conventions](https://github.com/YoyoBesser/yoyo-repo-conventions)
(skills `repo-layout`, `repo-tooling`, `repo-ci`, `repo-docs`, `repo-prs`). Rules below are
specific to this repo and win on conflict.

Read the AGENTS.md of the folder you work in:

| Folder | What | Details |
|---|---|---|
| `florentin-parking-adventure/` | PS1-style 3D parking game. Design only, no code yet | [AGENTS.md](florentin-parking-adventure/AGENTS.md) |
| `docs/<project>/` | Design and reference docs, linked from code comments | [docs/README.md](docs/README.md) |
| `docs/changelog/` | One entry per change | [README.md](docs/changelog/README.md) |

## Rules (all folders)

- **Public repo.** No secrets, tokens or private info. Check the diff before every commit.
- Original work only: genres and mechanics are fine, but no names, characters, art, music or levels from existing games.
- Gate: `dagger check` at the repo root, Docker running. Each project with code adds its checks to a `ci` module in `.dagger/modules/ci/` (see `repo-ci`).
- `docs/<project>/`: `<project>` = the project's folder name.
- New project: own folder + README + AGENTS.md + CLAUDE.md (`@AGENTS.md`), a row here and in the root README.
