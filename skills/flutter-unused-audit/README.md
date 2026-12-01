# Flutter Unused Audit Skill

> Part of [Flutter Agent Kit](../../README.md), Simform's open-source skills and agents for Flutter.

An agent skill that finds unused items in a Flutter project — Dart files, code, constants, assets, packages and localization keys — reports each one with a confidence level, and deletes files, assets and packages only after you approve. Run it every couple of weeks to catch leftovers from recent work.

Works with **Claude Code, Cursor, GitHub Copilot, Codex** and other agents that support [Agent Skills](https://github.com/vercel-labs/skills).

```bash
npx skills add SimformSolutionsPvtLtd/flutter-agent-kit --skill flutter-unused-audit
```

---

## What it does

```
Step 1  Discover ───────── sub-projects, apps vs packages, ignore file, ripgrep, generated files
Step 2  Scan ───────────── one batched ripgrep / awk pass per category (seconds, not one search per item)
Step 3  Verify ─────────── re-check every "likely" item and spot-check the "certain" ones you could delete
Step 4  Report ─────────── grouped list, "certain" first, "likely" separate, counts per category
Step 5  Ignore file ────── keep false positives out of future runs
Step 6  ✋ Delete ───────── only when you ask and approve; files, assets and packages only
```

It handles:

- **Project shapes** — single app, package, app + local packages, Melos / pub-workspace monorepos
- **Dart files** — files nothing imports, including chains of dead files; entry points such as flavor targets are never reported
- **Code** — classes, enums, mixins, typedefs, functions and methods that nothing refers to
- **Constants** — `const` / `final` string, number and date values
- **Assets** — images, vectors, fonts, Lottie, Rive, audio, video and JSON; asset paths held in constants and `flutter_gen` accessors are followed
- **Packages** — unused `dependencies` and `dev_dependencies`; build tools, lints, generators and native-only packages are not reported as unused
- **Localization** — keys in the template ARB file that no code uses

There are no scripts to install. The skill is Markdown instructions: `SKILL.md` for the flow and `references/` for the exact commands of each category.

## Requirements

| | |
|---|---|
| ripgrep | Installed and on `PATH` (`rg`). The skill stops and asks you to install it if it is missing. |
| Shell | `bash` — the commands are run through it even if your default shell is zsh |
| Git | Recommended — the skill uses it for the clean-tree check and for restoring after a deletion |
| Flutter / Dart | Needed for `dart analyze` and `flutter pub get` after a deletion |
| Localization output | `flutter gen-l10n` output must exist for the l10n check; otherwise that check is skipped with a warning |
| Node.js | 22.20 or later, only for the `npx skills` installer |
| Agent | Any agent that loads Agent Skills (`SKILL.md`). Sub-agent support is optional — see [Execution modes](#execution-modes). |

## Install

Open a terminal **in the root of your Flutter project** (`cd` into it first) and run:

```bash
npx skills add SimformSolutionsPvtLtd/flutter-agent-kit --skill flutter-unused-audit
```

> The skill is installed into the **current folder**. If you run the command from somewhere else, such as your home folder, the skill is installed there instead of in your project.

The CLI detects which agents you use and installs the skill where each one looks for it:

| Agent | Project install location |
|---|---|
| Claude Code | `.claude/skills/flutter-unused-audit/` (symlink to `.agents/skills/`) |
| Cursor, GitHub Copilot, Codex | `.agents/skills/flutter-unused-audit/` |

Useful flags:

```bash
# install for specific agents only
npx skills add SimformSolutionsPvtLtd/flutter-agent-kit --skill flutter-unused-audit -a claude-code -a cursor
```

```bash
# install for your user (all projects) instead of this project;
# Claude Code gets it in ~/.claude/skills/
npx skills add SimformSolutionsPvtLtd/flutter-agent-kit --skill flutter-unused-audit --global
```

```bash
# see what is in the repo without installing
npx skills add SimformSolutionsPvtLtd/flutter-agent-kit --list
```

Update or remove later (add `-g` for a `--global` install):

```bash
npx skills update flutter-unused-audit
```

```bash
npx skills remove flutter-unused-audit
```

### Try it without installing

`npx skills use` loads the skill for a single run and leaves nothing behind. Run it from your Flutter project root:

```bash
npx skills use SimformSolutionsPvtLtd/flutter-agent-kit@flutter-unused-audit --agent claude-code
```

Without `--agent`, it prints the skill as a prompt you can paste into any agent.

> The `skills` CLI sends anonymous usage data. Set `DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1` to turn it off.

<details>
<summary>Manual install (no Node.js)</summary>

Copy the whole `skills/flutter-unused-audit/` folder — including `references/` — into your agent's skills directory:

```bash
git clone https://github.com/SimformSolutionsPvtLtd/flutter-agent-kit.git
```

```bash
cp -r flutter-agent-kit/skills/flutter-unused-audit .claude/skills/
```

Use `.agents/skills/` for Cursor, GitHub Copilot and Codex, or `~/.claude/skills/` for a user-level Claude Code install.

</details>

## Usage

Open your Flutter project in your agent, then:

**Claude Code**

```
/flutter-unused-audit
```

Add a scope to narrow it, for example `/flutter-unused-audit assets and packages only` or `/flutter-unused-audit apps/mobile`.

**Cursor, GitHub Copilot, Codex and others**

```
Find unused files, assets and packages in this project using the flutter-unused-audit skill.
```

The skill scans and prints a report. **Nothing in your project is changed until you ask for a deletion and approve the list.**

After the report you can say things like *"delete the certain unused files and assets"*, *"keep ExtraPublic"* (adds it to the ignore file) or *"why is b/dup.dart only likely?"*.

## Confidence levels

| Level | Meaning |
|---|---|
| `certain` | No use found by any check, and no caveat applies. |
| `likely` | Something might still use it: only tests use it, it is public API of a publishable package, an asset directory is read with a runtime-built path, a same-named file exists elsewhere, the name appears only in a comment, or it is a dev dependency or platform package that nothing imports. Always needs a human decision. |

### Rules it keeps

- **Entry points** — `lib/main*.dart`, any `lib/` file that declares a top-level `main()` (flavor targets, tools) and everything under `bin/` are never reported.
- **Tests** — test files are scanned but are not entry points; a file used only by tests is `likely`, not `certain`.
- **Generated code** — files such as `*.g.dart`, `*.freezed.dart`, `*.gr.dart`, `*.mocks.dart`, `*.config.dart`, `*.gen.dart`, `app_localizations*.dart` and anything under a `gen/` or `generated/` folder are never reported, and what they import counts as used. They are not accepted as proof that an asset or l10n key is used.
- **Apps vs packages** — a sub-project with `android/`, `ios/`, `web/` or similar folders is an app, even without `publish_to: none`. Only publishable packages have "public API".
- **Skipped names** — methods marked `@override`, lifecycle methods, `main`, `copyWith`, `toJson` / `fromJson` and `@pragma('vm:entry-point')` code are never reported.

### Ignore file

`.unused-audit-ignore` at the workspace root. Commit it so the team shares it:

```
# category:value, or just value. Value = path, glob, directory ending in /, or a name
file:apps/mobile/lib/legacy/old_screen.dart
class:ExtraPublic
asset:apps/mobile/assets/promo/
```

Paths are relative to the workspace root, the folder you run the skill from, not to a sub-project. An ignored path hides every item inside it. The category is optional (without one the entry applies to every category) and can be `file`, `class`, `enum`, `mixin`, `typedef`, `function`, `method`, `constant`, `asset`, `font`, `package` or `l10n`. A name can be `Foo`, `Foo.bar`, an l10n key or a package name. An ignored **file** also stays a root, so files only it imports are not reported as unused.

## Safety

- **Report first** — the scan is read-only. Nothing is changed until you approve a specific list.
- **Deletable kinds** — only **files, assets (with their `pubspec.yaml` entries) and packages**. Code, constants and l10n keys are report-only.
- **Asset variants go with the base file** — the `2.0x/` and `3.0x/` copies of an asset are listed as companions in the approval list and deleted together with it, so no orphans are left behind.
- **`likely` items one by one** — never deleted in bulk.
- **Clean tree and branch** — before deleting, the skill checks the git state and offers a branch.
- **Check after deleting** — it runs `dart analyze` and stops with a restore option if new errors appear. The restore puts back the deleted files, `pubspec.yaml` and `pubspec.lock`, then runs `pub get` again. `dart analyze` cannot see a deleted asset or a package needed only by native code, so build and run the app too.
- **Every shell command and edit asks you first** — the skill does not pre-approve `Bash`, `Write` or `Edit`, so your agent prompts before each scan command, deletion and `pubspec.yaml` edit. Expect a handful of prompts during the scan and one per change when deleting.
- **No commits, pushes or stashes** — you review the diff and commit yourself.
- **No files in your project** — scratch data goes to a temporary folder that is deleted afterwards.

## Execution modes

| Mode | When | How |
|---|---|---|
| **Parallel** | The agent can launch sub-agents (for example Claude Code) | Each category runs in its own sub-agent at the same time |
| **Sequential** | No sub-agent support | The agent reads each file in `references/` and runs the categories one after another in the same session |

Both modes produce the same result. The skill tells you which mode it is using.

## Limitations

- **Matching is by name, not by type.** A name used in a comment or a string counts as used, and a method name shared by two classes counts as used if either is called. The audit is biased toward missing unused items rather than flagging used ones, but it is not infallible: `likely` items and every deletion need your decision.
- Code detection assumes `dart format` style: top-level declarations at column 0, members indented two spaces.
- Fields, getters, constructors and extensions as such are not reported (extension methods are checked by name).
- Assets referenced only from native code or non-Dart config are caught by the verify step, not by the first scan.
- Native Android / iOS / web code is not scanned for unused items.

## Skill layout

```
skills/flutter-unused-audit/
  SKILL.md              flow, rules, report format, deletion procedure
  README.md             this file
  references/
    files.md            unused Dart files
    code.md             classes, enums, mixins, typedefs, functions, methods, constants
    assets.md           assets and fonts
    packages.md         pubspec dependencies
    l10n.md             ARB keys
```

## Contributing

Issues and pull requests are welcome — especially:

- Project setups where the skill reports a used item as `certain` (a wrong verdict is the most serious bug)
- Patterns it doesn't understand yet (other code generators, asset-path helpers, custom entry points)
- Results from agents other than Claude Code

Please include the project shape (single app / packages / Melos), the agent, the item that was reported wrongly, and why it is wrong.

## License

This project is licensed under the MIT License - see the [LICENSE](../../LICENSE) file for details.
