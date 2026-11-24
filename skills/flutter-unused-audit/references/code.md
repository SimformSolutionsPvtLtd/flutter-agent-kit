# Unused code: classes, enums, mixins, typedefs, functions, methods, constants

Finds declarations whose name nothing else uses. Run from the **workspace root**, after `files.md`. One awk pass reads every Dart file once, so it scales to large projects (seconds, not one search per symbol).

## How it decides

- **Occurrence table**: every identifier in every Dart file (production, `test/`, generated), counted two ways: `R` = all lines, `C` = lines that are not whole-line comments. Test-file counts are kept as `T`.
- **Declarations**: only from non-generated files under `lib/` or `bin/`. Recognised forms: `class` (with `abstract/sealed/base/final/interface/mixin` modifiers), `enum`, `mixin`, `typedef`, top-level functions, methods (2-space indent inside a class, mixin, enum or extension), and string / number / `DateTime` / `Duration` `const`/`final` values. It assumes `dart format` style (top-level declarations at column 0, members at 2 spaces).
- **Unused** when `C(name) - declarations(name) == 0`.
- **Skipped**: methods marked `@override`, anything with `@pragma('vm:entry-point')`, `main`, and the names `build initState dispose didChangeDependencies didUpdateWidget deactivate reassemble copyWith toString fromJson toJson props noSuchMethod`.
- **Dedup with files**: pass `SKIP=<file>` listing every path `files.md` already reported (one per line); declarations in those files are not repeated.
- **Extensions** are not reported as such (their members are called implicitly). Their *methods* are checked by name like any other method (`UnusedExt.whisper`), and an extension in an unreachable file is covered by the file item.
- Fields, getters and constructors are out of scope.

## Procedure

