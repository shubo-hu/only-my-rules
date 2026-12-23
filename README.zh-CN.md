# Only My Rules

[English](README.md) | 简体中文

一个 skill：找出 agent 自己编的、却写成是你要求的规则。

| `CLAUDE.md` 里的规则 | 谁说的 |
|---|---|
| 用中文回复。 | ✅ 你 |
| 改动超过 3 个文件前先问。 | ❌ 没人 |
| 用户偏好保守的重构。 | ❌ 没人 |
| 尊重版权。 | ♻️ 系统提示词里早就有了 |

多个代理共用说明文件时，可能有代理擅自加入不符合用户要求的规则。其他代理之后照着执行，任务里就会多出越来越多不必要的要求。GPT的防御，Claude的版权。~~你这个agent，满脑子都只想着自己呢。~~

~~只治龙/小克自己加的指令，治不了ANT的天才分类器~~

这个 skill 用来清除代理自作主张加进去的内容。

它先出报告，人类拍板之前什么都不改。

**和官方的区别：** Claude Code 自带的 [`/doctor prompt-audit`](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md) 查规则的时效性，这个查规则的来源。

例子是编的，只为说明意思。

skill 正文是英文，中文提问时一样可用。~~在ANT不封你号的时候~~

## 安装

**Claude Code**

```bash
claude plugin marketplace add shubo-hu/only-my-rules
claude plugin install only-my-rules@only-my-rules
```

**Claude 应用**

下载本仓库，把 `skills/only-my-rules` 文件夹压缩成 ZIP，再作为自定义 skill 上传。具体位置见 Anthropic 的[帮助页面](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。

**其他代理工具**

文件夹遵循开放的 [Agent Skills](https://agentskills.io/specification) 格式，支持这个格式的工具应该都能读取。我自己只在 Claude 里用过。

## 改成适合你的样子

这个 skill 来自我自己的日常使用，所以有些段落讲的是我的经验。这些地方都标明了是“作者”（the author），免得你的代理把我的偏好当成你的。不合适的地方尽管改。

想法、标准和反馈是我的，大部分文字是 Claude 和我一起起草的。如果你觉得哪里不对，或者没讲清理由，欢迎提 issue。

## 我的其他 skill

- [Stop Overprompting](https://github.com/shubo-hu/stop-overprompting)：别再让 agent 给现在的模型写 2025 年风格的 prompt。
- [Attention Is All I Have](https://github.com/shubo-hu/attention-is-all-i-have)：让公式、图和解释挨在一起。

## 许可证

[MIT](LICENSE)
