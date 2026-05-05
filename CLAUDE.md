# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This repository is a **content library, not a software project**. It stores league export JSON files for the [ZenGM](https://zengm.com) family of sports simulation games (Football GM, Basketball GM, Baseball GM, Hockey GM). Each file is a self-contained league snapshot that a user imports into the corresponding ZenGM game in their browser.

There is no source code, build system, package manifest, test suite, or linter. "Development" here means curating, validating, renaming, reorganizing, and adding JSON league files.

## Directory layout

Top-level folders group leagues by sport / use case:

- `NFL History/` — Year-by-year NFL league files for FBGM, organized into decade subfolders (`1920s/` … `2020s/`). The bulk of the repo (~100 files), all named like `YYYY Update 1_4_22.json`.
- `NFL-History-IRL-Rosters/` — Real-life roster snapshots for FBGM, with an `Archive/` subfolder for older variants.
- `Expansions/` — Expansion-draft scenarios (NFL, NHL, WNBA, IFL).
- `MISC-Football-Leagues/` — Defunct / alternative football leagues for FBGM (AAF, AFL, CFL, FCF, FXFL, LFA, NFL Europe, NAL, SFL, Spring League, UFL, USFL, WFL, XFL, Ukrainian).
- `NCAA-Base/` — College football starter leagues (FBS, FCS, D-II, D-III).
- `Baseball/` — ZGMB (Baseball GM) starter leagues for MLB and the four affiliated minor-league levels.

## File conventions and known inconsistencies

- **Naming prefixes encode the target game**: `FBGM_*` = Football GM, `ZGMB_*` = Baseball GM, `ZGMH_*` = Hockey GM. Files without a prefix are FBGM unless inside `Baseball/`.
- **Extensions are inconsistent.** Several committed files lack a `.json` extension entirely (`Baseball/MLB-Base`, `Baseball/Triple-A-Base`, `Baseball/Double-A-Base`, `Expansions/IFL Expansion 09-23`, `MISC-Football-Leagues/Ukrainian League of American Football`). They are still valid JSON — confirm with `file <path>` before assuming a file is a directory. Do **not** rename these to add `.json` unless explicitly asked; they are referenced by users in their current names.
- **Filenames contain spaces, parentheses, and download artifacts** like ` (1)`, ` (2)`. Always quote paths in shell commands.
- **Placeholder files**: `NFL History/1940s/d` and `NFL History/1950s/d` are 1-byte stubs left over from old `Create d` / `Delete d` commits. Do not treat them as data; leave them alone unless asked to clean up.

## JSON schema (ZenGM league format)

All files share the ZenGM league export schema. Common top-level keys:

- `version` — schema version (seen: 48, 50, 51). Higher = newer game version.
- `meta.name` — display name shown in ZenGM after import.
- `teams[]` — team records (`tid`, `cid`, `did`, `region`, `name`, `abbrev`, `imgURL`, `colors`, `jersey`, `pop`, `stadiumCapacity`, optional `budget`, `strategy`, `depth`).
- `players[]` (when present) — player records keyed by `pid`.
- `gameAttributes[]` — league-wide settings.
- `scheduledEvents[]` — future contractions, expansions, gameAttribute changes (used heavily by `Expansions/` files and historical leagues).
- `startingSeason` — first season the league simulates from.

When editing or adding files, preserve this schema exactly — ZenGM's importer will reject unknown shapes.

## Common workflows

**Validate a file is well-formed JSON** (the only meaningful "lint"):
```bash
python3 -m json.tool "<path>" > /dev/null
```

**Validate every tracked file at once**:
```bash
git ls-files -z | xargs -0 -I{} sh -c 'python3 -m json.tool "{}" > /dev/null || echo "BAD: {}"'
```
(Expect the two `d` placeholder files to fail — that's fine.)

**Inspect a league's metadata without loading the whole file**:
```bash
python3 -c "import json,sys; d=json.load(open(sys.argv[1])); print(d.get('version'), d.get('meta',{}).get('name'), 'teams:', len(d.get('teams',[])), 'players:', len(d.get('players',[])))" "<path>"
```

**Adding a new league file**: drop it into the most specific existing folder (`NFL History/<decade>s/`, `MISC-Football-Leagues/`, etc.). Match the naming style already present in that folder rather than introducing a new convention.

**Renames** are the most common change in this repo's history (e.g. `ZGMB_League_2_2022_preseason.json` → `MLB-Base`). Use `git mv` so history is preserved.

## Git workflow notes

- The default working branch for Claude sessions in this environment is `claude/add-claude-documentation-NGwRM` (set by the harness). All commits and pushes should target the branch the harness has already checked out.
- Historical commits are dominated by `Add files via upload` (GitHub web UI) and rename commits — match that terse style only if no better description applies; prefer descriptive messages when you actually know what changed.
- Do not create pull requests unless the user explicitly asks.
