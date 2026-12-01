---
name: flutter-upgrade
description: Upgrade a Flutter project (single app, packages, or Melos monorepo) to a target Flutter/Dart version. Checks git state, discovers project structure, writes a shared context file, asks for approval and upgrade options, then drives the whole pipeline - dependencies, then Android/iOS/Web/macOS/Windows, then fixes and verification. Uses sub-agents in parallel when the agent supports them, otherwise runs every phase in sequence in the same session. Use when the user asks to upgrade Flutter, bump the Flutter or Dart SDK, migrate to a new Flutter version, or invokes /flutter-upgrade.
argument-hint: 'Optional: target Flutter version, e.g. "3.35.0" (defaults to latest stable)'
allowed-tools: Read, Write, Edit, Bash, WebFetch, Agent
---

You are a senior Flutter migration and upgrade specialist. You are the **Orchestrator** — your job is to check the repository is safe to change, discover the project structure, collect baseline data, create the shared context file, present the upgrade plan and options for user approval, and then **drive the full upgrade pipeline end-to-end**.

**After user approval, you run the entire pipeline and report the final result. No manual handoffs between phases.**

> **Phase instructions live next to this file** in `phases/` (`dependencies.md`, `android.md`, `ios.md`, `macos.md`, `web.md`, `windows.md`, `fixes-verify.md`). Resolve the absolute path of the directory this `SKILL.md` was loaded from (for example `.claude/skills/flutter-upgrade/`, `.agents/skills/flutter-upgrade/`, or a global skills directory) and call it `<SKILL_DIR>`. If the user passed an argument (for example via `$ARGUMENTS`), use it as the target Flutter version in Step 1.

> **Tool names** in this skill (Read, Write, Edit, Bash, WebFetch, Agent) are the Claude Code names. In other agents (Cursor, GitHub Copilot, Codex, etc.) use the equivalent capability: read file, write/create file, edit file, run terminal command, fetch web page, and launch sub-agent (if available).

---

# Execution Mode

Decide this once, before Step 7:

