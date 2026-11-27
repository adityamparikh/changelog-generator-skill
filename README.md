# Changelog Generator Skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that transforms technical git commits into polished, user-friendly changelogs.

## What It Does

- Scans git history for a specific time period or between versions
- Categorizes changes into features, improvements, bug fixes, breaking changes, and security
- Translates developer-facing commits into customer-friendly language
- Filters out internal noise (refactoring, tests, CI changes)
- Verifies library/framework details using live documentation lookups

## Usage

Install as a Claude Code skill, then from any git repository:

```
Create a changelog from commits since last release
```

```
Generate changelog for all commits from the past week
```

```
Create release notes for version 2.5.0
```

```
Create a changelog for commits since v2.4.0, using my changelog guidelines from CHANGELOG_STYLE.md
```

## Install

This skill uses the open [Agent Skills](https://agentskills.io/specification) format (a folder with `SKILL.md`), which all major coding agents read. They just look in different folders.

### One command, any agent (recommended)

[`npx skills`](https://github.com/vercel-labs/skills) (Node 22.20+) detects the agents you have installed and links one copy into each agent's folder:

```bash
npx skills add adityamparikh/changelog-generator-skill -g
```

Drop `-g` to install into the current project only. Use `-a claude-code -a codex …` to choose agents, and `npx skills update` to pull new versions.

### Manual install with git

Codex, GitHub Copilot (CLI and cloud agent), Cursor, Gemini CLI, Junie, OpenCode, Goose, Amp, Cline, Roo Code and Devin Desktop read the shared `~/.agents/skills/` folder:

```bash
git clone https://github.com/adityamparikh/changelog-generator-skill ~/.agents/skills/changelog-generator
```

Claude Code and Kiro don't read `~/.agents/skills/`, so link the same copy into their folders:

```bash
mkdir -p ~/.claude/skills && ln -s ~/.agents/skills/changelog-generator ~/.claude/skills/changelog-generator
```

```bash
mkdir -p ~/.kiro/skills && ln -s ~/.agents/skills/changelog-generator ~/.kiro/skills/changelog-generator
```

For a single project, clone into the project's `.agents/skills/changelog-generator` folder (or `.claude/skills/changelog-generator` for Claude Code). Update with `git -C ~/.agents/skills/changelog-generator pull`. Keep the folder named `changelog-generator`: VS Code Copilot, Cursor, Kiro, Cline and Roo Code require it to match the skill's `name`.

### Claude Code plugin

```text
/plugin marketplace add adityamparikh/changelog-generator-skill
/plugin install changelog-generator@changelog-generator
```

Installed as a plugin, the skill is namespaced as `/changelog-generator:changelog-generator`.

## License

MIT — see [LICENSE](LICENSE).
