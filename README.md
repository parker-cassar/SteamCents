# SteamCents (public)

[steamcents.com](https://steamcents.com) checks if a Steam game is a good price right now. This repo is the part that checks prices and stores the history. The site, API, scoring, and server are in a private repo.

See [ARCHITECTURE.md](ARCHITECTURE.md) for how it fits together. Live numbers are at [steamcents.com/engineering](https://steamcents.com/engineering).

## How it collects prices

Steam's store API rate limits by IP. Around 200 requests per 5 minutes is the usual number. This batches `appdetails` at 100 appids and runs at 10 requests per minute to stay under that. It backs off on 429s.

Recheck timing:

- 2 hours if the price moved in the last two weeks
- 12 hours if it's priced and quiet
- 3 days if Steam says there's no price

Never-checked apps go first. The cadences are in `TIER_HOURS` in `steamprice/config.py`.

It only writes a row when the currency, list price, sale price, or discount changes. On Dec 30 2026 that was 828k rows from 111.6M checks. About 99.3% fewer writes, and 0 429s.

About a third of the catalog has no price (free games, videos, hardware, most DLC). Steam returns `{"success": true, "data": []}` for those. That's a real answer, not a failed request.

## Run it

```bash
cp .env.example .env
# add STEAM_WEB_API_KEY
docker compose up -d
pip install -r requirements.txt

python3 -m steamprice.catalog migrate
python3 -m steamprice.catalog
python3 -m steamprice.sweep --once
# drop --once to leave it running

python3 -m steamprice.sweep --status
python3 -m steamprice.catalog --status
```

Free Web API key: https://steamcommunity.com/dev/apikey

Tests use the Postgres from docker compose and make their own database:

```bash
PYTHONPATH=. python3 -m pytest -q
```

## Layout

```
steamprice/sweep.py      the loop
steamprice/schedule.py   which tier an app is in and when it's due
steamprice/steam.py      talking to Steam
steamprice/catalog.py    daily app list sync
steamprice/db.py         connection and migrations
migrations/              the tables
tests/                   sweep, schedule, catalog, and a recorded Steam answer
```

Migrations are numbered against the private repo so there are gaps here.
