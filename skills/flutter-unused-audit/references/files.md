# Unused Dart files

Finds `lib/` Dart files that nothing reachable imports. Run from the **workspace root** (the folder that contains every sub-project). Takes well under a second on a small project and a bounded number of `rg` runs on a large one — never one search per file.

## How it decides

- **Graph**: every `import`, `export`, `part` and conditional-import (`if (...) 'x.dart'`) URI in every Dart file (generated and `test/` included) becomes an edge. `part of` is deliberately **not** an edge: generated files are roots, so a `part of 'x.dart'` edge would keep every unused `@freezed`/`@JsonSerializable` model alive. The host's `part 'x.g.dart'` line already links the pair. `package:<name>/x` resolves through the `name:` in each `pubspec.yaml`; relative URIs resolve against the importing file (inside `lib/`, extra `../` segments are clamped at the package's `lib/` folder, exactly as Dart does, so `lib/a/b/c.dart` importing `../../../x.dart` means `lib/x.dart`); `dart:` and external packages are ignored.
- **Production roots**: `lib/main*.dart`, any non-generated `lib/` file that declares a top-level `main(` (flavor targets such as `lib/flavors/main_dev.dart`, tool entry points), everything under `bin/`, **every generated file** (`*.g.dart`, `*.freezed.dart`, `*.gr.dart`, `*.mocks.dart`, `*.config.dart`, `*.gen.dart`, `app_localizations*.dart`, and anything under a `gen/` or `generated/` folder), and, for a publishable package (no `publish_to: none`, and not an app: a sub-project with `android/`, `ios/`, `web/`, `macos/`, `linux/` or `windows/` folders is an app unless it is a plugin), the barrel and every `lib/` file outside `lib/src/`.
- **Test roots**: anything that is not under `lib/` or `bin/` (`test/`, `integration_test/`, `tool/`, `example/`). Test files are never reported.
- **Ignored files are roots**: a file matched by `.unused-audit-ignore` (a `file:` entry, an uncategorized path or glob, or a directory ending in `/`) counts as a production root, so everything it imports stays reachable. Without this, ignoring `a.dart` would leave `b.dart` (imported only by `a.dart`) reported as `certain` and deletable.
- A dead chain (`a` imports `b`, nobody imports `a`) is found in one pass because reachability is computed with a breadth-first walk from the roots.
- Generated files are never reported, but their imports keep files alive.

## Procedure

Run the block below as one shell command from the workspace root. It prints `file<TAB>path<TAB>confidence<TAB>reason` lines. It needs `rg` (ripgrep): if it is missing, stop and ask the user to install it. All searches use `--no-ignore`, so folders listed in `.gitignore` (for example a generated `lib/gen/`) are still scanned; `build/`, `.dart_tool/`, `.git/` and `ios/Pods/` are excluded explicitly.