```bash
UA=$(mktemp -d)
# rgw = ripgrep over the workspace, paths printed relative to it
rgw() { rg --no-ignore "$@" . | sed 's#^\./##'; }
EX="-g !**/build/** -g !**/.dart_tool/** -g !**/.git/** -g !**/ios/Pods/**"
rgw --files -g '*.dart' $EX | grep '\.dart$' | sort > $UA/files.txt
rgw -N --no-heading -g 'pubspec.yaml' $EX '^name:\s*(\S+)' -r '$1' | awk -F: '{d=$1; sub(/\/?pubspec.yaml$/,"",d); if(d=="")d="."; print d}' | sort > $UA/dirs.txt
rgw -l -g 'pubspec.yaml' $EX '^publish_to:\s*[\x27"]?none' | awk '{d=$0; sub(/\/?pubspec.yaml$/,"",d); if(d=="")d="."; print d}' > $UA/private.txt
# an app (has android/ ios/ web/ macos/ linux/ windows/ and is not a plugin) is never "publishable API", even without publish_to: none
cat $UA/dirs.txt | while read -r d; do grep -q '^  plugin:' "$d/pubspec.yaml" && continue; for p in android ios web macos linux windows; do [ -d "$d/$p" ] && { echo "$d" >> $UA/private.txt; break; }; done; done
SKIP=${SKIP:-/dev/null}   # optional: file listing paths already reported by files.md, one per line
awk -v UA=$UA -v SKIP=$SKIP '
function owner(f,  o,best,bl){best=".";bl=-1;for(o in dirs){if(o=="."){if(bl<0){best=".";bl=0}}else if(index(f,o"/")==1&&length(o)>bl){best=o;bl=length(o)}}return best}
function isSkipWord(w){return (w ~ /^(return|await|throw|else|yield|new|assert|case|final|const|var|late|if|for|while|switch|get|set|operator|static|class|enum|mixin|typedef|import|export|part|library|extension|abstract|sealed|base|interface|factory|super|this|in|is|as|do|try|catch|on|with|extends|implements)$/)}
BEGIN{while((getline l < (UA"/dirs.txt"))>0)dirs[l]=1; while((getline l < (UA"/private.txt"))>0)priv[l]=1; while((getline l < SKIP)>0)skip[l]=1
  while((getline f < (UA"/files.txt"))>0){
    gen=(f ~ /\.(g|freezed|gr|mocks|config|gen)\.dart$/ || f ~ /(^|\/)app_localizations[^\/]*\.dart$/ || f ~ /(^|\/)(gen|generated)\//)
    ow=owner(f); rel=(ow=="."?f:substr(f,length(ow)+2)); inlib=(rel ~ /^(lib|bin)\//); istest=!inlib
    pub=(inlib && rel ~ /^lib\// && !(ow in priv) && rel !~ /^lib\/src\//)
    inClass=0; cls=""; prevOverride=0
    while((getline L < f)>0){
      raw=L; trimmed=L; sub(/^[ \t]+/,"",trimmed)
      iscomment=(trimmed ~ /^(\/\/|\/\*|\*)/)
      # identifier counts
      t=L; while(match(t,/[A-Za-z_][A-Za-z0-9_]*/)){w=substr(t,RSTART,RLENGTH);R[w]++;if(!iscomment){C[w]++;if(istest)T[w]++};t=substr(t,RSTART+RLENGTH)}
      if(gen||!inlib||iscomment||trimmed=="")continue
      if(trimmed ~ /^@override/ || trimmed ~ /vm:entry-point/){prevOverride=1; if(trimmed ~ /^@[A-Za-z]+(\(.*\))?[ \t]*$/)continue}
      kind="";name=""
      if(L ~ /^((abstract|sealed|base|final|interface|mixin)[ \t]+)*class[ \t]+[A-Za-z_]/){match(L,/class[ \t]+[A-Za-z_][A-Za-z0-9_]*/);name=substr(L,RSTART,RLENGTH);sub(/class[ \t]+/,"",name);kind="class";cls=name;inClass=1}
      else if(L ~ /^enum[ \t]+[A-Za-z_]/){match(L,/enum[ \t]+[A-Za-z_][A-Za-z0-9_]*/);name=substr(L,RSTART,RLENGTH);sub(/enum[ \t]+/,"",name);kind="enum";cls=name;inClass=1}
      else if(L ~ /^(base[ \t]+)?mixin[ \t]+[A-Za-z_]/){match(L,/mixin[ \t]+[A-Za-z_][A-Za-z0-9_]*/);name=substr(L,RSTART,RLENGTH);sub(/mixin[ \t]+/,"",name);kind="mixin";cls=name;inClass=1}
      else if(L ~ /^extension[ \t]/){inClass=1;cls="(unnamed extension)";if(match(L,/^extension[ \t]+(type[ \t]+)?[A-Za-z_][A-Za-z0-9_]*/)){x=substr(L,RSTART,RLENGTH);sub(/^extension[ \t]+(type[ \t]+)?/,"",x);if(x!="on")cls=x}}
      else if(L ~ /^typedef[ \t]+[A-Za-z_]/){match(L,/typedef[ \t]+[A-Za-z_][A-Za-z0-9_]*/);name=substr(L,RSTART,RLENGTH);sub(/typedef[ \t]+/,"",name);kind="typedef";inClass=0}
      else if(match(L,/^(const|final)[ \t]+([A-Za-z_][A-Za-z0-9_<>?,. ]*[ \t]+)?[A-Za-z_][A-Za-z0-9_]*[ \t]*=[ \t]*(r?[\x27"]|-?[0-9]|DateTime|Duration)/) || (inClass && match(L,/^  (static[ \t]+)?(const|final)[ \t]+([A-Za-z_][A-Za-z0-9_<>?,. ]*[ \t]+)?[A-Za-z_][A-Za-z0-9_]*[ \t]*=[ \t]*(r?[\x27"]|-?[0-9]|DateTime|Duration)/))){s=substr(L,RSTART,RLENGTH);sub(/[ \t]*=.*$/,"",s);n=split(s,p,/[ \t]+/);name=p[n];kind="constant";if(L ~ /^[A-Za-z]/)inClass=0}
      else if(L ~ /^[A-Za-z_][A-Za-z0-9_<>?,. \[\]]*[ \t]+[a-z_][A-Za-z0-9_]*[ \t]*(<[^>]*>)?\(/ ){split(L,p,/[ \t]+/);if(!isSkipWord(p[1])){match(L,/[a-z_][A-Za-z0-9_]*[ \t]*(<[^>]*>)?\(/);name=substr(L,RSTART,RLENGTH);sub(/[ \t]*(<[^>]*>)?\($/,"",name);kind="function";inClass=0;if(name=="main")name=""}}
      else if(inClass && L ~ /^  (static[ \t]+)?[A-Za-z_][A-Za-z0-9_<>?,. \[\]]*[ \t]+[a-z_][A-Za-z0-9_]*[ \t]*(<[^>]*>)?\(/){x=L;sub(/^  (static[ \t]+)?/,"",x);split(x,p,/[ \t]+/);if(!isSkipWord(p[1])){match(x,/[a-z_][A-Za-z0-9_]*[ \t]*(<[^>]*>)?\(/);name=substr(x,RSTART,RLENGTH);sub(/[ \t]*(<[^>]*>)?\($/,"",name);kind="method";if(name ~ /^(build|initState|dispose|didChangeDependencies|didUpdateWidget|deactivate|reassemble|copyWith|toString|fromJson|toJson|props|main|noSuchMethod)$/)name=""}}
      if(name!=""){ if(prevOverride)name=""; }
      if(name!=""&&!(f in skip)){D[name]++;dn[++nd]=name;dk[nd]=kind;df[nd]=f;dc[nd]=cls;dp[nd]=pub}
      if(trimmed !~ /^@/)prevOverride=0
    }
    close(f)
  }
}
END{for(i=1;i<=nd;i++){n=dn[i];extra=C[n]-D[n];label=(dk[i]=="method"?dc[i]"."n:n)
  cat=dk[i]; if(cat=="class")cat="class"
  if(extra<=0){ if(R[n]-D[n]>0){conf="likely";why="name-only-in-comments"} else if(dp[i]){conf="likely";why="public-api"} else {conf="certain";why="zero-refs"} }
  else if(extra==T[n]){conf="likely";why="test-only"}
  else continue
  print cat"\t"df[i]" -> "label"\t"conf"\t"why}}' /dev/null | sort
rm -rf "$UA"
```

