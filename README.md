# Game Vocabulary Skills

A portable vocabulary skill for AI coding agents working on games. It helps turn vague symptoms or design questions into precise terms, a focused technical brief, and observable acceptance checks.

The skill uses the Agent Skills `SKILL.md` format and relative Markdown references. Its single entry point routes to only the domain guidance a task needs. The references cover 342 terms across 17 game development domains.

## Use

Load `game-vocab` when a game development request would benefit from shared vocabulary or a more actionable brief. Start with the [routing table](game-vocab/SKILL.md#find-the-relevant-terms), then browse the matching reference by subtopic. Each entry contains a plain-language definition, a copy-ready **Say this to an AI** example, and an observable **Check**. Look for **Tune / apply** and **Distinguish** where they help you make a decision.

- **Understand a term:** “What’s the difference between coyote time and jump buffering?”
- **Diagnose a symptom:** “My character snaps back after crossing a bridge online. What evidence would tell me whether it's a server correction or a camera issue?”
- **Write a brief:** “The game hitches when I enter town for the first time. Give me a repeatable test that separates asset streaming from shader compilation.”

Start with the prompt examples, then substitute your engine, target, and actual player behavior. Numerical examples are starting points, not universal requirements.

## Install

Copy the `game-vocab` folder into a skills directory recognized by your agent harness. Keep `SKILL.md` and the `references/` folder together. Your harness needs to support the Agent Skills format and allow the entry point to read its linked local references.

Discovery, refresh, and invocation vary by harness. Use that harness's documented method to install and invoke `game-vocab`.

### Codex example

Copy the folder to `~/.codex/skills/game-vocab`. On Windows, use `%USERPROFILE%\.codex\skills\game-vocab`. In Codex, invoke the skill as `$game-vocab`.

## Attribution

@poteto from SpaceXSI inspired the idea that naming concepts helps people prompt for them. The source game development term inventory came from @ziwenxu_. This repository adapts that vocabulary for compatible agent harnesses and is not affiliated with or endorsed by either author. [@poteto's post](https://x.com/i/status/2128224903812006072), [@ziwenxu_'s vocabulary list](https://x.com/i/status/2129076297951322265)

## Releases

Versioned ZIP distributions are attached to the [GitHub Releases](https://github.com/masterjaso/game-vocab-skills/releases) page. Each ZIP contains the installable `game-vocab/` skill folder.

## Licensing

This repository does not include an open source license. Public visibility does not grant permission to reuse or redistribute these files. The cited posts remain the work of their respective authors.
