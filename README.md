# ACC Reality Check

**DS2002 · Fall 2026 capstone**: Which ACC men's basketball teams are as good as their records say, and which have built their records on easy opponents?

We combine Bart Torvik's team ratings with ESPN game results and box scores, store everything in a SQLite database (`acc.db`), answer six questions with SQL, and publish the results as a FastAPI web API.

## Team: The Cleaners

| Member | Role |
|---|---|
| Karen Tran | Ratings CSV and name crosswalk; SQLite schema and queries |
| Zach Bernas | ESPN pulls and box scores; API and PythonAnywhere |

## Links

- **Final notebook:** [`ACC Reality Check Starter.ipynb`](ACC%20Reality%20Check%20Starter.ipynb) ([open in Colab](https://colab.research.google.com/github/karen-tran08/ds2002-acc-reality-check/blob/main/ACC%20Reality%20Check%20Starter.ipynb))
- **Live API:** https://thecleaners.pythonanywhere.com (interactive docs at [`/docs`](https://thecleaners.pythonanywhere.com/docs))
- **Presentation video:** [Recorded presentation](https://drive.google.com/file/d/1hkf_KRvthRRwSPX6m-kWZe5HHWgj4oTh/view?usp=sharing)
- **Slides (PDF):** [ACC Reality Check Presentation.pdf](https://drive.google.com/file/d/1uA4ezADpOPgA070ieeSX_2JBORJXD7WI/view?usp=sharing)
- **Demo video:** [Demo](https://drive.google.com/file/d/1b7CKvJiFqkXOy2OXkiddj2r-GMFbtYyZ/view?usp=sharing)
- **Reflection:** Section 7 at the end of the final notebook

## Data sources

| Source | URL | Pulls used for the final results |
|---|---|---|
| Bart Torvik team ratings (CSV) | https://barttorvik.com/2027_team_results.csv | Eleven snapshots, dated 2026-11-20, 2026-11-22, 2026-11-24, 2026-11-27, 2026-11-29, 2026-12-01, 2026-12-04, 2026-12-08, 2026-12-11, 2026-12-15 and 2026-12-17 (final) |
| ESPN scoreboard (JSON) | https://site.api.espn.com/apis/site/v2/sports/basketball/mens-college-basketball/scoreboard?groups=2&dates=YYYYMMDD&limit=200 | One file per date, 2026-11-01 through 2026-12-17 |
| ESPN game summary (JSON) | https://site.api.espn.com/apis/site/v2/sports/basketball/mens-college-basketball/summary?event=GAME_ID | One file per finished game: 214 ACC games, the last played on 2026-12-16 |

Torvik returns `403 Forbidden` to scripted requests from Colab, so each ratings snapshot is downloaded in a browser and committed to `data/raw/torvik/torvik_YYYY-MM-DD.csv`, using the date it was downloaded. The notebook restores these files from this repository when it runs.

## Main findings (final data, Dec 17)

- **Record vs. play (Q1):** Pittsburgh (11-1) is the one ACC team whose record ranks 9 or more places above its efficiency margin (2nd in win%, 13th by margin). Louisville (8-4) is the clearest case the other way: 15th in win% but 4th by margin.
- **Schedules (Q2, Q4):** Syracuse, Georgia Tech and Boston College have the three weakest schedules, and once opponents are accounted for their margins drop sharply. Boston College's three losses came against its three highest-rated opponents. Pittsburgh's gap is not a schedule effect: it has the fourth-hardest schedule and fell after a 93–59 loss to West Virginia.
- **Close games and scoring (Q3, Q5):** Notre Dame and SMU lean most on close wins (3 of 10 wins each by 5 points or fewer). No ACC team gets a quarter of its points from one player, and three of the four best teams by margin (Duke, Miami and Louisville) are among the four least dependent on a single scorer.
- **Does the rating predict the winner? (Q6):** The higher-rated team won 84 of 112 testable games (75.0%): all 43 where the two teams' Barthag ratings were 0.3 or more apart, but only 23 of 46 where they were within 0.1.

## Repository layout

```
.
├── ACC Reality Check Starter.ipynb   final notebook: extract, transform, load, questions, decision log, API calls, reflection
├── acc.db                       the SQLite database the answers and the API come from
├── api/
│   ├── main.py                  FastAPI application (reads only acc.db)
│   └── requirements.txt
├── data/raw/torvik/             committed Torvik snapshots, one CSV per download date
├── 2026-11-18 — Capstone Kickoff and First Pulls — Studio.ipynb             studio notebook
├── 2026-11-20 — Capstone Proposal and Pipeline Setup — Check-In.ipynb       check-in notebook
└── README.md
```

`data/raw/scoreboard/` and `data/raw/summaries/` are not committed (see `.gitignore`). The notebook downloads them again from ESPN and skips any file it already has.

## How to run the notebook

1. Open the final notebook in Google Colab (File → Open notebook → GitHub → `karen-tran08/ds2002-acc-reality-check`).
2. Run **Runtime → Run all**. The notebook:
   - restores the committed Torvik snapshots from this repository,
   - downloads every ESPN scoreboard date from Nov 1 to today and a summary for every finished game, re-downloading only days that still had unfinished games,
   - builds the crosswalk and the reshaped tables, loads `acc.db`, and proves that a second load leaves every row count unchanged,
   - runs the six questions, draws the charts, and calls the live API for Chart 4.
3. To add a new ratings snapshot: download the Torvik CSV in a browser, commit it as `data/raw/torvik/torvik_YYYY-MM-DD.csv`, add the date to `SNAPSHOT_DATES` in the notebook, and run all again. Check the crosswalk cell's "Still unmatched after fixes" line: only Adams State (not Division I) should be listed. If a new opponent appears there, add its ESPN and Torvik names to `MANUAL` (for example `'UConn': 'Connecticut'` or `'Grambling': 'Grambling St.'`).

The pipeline uses Python 3 with `requests`, `pandas`, `numpy` and `matplotlib`, all preinstalled in Colab.

## The database (`acc.db`)

| Table | One row per | Primary key | Contents |
|---|---|---|---|
| `teams` | team | `espn_id` | Every team in our games: ESPN id, ESPN name, Torvik name (empty for non-Division I teams), how it was matched (automatic, manual fix, or unrated), ACC flag |
| `team_crosswalk` | spelling | `source`, `source_name` | Which ESPN or Torvik spelling belongs to which ESPN team id |
| `ratings` | team per snapshot date | `snapshot_date`, `torvik_name` | Torvik values for every Division I team on the day we downloaded them |
| `games` | game | `game_id` | Eastern game date, UTC start time, home and away teams, both scores, neutral site, conference game |
| `team_games` | team per game | `game_id`, `espn_id` | Points for and against, margin, win, site, box score totals, estimated possessions |
| `player_games` | player per game | `game_id`, `player_id` | Minutes, points, shooting, rebounds, assists, steals, blocks, turnovers, fouls |

Every table is loaded with `INSERT OR REPLACE`, so rerunning the pipeline replaces rows instead of duplicating them.

## The API

Live at **https://thecleaners.pythonanywhere.com**. It reads only `acc.db` and never contacts Torvik or ESPN. Every query uses `?` placeholders for values that come from a request.

| Route | Returns |
|---|---|
| `/teams` | All 18 ACC teams with record, efficiency margin, average opponent Barthag, and our label |
| `/teams/{team}` | One team's summary and its last five games with opponent and margin. An unknown team returns **404** |
| `/games?date=YYYY-MM-DD` | Every game on that Eastern date with both teams and scores. A malformed or impossible date returns **400** |
| `/matchup?a=...&b=...` | Both teams' current ratings, which one is the favorite, and the gap between their efficiency margins |
| `/leaders?stat=...` | ACC players ranked by `points`, `rebounds`, `assists`, `steals` or `blocks` per game. Any other value returns **400** |

**Our labels** (`/teams`), checked in this order:

- **unbeaten, weak schedule:** no losses and average opponent Barthag below 0.35
- **unbeaten, tested:** no losses against a stronger schedule
- **better than its record:** top-5 efficiency margin but a winning percentage below .800
- **tough schedule:** average opponent Barthag of 0.50 or higher
- **record built on a weak schedule:** average opponent Barthag below 0.50 and a winning percentage that ranks 9 or more places above the team's efficiency margin (the same cutoff as Q1)
- **as advertised:** everyone else

**Updating the live site:** after pushing a new `acc.db`, open a Bash console on PythonAnywhere and run:

```bash
cd ds2002-acc-reality-check && git pull
pa website reload --domain thecleaners.pythonanywhere.com
```

## Reflection

Our answers to the five reflection questions (the crosswalk, a pipeline decision, trust, our numbers vs. Torvik's, and teamwork) are in **Section 7 of the final notebook**.
