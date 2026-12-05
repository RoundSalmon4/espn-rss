# ESPN RSS Feeds — agent instructions

## Commands

- Syntax check only (do not run the full script locally — it hits the ESPN API and writes feed files):
  - `python -m py_compile scripts/update_feeds.py`
  - `python -m py_compile scripts/create_team_feeds.py scripts/fetch_teams.py scripts/merge_cache.py`
- Run the full update (this is normally done by GitHub Actions; local runs write to `rss/` and `data/`):
  - `python scripts/update_feeds.py`
- Fetch teams for specific leagues (updates `data/team_cache.json`):
  - `python scripts/fetch_teams.py <league1> <league2> ...`
  - Optional env `CACHE_SUFFIX` writes to `data/team_cache_<suffix>.json` instead.
- Create team XML feeds from an existing cache:
  - `python scripts/create_team_feeds.py`
- Merge per-league cache artifacts into `data/team_cache.json`:
  - `python scripts/merge_cache.py`

## Git / commit rules (always follow)

- Re-sync before starting work:
  - `git fetch origin main && git reset --hard origin/main`
- Commit identity (set locally or per-command):
  - `git config user.name "roundsalmon4"`
  - `git config user.email "209016228+RoundSalmon4@users.noreply.github.com"`
- Push with PAT (the remote URL embeds it; do not hardcode a different one).
- Codebase changes go through a pull request against the base branch, not directly committed to it. Open the PR for review and let the maintainer merge it.
- If AGENTS.md is tracked in the local repo, untrack it (git rm --cached) so it stays local only.
- Always summarize the commit and wait for a go-ahead before committing.
- Write commits, changelogs, and notes in solo-dev style — no "generated with", no "assisted by AI", no em dashes.
- Commit messages end with `[skip ci]` to avoid workflow loops (e.g. `Update RSS feeds [skip ci]`).
- Never commit AGENTS.md to remote repo.

## Repo layout

- `scripts/update_feeds.py` — core engine: fetches ESPN scoreboards, builds RSS feeds, updates `data/state.json`.
- `scripts/create_team_feeds.py` — creates empty team XML files from `data/team_cache.json`.
- `scripts/fetch_teams.py` — fetches teams from ESPN API for given league keys, writes per-suffix cache files.
- `scripts/merge_cache.py` — merges `team_cache_*.json` artifacts into `data/team_cache.json`.
- `scripts/scrape_historical_teams.py` — scrapes ESPN calendar/scoreboard for leagues without `/teams` endpoints.
- `data/state.json` — published game dedup state. GUID format: `{league}-{team_id1}-{team_id2}-{YYYY-MM-DD}` or `{league}-{code1}-{code2}-{YYYY-MM-DD}`. Only today + yesterday are kept; older keys are pruned by `validate_state()`.
- `data/team_cache.json` — team name/abbrev cache, 24-hour TTL.
- `rss/<league>.xml` — league final-score feed.
- `rss/teams/<league>/<abbrev>.xml` — team final-score feed (subdirectory format; the hyphen format `rss/teams/<league>-<team>.xml` is legacy and only works for some leagues).
- `rss/all-finals.xml` — combined feed across all leagues.

## ESPN API details

- Base: `https://site.web.api.espn.com/apis/site/v2` (fallback relay `https://r.jina.ai/` when the primary returns 403).
- Scoreboard: `GET /sports/{path}/scoreboard?dates=YYYYMMDD`
- Teams: `GET /sports/{path}/teams?page={N}` (paginated; some leagues return 0 teams — they are individual sports or lack a `/teams` endpoint).
- Group filter (`&groups=`) is required for some sports: `basketball/mens-college-basketball`, `basketball/womens-college-basketball`, `football/college-football` → `groups=80`; `volleyball`, `softball`, `lacrosse` → `groups=50`.
- Team ID uniqueness: sorted team IDs when available, otherwise sorted abbreviations.
- Completed games only: `status.type.completed == True` and exactly 2 competitors.
- Overtime marker: `(OT)` when `period > 4` and status is `STATUS_FINAL`.
- Titles are `AWAY_CODE AWAY_SCORE - HOME_CODE HOME_SCORE (Final)` — away team first.

## League config (`KNOWN_LEAGUE_PATHS` in `update_feeds.py`)

Each entry: `{"path": "...", "name": "...", "has_teams": true|false}`.

Leagues **without** a `/teams` endpoint (`has_teams: False`): team feeds are created on-demand when a game is played, not pre-created. These include ncaasoftball, lacrosse, wla, tennis, atp, ncaaw, ncaam, indycar, nascar, pga, lpga, eur.

Leagues **with** `/teams`: nba, wnba, mlb, nhl, nfl, ncaamb, ncaawb, mls, nwsl, premier-league, champions-league, europa-league, ncaaf, ncaab, f1, ncaah, ncaawh, nbl, cfl, efl-championship, la-liga, bundesliga, serie-a, ligue-1.

## Gotchas

- Windows reserved filenames: `con.xml` fails checkout on Windows (GitHub Actions runs on Ubuntu, so it's fine there, but local checkouts may skip it).
- `data/team_cache.json` and `data/state.json` are committed; the workflow only commits `rss` and `data/state.json` on update runs.
- No `package.json`/`requirements.txt`; the only dependency is `requests` (`pip install requests`).
- Python 3.11 in workflows.
- Two workflow concurrency groups: `update-feeds` and `trigger-run`, both `cancel-in-progress: false`.
- Workflows: `update.yml` (manual dispatch), `trigger.yml` (workflow_dispatch + repository_dispatch `ping`), `setup-all.yml` (matrix team setup), `scrape-historical.yml` (calendar-based team scrape for leagues without `/teams`).
- If a league feed is empty, it has no `pubDate` item, so RSS readers won't be notified. Empty feeds are intentional and safe.
