# AGENTS.md

This repository is a **web-novel (网文) writing project**, not a software project. There is
**no application, package manifest, dependency list, test suite, lint config, or build
system** — and none is needed.

## Writing skills

Custom Cursor skills for web-novel writing live under `.cursor/skills/webnovel-*` and are
picked up automatically by their `description` frontmatter (no install step — they are plain
Markdown):

- `webnovel-planning` — 立项、卖点、金手指、卷纲。
- `webnovel-worldbuilding` — 世界观与力量体系。
- `webnovel-characters` — 人物设定与成长弧线。
- `webnovel-chapter` — 单章正文写作。
- `webnovel-consistency` — 连载一致性 / 伏笔校验。
- `webnovel-project-structure` — 文件组织规范（manuscript 放在 `novel/`）。

## Cursor Cloud specific instructions

- There is no app/test/build/lint here — it's a writing repo. "Running" the project means using
  the writing skills above to plan and draft chapters under `novel/` (设定放 `novel/00-设定/`，
  正文放 `novel/正文/`，章节命名 `第NNN章-<标题>.md`)。
- The skills are dependency-free Markdown, so the startup update script is a no-op unless a
  `package.json` is later added.
- Default working language is Chinese; follow the user's preferred tone, POV, and naming.