```bash
UA=$(mktemp -d)
# rgw = ripgrep over the workspace, paths printed relative to it
rgw() { rg --no-ignore "$@" . | sed 's#^\./##'; }
EX="-g !**/build/** -g !**/.dart_tool/** -g !**/.git/** -g !**/ios/Pods/**"
# 1. every Dart file
rgw --files -g '*.dart' $EX | grep '\.dart$' | sort > $UA/files.txt
# 2. sub-projects: name<TAB>dir<TAB>publishable
rgw -N --no-heading -g 'pubspec.yaml' $EX '^name:\s*(\S+)' -r '$1' | awk -F: '{d=$1; sub(/\/?pubspec.yaml$/,"",d); if(d=="")d="."; print $2"\t"d}' | sort > $UA/pkgs.txt
rgw -l -g 'pubspec.yaml' $EX '^publish_to:\s*[\x27"]?none' | awk '{d=$0; sub(/\/?pubspec.yaml$/,"",d); if(d=="")d="."; print d}' > $UA/private.txt
# an app (has android/ ios/ web/ macos/ linux/ windows/ and is not a plugin) is never "publishable API", even without publish_to: none
cut -f2 $UA/pkgs.txt | while read -r d; do grep -q '^  plugin:' "$d/pubspec.yaml" && continue; for p in android ios web macos linux windows; do [ -d "$d/$p" ] && { echo "$d" >> $UA/private.txt; break; }; done; done
# 3. directives: file:uri (import, export, part, conditional imports; `part of` excluded on purpose)
{ rgw -N --no-heading --with-filename -o -g '*.dart' $EX "^\s*(?:import|export|part)\s+['\"]([^'\"]+)['\"]" -r '$1'
  rgw -N --no-heading --with-filename -o -g '*.dart' $EX "\bif\s*\([^)]*\)\s*['\"]([^'\"]+)['\"]" -r '$1'; } > $UA/directives.txt
# 3b. files that declare a top-level main(): entry points (flavor targets, tools) are always production roots
rgw -l -g '*.dart' $EX '^(?:[A-Za-z_<>?]+\s+)?main\s*\(' > $UA/mains.txt
# 4. resolve to edges "src<TAB>dst"
awk -F'\t' -v UA=$UA '
function norm(p,  n,a,i,o,k){n=split(p,a,"/");k=0;for(i=1;i<=n;i++){if(a[i]==""||a[i]==".")continue;if(a[i]==".."){if(k>0)k--;continue}o[++k]=a[i]}p="";for(i=1;i<=k;i++)p=p ((i>1)?"/":"") o[i];return p}
function libroot(f,  o,pre,best,bl){best="";bl=-1;for(o in dset){pre=(o=="."?"lib":o"/lib");if(index(f,pre"/")==1&&length(pre)>bl){best=pre;bl=length(pre)}}return best}
BEGIN{while((getline l < (UA"/pkgs.txt"))>0){split(l,x,"\t");dir[x[1]]=x[2];dset[x[2]]=1}
      while((getline l < (UA"/files.txt"))>0)have[l]=1}
{i=index($0,":");f=substr($0,1,i-1);u=substr($0,i+1);
 if(u ~ /^dart:/)next
 if(u ~ /^package:/){s=substr(u,9);j=index(s,"/");n=substr(s,1,j-1);r=substr(s,j+1);if(!(n in dir))next;t=(dir[n]=="."?"":dir[n]"/")"lib/"r}
 else{lr=libroot(f);b=f;sub(/[^\/]*$/,"",b);if(lr!=""){b=substr(b,length(lr)+2);t=lr"/"norm(b u)}else t=norm(b u)}  # inside lib/, Dart clamps excess ../ at the package lib root
 t=norm(t); if(t in have)print f"\t"t}' $UA/directives.txt | sort -u > $UA/edges.txt
# 4b. files covered by .unused-audit-ignore ("keep it") are kept alive as production roots, so files that only they import are not reported either
: > $UA/ign.txt
if [ -f .unused-audit-ignore ]; then
  sed -E 's/[[:space:]]*#.*$//; s/^[[:space:]]+//; s/[[:space:]]+$//' .unused-audit-ignore | grep -v '^$' | grep -Ev '^(class|enum|mixin|typedef|function|method|constant|asset|font|package|l10n):' | sed -E 's/^file://' > $UA/ignpat.txt
  while IFS= read -r pat; do
    while IFS= read -r f; do
      case "$pat" in */) case "$f" in "$pat"*) echo "$f";; esac;; *) case "$f" in $pat) echo "$f";; esac;; esac
    done < $UA/files.txt
  done < $UA/ignpat.txt | sort -u > $UA/ign.txt
fi
# 5. classify each file: owner dir, kind (cand|test|other), root flags
awk -F'\t' -v UA=$UA '
BEGIN{while((getline l < (UA"/pkgs.txt"))>0){split(l,x,"\t");d[x[2]]=1}
      while((getline l < (UA"/ign.txt"))>0)IG[l]=1
      while((getline l < (UA"/mains.txt"))>0)M[l]=1
      while((getline l < (UA"/private.txt"))>0)priv[l]=1}
{f=$0;best=".";bl=-1;for(o in d){if(o=="."){if(bl<0){best=".";bl=0}}else if(index(f,o"/")==1&&length(o)>bl){best=o;bl=length(o)}}
 rel=(best=="."?f:substr(f,length(best)+2));
 gen=(f ~ /\.(g|freezed|gr|mocks|config|gen)\.dart$/ || f ~ /(^|\/)app_localizations[^\/]*\.dart$/ || f ~ /(^|\/)(gen|generated)\//)
 kind="other"; if(rel ~ /^lib\//)kind="lib"; else if(rel ~ /^bin\//)kind="bin"; else kind="test"
 root="n"
 if(gen)root="p"
 else if(kind=="bin")root="p"
 else if(kind=="lib"){m=substr(rel,5); if(f in M || m ~ /^main(_[^\/]*)?\.dart$/)root="p"; else if(!(best in priv) && m !~ /^src\//)root="p"}
 else root="t"
 if(f in IG)root="p"
 print f"\t"kind"\t"gen"\t"root}' $UA/files.txt > $UA/meta.txt
# 6. reachability from production roots, then from production+test roots
reach(){ awk -F'\t' -v UA=$UA -v R="$1" '
BEGIN{while((getline l < (UA"/edges.txt"))>0){split(l,x,"\t");adj[x[1]]=adj[x[1]]"\n"x[2]}
      while((getline l < (UA"/meta.txt"))>0){split(l,m,"\t");if(m[4]=="p"||(R=="pt"&&m[4]=="t")){q[++n]=m[1];seen[m[1]]=1}}
      for(h=1;h<=n;h++){k=split(adj[q[h]],a,"\n");for(i=2;i<=k;i++)if(!(a[i] in seen)){seen[a[i]]=1;q[++n]=a[i]}}
      for(s in seen)print s}' /dev/null | sort; }
reach p > $UA/prod.txt; reach pt > $UA/all.txt
# 7. verdicts for non-generated lib files
awk -F'\t' -v UA=$UA '
BEGIN{while((getline l < (UA"/prod.txt"))>0)P[l]=1; while((getline l < (UA"/all.txt"))>0)A[l]=1}
{ if($2=="lib"&&$3==0&&!($1 in P)){f=$1;b=f;sub(/.*\//,"",b);c[b]++;list[++n]=f}
  if($2=="lib"&&$3==0&&($1 in P)){b=$1;sub(/.*\//,"",b);reachbase[b]=1}}
END{for(i=1;i<=n;i++){f=list[i];b=f;sub(/.*\//,"",b); if(f in A)print "file\t"f"\tlikely\ttest-only"; else if(b in reachbase)print "file\t"f"\tlikely\tambiguous-basename"; else print "file\t"f"\tcertain\tunreachable"}}' $UA/meta.txt | sort
rm -rf "$UA"
```