If `files.md` reported files, write their paths (one per line) to a temp file and run with `SKIP=/path/to/that/file bash ...`; otherwise leave `SKIP` unset. The block prints `category<TAB>path -> name<TAB>confidence<TAB>reason`.

Then remove every line matching `.unused-audit-ignore` (`<category>:<path or name>`, a glob on the path, or a directory ending in `/`). An ignored path removes all items in it.

## Reasons and confidence

| Output | Meaning |
|---|---|
| `certain` `zero-refs` | No use anywhere outside its own declaration. |
| `likely` `test-only` | Every remaining use is in `test/` or `integration_test/`. |
| `likely` `public-api` | Zero uses, but it is public API of a publishable package (`lib/` outside `lib/src/`). An app is never a publishable package, even without `publish_to: none`: a sub-project with `android/`, `ios/`, `web/`, `macos/`, `linux/` or `windows/` folders is an app unless its pubspec has a `flutter: plugin:` section. Consumers outside the repo may use it. |
| `likely` `name-only-in-comments` | Zero code uses, but the name appears in a comment (maybe a stale TODO, maybe commented-out code). |

Verify step for every item before it is shown or deleted: `rg -w "<name>"` across the workspace, read the hits. Strings count as use (for example `'UnusedClass'` in a route table), which keeps the result safe but can hide real leftovers.

## Pitfalls

- Names are matched without types: a method called `run` on two classes is "used" if either is called. Safe direction: it under-reports.
- A project that does not follow `dart format` indentation can have methods missed.
- Trailing comments on a code line count as code.
- Optional extra evidence: `dart analyze` already flags unused private members and imports; treat its `unused_element` / `unused_field` / `unused_import` lines as an additional `certain` source, never as the only one.
