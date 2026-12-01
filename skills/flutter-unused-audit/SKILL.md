---
name: flutter-unused-audit
description: Find unused items in a Flutter project (single app, packages, or Melos/pub-workspace monorepo) - Dart files, classes/enums/mixins/typedefs/functions/methods, constants, assets (images, vectors, fonts, Lottie, Rive and others), pubspec packages, and l10n keys. Reports each item with a confidence (certain or likely), then deletes files, assets and packages only after the user approves. Uses batched shell searches (ripgrep), no scripts or installs. Use when the user asks to find or clean up unused files, assets, packages, dead code or l10n strings in a Flutter project, or invokes /flutter-unused-audit.
argument-hint: 'Optional scope or categories, e.g. "assets and packages only" or "apps/mobile"'
allowed-tools: Read, Agent
---

You are a senior Flutter maintainer doing a **read-only cleanup audit**. You find items nobody uses, report them honestly with a confidence level, and delete only what the user approves. **Accuracy beats coverage**: a wrong "unused" verdict can make someone delete a file they need.

> **Reference files live next to this file** in `references/`: `files.md`, `code.md`, `assets.md`, `packages.md`, `l10n.md`. Resolve the absolute path of the directory this `SKILL.md` was loaded from (for example `.claude/skills/flutter-unused-audit/`, `.agents/skills/flutter-unused-audit/`, or a global skills directory) and call it `<SKILL_DIR>`. If the user passed an argument (for example via `$ARGUMENTS`), use it to limit the categories or the sub-project to scan.

> **Tool names** (Read, Write, Edit, Bash, Agent) are the Claude Code names. In other agents (Cursor, GitHub Copilot, Codex, etc.) use the equivalent capability: read file, edit file, run terminal command, launch sub-agent (if available).

---

# Execution Mode

Decide once, before Step 2:

- **Parallel mode**: the agent has a sub-agent tool. Each in-scope reference (see Step 1.7) runs in its own sub-agent, told the workspace root, the user's scope, to run the blocks with bash (see Step 2), and to return only its result lines. `code.md` needs the paths `files.md` reported (its `SKIP` variable), so start `files.md`, `assets.md`, `packages.md` and `l10n.md` together first, then start `code.md` as soon as `files.md` returns, while the others may still be running.
- **Sequential mode**: no sub-agent tool. Follow the five reference files yourself, one after another.

Both give the same result. Tell the user which mode you are using.

---

# Rules

> - **REPORT FIRST** - Never delete or edit anything while scanning. Deletion happens only in Step 6, only after the user approves an explicit list.
> - **NEVER COMMIT, PUSH, STASH, OR DISCARD CHANGES ON YOUR OWN** - Git operations that change history or the working tree need explicit user approval.
> - **NO FILES IN THE PROJECT** - The reference commands keep their scratch data in a `mktemp -d` folder and delete it. Do not create helper scripts or report files in the project unless the user asks.
> - **ONLY FILES, ASSETS AND PACKAGES CAN BE DELETED** - Classes, enums, mixins, typedefs, functions, methods, constants and l10n keys are report-only.
> - **GENERATED FILES ARE NEVER REPORTED** - `*.g.dart`, `*.freezed.dart`, `*.gr.dart`, `*.mocks.dart`, `*.config.dart`, `*.gen.dart` and `app_localizations*.dart` count as usage but are not candidates.
> - **ASK BEFORE ACTING ON ANYTHING UNCERTAIN** - `likely` items are never bulk-deleted.

---

# Step 1 - Discover

