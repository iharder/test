# AGENTS.md

## Cursor Cloud specific instructions

This repository is an experimental/placeholder project. As of this writing it contains
only:

- `1.js` — an empty JavaScript file (no code).
- `LICENSE` — MIT license.
- `README.md` — short note (in Chinese) stating the project is experimental.

There is **no application, package manager manifest, dependency list, test suite, lint
config, or build system**. Nothing needs to be installed to work with the current files.

Notes for future agents:
- Node.js is available on the VM (used to execute `1.js`, which currently is a no-op).
- There is nothing to lint, test, or build until real source code and a manifest
  (e.g. `package.json`) are added.
- If a `package.json` is added later, the startup update script already runs `npm ci`
  (when a lockfile exists) or `npm install` to refresh dependencies automatically.
