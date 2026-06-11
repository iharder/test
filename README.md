# 网文写作项目

这是一个用于**写网络小说（网文）**的仓库，不是软件工程项目。这里没有应用、依赖、测试或构建系统，"运行"项目指的是用下面的写作技能来规划、设定和写正文。

## 写作技能（Cursor Skills）

技能位于 `.cursor/skills/webnovel-*/SKILL.md`，会根据其 `description` 自动被 Cursor 识别调用：

| 技能 | 用途 |
| --- | --- |
| `webnovel-planning` | 立项、卖点、金手指、爽点节奏、卷纲 |
| `webnovel-worldbuilding` | 世界观与力量体系设定 |
| `webnovel-characters` | 人物设定与成长弧线 |
| `webnovel-chapter` | 单章正文写作与章节钩子 |
| `webnovel-consistency` | 连载一致性 / 伏笔回收校验 |
| `webnovel-project-structure` | 文件组织规范（manuscript 放在 `novel/`） |

## 目录约定

正文与设定按 `webnovel-project-structure` 的约定放在 `novel/` 下（设定在 `novel/00-设定/`，正文在 `novel/正文/`）。开新书时由 `webnovel-planning` + `webnovel-project-structure` 生成骨架。
