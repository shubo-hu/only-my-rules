# Only My Rules

English | [简体中文](README.zh-CN.md)

A skill that finds the rules your agents made up and wrote down as if you had asked for them.

For example:

| Rule in your `CLAUDE.md` | Who said it |
|---|---|
| Reply in Chinese. | ✅ You did |
| Ask before editing more than 3 files. | ❌ Nobody |
| The user prefers cautious refactors. | ❌ Nobody |
| Respect copyright. | ♻️ Already in the system prompt |

When several agents share the same instruction files, one of them may add rules that the user doesn't want. Other agents then follow them, and the project ends up with too many limitations and requirements. Recent GPT and Claude models seem to do this a lot. This skill clears out what agents added on their own initiative.

It reports first and changes nothing until you decide.

**How it differs from the official one:** Claude Code's own [`/doctor prompt-audit`](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md) checks whether your rules are still current. This one checks where they came from.

## Install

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

**Claude app**

Download this repository, zip the folder `skills/only-my-rules`, and upload the ZIP as a custom skill. Anthropic's [help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) shows where.

**Other agents**

```bash
npx skills add shubo-hu/only-my-rules
```

It lets you pick your tool. This command and the Antigravity one use Vercel's [skills](https://github.com/vercel-labs/skills) installer, which needs Node.js. You can also copy `skills/only-my-rules` by hand.

The folder follows the open [Agent Skills](https://agentskills.io/specification) format, so tools that support it should be able to read it. I have only used it with Claude.

## Making it yours

This grew out of my own daily use, so some passages describe my experience. They are marked "the author" so that your agent doesn't mistake my preferences for yours. Change anything that doesn't suit you.

I set the ideas, the standards and the feedback, and Claude drafted most of the text with me. If something seems wrong or is missing its reason, please open an issue.

## My other skills

- [Stop Overprompting](https://github.com/shubo-hu/stop-overprompting): stops your agent writing 2025-style prompts for today's models.
- [Attention Is All I Have](https://github.com/shubo-hu/attention-is-all-i-have): keeps each formula, figure and explanation side by side.

## License

[MIT](LICENSE)
