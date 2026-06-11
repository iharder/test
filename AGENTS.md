# AGENTS.md

This repository is a **writing project driven by OpenSpec** (spec-driven planning for
content: articles / chapters / outlines), not a software project. There is no app, test,
build, or lint to run.

## OpenSpec

OpenSpec (`@fission-ai/openspec`) is installed as a **global npm CLI** (not committed to the
repo) and initialized for Cursor.

- Committed files: `openspec/config.yaml`, `.cursor/commands/opsx-*.md`, and the
  `openspec-*` skills under `.cursor/skills/`.
- Cursor slash commands: `/opsx:explore`, `/opsx:propose`, `/opsx:apply`, `/opsx:archive`,
  `/opsx:sync`. Recommended order: explore → propose → apply → archive.
- CLI examples: `openspec list`, `openspec list --specs`, `openspec --version`,
  `openspec new change "<kebab-name>"`, `openspec status --change "<name>" --json`,
  `openspec validate <name>`.

### Workflow notes

- **Explore mode** (`/opsx:explore`) is a *thinking* stance: read/investigate and capture
  decisions into OpenSpec artifacts, but do NOT draft the final content there. Draft content
  during `/opsx:apply`.
- Change names must be **kebab-case** (no underscores).
- Spec requirements must contain **SHALL** or **MUST** and at least one `#### Scenario:` block,
  or `openspec validate` fails. (English keywords even when the prose is Chinese.)
- `openspec/config.yaml` `context`/`rules` are injected into `openspec instructions` output —
  edit it to steer proposal/spec generation.

## Cursor Cloud specific instructions

- There is no app/test/build/lint here. "Running" the project means using the OpenSpec
  commands above to plan and draft content; `openspec/changes/` holds in-progress work and
  `openspec/specs/` holds archived specs.
- The `openspec` CLI lives at `~/.npm-global/bin` (npm global `prefix` is set to
  `~/.npm-global` in `~/.npmrc`); `~/.bashrc` adds it to `PATH`. If `openspec` is not found in a
  fresh shell, run `export PATH="$HOME/.npm-global/bin:$PATH"`.
- `npm` comes from nvm while the active node is `/exec-daemon/node`, so npm prints a harmless
  warning ("globalconfig/prefix ... incompatible with nvm") — ignore it.
- The startup update script reinstalls the global `openspec` CLI (it is not persisted in the
  repo), so the committed commands/skills keep working.
- Default working language is Chinese; follow the user's preferred tone and POV.
