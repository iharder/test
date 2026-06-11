# AGENTS.md

## Cursor Cloud specific instructions

This repository is an experimental/placeholder project. As of this writing it contains
only:

- `1.js` — an empty JavaScript file (no code, runs as a no-op).
- `LICENSE` — MIT license.
- `README.md` — short note (in Chinese) stating the project is experimental.

There is **no application, package manager manifest, dependency list, test suite, lint
config, or build system**. Nothing needs to be installed to work with the current files.

Notes for future agents:

- Node.js is available on the VM (`node --version` → v22.x at `/exec-daemon/node`). It is the
  only relevant runtime, since the single code file is `1.js`. Running the "app" today just
  means `node 1.js`, which is a no-op (exit 0).
- There is nothing to lint, test, or build until real source code and a manifest
  (e.g. `package.json`) are added.
- The startup update script is intentionally minimal: if a `package.json` is added later, it
  runs `npm ci` (when a lockfile exists) or `npm install` to refresh dependencies; otherwise it
  does nothing. It will not fail on the current empty repo.
