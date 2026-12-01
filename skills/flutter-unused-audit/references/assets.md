# Unused assets and fonts

Finds files declared under `flutter: assets:` and `flutter: fonts:` that no Dart code refers to. Run from the **workspace root**. Images, vectors, Lottie, Rive, audio, video, JSON and any other asset type are all handled the same way.

## How it decides

- **Declared files**: read from every `pubspec.yaml`. A directory entry (`assets/images/`) expands to the files directly inside it (Flutter does not recurse into sub-folders, and neither does this).
- **Usage evidence**: every string literal in every Dart file is collected once. An asset is used when a literal equals its pubspec path, equals its file name, or ends with `/<pubspec path>` or `/<file name>` (covers `packages/<pkg>/...` and path helpers).
- **Paths held in constants**: when the only occurrence of a path is the value of a named declaration (`const homeIcon = 'assets/home.png';`, also across a line break, or `String get icon => '...'`), the asset counts as used only if that constant's name is used somewhere else in non-generated code. A path literal that also appears anywhere else, or never in a declaration, counts as used directly.
- **Dynamic paths**: when no literal matches the file, but a literal that contains `$` contains the asset's directory anywhere in it (`'assets/dyn/$name.png'`, `'packages/core/assets/dyn/$n.png'`), or some literal equals the directory with or without a trailing slash (`const _base = 'assets/icons'`, `'assets/icons/' + name`), the file is `likely` `dynamic-asset-dir`, never `certain`. This applies to individually declared files as well as directory entries.
- **Fonts**: a font family is used when a literal equals the family name (or ends with `/<family>`), or one of its files is referenced like an asset.
- **Generated files are ignored as evidence**: string literals are collected only from non-generated Dart (`*.gen.dart`, `*.g.dart`, anything under `gen/` or `generated/`, ...), because a generator such as `flutter_gen` lists every asset in `assets.gen.dart` and would make all of them look used.
- **`flutter_gen` accessors**: when an `assets.gen.dart` or `fonts.gen.dart` exists, code uses `Assets.images.logo` instead of paths. The block then also treats an asset as used when its file name (extension and separators removed, compared case-insensitively) equals a member name used after a dot in non-generated code, so `my_logo.png` is used if `.myLogo` appears, and the font family `SF-Pro-Text` is used if `FontFamily.sFProText` appears (only dotted member access counts, so a word in a string or a variable with the same name cannot hide an unused asset).

## Procedure

