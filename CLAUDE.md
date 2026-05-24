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

Files are organized by sport/league into top-level folders:

- `NFL History/` — the bulk of the repo (~106 files). Year-by-year NFL league snapshots
  organized into decade subfolders (`1920s/` … `2020s/`), named `<year> Update 1_4_22.json`.
  These are **team-history files**: they contain franchise `teams` with `seasons` and
  `stats` records but **no player array**. File size grows with the year (~13–18 MB)
  because each accumulates more historical seasons.
- `NFL-History-IRL-Rosters/` — full league files that **do** include a top-level
  `players` array (real-life rosters for a season), plus an `Archive/` subfolder.
- `NCAA-Base/` — college football base leagues (FBS, FCS, Division II/III).
- `MISC-Football-Leagues/` — alternative/defunct football leagues (XFL, USFL, UFL, AAF,
  WFL, AFL, NFL Europe, CFL, arena leagues, etc.), mostly `*_preseason.json` exports.
- `Baseball/` — MLB and minor-league (Triple-A, Double-A, High-A, Single-A) base leagues
  for Baseball GM (originally named `ZGMB_*`).
- `Expansions/` — expansion-draft scenario files spanning multiple sports: NFL, IFL
  (indoor football), WNBA (Basketball GM), and NHL (`ZGMH_*`, Hockey GM). These rely on
  `scheduledEvents` to add/relocate teams over time.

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
