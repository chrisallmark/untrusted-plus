# Untrusted+

An 8-bit spin on Untrusted - a JavaScript puzzle game where players edit code within the game itself to solve levels.

## How it works

Players guide Dr. Eval through levels by finding and modifying editable sections of the level's JavaScript code, then re-executing it to change the game world.

## Architecture

The repo has two layers:

- **Next.js wrapper** (`/src/`) — serves the game; the root route opens the static game on viewports at least 1344 × 768 and shows a desktop requirement message on smaller viewports
- **Legacy game engine** (`/untrusted/`) — vanilla JavaScript built via Makefile, with rot.js for rendering and CodeMirror for the in-game editor

## Prerequisites

- **Node.js** 26.13 or later within the 26.x line, matching the release workflow
- **pnpm** 12.26.0, as pinned in `package.json`
- **Bash**, **Make**, and **Java** to build and copy the game assets

## Development

```bash
pnpm install
npm_config_script_shell=/bin/bash pnpm untrusted
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). Rerun the `untrusted` script when game assets or engine files change. It builds the game with Java and copies it into `public/untrusted/`. Bash handles the copy command’s brace expansion.

For a production build, run `npm_config_script_shell=/bin/bash pnpm build` followed by `pnpm start`. Run `pnpm lint` for ESLint.

To build and preview the game engine directly with Python 3:

```bash
cd untrusted
make            # Unminified debug build
make release    # Minified production build (requires Java)
python3 -m http.server 8080  # Serve the game at http://localhost:8080
```

## Docker

A `Dockerfile` is included for containerised deployments. It uses a multi-stage build: a `builder` stage (requires `make` + Java) produces the game assets and Next.js standalone output, and a slim `runner` stage serves it.

```bash
docker build -t untrusted-plus .
docker run -p 3000:3000 untrusted-plus
```

## Commits & releases

This repo follows [Conventional Commits](https://www.conventionalcommits.org/) and uses [semantic-release](https://semantic-release.gitbook.io/) to publish versions automatically.

- Run `pnpm commit` for an interactive prompt (commitizen), or write the message by hand.
- A husky `commit-msg` hook runs commitlint and rejects non-conventional messages.
- Pushes to `main` trigger [`.github/workflows/release.yml`](.github/workflows/release.yml), which decides the next version from the commits, updates `CHANGELOG.md` and `package.json`, tags the commit, and publishes a GitHub Release.

| Commit type | Effect |
|-------------|--------|
| `feat: …` | Minor version bump |
| `fix: …` | Patch version bump |
| `…!: …` or `BREAKING CHANGE:` footer | Major version bump |
| `chore:`, `docs:`, `ci:`, `refactor:`, `test:`, `style:` | No release |
