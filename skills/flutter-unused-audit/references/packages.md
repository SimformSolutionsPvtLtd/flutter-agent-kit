# Unused packages

Finds dependencies in `pubspec.yaml` (`dependencies` and `dev_dependencies`) that nothing uses. Run from the **workspace root**; every sub-project is judged on its own pubspec and its own files.

## How it decides

A dependency is used when any of these is true for the same sub-project:

- a Dart file contains `package:<name>/` (import, export or part);
- `<name>` appears as a word in any other YAML file (`build.yaml`, `analysis_options.yaml`, `flutter_launcher_icons.yaml`, ...) — build tools and lints are configured there;
- `<name>:` is a top-level key of its own `pubspec.yaml` (tool config such as `flutter_launcher_icons:`).

Packages that are used without being imported are **never reported** (allowlist): `flutter`, `flutter_test`, `flutter_localizations`, `flutter_web_plugins`, `integration_test`, `cupertino_icons`, `flutter_lints`, `lints`, `very_good_analysis`, `build_runner`, `json_serializable`, `freezed`, `injectable_generator`, `auto_route_generator`, `flutter_gen_runner`, `flutter_launcher_icons`, `flutter_native_splash`, `mockito`, `mocktail`, `build_verify`, `source_gen`, `dependency_validator`, and any name ending in `_generator`, `_builder`, `_runner`, `_flutter_libs` (native binaries such as `sqlite3_flutter_libs`), `_codegen`, `_dev`, `_lint` or `_lints`.

A **dev dependency** that nothing imports is reported `likely` (`dev-dependency`), never `certain`: build and test tooling is often configured outside Dart code.

A dependency that looks like a platform or compatibility pin (`*_platform_interface`, `*_android`, `*_ios`, `*_web`, `*_macos`, `*_windows`, `*_linux`, `flutter_plugin_android_lifecycle`, `analyzer`) is reported `likely` (`platform-or-tooling`): such packages are often declared only to pin a version or pull in native code. A tool configured by a `<name>.yaml` file in the project (`spider.yaml`, `flutter_launcher_icons.yaml`, ...) counts as used.

## Procedure

```bash
UA=$(mktemp -d)
# rgw = ripgrep over the workspace, paths printed relative to it
rgw() { rg --no-ignore "$@" . | sed 's#^\./##'; }
EX="-g !**/build/** -g !**/.dart_tool/** -g !**/.git/** -g !**/ios/Pods/**"
rgw --files -g 'pubspec.yaml' $EX | sed -E 's#/?pubspec.yaml$##; s#^$#.#' | sort > $UA/dirs.txt
# 1. dependencies per sub-project: dir<TAB>name<TAB>section ; and top-level pubspec keys (tool config such as flutter_launcher_icons:)
for D in $(cat $UA/dirs.txt); do P="$D/pubspec.yaml"
  awk -v D="$D" '
    /^[^ #\t]/ {sec=$0; sub(/:.*/,"",sec); if(sec!~/^(dependencies|dev_dependencies)$/)sec=""; k=$0; sub(/:.*/,"",k); print D "\tKEY\t" k; next}
    sec!="" && /^  [A-Za-z_][A-Za-z0-9_]*:/ {n=$0; sub(/^  /,"",n); sub(/:.*/,"",n); print D "\t" n "\t" sec}' "$P"
done > $UA/deps.txt
# 2. package:<name>/ imports per Dart file, and words used in other YAML (build.yaml, analysis_options.yaml, ...)
{ rgw -o -N --with-filename -g '*.dart' $EX "package:([A-Za-z0-9_]+)/" -r '$1'
  rgw -o -N --with-filename -g '*.yaml' -g '!pubspec.yaml' -g '!pubspec_overrides.yaml' $EX '[A-Za-z_][A-Za-z0-9_]*'
  # a tool configured through <name>.yaml (spider.yaml, flutter_launcher_icons.yaml, ...) is in use
  rgw --files -g '*.yaml' -g '!pubspec.yaml' $EX | awk '{n=$0; sub(/.*\//,"",n); sub(/\.yaml$/,"",n); print $0 ":" n}'; } > $UA/mentions.txt
# 3. verdicts
awk -F'\t' -v UA=$UA '
function owner(f,  o,best,bl){best=".";bl=-1;for(o in dirs){if(o=="."){if(bl<0){best=".";bl=0}}else if(index(f,o"/")==1&&length(o)>bl){best=o;bl=length(o)}}return best}
BEGIN{while((getline l < (UA"/dirs.txt"))>0)dirs[l]=1
  while((getline l < (UA"/mentions.txt"))>0){i=index(l,":");f=substr(l,1,i-1);w=substr(l,i+1);used[owner(f)"\t"w]=1}
  while((getline l < (UA"/deps.txt"))>0){split(l,x,"\t"); if(x[2]=="KEY")used[x[1]"\t"x[3]]=1; else {n++;dd[n]=x[1];dn[n]=x[2];ds[n]=x[3]}}
  plat="(_platform_interface|_android|_ios|_web|_macos|_windows|_linux)$|^(flutter_plugin_android_lifecycle|analyzer)$"
  allow="^(flutter|flutter_test|flutter_localizations|flutter_web_plugins|integration_test|cupertino_icons|flutter_lints|lints|very_good_analysis|build_runner|json_serializable|freezed|injectable_generator|auto_route_generator|flutter_gen_runner|flutter_launcher_icons|flutter_native_splash|mockito|mocktail|build_verify|source_gen|dependency_validator)$|_generator$|_builder$|_runner$|_flutter_libs$|_codegen$|_dev$|_lint$|_lints$"
  for(i=1;i<=n;i++){ if(dn[i] ~ allow)continue; if(((dd[i]"\t"dn[i]) in used))continue; if(ds[i]=="dev_dependencies")print "package\t"dd[i]" -> "dn[i]"\tlikely\tdev-dependency"; else if(dn[i] ~ plat)print "package\t"dd[i]" -> "dn[i]"\tlikely\tplatform-or-tooling"; else print "package\t"dd[i]" -> "dn[i]"\tcertain\tzero-refs"}}' /dev/null | sort
rm -rf "$UA"
```

The block prints `package<TAB>sub-project -> name<TAB>certain<TAB>zero-refs`. Then remove every line matching `.unused-audit-ignore` (`package:<name>` or `package:<sub-project> -> <name>`).

## Verify before listing or deleting

Plugins can be required without any Dart import (a platform plugin that registers itself, a package referenced only from native code). For each item run `rg -F --hidden --no-ignore "<name>" -g '!.git' -g '!.idea/shelf/**' --glob '!pubspec.lock' --glob '!pubspec.yaml' --glob '!**/build/**' .` and read the hits; also check the other sub-projects, because a path dependency may be used by name from a sibling package. Any non-trivial hit demotes it to `likely`.

## Pitfalls

- A federated plugin's `_platform_interface` or `_android` package is often needed even though never imported. They are shown as `likely` after the verify step, never deleted in bulk.
- `dependency_overrides` entries are not scanned.
- Removing a dependency requires `flutter pub get` afterwards (see deletion in `SKILL.md`).
