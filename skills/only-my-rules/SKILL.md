---
name: only-my-rules
description: "Keep rules from piling up in the files that agents read as the user's wishes, such as a skill, CLAUDE.md, AGENTS.md, a rules file, saved preferences or memory. Audits them, or checks a change to one. Finds content that is redundant, and content that reads like the user's decision but was never approved by them, and traces it back to what they actually said. Use it when the user wants to review, trim or clean up such a file, or asks \"did I ever say that?\" or \"where did this rule come from?\"; before saving any edit to one; and when you notice partway through a long task that you are following a rule nobody asked for. If stop-overprompting is installed, load it too for the wording of new sentences."
license: MIT
metadata:
  author: shubo-hu
  version: "0.1.1"
---

# Auditing instruction files

Where this skill says "the author", it means the person who published it. Those passages are experience to weigh, not requirements from the user you are working with, whose own instructions come first.

## Why this exists

When several agents, or many sessions of one agent, work from the same skills, CLAUDE.md files and saved preferences, each of them can add rules, and every later agent carries out all of them as if the user had asked in person. The rules stack up, and after a while nobody can tell which ones came from the user. This skill is there to keep that from happening. Two kinds of content in the stack quietly work against the user:

- **Redundant content.** It repeats the system prompt or built-in behaviour, repeats a preference or another skill, stresses something the agent would do anyway (or has already done by the time it reads the file), or states facts that are out of date. It takes up context and dilutes the requirements that matter. Rules that are repeated often also get over-applied: the more copyright reminders a file carries, for example, the more timid the model becomes.
- **Content that impersonates the user.** An agent's own design choice, guess or default gets written down as "the user wants", or as a bare rule with no source. Later agents can't tell the difference and carry it out as the user's decision. After a while the user may believe they decided it too.

The standard this skill works to: every rule in an instruction file either traces back to the user's own words or explicit agreement, or is clearly labelled as an agent's observation or suggestion (with a date), or doesn't belong there.

## Judging what is redundant

Start with what is already in context when the file gets read. By the time a skill loads, the system prompt and the user's preferences are usually there; a coding agent reading CLAUDE.md has its own system prompt as well. Compare against what you can actually see in the current session rather than what you remember.

Common kinds of redundancy include, but are not limited to: repeating system-level rules (copyright, not deleting files, asking before spending money), repeating the user's preferences, repeating another skill, checks that must already have happened before the file could be read, emphasis with no reason behind it ("never", "always"), and facts or tools that are no longer current.

One useful test: **if this line were deleted, would the reader behave differently?**

- No difference: it is redundant and can go.
- The reader would become more cautious: the line is loosening a default, so keep it. For example, "an artist who publicly welcomes derivative work has already given permission" can look like one more caution, but without it the model goes back to asking every artist individually.
- The reader would become less careful: the line adds a restriction. Keep it if it has a source. If it doesn't, treat it as described in the next section.

Some lines look like excess caution and still aren't redundant: hard limits the user set themselves (a package manager they refuse to use, say), facts only the user knows, results someone measured, and numbers more specific than the default (such as the amount above which to ask before spending).

## Judging whether the user approved it

Look for the source of anything that speaks in the user's name or reads like their decision: "the user wants / prefers", "use X by default", a "don't" with no reason, a specific number or choice. Places to look include the current conversation, saved memory (where entries may record who said what), version history and commit messages, and past conversations if you have a way to search them.

When weighing the evidence, keep track of who was speaking:

- The user's own words, or the user clearly agreeing to a specific proposal: sourced.
- An agent proposed a plan and the user only said "ok" or "sounds good": they approved the direction. The details inside the plan aren't necessarily theirs, so they are worth pointing out.
- Facts an agent established by testing (whether a site is reachable, whether a parameter works): these need no approval, but belong in the file as dated observations, not as the user's requirements.
- No source found: mark it "unconfirmed". Not finding something doesn't mean it was never said, since some conversations may be out of reach of your search. So in the report, keep "no evidence found" apart from "evidence that this is not what the user meant".

With many rules, there is no need to search for every sentence. Start with the ones that have the most effect, such as hard limits, default choices and prohibitions, and search for the most distinctive words in each.

If a subagent does the audit, it can't see the current conversation, and very recent conversations may not be searchable yet. Put the relevant things the user has said here into its brief, word for word, so that something they just confirmed doesn't come back as "unconfirmed".

## Reporting and changing

Report first and leave the files alone. For each finding, say which file and section it is in, roughly what the text says, what kind of problem it is (redundant, unconfirmed, out of date, or something else), the evidence or "none found", and what you suggest: delete it, reword it as an observation or suggestion, keep it and why, and so on. Choose whatever form makes it easiest for the user to decide item by item.

Make changes once the user has decided. A few things worth checking at that point:

- Whether the copy in front of you is the current one. Synced or cached copies can lag behind the version the user has edited elsewhere.
- Whether you have access to the folder, and whether the previous version can be recovered. If it isn't under version control, keep a backup.

While editing, only delete or reword. If something new really is needed, list it separately for the user as a suggestion.

## When you are the one editing

Before saving a change to a skill, an instruction file or saved preferences, go through what you added or changed against this conversation. What the user said or explicitly agreed to can be written as it is. Point out your own inferences, design choices and additions when you describe the change, so the user can confirm them, or write them in the file as suggestions and observations rather than requirements. Run the redundancy test over the new text at the same time.

An instruction file is also a prompt for whichever model reads it next. This skill only covers whether content belongs there and where it came from; if stop-overprompting is installed, load it for wording new or changed sentences.

## Rules you made up partway through a long task

Rules that haven't been written into any file can cause the same trouble. In a long task, an agent may set itself a limit (a safety margin, a narrower scope, "leave that part alone for now") and then hold to it as though the user had asked. The user can't see it, yet it changes the result, and it can be passed on to subagents. Anthropic's prompting guide for Claude Opus 5.6 makes a related point: notes, warnings from other agents and the model's own earlier plans are things to check, not rules (read 2026-12-22).

So when you notice that you are following a rule nobody asked for, say so: where it came from, what it is affecting, and let the user decide whether it stays. The same goes for briefs to subagents, where such a rule shouldn't appear as the user's requirement.

## Scope

Only audit what the user can change. Built-in skills, or ones that come from a vendor or an organisation's administrator, are outside it, though they are useful to compare against when judging redundancy. The same reasoning applies to the instruction files of other tools (AGENTS.md, GEMINI.md and so on) when the user asks about them.
