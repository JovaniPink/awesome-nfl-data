# Awesome NFL Data & Analysis [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of up-to-date NFL data sources, analytics sites, APIs, tools, film study, and low-noise podcasts. Each item includes a short description and a reliable URL.

Maintained by [Jovani Pink](https://github.com/JovaniPink), with support from The Measured
Studios and community contributors. This public catalog helps people discover useful
sources for NFL data and analysis and understand their limitations. Everyone is welcome to
[suggest a source, report a correction, or contribute](#contributing); no coding is
required to open an issue. See [reuse and attribution](LICENSING.md).

Last reviewed: August 2026.

The [machine-readable resource index](catalog/resources.v1.json) assigns stable public identifiers while preserving the catalog boundary: inclusion is curation, not endorsement, permission, maintenance proof, or model fitness proof. The index uses schema version 1.1 and retains unknown access and source authority until reviewed evidence is supplied. See the [resource index contract](docs/knowledge-resource-index.md) before using an entry in a model or lab.

## Contents

- [Official & League Data](#official--league-data)
- [Open Data & APIs](#open-data--apis)
- [Analytics, Charting & Tracking](#analytics-charting--tracking)
- [Historical Research](#historical-research)
- [Contracts, Injuries & Transactions](#contracts-injuries--transactions)
- [Data Analysis Libraries & Tools](#data-analysis-libraries--tools)
- [YouTube & Film Study](#youtube--film-study)
- [Podcasts](#podcasts)
- [Metrics & Methods](#metrics--methods)
- [Legacy / Archived](#legacy--archived)
- [Choosing a Data Stack](#choosing-a-data-stack)

---

## Official & League Data

League-operated sources. Use these first for official schedules, statistics, designations, transactions, rules, and the NFL's published tracking-derived metrics.

- [NFL Scores](https://www.nfl.com/scores) - Official preseason and regular-season schedules, live game status, final scores, recaps, highlights, and replay links.
- [NFL Statistics](https://www.nfl.com/stats/player-stats/) - Official player leaderboards, with team statistics and standings linked from the NFL's statistics navigation.
- [Next Gen Stats](https://nextgenstats.nfl.com/) - Public dashboards for selected tracking-derived metrics such as completion probability, expected rushing yards, separation, and time to throw. This is not the raw tracking feed.
- [Next Gen Stats: How It Works](https://operations.nfl.com/game-operations-logistics/technology/performance-tracking-data-next-gen-stats) - NFL Football Operations overview of the RFID tracking system, collection frequency, and metric types.
- [NFL Big Data Bowl](https://operations.nfl.com/programs-initiatives/innovation/big-data-bowl) - Annual analytics competition using bounded releases of traditional and Next Gen Stats data; the best official entry point for public tracking-data research.
- [NFL Draft Tracker](https://www.nfl.com/draft/tracker) - Official draft selections and prospect profiles that combine reported measurements, Next Gen Stats scores, and human analyst evaluations; keep these field types distinct. This is a public web reference, not a bulk-data license.
- [NFL Scouting Combine](https://www.nfl.com/combine) - Official participant and prospect surface for combine measurements and workout results; public web access does not establish bulk retrieval or redistribution rights.
- [NFL Injury Reports](https://www.nfl.com/injuries/) - Official practice participation and game-status designations while weekly reporting windows are active.
- [NFL Transactions](https://www.nfl.com/transactions/) - Official trades, signings, reserve-list moves, waivers, and terminations.
- [NFL Rulebook](https://operations.nfl.com/rules-officiating/2026-nfl-rulebook) - Official 2026 playing rules and definitions.
- [NFL Player Health & Safety Injury Data](https://www.nfl.com/playerhealthandsafety/health-and-wellness/injury-data/injury-data) - League-published, aggregate injury trends and annual summaries; distinct from weekly player designations.

These public league pages are official reference surfaces, not open-data licenses. NFL and team
marks, footage, and other protected materials remain subject to the applicable NFL terms.

## Open Data & APIs

Programmatic and bulk access for research. Check dataset-specific licenses, update schedules, rate limits, and commercial-use terms before redistributing data.

- [nflverse](https://nflverse.nflverse.com/) - The open-source NFL analytics ecosystem and the best starting point for public play-by-play, rosters, schedules, player stats, and related datasets.
- [nflverse-data](https://github.com/nflverse/nflverse-data) - Current automated releases and machine-readable files behind much of the nflverse ecosystem; retain retrieval timestamps and hashes because a release URL alone is not immutable artifact identity.
- [nfldata](https://github.com/nflverse/nfldata) - Schedules, game results, team metadata, and consolidated historical betting lines; treat its market fields as closing proxies rather than authenticated sportsbook snapshots.
- [nflverse Data Update and Availability Schedule](https://nflreadr.nflverse.com/articles/nflverse_data_schedule.html) - Official refresh cadence, correction timing, automation status, source changes, and known availability gaps for nflverse datasets.
- [nflreadpy](https://nflreadpy.nflverse.com/) - Current MIT-licensed Python loader for nflverse data. It returns Polars DataFrames and supports caching; its documentation says most of the first version was written by Claude, so validate outputs before production use.
- [nflreadr](https://nflreadr.nflverse.com/) - R package for downloading play-by-play and the broader nflverse dataset catalog, with data dictionaries and update-status documentation.
- [nflfastR](https://nflfastr.com/) - MIT-licensed R package and methodology hub for cleaning play-by-play and computing expected points and win probability fields used across nflverse.
- [SportsDataIO NFL API](https://sportsdata.io/developers/api-documentation/nfl) - Commercial HTTP API for scores, statistics, play data, fantasy, projections, odds, news, and images; access depends on the purchased feed.
- [Sportradar NFL API](https://developer.sportradar.com/football/docs/nfl-ig-api-basics) - Licensed B2B REST feeds for production applications that need structured schedules, rosters, statistics, and play-by-play with vendor support.
- [EndzoneAPI](https://endzoneapi.com/) - Unofficial paid HTTP and MCP API with a limited free credit allowance for NFL play-by-play, model metrics, statistics, injuries, depth charts, snap counts, and bookmaker odds; its terms restrict standalone data redistribution and raw odds feeds, while separately open-licensed upstream data retains its own terms. Coverage and accuracy beyond the public documentation have not been independently qualified.
- [NFL Weekly Stats & Injuries (Apify Actor)](https://apify.com/pennydata/nfl-weekly-stats-injuries) - Pay-per-use Apify Actor that returns weekly player stats and injury report rows as JSON or CSV by reading the open nflverse-data releases (CC BY 4.0); a convenience wrapper with no extra data of its own, so check nflverse freshness notes and retrieval dates.
- [Pigskin Nightly NFL analytics open data](https://github.com/nightlydata-official/nfl-analytics-open-data) - Weekly CSV tables of derived NFL analytics (game-model forecasts with calibration, referee crew tendencies, end-of-game clock decisions, market-versus-model games, scheme traits, cap hits against production, stadium and surface splits, coaching careers) with a `datapackage.json` data dictionary; CC BY 4.0, mirrored on Hugging Face and Kaggle and archived monthly on Zenodo with a DOI; values are model outputs and aggregates from the publisher, not official NFL statistics, and each weekly refresh replaces the previous tables.

For live or preseason games, begin with NFL Scores or a licensed API. nflfastR's published
play-by-play files contain regular-season and postseason games, not preseason. During the season,
nflverse schedule data refreshes every five minutes; cleaned play-by-play and player/team statistics
update nightly after game days, raw play-by-play is usually available within 15 minutes after a game,
and Thursday's refresh is the cleanest version after NFL stat corrections.

Do not depend on nflverse participation files for current in-season reporting.
Participation data from 2023 onward is released only after the postseason.
The nflverse injury release now includes 2025 and 2026 files; its publisher documents
daily updates at 7AM UTC during the season. File availability does not establish
complete current-week coverage: inspect the season, weeks, and retrieval timestamp.
Use the official NFL injury reports for current weekly designations.

## Analytics, Charting & Tracking

These sources add models, human classifications, grades, or tracking-derived fields. Their outputs are not interchangeable with directly observed play-by-play facts.

- [FTN Data](https://ftnfantasy.com/stats/sports-data) - Paid NFL charting and APIs covering play-by-play plus contextual fields such as routes, motion, personnel, coverage, and pressure; also offers DVOA data. The wider FTN site carries sportsbook-partner promotions and betting picks.
- [SumerSports](https://sumersports.com/) - Football analysis, much of it now inside the paid SumerPass fan subscription, plus professional NFL scouting, roster, film, and analytics products.
- [PFF NFL](https://www.pff.com/nfl) - Subscription player grades, advanced statistics, and position-specific charting. Grades are evaluations produced by PFF's framework, not physical measurements.
- [Sports Info Solutions Football](https://www.sportsinfosolutions.com/football/) - Professional NFL and college charting, advanced metrics, and commercial data feeds, including Total Points; its legacy DataHub also retains a free public tier.
- [RBSDM](https://rbsdm.com/) - Public EPA-based team and player dashboards built from play-by-play data.
- [Keel Stats](https://keelstats.com/nfl) - NFL statistical views alongside Keel's modeled EPA, rankings and projections; public pages are free, documented MCP access includes limited account-free coverage, free accounts expand history, and some tools require Pro. Credited editorial quotation of its own numbers is permitted; raw exports and bulk reuse are restricted, and MCP behavior has not been independently tested here.
- [StatsNext NFL defense vs position](https://statsnext.com/nfl/defense-vs-position) - Public per-game box-score allowances to listed quarterbacks, running backs, wide receivers and tight ends, with sample dates, counts and recent-game comparisons; small samples, position assignments and lack of opponent adjustment limit interpretation. Free reading does not grant API, bulk-download or redistribution rights.
- [nfelo](https://www.nfeloapp.com/) - Elo ratings, team tiers, quarterback adjustments, game projections, and model-focused NFL analysis.
- [NoPunt](https://www.nopunt.com/) - Model estimates of win probability, margin, and confidence for regular-season NFL games, with a free JSON API that needs no authentication (documented on the site) covering per-game model win probability, margin, and confidence tier plus team and power ratings. The publisher distinguishes retrospective backtests from timestamped live picks; performance claims are not independently verified here, and betting and fantasy tools require a subscription.
- [ESPN Analytics](https://www.espn.com/analytics/) - Public analytical models and explainers, including blocking and pass-rush win-rate work; availability varies by season and feature.
- [Unexpected Points](https://www.unexpectedpoints.com/) - Current model-driven articles, power rankings, and advanced game reviews; some posts require a subscription, and the podcast feed stopped updating in December 2024.

## Historical Research

- [Pro Football Reference](https://www.pro-football-reference.com/) - Deep historical player, team, game, draft, award, and conventional-stat reference.
- [Stathead Football](https://stathead.com/football/) - Paid query tools for player, team, game, drive, streak, and play research.
- [The Football Database](https://www.footballdb.com/) - Historical standings, scores, player statistics, and team records; useful as a secondary reference.
- [Pro Football Archives](https://www.profootballarchives.com/) - Long-run professional-football records, rosters, standings, and results extending beyond the modern NFL.
- [BET Intelligence: How accurate are betting odds?](https://betintell.com/are-betting-odds-accurate/) - Calibration study of NFL closing moneylines for 5,281 games (2006-2025 seasons, from nflverse): how often favorites won versus what the de-vigged odds implied, by price band with 95% intervals; free CC BY 4.0 CSV of aggregated bands (no game-level rows, moneyline only). Market data analysis, not picks.

## Contracts, Injuries & Transactions

- [Over the Cap](https://overthecap.com/) - NFL-specific contracts, guarantees, cap space, dead money, restructures, valuations, and future obligations.
- [Spotrac NFL](https://www.spotrac.com/nfl/) - Free contract and multi-year cap summaries for cross-checking reported terms, with complete breakdowns and additional tools requiring Spotrac Premium.

Use the official injury and transaction sources listed above for weekly designations and roster
moves. Contract details often arrive incrementally. Preserve the source and an `as_of` timestamp,
and reconcile reported terms rather than silently replacing one vendor's representation with
another.

## Data Analysis Libraries & Tools

- [nflplotR](https://nflplotr.nflverse.com/) - Helpers for using NFL team logos, player headshots, wordmarks, and field visualizations with ggplot2.
- [nfl4th](https://www.nfl4th.com/) - Fourth-down decision modeling and analysis in R.
- [Polars](https://pola.rs/) - Fast DataFrame engine used by nflreadpy.
- [DuckDB](https://duckdb.org/) - Embedded analytical database well suited to querying Parquet and joining NFL datasets locally.

## YouTube & Film Study

High-signal channels that teach scheme, technique, scouting, and roster construction rather than relying on debate-show reactions.

- [The QB School](https://www.youtube.com/@TheQBSchool) - Former NFL quarterback J.T. O'Sullivan explains reads, progressions, protections, route concepts, footwork, and defensive rotations with All-22 film.
- [Thinking Football](https://www.youtube.com/@ThinkingFootball) - Polished film essays connecting player execution, offensive structure, defensive answers, and historical context.
- [The Athletic Football Show (YouTube)](https://www.youtube.com/@TAFootballShow) - League-wide scheme, personnel, coaching, and roster-construction analysis, with selected film-room episodes.
- [Brett Kollmann](https://www.youtube.com/@BrettKollmann) - Detailed film essays on NFL players, prospects, trends, and schematic fit.
- [Bootleg Football](https://www.youtube.com/@BootlegFootball) - Long-form team, draft, scouting, roster, and scheme analysis from Brett Kollmann and E.J. Snyder.
- [Kurt Warner x QBConfidential](https://www.youtube.com/@kurtwarnerqbc) - Advanced quarterback-room analysis of progressions, leverage, coverage indicators, route conversions, timing, and footwork.
- [MatchQuarters](https://www.matchquarters.com/) - Current defensive film and whiteboard analysis covering split-field coverages, simulated pressures, fronts, spacing, and pattern-match rules; some articles and videos require a subscription.
- [NFL Films](https://www.youtube.com/@NFLFilms) - League-produced football history and film features; player-led film sessions are especially useful for position technique and responsibility.

## Podcasts

Low-temperature shows where arguments are usually grounded in film, personnel, data, coaching structure, or front-office constraints.

- [The Athletic Football Show (Podcast)](https://podcasts.apple.com/us/podcast/the-athletic-football-show-a-show-about-the-nfl/id1528622068) - Best all-around mix of league-wide scheme, coaching, roster construction, and player evaluation.
- [The Mina Kimes Show featuring Lenny](https://www.espn.com/espnradio/podcast/archive/_/id/2544457) - Accessible weekly analysis of every team's strengths, weaknesses, personnel, and schematic direction.
- [Check the Mic](https://podcasts.apple.com/us/podcast/check-the-mic-with-steve-palazzolo-sam-monson/id1761398472) - The 33rd Team's high-volume previews and reviews of every NFL game, player performance, analytics, and team-building discussion from Steve Palazzolo and Sam Monson; episodes carry sportsbook sponsorship.
- [The Bill Barnwell Show](https://www.espn.com/espnradio/podcast/archive?id=15230808) - Transactions, contracts, coaching decisions, team-building logic, and analytical skepticism.
- [NFL Daily](https://www.nfl.com/podcasts/nfl-daily) - Frequent league-news layer hosted by Gregg Rosenthal with rotating reporters and analysts; depth varies by episode.

## Metrics & Methods

- [nflverse Play-by-Play Dictionary](https://nflreadr.nflverse.com/articles/dictionary_pbp.html) - Field definitions for nflverse play-by-play data; consult this before interpreting model columns.
- [FTN DVOA](https://ftnfantasy.com/stats/nfl/team-total-dvoa) - Opponent- and situation-adjusted team efficiency rankings and articles; downloads and additional views may require a subscription, and the wider FTN site carries sportsbook-partner promotions.
- [Pro Football Reference Glossary](https://www.pro-football-reference.com/about/glossary.htm) - Definitions for conventional and advanced fields used throughout the site.
- [Wind and NFL Player Production (Open Source Football)](https://opensourcefootball.com/posts/2026-12-02-nfl-wind-and-player-production/) - Reproducible study of how recorded game-time wind and temperature moved quarterback, receiver, and kicker production against each player's own season norm in 2014-2025 nflverse regular-season data, with full Python code, game-clustered intervals, and a list of results that did not hold up; free to read, uses recorded weather rather than forecasts, and has no precipitation, gust, or injury adjustments.

## Legacy / Archived

Useful for reproducibility and historical work, but not recommended as the default for a new project.

- [nflverse-data-archives](https://github.com/nflverse/nflverse-data-archives) - Point-in-time and legacy nflverse release files for reproducibility and as-of research; archive snapshots overlap heavily and must not be concatenated as independent training observations.
- [FiveThirtyEight NFL Elo](https://github.com/fivethirtyeight/nfl-elo-game) - Static scores, Elo probabilities, model code, and reader forecasts for historical forecast evaluation, last updated in 2019; the repository shows no license file, so check reuse terms. Useful as a benchmark rather than a current production feed.
- [nfl_data_py](https://github.com/nflverse/nfl_data_py) - Deprecated, read-only Python package archived in September 2025 and retained for older notebooks; new work should use nflreadpy.
- [Advanced Football Analytics](https://www.advancedfootballanalytics.com/) - Archived essays and early public NFL EPA/WPA work.
- [nflfastR Models](https://opensourcefootball.com/posts/2020-09-28-nflfastr-ep-wp-and-cp-models/) - Archived documentation for expected points, win probability, completion probability, expected yards after catch, and expected-pass models; its code points to a data repository that no longer exists, so use it to understand the models rather than to rebuild them.
- [Move the Sticks](https://podcasts.apple.com/us/podcast/nfl-news-hub/id915544088) - Former Daniel Jeremiah and Bucky Brooks scouting podcast; the long-running feed now identifies itself as NFL News Hub, so use it as an archive rather than assuming new episodes retain the original format.

## Choosing a Data Stack

| Goal                               | Start with                                  | Add when needed                                             |
| ---------------------------------- | ------------------------------------------- | ----------------------------------------------------------- |
| Live preseason schedules/results   | NFL Scores                                  | Licensed Sportradar or SportsDataIO feed for production use |
| Personal analysis or modeling      | nflverse + nflreadpy/nflreadr               | DuckDB, FTN charting, Pro Football Reference                |
| Scheme and film research           | The QB School + Thinking Football           | MatchQuarters, FTN, SumerSports                             |
| Historical fact-checking           | Pro Football Reference                      | Stathead, Pro Football Archives                             |
| Contracts and cap analysis         | Over the Cap                                | Spotrac cross-checks and source timestamps                  |
| Player-tracking research           | Big Data Bowl releases                      | Public Next Gen Stats derived metrics                       |
| Production scores or live products | Licensed Sportradar or SportsDataIO feed    | nflverse historical enrichment and specialist charting      |

Keep these categories distinct in a data model:

| Data layer            | Examples                                                 |
| --------------------- | -------------------------------------------------------- |
| Observed facts        | Down, distance, participants, result, and position.      |
| Human classifications | Routes, coverages, assignments, and pressure sources.    |
| Model outputs         | EPA, win probability, completion probability, forecasts. |
| Evaluations           | Player grades and scouting judgments.                    |
| Market signals        | Odds, lines, and contract reporting.                     |

Retain provenance, metric definitions, licensing, uncertainty, and `as_of` timestamps when combining sources.

An archived release represents what a source published at a particular time, not an additional
football observation. Preserve revisions for correction and leakage research, but select one
declared as-of version when constructing a training or evaluation dataset.

The nflverse-data repository is CC-BY-4.0, while nflreadpy, nflreadr, and nflfastR package code is
MIT-licensed. A package code license does not relicense every dataset it accesses. In particular,
FTN-derived nflverse data is CC-BY-SA-4.0, and other upstream sources can carry distinct attribution
or usage terms.

---

## Contributing

Help make this catalog more useful: suggest a source, report a broken link, improve a
limitation, or clarify an explanation. First-time contributors are welcome, and opening
an issue does not require coding. Start with the [contribution guide](contributing.md).
We review evidence and disclose affiliations; inclusion is not endorsement or a grant
of rights to third-party data. Please follow our [Code of Conduct](code-of-conduct.md).
