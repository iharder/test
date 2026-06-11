# AGENTS.md

This repository is a **web-novel (网文) writing project**, not a software project.

## OpenSpec

OpenSpec (`@fission-ai/openspec`) is installed as a global CLI and initialized for Cursor.

- Generated files (committed): `openspec/config.yaml`, `.cursor/commands/opsx-*.md`, and the
  `openspec-*` skills under `.cursor/skills/`.
- Cursor slash commands: `/opsx:propose`, `/opsx:apply`, `/opsx:archive`, `/opsx:explore`,
  `/opsx:sync`.
- CLI examples: `openspec list`, `openspec --version`, `openspec init`.

## Writing skills

Custom Cursor skills for web-novel writing live under `.cursor/skills/webnovel-*` and are
picked up automatically by their `description` frontmatter:

- `webnovel-planning` — 立项、卖点、金手指、卷纲。
- `webnovel-worldbuilding` — 世界观与力量体系。
- `webnovel-characters` — 人物设定与成长弧线。
- `webnovel-chapter` — 单章正文写作。
- `webnovel-consistency` — 连载一致性 / 伏笔校验。
- `webnovel-project-structure` — 文件组织规范（manuscript 放在 `novel/`）。

## Cursor Cloud specific instructions

- There is no app/test/build/lint here — it's a writing repo. "Running" the project means using
  the writing skills + OpenSpec commands to plan and draft chapters under `novel/`.
- The `openspec` CLI is installed at `~/.npm-global/bin` (npm global `prefix` is set to
  `~/.npm-global` in `~/.npmrc`). `~/.bashrc` adds `~/.npm-global/bin` to `PATH`. If `openspec`
  is not found in a fresh shell, run `export PATH="$HOME/.npm-global/bin:$PATH"`.
- The active Node runtime is `/exec-daemon/node` while `npm` comes from nvm; this prints a
  harmless nvm warning ("globalconfig/prefix ... incompatible with nvm") that can be ignored.
- The update script reinstalls the `openspec` CLI on startup (it is global and not persisted in
  the repo), so the slash commands/skills committed here keep working.
