# AGENTS.md

No Spoilers is a Manifest V3 browser extension (Firefox and Chrome) that hides spoilers on YouTube, Twitch and Kick, mostly with CSS. Instructions for AI coding tools. [CONTRIBUTING.md](CONTRIBUTING.md) is the source of truth for everything not listed here, including the architecture and "Adding a platform".

## Layout

- `src/core/` shared runtime, `src/platforms/<id>/` one folder per site (`platform.json`, `content.css`, optional `content.js`), plus `src/background/`, `src/popup/`, `src/options/`, `src/ui/`.
- `scripts/` build and store tooling, `test/` vitest unit tests and DOM fixtures in `test/fixtures/`.
- There is no bundler. `dist/` is build output and gitignored.

## Commands

Node.js as required by `engines` in `package.json` (CI uses 24).

```bash
npm ci
npm test          # vitest + jsdom
npm run lint      # builds dist/firefox, then web-ext lint
npm run build     # dist/firefox and dist/chrome
npm run package   # build plus zips, also run by CI
```

## Code style

- No formatter is configured: match the surrounding code. Plain JavaScript, 2-space indentation, double quotes, semicolons.
- Content and background scripts are classic scripts: `"use strict"`, wrapped in an IIFE, sharing `globalThis.NoSpoiler`. ES modules only in `scripts/` and `test/`.
- `camelCase` for variables, functions and option keys, `UPPER_SNAKE_CASE` for frozen constants, lowercase hyphenated file and folder names.
- Start a file with a short comment on what it does. Comments and user-facing text in English, explain why rather than what.
- CSS first, JavaScript only where CSS cannot decide, and undo every JavaScript change when the option or protection is off.
- One throttled `MutationObserver` per page (the core's), no retry timers, no `console` output in normal operation.
- No network requests, no remote code, no new permissions, no runtime dependencies.
- A new platform option needs a row in the README option table, or `test/readme.test.js` fails. Selector changes come with an updated fixture.

## Do not

- Bump `version` in `package.json` or move `CHANGELOG.md` entries out of `## [Unreleased]`. Add user-visible changes there.
- Edit `dist/` or `core/platforms.generated.js`. Both are build output, generated from `src/` and the `platform.json` files.
- Change `package-lock.json` or add a dependency unless the task needs it. Only versions published at least 7 days ago, see CONTRIBUTING.
- Add `Co-Authored-By` trailers to commits.

## Before opening a PR

`npm test` and `npm run lint` pass. Selectors only prove themselves on the live site, so say in the PR what you checked in a browser (see [TESTING.md](TESTING.md)). Branch from `master`, keep the PR small, fill in the template. The description names the AI tool and what it did, see [AI-assisted contributions](CONTRIBUTING.md#ai-assisted-contributions). Write the description and review replies yourself.