```bash
UA=$(mktemp -d)
# rgw = ripgrep over the workspace, paths printed relative to it
rgw() { rg --no-ignore "$@" . | sed 's#^\./##'; }
EX="-g !**/build/** -g !**/.dart_tool/** -g !**/.git/** -g !**/ios/Pods/**"
# 1. declared assets and fonts from every pubspec: kind<TAB>subproject<TAB>entry<TAB>extra
for P in $(rgw --files -g 'pubspec.yaml' $EX | sort); do
  D=$(dirname "$P")
  awk -v D="$D" '
    /^flutter:/ {fl=1; sect=""; next}
    /^[^ #\t]/ {fl=0; sect=""}
    fl && /^  assets:/ {sect="assets"; next}
    fl && /^  fonts:/ {sect="fonts"; next}
    fl && /^  [A-Za-z]/ {sect=""}
    sect=="assets" && /^[ ]+-/ {v=$0; sub(/^[ ]+-[ ]*/,"",v); sub(/^path:[ ]*/,"",v); gsub(/["\x27]/,"",v); sub(/[ ]+#.*$/,"",v); if(v!="") print "asset\t" D "\t" v}
    sect=="fonts" && /family:/ {v=$0; sub(/^.*family:[ ]*/,"",v); gsub(/["\x27 ]/,"",v); fam=v}
    sect=="fonts" && /asset:/ {v=$0; sub(/^.*asset:[ ]*/,"",v); gsub(/["\x27 ]/,"",v); print "font\t" D "\t" v "\t" fam}
  ' "$P"
done > $UA/declared.txt
# 2. expand directory entries (Flutter does not recurse): kind<TAB>subproject<TAB>entry<TAB>file(workspace path)<TAB>family
while IFS=$'\t' read -r K D E F; do
  case "$E" in
    */) find "$D/$E" -maxdepth 1 -type f ! -name '.*' | sort | while read -r X; do printf 'asset\t%s\t%s\t%s\t\n' "$D" "$E" "$X"; done ;;
    *)  printf '%s\t%s\t%s\t%s/%s\t%s\n' "$K" "$D" "$E" "$D" "$E" "$F" ;;
  esac
done < $UA/declared.txt > $UA/files.txt
# 3. every string literal in non-generated Dart, once (generated files such as flutter_gen's assets.gen.dart list every asset and would make all of them look used)
GX="-g !**/*.gen.dart -g !**/*.g.dart -g !**/*.freezed.dart -g !**/*.gr.dart -g !**/*.config.dart -g !**/app_localizations*.dart -g !**/gen/** -g !**/generated/**"
rg --no-ignore -o -N --no-filename -g '*.dart' $EX $GX "'(?:[^'\\\\\n]|\\\\.)*'|\"(?:[^\"\\\\\n]|\\\\.)*\"" . | sed -E "s/^['\"]//; s/['\"]\$//" | sort | uniq -c > $UA/strings.cnt
# 3a. asset paths held in named constants (const home = 'assets/home.png'): such a literal only counts as used if the constant itself is used
rg --no-ignore -U -o -N --no-filename -g '*.dart' $EX $GX -r '$1@@$2$3' "\b([A-Za-z_][A-Za-z0-9_]*)\s*(?:=>|=)\s*(?:'([^'\n]*)'|\"([^\"\n]*)\")" . > $UA/decl.txt
rg --no-ignore -o -N --no-filename -w -g '*.dart' $EX $GX '[A-Za-z_][A-Za-z0-9_]*' . | sort | uniq -c > $UA/ids.cnt
# 3b. flutter_gen: assets are used through accessors (Assets.images.logo), so also collect the member names (`.name`) used in non-generated code, lower-cased
FG=0; rgw --files -g 'assets.gen.dart' -g 'fonts.gen.dart' $EX | grep -q . && FG=1
rg --no-ignore -o -N --no-filename -g '*.dart' $EX $GX -r '$1' '\.([A-Za-z_][A-Za-z0-9_]*)' . | tr 'A-Z' 'a-z' | sort -u > $UA/idents.txt
# 4. verdicts
awk -F'\t' -v UA=$UA -v FG=$FG '
BEGIN{while((getline s < (UA"/idents.txt"))>0)ID[s]=1
  while((getline s < (UA"/strings.cnt"))>0){sub(/^ +/,"",s);i=index(s," ");c=substr(s,1,i-1)+0;s=substr(s,i+1);S[++n]=s;SC[s]=c;ex[s]=1; if(s ~ /\$/)dyn[++nd]=s}
  while((getline s < (UA"/decl.txt"))>0){i=index(s,"@@");nm=substr(s,1,i-1);lt=substr(s,i+2);DC[lt]++;ND[nm]++;DN[lt]=DN[lt]"\n"nm}
  while((getline s < (UA"/ids.cnt"))>0){sub(/^ +/,"",s);i=index(s," ");IC[substr(s,i+1)]=substr(s,1,i-1)+0}}
function lituse(L,  k,a,i){ if(!(L in DC))return 1; if(SC[L]>DC[L])return 1; k=split(DN[L],a,"\n"); for(i=2;i<=k;i++)if(IC[a[i]]-ND[a[i]]>0)return 1; return 0}
function endsWith(s,t){return length(s)>=length(t)&&substr(s,length(s)-length(t)+1)==t}
function used(rel,base,  i,s,acc){ if((rel in ex)&&lituse(rel))return 1; if((base in ex)&&lituse(base))return 1
  if(FG){acc=tolower(base);sub(/\.[^.]*$/,"",acc);gsub(/[^a-z0-9]/,"",acc);if(acc in ID)return 1}
  for(i=1;i<=n;i++){s=S[i]; if((endsWith(s,"/"base)||endsWith(s,"/"rel))&&lituse(s))return 1} return 0}
function dynamic(rel,  dp,i){ dp=rel; sub(/\/[^\/]*$/,"",dp); if((dp in ex)||((dp"/") in ex))return 1; for(i=1;i<=nd;i++)if(index(dyn[i],dp)>0)return 1; return 0}
{ kind=$1; D=$2; E=$3; F=$4; fam=$5; G=F; sub(/^\.\//,"",F)   # F: workspace-relative path without a leading ./
  if(kind=="asset"){ rel=G; if(D==".")sub(/^\.\//,"",rel); else sub("^"D"/","",rel); base=F; sub(/.*\//,"",base)
    if(used(rel,base))next
    if(dynamic(rel)) print "asset\t"F"\tlikely\tdynamic-asset-dir"; else print "asset\t"F"\tcertain\tzero-refs" }
  else { rel=E; base=E; sub(/.*\//,"",base)
    famused=0; for(i=1;i<=n;i++)if((S[i]==fam||endsWith(S[i],"/"fam))&&lituse(S[i])){famused=1;break}
    if(!famused&&FG){acc=tolower(fam);gsub(/[^a-z0-9]/,"",acc);if(acc in ID)famused=1}
    if(!famused&&!used(rel,base)) print "font\t"fam" ("F")\tcertain\tzero-refs" }
}' $UA/files.txt | sort
rm -rf "$UA"
```

The block prints `asset|font<TAB>path<TAB>confidence<TAB>reason`. Then remove every line matching `.unused-audit-ignore` (`asset:<path>`, a glob, or a directory ending in `/`).

## Reasons and confidence

| Output | Meaning |
|---|---|
| `certain` `zero-refs` | No Dart string refers to it by path or file name. |
| `likely` `dynamic-asset-dir` | Its directory is used with a runtime-built path. Looks unused but may be loaded dynamically. |

## Verify before listing or deleting

For each `certain` item, search everything except the asset declaration itself (Dart files included, plus hidden folders), because assets are also referenced from native code, launcher-icon / splash config, JSON and code the string scan could not parse:

```bash
rg -F --hidden --no-ignore "<file name>" -g '!.git' -g '!.idea/shelf/**' --glob '!pubspec.yaml' --glob '!pubspec.lock' --glob '!**/build/**' .
```

Any hit demotes the item to `likely` and the hit is shown as the reason. For `dynamic-asset-dir` items, read the Dart line that builds the path and report which names it can produce when that is obvious (for example a fixed set of enum values).

## Pitfalls

- Paths in `pubspec.yaml` written as maps (`- path: x` with `flavors:`) are supported only for the `path:` value.
- Flutter's asset variants (`2.0x/`, `3.0x/` folders) are declared by the base path; a variant file that is not a declared entry is not listed. When the base file is deleted (`SKILL.md` Step 6.4), its variants are found and deleted with it as companions.
