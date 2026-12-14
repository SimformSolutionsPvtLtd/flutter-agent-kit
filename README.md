# Flutter Agent Kit

![Flutter Agent Kit: let your AI agent handle the Flutter chores](assets/banner.webp)

Open-source agent skills and custom agents for Flutter development, from [Simform](https://github.com/SimformSolutionsPvtLtd). We publish one at a time.

Skills work with **Claude Code, Cursor, GitHub Copilot, Codex** and other agents that support [Agent Skills](https://github.com/vercel-labs/skills).

## What's in this repository

| Path | What it holds |
|---|---|
| [`skills/`](skills) | Agent skills. Each skill is a folder with a `SKILL.md` and its own `README.md`. |
| [`agents/`](agents) | Custom agents. Each agent is a folder with an agent file and its own `README.md`. |
| `README.md` | This overview. |

### Skills

| Skill | What it does |
|---|---|
| [flutter-upgrade](skills/flutter-upgrade) | Upgrades a Flutter project to a new Flutter / Dart version: dependencies, Android / iOS / Web / macOS / Windows config, deprecated APIs, builds and tests. Asks for approval before changing anything. |
| [flutter-unused-audit](skills/flutter-unused-audit) | Finds unused Dart files, code, assets, packages and l10n keys in a Flutter project, reports each with a confidence level, and deletes files, assets and packages only after you approve. |

## Getting started

Open the skill's folder above and follow its README for requirements, install, usage and safety notes.

Skills install with the [`skills` CLI](https://github.com/vercel-labs/skills), run from your Flutter project's root folder:

```bash
npx skills add SimformSolutionsPvtLtd/flutter-agent-kit --skill <skill-name>
```

To install **every skill** in this repository at once, for Claude Code:

```bash
npx skills add SimformSolutionsPvtLtd/flutter-agent-kit --skill '*' -a claude-code -y
```

Use `-a cursor`, `-a github-copilot` or `-a codex` for other agents (repeat `-a` for several), and add `--global` to install for all your projects instead of the current one. Agents in [`agents/`](agents) are not installed by this command.

To see every skill in this repository first:

```bash
npx skills add SimformSolutionsPvtLtd/flutter-agent-kit --list
```

## Adding a new skill or agent

```
skills/<new-skill>/
  SKILL.md        the skill (required)
  README.md       documentation for this skill only
  phases/         supporting files the skill reads (optional)

agents/<new-agent>/
  <new-agent>.md  the agent definition
  README.md       documentation for this agent only
```

Add the new skill or agent to the table above. The root README stays short; details belong in the skill's or agent's own README.

## Contributing

Issues and pull requests are welcome. Please open an issue first for a new skill or agent, so we can agree on scope.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
