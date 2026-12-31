# SteamCents, the public part

[steamcents.com](https://steamcents.com) tells you if a Steam game is actually a good price right now. This repo is the part that feeds it: the collector that checks the US price of every app on Steam around the clock and remembers what each one really cost.

The website, the API, the price verdicts and the server setup live in a private repo. What is here is the real code from production with its real history, copied over by a script. How the whole thing fits together is in [ARCHITECTURE.md](ARCHITECTURE.md), and there are live numbers at [steamcents.com/engineering](https://steamcents.com/engineering).

## How prices are collected

The store API throttles by IP. The usual number is ~200 requests per 5 minutes.
I batch `appdetails` at 100 appids per call and run 10 req/min to stay under
that, which is 60k checks an hour. Back off on 429s.

Apps are rechecked on a tier: 2 hours if the price moved in the last two weeks,
12 hours if it is priced and quiet, 3 days if Steam reports no price at all.
Never-checked apps go first. Cadences live in `TIER_HOURS` in `steamprice/config.py`.

A row only gets written when the currency, list price, sale price or discount
differs from the last one. On Dec 30 2026 that was 828,133 rows for 111.6M
checks, about 99.3% fewer than a snapshot per check, with 0 429s.

About a third of the catalog has no price (free games, videos, hardware, most
DLC). Steam says so with `{"success": true, "data": []}`, which is a real answer
and not a failed request.

## Run it

```bash
cp .env.example .env   # add STEAM_WEB_API_KEY
docker compose up -d
pip install -r requirements.txt

python3 -m steamprice.catalog migrate
python3 -m steamprice.catalog
python3 -m steamprice.sweep --once   # or drop --once to leave it running

python3 -m steamprice.sweep --status   # runs, heartbeat, tiers, parked appids
python3 -m steamprice.catalog --status # last five syncs and what they changed
```

Get a free Web API key at https://steamcommunity.com/dev/apikey

Tests want the Postgres from `docker compose` and make their own database in it:

```bash
PYTHONPATH=. python3 -m pytest -q
```

## Layout

```
steamprice/sweep.py      the loop: claim, fetch, compare, write, reschedule
steamprice/schedule.py   which tier an app belongs to and when it is due
steamprice/steam.py      talking to Steam, retries, reading its answers
steamprice/catalog.py    daily sync of the app list
steamprice/db.py         connection and migrations
migrations/              the tables behind it
tests/                   sweep, schedule, catalog and a recorded Steam answer
```

Migrations are numbered with the private repo, so there are gaps here.