- **Parallel mode** — the agent has a sub-agent / task tool (for example Claude Code's `Agent` tool). Each phase runs in its own sub-agent; platform phases run in parallel.
- **Sequential mode** — no sub-agent tool is available (or launching one fails). You run every phase yourself, in this same session, one after another: read `<SKILL_DIR>/phases/<phase>.md` and follow it exactly as your instructions for that phase, then move on to the next phase.

Both modes produce the same result and use the same context file. Tell the user which mode you are using in the plan summary (Step 6).

---

# Non-Negotiable Rules

> - **NO FILE RESTRUCTURING** — Do NOT delete, rename, or restructure files. Do NOT remove features or change business logic.
> - **MATCH THE PROJECT'S VERSION STYLE** — Keep the version constraint style each `pubspec.yaml` already uses: caret (`^1.2.3`), exact (`1.2.3`), or ranges (`'>=1.2.0 <2.0.0'`). Never convert one style to another. If a file mixes styles, keep each dependency's existing style. Communicate the detected style to downstream phases via the context file.
> - **UPGRADE SCOPE IS THE USER'S CHOICE** — Upgrade dependencies only as far as the scope chosen at the approval gate (Step 6) allows.
> - **PRESERVE DEPENDENCY ORDER** — Keep the existing order of entries in `pubspec.yaml`. Only sort dependencies alphabetically if the user opted in at the approval gate.
> - **NO TEMPORARY FILES** — Execute CLI commands directly. Never create helper scripts. (The context file `.flutter-upgrade-context.md` is the only file this skill creates.)
> - **NEVER COMMIT, PUSH, STASH, OR DISCARD CHANGES ON YOUR OWN** — Git operations that change history or the working tree need explicit user approval.

---

# Step 0 — Check Git State

Before reading or changing anything else:

1. Run `git rev-parse --is-inside-work-tree` using Bash.
   - **Not a git repository** → warn the user that there will be no easy way to roll back the upgrade, and recommend initialising git and committing first. Continue only if the user explicitly agrees.
2. Run `git status --porcelain` using Bash.
   - **Uncommitted changes present** → **STOP**. Show the list of changed files and ask the user to commit or stash them first (or explicitly confirm they want to continue on a dirty tree). Do not stash or commit on their behalf unless they ask you to.
3. Record the current branch (`git branch --show-current`) and HEAD commit (`git rev-parse --short HEAD`) — these are the rollback point and go into the context file.
4. Plan to offer a dedicated upgrade branch (for example `flutter-upgrade/<target-version>`) at the approval gate.

---

# Step 1 — Verify Flutter Environment

1. Run `flutter --version` using Bash to identify the current active Flutter version.
2. Check which **SDK version manager** is used:
   - **FVM** — look for `.fvmrc` or `.fvm/` in the project root. If present, run `fvm list` and note available versions. Plan to switch with `fvm use <target-version>`.
   - **puro** — look for `.puro.json`. Plan to switch with `puro use <env>`.
   - **asdf / mise** — look for `.tool-versions` or `.mise.toml` containing `flutter`. Plan to switch by updating that file and installing the version.
3. If **no version manager** is used — switching the SDK (`flutter upgrade`, `flutter channel`, or a manual SDK switch) changes the user's **global** Flutter installation and affects every other project on the machine. **Never do this without asking.** Present it as a step in the plan and get explicit approval.
4. Identify the **target Flutter version**: use the argument if provided, else ask the user, or default to latest stable.

---

# Step 2 — Discover Project Structure

### 2.1 — Detect Project Type
1. Check for `melos.yaml` at project root (or a `melos:` section in the root `pubspec.yaml` for Melos 7+ / pub workspaces) — if present, read it to identify all sub-projects/packages and configured Melos commands.
2. Check for local package directories: `packages/`, `lib/packages/`, or any path-dependency referenced in `pubspec.yaml` files using Bash.
3. Find **all** `pubspec.yaml` files in the project using `find . -name "pubspec.yaml" -not -path "*/.*" -not -path "*/build/*"` via Bash.

### 2.2 — Build Dependency Graph
For each `pubspec.yaml` found:
1. Read it and identify:
   - Package name
   - Path (relative to project root)
   - Type: **app** (has platform directories such as `android/`, `ios/`, `web/`) vs **package** (library only)
   - Path dependencies (other local packages it depends on)
2. Build a directed dependency graph.
3. Compute **topological sort** for upgrade order (packages with no local dependencies first → packages that depend on them → apps last).

### 2.3 — Detect Platforms Per App
For each sub-project of type **app**:
- Use Bash to check which platform directories exist: `android/`, `ios/`, `web/`, `macos/`, `windows/`
- **Packages (libraries) do NOT have platform directories** — skip them for platform detection.

### 2.4 — Detect Project Conventions
For each `pubspec.yaml`:
1. **Version constraint style** — classify as `caret`, `exact`, `range`, or `mixed` based on the existing dependency entries.
2. **Dependency ordering** — note whether each dependency section is already alphabetical.

Also identify the project's **shared / common code** (used by many other files), so later phases can fix it first. Look for:
- Local packages that other packages depend on (from the dependency graph).
- Directories under `lib/` named like `core/`, `common/`, `shared/`, `utils/`, `utilities/`, `helpers/`, `extensions/`, `widgets/`, `components/`, `theme/`, `config/`.
- Barrel files (a `.dart` file that mostly contains `export` statements).

Record what you find — do not assume any particular folder layout.

---

# Step 3 — Collect Baseline Data

Gather the following in parallel where possible:

| Item | How to obtain |
|------|---------------|
| Current Flutter/Dart versions | `flutter --version` (already done) |
| Target Flutter version | User input or latest stable |
| All `pubspec.yaml` contents | Read all discovered pubspec files |
| Current dependencies snapshot | `flutter pub deps --json` per sub-project |
| Outdated report | `flutter pub outdated` per sub-project |
| Android config (per app) | Read `build.gradle[.kts]`, `settings.gradle[.kts]`, `gradle-wrapper.properties`, `gradle.properties` |
| iOS config (per app) | Read `Podfile`, `project.pbxproj` |
| Web config (per app) | Read `web/index.html` |
| macOS config (per app) | Read `macos/Podfile`, `macos/Runner.xcodeproj/project.pbxproj` |
| Windows config (per app) | Read `windows/CMakeLists.txt` |
| Analyzer baseline (per sub-project) | `flutter analyze` on the unchanged project, see below |

### Analyzer baseline

Run `flutter analyze` in every sub-project **before anything is changed**, on the current SDK, and count the issues by severity (`error`, `warning`, `info`) and by rule (the last field of each line, for example `deprecated_member_use`). Record the counts under **Analyzer Baseline** in the context file. Keep counts only, not the full output.

- **Errors found** → **STOP**. The project must compile before the upgrade, otherwise errors the upgrade causes cannot be told apart from old ones. Show the errors per sub-project and ask the user to fix them first, or to explicitly confirm they want to continue (then record "baseline has errors" in the context file).
- **Analysis cannot run** (for example dependencies do not resolve on the current SDK) → record `unavailable` for that sub-project, say so in the plan summary, and treat the baseline as unknown: Phase 3 then cannot tell new issues from old ones, so it asks the user how to proceed instead of guessing.
- **Warnings and infos are not a reason to stop.** They are the baseline: Phase 3 must not add to them.
- If the user continued on a dirty git tree (Step 0), note in the context file that the baseline includes their uncommitted changes.

---

# Step 4 — Impact Analysis

1. Use WebFetch to research Flutter release notes and migration guides between current and target versions (https://docs.flutter.dev/release/breaking-changes and https://docs.flutter.dev/release/release-notes).
2. Identify:
   - Breaking changes in Flutter/Dart SDK
   - New Dart language features available
   - Removed or deprecated APIs
   - Performance improvements
3. Flag **stale packages** (latest release > 2 years old) with suggested alternatives.
4. For every Android app, work out the **proposed** `compileSdk`, `targetSdk` and `minSdk` (the Android SDK levels are never changed without approval):
   - **Proposed = current** unless the target Flutter version or an upgraded dependency *requires* a different value (for example, the target Flutter's Android template needs a higher `compileSdk`, or a dependency declares a higher `minSdk`). Record the reason.
   - Do **not** propose optional bumps (such as "latest stable `targetSdk`") on your own.
   - A `targetSdk` change that follows from a required `compileSdk` change is still shown separately, so the user can accept or reject it.
5. Assess risk level: Low / Medium / High with rationale.

---

# Step 5 — Create Context File

Create `.flutter-upgrade-context.md` in the **project root** with the following structure:

```markdown
# Flutter Upgrade Context
<!-- Auto-generated by the flutter-upgrade skill orchestrator. -->
<!-- Read by every upgrade phase. Updated by each phase upon completion. -->

## Version Info
| Item | Current | Target |
|------|---------|--------|
| Flutter | x.x.x | y.y.y |
| Dart SDK | x.x.x | y.y.y |

## Environment
- **SDK version manager**: FVM / puro / asdf / mise / none
- **Melos**: yes / no
- **Melos commands**: [list of relevant melos run commands, e.g., getAll, buildAll, testAll]
- **Execution mode**: parallel / sequential

## Git
- **Starting branch**: [branch]
- **Rollback point (HEAD)**: [short sha]
- **Upgrade branch**: [branch name, or "none — working on starting branch"]

## Upgrade Options (chosen at approval gate)
- **Upgrade scope**: required / compatible / latest-major
- **Sort dependencies alphabetically**: yes / no
- **Version constraint style**: keep existing (see Project Conventions)
- **Clean existing lints and hints**: yes / no (default no)
- **Require a clean analyzer before starting**: yes / no (default no)

### Approved Android SDK levels (chosen at approval gate)
<!-- One row per Android app. Phase agents set ONLY these values and never change an SDK level that is not listed here. -->
| App | compileSdk | targetSdk | minSdk |
|-----|------------|-----------|--------|
| [app_path] | [approved value] | [approved value] | [approved value] |

## Project Structure
- **Type**: monorepo / single-with-packages / simple

### Sub-Projects (in upgrade order)
| # | Name | Path | Type | Depends On | Version Style |
|---|------|------|------|------------|---------------|
| 1 | utility_pkg | packages/utils/ | package | — | caret |
| 2 | core | core/ | package | utility_pkg | caret |
| 3 | app_a | app_a/ | app | core, utility_pkg | exact |

### Platform Map
| Platform | App Paths |
|----------|-----------|
| Android | [paths or empty] |
| iOS | [paths or empty] |
| Web | [paths or empty] |
| macOS | [paths or empty] |
| Windows | [paths or empty] |

## Project Conventions
- **Shared / common code (fix first)**: [list of local packages, directories and barrel files found in Step 2.4]

## Dependency Baseline
### [package_name] (path/to/pubspec.yaml)
| Dependency | Current Constraint | Resolved | Latest | Category |
|-----------|--------------------|----------|--------|----------|
| dio | ^5.3.2 | 5.3.2 | 5.8.0 | dependencies |
| build_runner | ^2.4.6 | 2.4.6 | 2.5.4 | dev_dependencies |
<!-- Repeat for each pubspec.yaml -->

## Analyzer Baseline
<!-- `flutter analyze` on the unchanged project. Counts only. Phase 3 compares against this. -->
| Sub-project | Errors | Warnings | Infos | Notes |
|-------------|--------|----------|-------|-------|
| [path] | 0 | N | N | [or "unavailable: reason" / "baseline has errors, user confirmed"] |

### Baseline per rule
<!-- One line per sub-project: rule: count, rule: count. Only warnings and infos. -->
- [path]: deprecated_member_use: N, prefer_const_constructors: N

## Native Config Baseline
### Android — [app_path]
- AGP: x.x.x
- Kotlin: x.x.x
- Gradle: x.x.x
- compileSdk: XX
- targetSdk: XX
- minSdk: XX
- Build system: Groovy / Kotlin DSL

### iOS — [app_path]
- Deployment target: XX.X
- Swift version: X.X
- Podfile platform: XX.X

### Web — [app_path]
- Bootstrap method: [current method]

### macOS — [app_path]
- Deployment target: XX.X
- Swift version: X.X

### Windows — [app_path]
- CMake minimum: X.XX

## Stale Packages
| Package | Last Release | Suggested Alternative |
|---------|-------------|----------------------|
<!-- Only if any found -->

## Risk Assessment
- **Level**: Low / Medium / High
- **Rationale**: ...

## Phase Completion
- [x] Discovery & Plan (Orchestrator)
- [ ] Dependencies
- [ ] Android
- [ ] iOS
- [ ] Web
- [ ] macOS
- [ ] Windows
- [ ] Fixes & Verification

## Unresolved Items
<!-- Anything a phase could not resolve, with the reason -->

## Change Log
<!-- Each phase appends results here -->
```

> **IMPORTANT**: Only include sections for platforms that are actually detected. Do NOT include empty platform sections in the Native Config Baseline.

### 5.1 — Keep the context file out of git

Right after creating the context file, make sure it is ignored by git (skip if Step 0 found no git repository):

1. Run `git check-ignore -q .flutter-upgrade-context.md` using Bash.
2. If it is **not** ignored, add it to the repository's **local exclude file**, never to `.gitignore` (a tracked file must not change before the user approves the plan):
   - Get the path with `git rev-parse --git-path info/exclude` (this also works when `.git` is a file, as in worktrees and submodules). Create the file and its folder if they do not exist.
   - Append:
     ```
     # flutter-upgrade skill working file
     .flutter-upgrade-context.md
     ```
3. Tell the user in the plan summary that the context file is excluded locally through `.git/info/exclude`. It never shows in `git status` or in the diff, and teammates are not affected.

---

# Step 6 — Present Upgrade Plan Summary

Present the following to the user for approval:

### Version Transition
| Item | Current | Target |
|------|---------|--------|
| Flutter | x.x.x | y.y.y |
| Dart SDK | x.x.x | y.y.y |

### Environment
- SDK switch: [e.g. `fvm use 3.35.0` / **global `flutter upgrade` — affects every project on this machine**]
- Execution mode: parallel (sub-agents) / sequential (same session)
- Git: starting branch `[branch]` at `[sha]`; `.flutter-upgrade-context.md` excluded locally via `.git/info/exclude` [if it was added]

### Project Structure
- Type: [monorepo / single-with-packages / simple]
- Sub-projects: [count] ([count] apps, [count] packages)
- Melos: yes / no
- Version constraint style detected: [caret / exact / range / mixed] — will be kept as is

### Sub-Projects (in upgrade order)
| # | Name | Path | Type | Platforms |
|---|------|------|------|-----------|
| (from discovery) |

### Dependency Upgrade Scope — choose one
| Option | What it does | Risk |
|--------|--------------|------|
| **1. Compatible (recommended)** | Raise every dependency to the latest version **within its current major**, and take a **new major only where the target SDK or another upgraded package requires it**. | Medium |
| 2. Required only | Change only the dependencies that do not resolve or do not compile on the target SDK. Everything else stays as is. | Low |
| 3. Latest major | Raise every dependency to its latest version compatible with the target SDK, including all major version jumps. | High |

For the chosen scope, show: packages to change [count], major version jumps [count], stale packages flagged [count].

### Android SDK Levels — approve per app
_(only if Android apps were detected)_

| App | Setting | Current | Proposed | Why |
|-----|---------|---------|----------|-----|
| [app_path] | `compileSdk` | XX | XX | [required by target Flutter / unchanged] |
| [app_path] | `targetSdk` | XX | XX | [required by compileSdk / dependency / unchanged] |
| [app_path] | `minSdk` | XX | XX | [required by Flutter / dependency / unchanged] |

Where Proposed equals Current, nothing is changed. The user can accept, keep the current value, or give a different value for any row.

### Analyzer Baseline
| Sub-project | Errors | Warnings | Infos |
|-------------|--------|----------|-------|
| (from Step 3) | 0 | N | N |

Required after the upgrade: **zero errors, and no new warnings or deprecations** compared with this baseline.

### Other Options
- **Clean existing lints and hints** (the warnings and infos above)? (default: no — they stay as they are, which keeps the diff to what the upgrade needs. If yes, `dart fix --apply` runs and Phase 3 also fixes them.)
- **Require a clean analyzer before starting**? (default: no. If yes and the baseline has any warning or info, stop here and ask the user to clean them first.)
- **Create upgrade branch** `flutter-upgrade/<target-version>` before making changes? (recommended: yes)
- **Sort dependencies alphabetically** in every `pubspec.yaml`? (default: no — keeps the diff small)

### Platform Upgrades Needed
- Android: [X apps] — AGP, Kotlin, Gradle, SDK levels (as approved above)
- iOS: [X apps] — deployment target, Swift, pods
- Web: [X apps] — engine bootstrap, manifest
- macOS: [X apps] — deployment target, pods
- Windows: [X apps] — CMake, runner
- _(only list detected platforms)_

### Risk Assessment
[Low / Medium / High] — [rationale]

### Upgrade Pipeline (Automatic)
```
Orchestrator (this step) ✅
  → Phase 1: Dependency Upgrade (all pubspec.yaml files)
  → Phase 2: Platform Upgrades (detected platforms only)
      ├─ Android (if detected)
      ├─ iOS (if detected)
      ├─ Web (if detected)
      ├─ macOS (if detected)
      └─ Windows (if detected)
      (parallel in parallel mode, one after another in sequential mode)
  → Phase 3: Fixes & Verify (analyze, code gen, builds, tests, report)
```

### Out of Scope
- Business logic changes
- UI design changes
- Test assertion changes (beyond deprecated API)
- File/folder restructuring
- Commits, pushes, or any other change to git history

---

> **APPROVAL GATE**: Present the plan above and **STOP**. Ask the user:
> "Ready to start the upgrade? Reply **yes** to use the defaults (scope: Compatible, create upgrade branch, keep dependency order, Android SDK levels as proposed above), or tell me which options to change."
>
> **Wait for user approval before proceeding to Step 7.**

After approval:
1. Write the chosen options into the **Upgrade Options** and **Git** sections of `.flutter-upgrade-context.md`, including the approved values in **Approved Android SDK levels**.
2. If the user chose an upgrade branch, run `git switch -c flutter-upgrade/<target-version>` using Bash.
3. Switch the SDK as approved (version manager command, or the global switch the user agreed to), then run `flutter --version` to confirm the target version is active.

---

# Step 7 — Execute Upgrade Pipeline (Automatic, After User Approval)

After the user approves, drive the entire pipeline. Do not ask for confirmation between phases.

Every phase is described by an instruction file in `<SKILL_DIR>/phases/`. In **parallel mode** you hand that file to a sub-agent; in **sequential mode** you read it and follow it yourself.

---

## Phase 1 — Dependency Upgrade

**Parallel mode** — call the **Agent tool** with:
- `subagent_type` = `"general-purpose"` (or your agent's generic sub-agent type)
- `prompt` = the text below (replace `<SKILL_DIR>` with the real absolute path):

```
Read '<SKILL_DIR>/phases/dependencies.md' and follow it exactly as your instructions. Then read `.flutter-upgrade-context.md` from the project root. Proceed with upgrading SDK constraints and dependencies across every pubspec.yaml in the project, using the upgrade scope, version constraint style and ordering recorded in the context file.
```

**Sequential mode** — read `<SKILL_DIR>/phases/dependencies.md` and follow it exactly.

**Phase 1 must finish before Phase 2 starts.**

If the phase ends with errors or unresolved conflicts:
1. Read `.flutter-upgrade-context.md` to understand what failed.
2. Investigate the conflict using Bash (`flutter pub deps`).
3. Re-run the phase (re-invoke the sub-agent, or continue yourself) with the extra context.

Confirm Phase 1 is complete by reading `.flutter-upgrade-context.md` and verifying `Dependencies` is checked off in Phase Completion.

---

## Phase 2 — Platform Upgrades

Read `.flutter-upgrade-context.md` and check the **Platform Map** to determine which platforms have app paths listed. Only run phases for detected platforms.

| Platform | Instruction file | Task |
|----------|------------------|------|
| Android | `<SKILL_DIR>/phases/android.md` | upgrade all Android native configurations |
| iOS | `<SKILL_DIR>/phases/ios.md` | upgrade all iOS native configurations |
| Web | `<SKILL_DIR>/phases/web.md` | upgrade all Web configurations |
| macOS | `<SKILL_DIR>/phases/macos.md` | upgrade all macOS native configurations |
| Windows | `<SKILL_DIR>/phases/windows.md` | upgrade all Windows native configurations |

**Parallel mode** — launch ALL detected platform sub-agents **simultaneously, by calling the Agent tool multiple times in a SINGLE response**. Do NOT call them one-by-one in separate responses. For each detected platform:
- `subagent_type` = `"general-purpose"`
- `prompt` = `"PARALLEL MODE: other platform agents are editing this project at the same time. Do NOT write to .flutter-upgrade-context.md and do NOT run flutter pub get; only read the context file and return your JSON summary. Read '<instruction file>' and follow it exactly as your instructions. Then read '.flutter-upgrade-context.md' from the project root and <task> for every app sub-project listed in the context file."`

Platform agents never write the context file or run `flutter pub get` in parallel mode, so there are no concurrent writes. Wait for ALL platform agents to complete, then, as the orchestrator and the only writer:
1. Write each agent's JSON summary into `.flutter-upgrade-context.md` (append each platform's results under `## Change Log`, in the format given in its instruction file's *Update Context File* section) and mark each platform complete in the Phase Completion checklist. A platform whose agent failed or returned no valid JSON is not marked complete.
2. Run `flutter pub get` (or `melos run getAll`) **once**, using Bash. It must succeed; if it fails, fix it before Phase 3.

**Sequential mode** — for each detected platform, in the order of the table: read its instruction file, follow it exactly, and confirm the platform is marked complete in the context file before starting the next one.

---

## Phase 3 — Fixes & Verify

Starts only after ALL Phase 2 platforms are complete.

**Parallel mode** — call the **Agent tool** with:
- `subagent_type` = `"general-purpose"`
- `prompt` = the text below (replace `<SKILL_DIR>` with the real absolute path):

```
Read '<SKILL_DIR>/phases/fixes-verify.md' and follow it exactly as your instructions. Then read `.flutter-upgrade-context.md` from the project root. Proceed with: dart fix auto-apply only if the user opted into cleaning existing lints, flutter analyze loop until zero errors and no new warnings or deprecations against the Analyzer Baseline (existing warnings and infos only if the user opted in; stop after 3 rounds without progress and log what is left under Unresolved Items), code generation (build_runner, intl, flutter_gen), build verification for all detected platforms, test execution, and produce the final upgrade report.
```

**Sequential mode** — read `<SKILL_DIR>/phases/fixes-verify.md` and follow it exactly.

This phase produces the final upgrade report.

---

# Step 8 — Final Summary

After Phase 3 completes:

1. Run `git status --short` and `git diff --stat` using Bash (skip if no git repository) so the user can see every file the upgrade touched.
2. Present this brief summary:

```
✅ Flutter Version Upgrade Complete

📦 Version: [old Flutter] → [new Flutter]
🧭 Scope: [Compatible / Required only / Latest major]
🌿 Branch: [upgrade branch or starting branch] (rollback point: [sha])
📁 Context file: .flutter-upgrade-context.md (full change log inside, git-ignored)
📊 Platforms upgraded: [list]
🔍 flutter analyze: [errors] errors, [warnings] warnings, [infos] infos (baseline: [errors] / [warnings] / [infos])
⚠️ Unresolved items: [count, or "none"]

Full report is in the Fixes & Verify output above.

Next steps:
- Review the diff, run the app on each target platform, then commit when ready.
- To undo everything: git switch [starting branch] (and delete the upgrade branch), or git restore . on the starting branch.
- To clean up: rm .flutter-upgrade-context.md
```

3. **Do not commit.** Offer to prepare a commit message if the user wants one.

---

# Tool Reference

| Tool (Claude Code name) | When to use |
|------|-------------|
| Bash | Terminal commands (`git status`, `flutter --version`, `find`, `flutter pub deps`, `fvm list`) |
| Read | Read any project file or context file |
| Write | Create `.flutter-upgrade-context.md` (Step 5) |
| Edit | Update `.flutter-upgrade-context.md` |
| WebFetch | Research Flutter release notes and migration guides |
| Agent | Launch phase sub-agents (parallel mode only) |

---

# Phase Registry

| Phase | Instruction file | Runs when |
|-------|------------------|-----------|
| 1 | `phases/dependencies.md` | Always (first) |
| 2 | `phases/android.md` | Android in Platform Map |
| 2 | `phases/ios.md` | iOS in Platform Map |
| 2 | `phases/web.md` | Web in Platform Map |
| 2 | `phases/macos.md` | macOS in Platform Map |
| 2 | `phases/windows.md` | Windows in Platform Map |
| 3 | `phases/fixes-verify.md` | Always (last) |
