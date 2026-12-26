# Tetris Game

[![CI](https://github.com/adrianeyre/tetris/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/adrianeyre/tetris/actions/workflows/ci.yml?query=branch%3Amaster)
[![Coverage](https://codecov.io/gh/adrianeyre/tetris/graph/badge.svg?branch=master)](https://codecov.io/gh/adrianeyre/tetris)
[![Release](https://github.com/adrianeyre/tetris/actions/workflows/release.yml/badge.svg?branch=master)](https://github.com/adrianeyre/tetris/actions/workflows/release.yml)
[![Pages](https://github.com/adrianeyre/tetris/actions/workflows/pages.yml/badge.svg?branch=master)](https://github.com/adrianeyre/tetris/actions/workflows/pages.yml)
[![Latest release](https://img.shields.io/github/v/release/adrianeyre/tetris?sort=semver)](https://github.com/adrianeyre/tetris/releases/latest)
[![Node](https://img.shields.io/badge/node-%3E%3D26.15.1-339933?logo=node.js&logoColor=white)](package.json)
[![pnpm](https://img.shields.io/badge/pnpm-%3E%3D12-F69220?logo=pnpm&logoColor=white)](package.json)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)
[![semantic-release](https://img.shields.io/badge/semantic--release-conventionalcommits-e10079?logo=semantic-release)](https://github.com/semantic-release/semantic-release)

#### Technologies: TypeScript, React, SCSS, Vite

## Index

- [Installation and Run](#Install)
- [Scripts](#Scripts)
- [Screen Shots](#Shots)
- [Play Tetris](#Play)

## <a name="Install">Installation and Run</a>

Node 26.15.1 or newer and pnpm 12 or newer are required (see `devEngines` in
`package.json`).

- To clone the repo and run the game

```shell
$ git clone https://github.com/adrianeyre/tetris
$ cd tetris
$ pnpm install
$ pnpm start
```

## <a name="Scripts">Scripts</a>

| Script                    | What it does                                        |
| ------------------------- | --------------------------------------------------- |
| `pnpm start` / `pnpm dev` | Run the game locally with Vite                      |
| `pnpm build`              | Typecheck and build the production site into `dist` |
| `pnpm preview`            | Serve the production build locally                  |
| `pnpm test`               | Run the test suite once with Vitest                 |
| `pnpm test:watch`         | Run the tests in watch mode                         |
| `pnpm test:coverage`      | Run the tests with a coverage report                |
| `pnpm lint`               | Lint with ESLint                                    |
| `pnpm typecheck`          | Typecheck with the TypeScript compiler              |
| `pnpm format`             | Format the source with Prettier                     |

CI runs formatting, lint, typecheck, tests (with coverage, sent to Codecov)
and the build as parallel jobs on every pull request and every push to
`master`. Once CI passes on `master`, two workflows start side by side: the
**Release** workflow runs semantic-release, which decides the next version from
the conventional-commit messages, tags it and publishes the GitHub release, and
the **Pages** workflow builds the site and deploys it to GitHub Pages.

## <a name="Shots">Screen Shots</a>

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/tetris/master/src/images/screenshot1.png)](https://raw.githubusercontent.com/adrianeyre/tetris/master/src/images/screenshot1.png 'Game View')

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/tetris/master/src/images/screenshot2.png)](https://raw.githubusercontent.com/adrianeyre/tetris/master/src/images/screenshot2.png 'Game View')

## <a name="Play">Play Tetris</a>

- [Tetris](https://tetris.adrianeyre.co.uk/)
