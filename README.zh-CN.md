# Only My Rules

[English](README.md) | 简体中文

skill：Agent 自己加规则，却写成了你钦点的样子。使用本 skill 让 agent 的钦定变回原形。

例：

| `CLAUDE.md` 里的规则 | 谁说的 |
|---|---|
| 用中文回复。 | ✅ 你 |
| 改动超过 3 个文件前先问。 | ❌ 没人 |
| 用户偏好保守的重构。 | ❌ 没人 |
| 尊重版权。 | ♻️ 小克权重里已经有一百个了 |

多个代理共用说明文件时，可能有代理擅自加入不符合用户要求的规则。其他代理之后照着执行，任务里就会多出越来越多不必要的要求。GPT的防御，Claude的版权。~~你这个agent，满脑子都只想着自己呢。~~

~~只治龙/小克自己加的指令，治不了ANT的天才分类器~~

清除代理自作主张加进去的内容。

先出报告，人类拍板后再改。

**和官方的区别：** Claude Code 自带的 [`/doctor prompt-audit`](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md) 查规则的时效性，这个查规则的来源。

skill 正文是英文，中文提问时一样可用。~~在ANT不封你号的时候~~

## 安装

**Claude Code**

```bash
claude plugin marketplace add shubo-hu/only-my-rules
claude plugin install only-my-rules@only-my-rules
```

**Codex**

```bash
codex plugin marketplace add shubo-hu/only-my-rules
codex plugin add only-my-rules@only-my-rules
```

**Antigravity**

```bash
npx skills add shubo-hu/only-my-rules -g -a antigravity
```

**Claude 应用**

下载本仓库，把 `skills/only-my-rules` 文件夹压缩成 ZIP，再作为自定义 skill 上传。具体位置见 Anthropic 的[帮助页面](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。

**其他代理工具**

```bash
npx skills add shubo-hu/only-my-rules
```

装的时候可以选你用的工具。这条和 Antigravity 那条用的都是 Vercel 的 [skills](https://github.com/vercel-labs/skills) 安装器，需要先有 Node.js。也可以自己复制 `skills/only-my-rules` 文件夹。

文件夹遵循开放的 [Agent Skills](https://agentskills.io/specification) 格式，支持这个格式的工具应该都能读取。我自己只在 Claude 里用过。

## 改成适合你的样子

这个 skill 来自我自己的日常使用，所以有些段落讲的是我的经验。这些地方都标明了是“作者”（the author），免得你的代理把我的偏好当成你的。不合适的地方尽管改。

想法、标准和反馈是我的，大部分文字是 Claude 和我一起起草的。如果你觉得哪里不对，或者没讲清理由，欢迎提 issue。

## 我的其他 skill

- [Stop Overprompting](https://github.com/shubo-hu/stop-overprompting)：别再让 agent 给现在的模型写 2025 年风格的 prompt。
- [Attention Is All I Have](https://github.com/shubo-hu/attention-is-all-i-have)：让公式、图和解释挨在一起。

## 许可证

[MIT](LICENSE)
