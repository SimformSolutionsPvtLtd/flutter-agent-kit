# Flutter Upgrade Skill

> Part of [Flutter AI Skills](../../README.md), Simform's open-source skills and agents for Flutter.

An agent skill that upgrades a Flutter project to a new Flutter / Dart version — dependencies, Android, iOS, Web, macOS and Windows configuration, deprecated APIs, code generation, builds and tests — and stops for your approval before it changes anything.

Works with **Claude Code, Cursor, GitHub Copilot, Codex** and other agents that support [Agent Skills](https://github.com/vercel-labs/skills).

```bash
npx skills add SimformSolutionsPvtLtd/flutter-ai-skills --skill flutter-upgrade
```

---

## What it does

```
Step 0  Check git state ─────────── stops on uncommitted changes, records a rollback point
Step 1  Check Flutter environment ─ current version, FVM / puro / asdf / mise
Step 2  Discover the project ────── apps, local packages, Melos, platforms, version style
Step 3  Collect baseline ────────── pubspec files, pub outdated, native configs
Step 4  Impact analysis ─────────── breaking changes, deprecations, stale packages, risk
Step 5  Write context file ──────── .flutter-upgrade-context.md (excluded locally via .git/info/exclude)
Step 6  ✋ Plan + options ────────── you approve, choose scope and branch
Step 7  Run the pipeline
          Phase 1  Dependencies
          Phase 2  Android · iOS · Web · macOS · Windows   (only detected platforms)
          Phase 3  dart fix · analyze loop · code gen · builds · tests · report
Step 8  Summary ─────────────────── git diff stat, rollback steps — never commits
```

It handles:

- **Project shapes** — single app, app + local packages, Melos monorepos (upgrade order follows the local dependency graph)
- **Dependencies** — SDK constraints, `pub` conflicts, changelog checks for major jumps, `dependency_overrides` only as a last resort
- **Android** — AGP, Gradle wrapper, Kotlin, JDK, `compileSdk` / `targetSdk` / `minSdk`, namespace, Kotlin DSL migration is never done automatically (it renames files) and is listed under Optional follow-ups in the final report, R8 / ProGuard rules
- **iOS / macOS** — deployment target, Swift version, Podfile, `project.pbxproj`, CocoaPods, Info.plist, entitlements, app extensions
- **Web** — engine bootstrap in `index.html`, manifest, renderer configuration, service worker
- **Windows** — CMake, runner, Visual Studio project
- **Code** — `dart fix --apply`, then a `flutter analyze` loop that fixes errors and anything new the upgrade adds (compared with a baseline taken before it starts), shared code first so downstream files need fewer changes. Old lints and hints are left alone unless you opt in; the loop stops after 3 rounds without progress and lists what is left as unresolved
- **Verification** — `build_runner` / localization / asset generation, debug builds for each detected platform, `flutter test`, and a final report

## Requirements

| | |
|---|---|
| Flutter | Installed and on `PATH` (or via FVM / puro / asdf / mise) |
| Git | Recommended — the skill uses it for safety checks and rollback |
| Node.js | 22.20 or later, only for the `npx skills` installer |
| Agent | Any agent that loads Agent Skills (`SKILL.md`). Sub-agent support is optional — see [Execution modes](#execution-modes). |

Building for iOS and macOS needs a macOS host; Windows builds need a Windows host. Platforms that can't be built on your machine are reported as *not verified*, not failed.

## Install

Open a terminal **in the root of your Flutter project** (`cd` into it first) and run:

```bash
npx skills add SimformSolutionsPvtLtd/flutter-ai-skills --skill flutter-upgrade
```

> The skill is installed into the **current folder**. If you run the command from somewhere else, such as your home folder, the skill is installed there instead of in your project.

The CLI detects which agents you use and installs the skill where each one looks for it:

| Agent | Project install location |
|---|---|
| Claude Code | `.claude/skills/flutter-upgrade/` (symlink to `.agents/skills/`) |
| Cursor, GitHub Copilot, Codex | `.agents/skills/flutter-upgrade/` |

Useful flags:

```bash
# install for specific agents only
npx skills add SimformSolutionsPvtLtd/flutter-ai-skills --skill flutter-upgrade -a claude-code -a cursor
```

```bash
# install for your user (all projects) instead of this project;
# Claude Code gets it in ~/.claude/skills/
npx skills add SimformSolutionsPvtLtd/flutter-ai-skills --skill flutter-upgrade --global
```

```bash
# see what is in the repo without installing
npx skills add SimformSolutionsPvtLtd/flutter-ai-skills --list
```

Update or remove later (add `-g` for a `--global` install):

```bash
npx skills update flutter-upgrade
```

```bash
npx skills remove flutter-upgrade
```

### Try it without installing

`npx skills use` loads the skill for a single run and leaves nothing behind. Run it from your Flutter project root:

```bash
npx skills use SimformSolutionsPvtLtd/flutter-ai-skills@flutter-upgrade --agent claude-code
```

Without `--agent`, it prints the skill as a prompt you can paste into any agent.

> The `skills` CLI sends anonymous usage data. Set `DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1` to turn it off.

<details>
<summary>Manual install (no Node.js)</summary>

Copy the whole `skills/flutter-upgrade/` folder — including `phases/` — into your agent's skills directory:

```bash
git clone https://github.com/SimformSolutionsPvtLtd/flutter-ai-skills.git
```

```bash
cp -r flutter-ai-skills/skills/flutter-upgrade .claude/skills/
```

Use `.agents/skills/` for Cursor, GitHub Copilot and Codex, or `~/.claude/skills/` for a user-level Claude Code install.

</details>

## Usage

Open your Flutter project in your agent, then:

**Claude Code**

```
/flutter-upgrade 3.35.0
```

Leave out the version to target the latest stable release.

**Cursor, GitHub Copilot, Codex and others**

```
Upgrade this Flutter project to 3.35.0 using the flutter-upgrade skill.
```

The skill discovers the project, writes `.flutter-upgrade-context.md`, and shows you the plan. **Nothing in your project is changed until you approve** (apart from the context file and its local `.git/info/exclude` entry, neither of which is tracked by git).

## Options at the approval step

| Option | Choices | Default |
|---|---|---|
| **Upgrade scope** | **Compatible** — latest version within each dependency's current major; a new major only when the target SDK or another upgrade requires it<br>**Required only** — change only what fails to resolve or compile on the target SDK<br>**Latest major** — every dependency to its latest version, including major jumps | Compatible |
| **Android SDK levels** | Per Android app, `compileSdk`, `targetSdk` and `minSdk` are shown as current → proposed. Proposed differs from current only when the target Flutter or a dependency requires it. Accept, keep current, or give your own value for each. | As proposed |
| **Clean existing lints** | Also fix the warnings and infos the project already had (and run `dart fix --apply`) | No |
| **Require clean analyzer** | Stop at the plan if the analyzer baseline has any warning or info | No |
| **Upgrade branch** | Create `flutter-upgrade/<version>` before changing anything | Yes |
| **Sort dependencies** | Sort `pubspec.yaml` entries alphabetically | No (keeps the diff small) |

Reply **yes** to accept the defaults, or say which options to change.

### Conventions it keeps

- **Version constraint style** — caret (`^1.2.3`), exact (`1.2.3`) and range constraints stay as they are. The skill never converts one style to another.
- **Dependency order** — unchanged unless you opt into sorting.
- **Project structure** — no files are moved, renamed or deleted, and business logic is not changed.

## Safety

- **Clean tree first** — the skill stops if you have uncommitted changes and asks you to commit or stash them.
- **Rollback point** — the starting branch and commit are recorded in the context file.
- **Upgrade branch** — offered by default, so your original branch stays untouched.
- **Errors before the upgrade stop it** — the skill runs `flutter analyze` first and asks you to fix existing errors (or confirm) so upgrade-caused errors can be told apart.
- **No endless analyze loop** — it stops after 3 rounds without progress and reports what is left under Unresolved Items.
- **No silent Android SDK level changes** — `compileSdk`, `targetSdk` and `minSdk` change only to the values you approved.
- **No global SDK changes without asking** — if you don't use a version manager, switching Flutter affects every project on your machine, so the skill asks first.
- **No commits, pushes or stashes** — you review the diff and commit yourself.
- **Context file stays local** — `.flutter-upgrade-context.md` is added to `.git/info/exclude` (local to your clone, so no tracked file changes). Delete it when you are done.

To undo an upgrade made on the upgrade branch, switch back to your original branch:

```bash
git switch <your-original-branch>
```

Optionally delete the upgrade branch too:

```bash
git branch -D flutter-upgrade/<version>
```

## Execution modes

| Mode | When | How |
|---|---|---|
| **Parallel** | The agent can launch sub-agents (for example Claude Code) | Each phase runs in its own sub-agent; platform phases run at the same time |
| **Sequential** | No sub-agent support | The agent reads each phase file in `phases/` and runs the phases one after another in the same session |

Both modes produce the same result and share the same context file. The plan tells you which mode is in use.

## Skill layout

```
skills/flutter-upgrade/
  SKILL.md              orchestrator: discovery, plan, approval, pipeline
  README.md             this file
  phases/
    dependencies.md     Phase 1
    android.md          Phase 2
    ios.md              Phase 2
    web.md              Phase 2
    macos.md            Phase 2
    windows.md          Phase 2
    fixes-verify.md     Phase 3
```

## Contributing

Issues and pull requests are welcome — especially:

- Breaking changes from new Flutter releases that the skill misses
- Project setups it doesn't handle (flavors, add-to-app, custom build tooling, other version managers)
- Results from agents other than Claude Code

Please include your Flutter versions (from → to), project shape (single app / packages / Melos), agent, and the relevant part of `.flutter-upgrade-context.md`.

## License

This project is licensed under the MIT License - see the [LICENSE](../../LICENSE) file for details.