Then:

1. Remove every line whose `path` matches `.unused-audit-ignore` (`file:<path>`, a glob, or a directory ending in `/`).
2. Delete the temp dir (`rm -rf "$UA"`).
3. Items still reported become the file list. **Symbols declared inside a reported file are not reported again** by `code.md`; the file item covers them.

## Reasons and confidence

| Output | Meaning |
|---|---|
| `certain` `unreachable` | Not reachable from production roots or test roots. |
| `likely` `test-only` | Reachable only from test roots. |
| `likely` `ambiguous-basename` | Unreachable, but another *reachable* file has the same file name (for example `a/dup.dart` and `b/dup.dart`), so a relative-path resolution mistake is possible. |

For every reported file the verify step searches `rg -F --hidden --no-ignore -g '!.git' -g '!.idea/shelf/**' "<basename>" .` and reads the hits. `--hidden` matters: flavor entry points and tool configs live in `.vscode/launch.json`, `.run/*.xml`, `.github/workflows/`, `.idea/`.

## Pitfalls

- Run from the workspace root; sub-projects are found from their `pubspec.yaml`.
- An `import` whose URI sits on a different line than the keyword (rare; `dart format` does not produce it) is missed, so a file imported only that way would be reported as unreachable. The verify step catches it: search `rg -F "<basename>"` for every reported file before it is listed as `certain` or deleted.
- `part of` lines are not parsed (neither the URI form nor the dotted `part of library.name;` form); the host's `part` line already links the two files, and counting `part of` would make generated files keep their unused models reachable.
