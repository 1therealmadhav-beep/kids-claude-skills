# Claude Code skills: kids content and local computer use

Two reusable Claude Code skills are included:

- `kids-content-creator` helps create engaging, age-appropriate content for children.
- `kids-youtube-content` plans and drafts child-friendly YouTube channel content.
- `local-computer-use` guides safe, user-directed work with files and apps on the local computer.

The channel artwork is available as editable SVG vectors:

- [Horizontal logo](assets/ai-raw-flow-logo.svg) — 1200 × 400.
- [Square logo](assets/ai-raw-flow-logo-square.svg) — 1024 × 1024.
- [YouTube channel banner](assets/ai-raw-flow-youtube-banner.svg) — 2560 × 1440. Keep important text in YouTube's centered safe area.

## Install

Copy the `.claude/skills/` directory into the root of a repository, or copy any individual skill directory into your personal `~/.claude/skills/` directory. Claude Code discovers each skill from its `SKILL.md` file.

Invoke a skill by name when needed, or let Claude Code use it when the request matches its description.

## Safety notes

The kids-content skill avoids soliciting identifying or sensitive information about children and flags topics that need a trusted adult. The local-computer skill favors reversible actions and requires confirmation before destructive or externally visible actions.
