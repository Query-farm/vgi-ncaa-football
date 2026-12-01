<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-ncaa-football</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-ncaa-football/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-ncaa-football/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-ncaa-football/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-ncaa-football?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/ncaa-football/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-ncaa-football</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

NCAA FBS and FCS college football scores, standings, polls, box scores and player
statistics as ordinary DuckDB tables. The worker fetches data on demand from ESPN's public
JSON endpoints; it requires no credentials and does not rehost or persist a dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/ncaa-football/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'ncaa_football' AS ncaa_football (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-ncaa-football@v0.3.1 vgi-ncaa-football'
);

-- Current Division I standings contain FBS teams with stable ids.
SELECT count(*) > 100 AND count(team_id) = count(*) AS populated
FROM ncaa_football.main.current_standings
WHERE division = 'FBS';

-- The latest AP poll ranks 25 teams.
SELECT count(*) = 25 AS ranked
FROM ncaa_football.main.current_rankings
WHERE poll_id = 1 AND rank IS NOT NULL;

-- Indiana beat Miami 27-21 in the 2025 national championship game.
SELECT home_team_name, home_score, away_team_name, away_score
FROM ncaa_football.main.game_summary(401769076);
```

## Documentation

- **[Orchard: vgi-ncaa-football](https://query.farm/products/orchard/connectors/ncaa-football/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/ncaa-football/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
