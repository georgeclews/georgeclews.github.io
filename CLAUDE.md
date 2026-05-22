# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is the `georgeclews.github.io` repository — a GitHub Pages user site. It is served directly from the default branch at https://georgeclews.github.io/ with no build step (plain static files; no Jekyll config, no SSG).

## Current contents

- `index.html` — the page served at the site root.
- `test.json` — a small JSON fixture at `/test.json`, useful for testing static asset fetches against the live site.

There is no package manager, build tool, test runner, or linter configured. Do not invent commands; if the user asks to "run tests" or "build", clarify that no such tooling exists yet.

## Working in this repo

- Any file committed to the default branch is published to the live site within a minute or two by GitHub Pages — treat pushes to `main` as a deploy.
- For local preview, any static server works (e.g. `python3 -m http.server`), but no preview command is part of the project itself.
- Keep `test.json` valid JSON — it is referenced by external callers as a stable fixture endpoint, so changes to its shape may break consumers.
