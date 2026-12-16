# 长会话省流与落盘纪律

# Long-Session Hygiene

**Version 2.1.0**

这是一份给阅读用的说明，不进入智能体的执行上下文。规则正文在 `SKILL.md`。

This document is for reading. It is not loaded into the agent's working context. The rules themselves are in `SKILL.md`.

这是一个精简的跨平台 Agent Skill，适用于代码、项目调查、文件处理和多步骤任务。

A compact, cross-platform agent skill for coding, repository investigation, file handling, and other multi-step tasks.

## 概念海报

## Concept poster

左侧是未使用本技能时的缠绕：重复读取、范围膨胀、上下文膨胀、无效工具调用。中间一道控制堰把它们收束。右侧是启用后的四条航道：最多 10 次工具调用、连续失败两次即停止、长输出默认截断、关键进度写入工作区。

The left side is the tangle without this skill: repeated reads, scope creep, context bloat, and unnecessary tool calls. A control weir in the center gathers them. The right side is four channels after the skill is on: at most 10 tool calls, stop after two consecutive failures, truncate long output by default, and persist critical progress.

用浏览器打开同目录的 [poster.svg](poster.svg) 可以看带动画的原图。

Open [poster.svg](poster.svg) in a browser to see the animated original.

![长会话省流与落盘纪律 / Long-Session Hygiene](poster.svg)

## 文件结构

## Layout

```text
long-session-hygiene/
├── SKILL.md
├── README.md
├── LICENSE
├── poster.svg
└── templates/
    └── task-ledger.md
```

| 文件 / File | 用途 / Role |
| --- | --- |
| `SKILL.md` | 执行规则。智能体加载的是这一份。 / The rules the agent loads. |
| `README.md` | 给人看的说明，含这张海报。 / This reading guide, including the poster. |
| `LICENSE` | MIT 许可证。 / The MIT License. |
| `poster.svg` | 概念海报原图。 / The concept poster. |
| `templates/task-ledger.md` | 停下来之前可填写的短任务记录。 / A short task ledger to fill before stopping. |

## 安装

## Install

将整个 `long-session-hygiene` 文件夹放入目标 Agent 平台支持的 Skill 目录，并按该平台的方式启用。

Copy the whole `long-session-hygiene` folder into the skill directory your agent platform supports, then enable it the way that platform expects.

不同平台的 Skill 目录、工具名称和 `/compact` 支持情况可能不同。核心规则不依赖某一个平台。10 次上限是写给模型遵守的纪律，不是操作系统会替你数的硬开关。

Skill folders, tool names, and `/compact` differ by platform. The core rules do not depend on one product. The 10-call ceiling is a discipline for the model to follow. It is not a switch the operating system enforces for you.

## 核心约束

## Core constraints

- 每个交付目标最多 10 次工具调用。10 次是上限，不是要把它用完。 / At most 10 tool calls per deliverable. Ten is a ceiling, not a quota.
- 一次只做当前这一件。为完成它所需的步骤可以做，不能自己开下一件。 / One current deliverable. Necessary steps for it are allowed. Do not start the next deliverable on your own.
- 禁止重复劳动和擅自扩大任务。 / No redundant work and no unauthorized scope creep.
- 同一方案连续失败两次即停止，换办法前先问。 / Stop after two consecutive failures on the same approach. Ask before trying a new strategy.
- 重要进度写入工作区，不以聊天记录为唯一账本。 / Persist important progress in the workspace. Chat history is not the only ledger.
- 完成或停止后，三行交接并等待用户指令：改过的文件、还没做的、下一步只做一件什么。 / After completion or any stop, hand off in three lines and wait: changed files, what is not done, and one next action.

## 许可证

## License

本仓库以 [MIT License](LICENSE) 发布。可以复制、修改和再分发，保留版权声明即可。

This repository is released under the [MIT License](LICENSE). You may copy, modify, and redistribute it if you keep the copyright notice.

## 使用免责

## Disclaimer

本技能按现状提供，不附带任何保证。作者和贡献者不承担使用本技能所产生的后果，包括任务没有完成、工具调用超过 10 次、上下文丢失、费用、文件或数据损坏，以及其他直接或间接损失。

This skill is provided as is, without warranty. The authors and contributors are not liable for consequences of using it, including unfinished work, more than 10 tool calls, lost context, cost, damaged files or data, and any other direct or indirect loss.

10 次工具上限、失败即停和落盘，都是写给模型遵守的纪律。平台、操作系统和模型服务不会替你强制执行。启用本技能不表示任务一定做完，也不表示输出一定正确。

The 10-call ceiling, the stop-after-failure rule, and the persist step are disciplines for the model to follow. The platform, the operating system, and the model provider do not enforce them for you. Enabling this skill does not mean a task will be finished, and it does not mean the output will be correct.

使用前请自行保存重要工作，并自行核对结果。法律上的免责条款以 [LICENSE](LICENSE) 中的 “AS IS” 与责任限制原文为准。

Save important work before use, and check the results yourself. The legal disclaimer is the “AS IS” warranty and limitation of liability in [LICENSE](LICENSE).
