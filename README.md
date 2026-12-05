# Game Vocabulary Skills

A portable vocabulary skill for AI coding agents working on games. It helps turn vague symptoms or design questions into precise terms, a focused technical brief, and observable acceptance checks.

The skill uses the Agent Skills `SKILL.md` format and relative Markdown references. Its single entry point routes to only the domain guidance a task needs. The references cover 342 terms across 17 game development domains.

## Use

Load `game-vocab` when a game development request would benefit from shared vocabulary or a more actionable brief. Follow its routing table to open the relevant topic references, then use their definitions and tradeoffs to specify constraints, tuning values, and acceptance checks.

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
