# 写作项目（OpenSpec 驱动）

这是一个**写作项目**，用 [OpenSpec](https://github.com/Fission-AI/OpenSpec) 的规格驱动工作流来规划与起草内容（文章/章节/大纲）。这里没有应用、依赖编译或构建系统。

## 工作流

OpenSpec 已初始化（`--tools cursor`），可用的 Cursor 斜杠命令：

| 命令 | 用途 |
| --- | --- |
| `/opsx:explore` | **探索模式**：先想清楚要写什么（思考伙伴，不落笔实现） |
| `/opsx:propose` | 基于探索结论生成提案（proposal/design/specs/tasks） |
| `/opsx:apply` | 按 tasks 实际动笔产出内容 |
| `/opsx:archive` | 完成后归档变更并更新主 specs |
| `/opsx:sync` | 同步 specs |

推荐顺序：`explore → propose → apply → archive`。

## 目录

- `openspec/config.yaml` — 项目上下文与规则（写作项目，默认中文）。
- `openspec/changes/` — 进行中的变更（提案/设计/规格/任务）。
- `openspec/specs/` — 已归档的能力规格（内容交付物）。
- `.cursor/commands/opsx-*.md`、`.cursor/skills/openspec-*` — Cursor 集成。

## 起步

在 Cursor 里先运行 `/opsx:explore "你想写的主题"` 进入探索模式，把要写的内容想清楚，再 `/opsx:propose` 立项、`/opsx:apply` 动笔。
