# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a **data-only repository** — a curated collection of [ZenGM](https://zengm.com)
league export files (Football GM, Basketball GM, Baseball GM, Hockey GM). There is
**no application code, build system, package manager, test suite, or CI**. Every
meaningful file is a large JSON document that a user downloads and imports into the
relevant ZenGM browser game (e.g. play.football-gm.com) to start or update a league.

Because there is nothing to build or run, "development" here means **editing,
validating, organizing, and adding JSON league files** — not writing software. Treat
the JSON schema and the folder taxonomy as the things that matter.

## Repository layout

Files are organized by sport/league into six top-level folders.

### `NFL History/` — the bulk of the repo (~106 files)
Year-by-year NFL league snapshots covering seasons **1922–2023**, organized into decade
subfolders `1920s/` … `2020s/`. Each decade holds ~10 files (the `2020s/` has 4, through
2023); files are named `<year> Update 1_4_22.json` (the `1_4_22` is a shared export-date
stamp, **not** a per-file version). These are **team-history files**: each contains all
~80 franchise `teams` with their `seasons` and `stats` records but **no top-level
`players` array**. File size grows with the year (~13 MB for 2004 → ~18 MB for 2023)
because each later snapshot accumulates more historical seasons. One stray
`FBGM_League_65_1921_preseason (1) (6).json` sits at the folder root (un-filed into a
decade). A couple of decade folders also contain a 1-byte `d` cruft file (see below).

### `NFL-History-IRL-Rosters/` — full roster files (3 files)
Unlike the snapshots above, these full league files **do** include a top-level `players`
array of real-life players for a season (e.g. ~697 players in the 1936 file). Two older
files live in an `Archive/` subfolder. Use these as the reference for the player-bearing
shape of the schema.

### `NCAA-Base/` — college football base leagues (5 files)
Starter leagues for the NCAA divisions: Division I FBS (a `2011 FBS NCAA.json` plus a
`FBGM_Division_I_FBS_2021_preseason.json`), Division I FCS, Division II, and Division III.
FBS files have ~130 teams; `numGames` is 12.

### `MISC-Football-Leagues/` — alternative/defunct pro leagues (16 files)
Mostly `FBGM_<LEAGUE>_<year>_preseason.json` exports for non-NFL football leagues: XFL
(2001 and 2018–2020), USFL, UFL, AAF, WFL, AFL, SFL, FXFL, FCF, NFL Europe, CFL,
LFA Mexico, National Arena League, The Spring League, and a `Ukrainian League of American
Football` file (no extension).

### `Baseball/` — Baseball GM leagues (5 files)
MLB plus the four minor-league tiers: `MLB-Base`, `Triple-A-Base`, `Double-A-Base`,
`High-A-Base.json`, `Single-A-Base.json`. Originally exported as `ZGMB_League_*` and
renamed; MLB uses `numGames` 162. Note most of these have **no `.json` extension**.

### `Expansions/` — multi-sport expansion-draft scenarios (4 files)
One file each for several sports, distinguished by settings rather than folder: NFL
(`NFL Expansion 1920-2022.json`, 50 teams), IFL indoor football (`IFL Expansion 09-23`,
no extension), WNBA via **Basketball GM** (`WNBA Expansion.json`), and NHL via
**Hockey GM** (`ZGMH_NHL_Expansion_1918_preseason (7).json`). These lean on
`scheduledEvents` to add/relocate teams across seasons.

## ZenGM league file format (the schema)

All files are a single JSON object. Common top-level keys:

- `version` — the ZenGM **league-file format version**, not a content version. Three
  versions coexist here: `48`, `50` (most common), and `51`. Preserve a file's existing
  version on edits; do not "upgrade" it unless the task is specifically about that.
- `meta` — usually just `{"name": "..."}` (often an auto-generated name like `"League 13"`).
- `gameAttributes` — league settings. Sport and league type are inferred from these,
  since the file does **not** store an explicit sport field. Useful tells:
  `numGames` (NFL 17, NCAA football 12, MLB 162, WNBA 28, NHL 18), `salaryCap`, `season`,
  `startingSeason`, `phase`, `userTids`. Note: `gameAttributes` may be either an object
  **or** an array of `{key, value}` records depending on the export — handle both.
- `teams` — array of franchises, each with `tid`, `cid`/`did` (conference/division),
  `region`, `name`, `abbrev`, `colors`, `seasons`, `stats`, etc.
- `players` — top-level array, present **only** in roster files (e.g. the IRL-Rosters
  folder). Most `NFL History` snapshot files omit it.
- `scheduledEvents` — used by expansion files to script team additions/relocations.
- `trade` — present in some files (a saved/empty trade state).

## Working with these files

- **Always validate JSON after editing.** A single broken file silently fails to import
  into ZenGM. Validate with: `python3 -m json.tool "<file>" > /dev/null && echo OK`.
- **Files are large (up to ~18 MB).** Do not `Read` an entire league file into context —
  it will be enormous and mostly repetitive. Inspect structure with `jq` or a small
  `python3 -c` snippet (extract top-level keys, a single team, counts) instead.
- **Some files intentionally have no extension** (e.g. `Baseball/MLB-Base`,
  `Expansions/IFL Expansion 09-23`). They are still valid JSON; GitHub's "rename" commits
  stripped the `.json`. ZenGM imports by content, not extension, so this is fine — don't
  "fix" extensions unless asked.
- **`d` files are cruft.** One-byte placeholder files named `d` exist in a couple of
  `NFL History` decade folders (created/deleted in git history). They are not data.

## Git conventions

- Default working branch for this work: `claude/claude-md-docs-TB1yR`. Push with
  `git push -u origin <branch>`.
- History shows two recurring commit styles, both from the GitHub web UI:
  `Add files via upload` (new league files) and
  `Rename <old>.json to <new>` (re-organizing/renaming). New manual commits should use a
  short descriptive message in the same spirit (e.g. what league/year was added or moved).
- This repo tends to accumulate parenthesized duplicate suffixes in filenames (e.g.
  `... (1) (6).json`) from repeated web uploads — preserve exact names when referencing
  files, and quote paths (they contain spaces).