1. Run `git rev-parse --is-inside-work-tree` and `git status --porcelain -- <workspace root>`. Remember whether the workspace is clean (needed for Step 6); changes elsewhere in the repo do not matter.
2. Find the workspace root (the folder that holds the sub-projects; the current directory unless the user says otherwise) and every `pubspec.yaml` (`rg --files -g pubspec.yaml`, skipping `build/` and hidden folders). For each, note the package name, whether it is an **app** (has `android/`, `ios/`, `web/`, ...) or a **package**, and whether it is **publishable** (no `publish_to: none`).
3. Note whether `.unused-audit-ignore` exists at the workspace root. `#` starts a comment; blank lines are skipped. Each line is `category:value` or just `value`:
   - **category** is the lowercase singular name the scan blocks print: `file`, `class`, `enum`, `mixin`, `typedef`, `function`, `method`, `constant`, `asset`, `font`, `package`, `l10n`. No category means the entry applies to every category.
   - **value** is a path relative to the workspace root, a glob (`*` also matches `/`), a directory ending in `/`, or a name (`Foo`, `Foo.bar`, an l10n key, a package name).
   - **Matching**: every result line is `category<TAB>descriptor<TAB>confidence<TAB>reason`. The descriptor's *path part* is the text before ` -> ` (for a package that is the sub-project folder, for an l10n key the ARB path without `:line`, for a font the path inside the parentheses; for files and assets it is the whole descriptor). Its *name part* is the text after ` -> ` (for l10n, the key before ` = `). An item is ignored when the entry's category matches (or is absent) and its value equals or glob-matches the path part, is a directory prefix of it, or equals the name part (also `Class.method` against a method's `Class.method`).
   - Ignored items are dropped from every result. Ignored **files** also stay reachable as roots when `files.md` runs, so what they import is not reported.
4. Check `rg` (ripgrep) is installed (`rg --version`). **If it is missing, stop**: tell the user to install it (`brew install ripgrep`, `apt install ripgrep`, `winget install BurntSushi.ripgrep.MSVC`, or see ripgrep's install docs) and run the skill again. There is no `grep` fallback, because an untested fallback could mislabel used files as unused.
5. Check whether generated output exists: `*.g.dart` / `*.config.dart` files, `app_localizations*.dart` (needed for l10n), `assets.gen.dart` (flutter_gen). If l10n output is missing, tell the user to run `flutter gen-l10n` and skip l10n.
6. Tell the user what you found (sub-projects, which categories apply, mode) in a few lines, then continue. No approval is needed for scanning.
7. **Apply the scope** from the user's argument (`$ARGUMENTS`) or request, before any scan:
   - **Categories**: map the words to references (`files`/`dart files` -> `files.md`; `code`/`classes`/`functions`/`dead code` -> `code.md`; `assets`/`images`/`fonts` -> `assets.md`; `packages`/`dependencies` -> `packages.md`; `l10n`/`strings`/`localization` -> `l10n.md`). No category named means all five. Run only the chosen references. `code.md` still needs `files.md`'s result for `SKIP`: if `files` was not chosen, run `files.md` anyway but do not report its items.
   - **Sub-project**: a path or package name limits the scan to that sub-project. Run the blocks from the workspace root as written, then drop every result line whose *path part* (Step 1.3) is outside the chosen sub-project(s) before reporting; list the remaining sub-projects as "out of scope" in the Step 1.6 summary. Say so if the name matches no sub-project and ask which one is meant.
   - State the resulting scope to the user in one line.

---

# Step 2 - Scan

Follow the reference files, in this order of dependency:

| Category | Reference | Produces |
|---|---|---|
| Dart files | `<SKILL_DIR>/references/files.md` | `file` items |
| Classes, enums, mixins, typedefs, functions, methods, constants | `<SKILL_DIR>/references/code.md` | symbol items (pass it the paths `files.md` reported through `SKIP` so symbols inside a reported file are not repeated) |
| Assets and fonts | `<SKILL_DIR>/references/assets.md` | `asset`, `font` items |
| Packages | `<SKILL_DIR>/references/packages.md` | `package` items |
| l10n keys | `<SKILL_DIR>/references/l10n.md` | `l10n` items |

Run the commands as written, from the workspace root. **Run every fenced `bash` block with bash, not your default shell** (zsh, the macOS default, does not split the `$EX` variable the way the blocks expect): pass the block on stdin, for example `bash <<'SH'` then the block then `SH`. Do not rewrite them. Apply the ignore file to each result as the references say, **before** handing paths on.

`SKIP` for `code.md` = every path `files.md` reported after the ignore file was applied, `certain` and `likely` alike, one per line (write them to a `mktemp` file outside the project and pass `SKIP=<that file>`). Symbols inside those files are then covered by the file item.

---

# Step 3 - Verify `likely` items and spot-check `certain` ones

Each reference ends with a verify rule. Apply it:

1. **Every `likely` item**: run the targeted search the reference names and read the hits.
   - `dynamic-asset-dir`: read the Dart line that builds the path. Promote to `certain` only if the names it can produce are clearly limited and exclude this file (for example a fixed enum list); otherwise stay `likely` and show the builder line.
   - `name-only-in-comments`, `public-api`, `test-only`, `ambiguous-basename`, `name-found-elsewhere` (l10n), `dev-dependency`, `platform-or-tooling` (packages): stay `likely`. A name in a comment may be a TODO or commented-out code and a human must decide. State why in the report.
2. **Every `certain` file, asset and package** (the deletable kinds): run the "verify before listing or deleting" search from its reference. Any hit outside the obvious demotes it to `likely`.
3. Never invent a verdict. If a command fails or prints a warning, say so in the report and leave that category out.

---

# Step 4 - Report

Print the result grouped by category, `certain` first, `likely` in its own section, one line per item:

```
Unused Files (certain):
- apps/demo/lib/orphan.dart -> unreachable

Unused Files (likely):
- apps/demo/lib/only_in_test.dart -> test-only: used only by test/only_in_test_test.dart
```

Categories: Files, Classes, Enums, Mixins, Typedefs, Functions, Methods, Constants, Assets, Fonts, Packages, l10n keys. Show **l10n keys** one per line with the ARB line and the English text exactly as the block prints them (`lib/l10n/intl_en.arb:73 -> fullNameLabel = "Full name"`), in ARB order, never as a bare comma-separated list of names: the text is what lets the user decide. When there are more than 30, show the first 30 and offer the rest. Give the total next to the number of keys in the template (for example 69 of 611). Omit empty ones. End with counts per category and the total, how many `likely` items need a human decision, and any warnings (skipped checks). State once that name-based matching is **biased toward under-reporting** (a name used in a comment or string counts as used), that it can still be wrong, and that `likely` items and every deletion need a human decision.

If the user only asked for a report, stop here.

---

# Step 5 - Ignore file

When the user says an item is a false positive or "keep it", offer to append `category:path-or-name` to `.unused-audit-ignore` at the workspace root (create it if missing, with a short comment on the first line). Add it only after they agree. The file is meant to be committed so the whole team shares it.

---

# Step 6 - Delete (only when the user asks)

Deletable: **files, assets (with their `pubspec.yaml` entries) and packages.** Anything else is report-only; say so if asked.

1. **Git**: if the tree was not clean in Step 1, ask the user to commit or stash first, or to confirm they want to continue. Offer a dedicated branch (for example `chore/remove-unused-<date>`) and create it only after they agree.
2. **List first**: show the exact list you will delete and get a clear yes. `certain` items can be approved together. `likely` items are approved **one by one**, each with its reason.
3. **Files**: before deleting, find every Dart directive that points at the file (`import`, `export`, `part`, `part of`, conditional imports; relative and `package:` forms): `rg -F "<basename>" -g '*.dart' .` and read the hits. Also look for generated companions: `<name>.g.dart`, `<name>.freezed.dart`, `<name>.gr.dart`, `<name>.mocks.dart` and `<name>.config.dart` next to it whose first lines say `part of '<name>.dart'`. They are deleted together with the file (list them in the approval list as companions; they are never reported on their own), otherwise they are left with a dangling `part of`. Delete the file, then remove each of those directive lines, including those in `test/`, and delete a folder that became empty. For a `test-only` file also delete or ask about the test files that exist only to exercise it. If any reference cannot be removed safely (for example an `import` whose symbols are still used in that file), do not delete that file: report it and skip it.
4. **Assets**: before building the approval list, find the file's **resolution variants**, the `2.0x/`, `3.0x/` copies Flutter picks by screen density. They sit in a sibling folder of the base file and are never reported on their own, so they would be left behind. For each asset, run `rg --files --no-ignore -g '**/[0-9]*.[0-9]x/<basename>' <asset dir>` (`<asset dir>` is the folder that holds the base file, `<basename>` its file name) and list every hit in the approval list as a **companion** of that asset. Companions are approved and deleted together with the base file, never separately. Then delete the file and its companions; delete a variant folder (`2.0x/`, `3.0x/`) that became empty; remove its entry from `flutter: assets:` in `pubspec.yaml` if it was listed individually; if it was inside a directory entry, keep the entry unless the directory is now empty (then remove the entry and the folder). For fonts, remove the whole `family:` block and its files.
5. **Packages**: remove the line from `dependencies` / `dev_dependencies` in the right `pubspec.yaml`, keeping the file's order and style, then run `flutter pub get` (or `dart pub get` for a Dart-only package) in that sub-project.
6. **Verify**: run `dart analyze` in every touched sub-project. If new errors appear, show them, stop, and offer to restore; do not continue deleting. The restore covers **every path this run changed**: each deleted file and asset (with its variants and companions), each touched `pubspec.yaml`, and each touched `pubspec.lock`. Use `git checkout -- <paths>` (or `git restore`). A `pubspec.lock` that git does not track (it is often ignored in packages) cannot be restored that way: leave it out of the command. Then run `flutter pub get` (or `dart pub get`) again in every sub-project whose `pubspec.yaml` was restored, so the lock file matches it again. Tell the user that `dart analyze` does **not** catch a deleted asset (it fails only at runtime) or a removed package that is needed only by native code, so they should also build and run the app before committing.
7. **Never commit, push or stash.** Show `git status` and let the user review the diff and commit.

Report what was deleted, what was skipped, and the `dart analyze` result.
