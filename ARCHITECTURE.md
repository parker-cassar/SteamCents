# How SteamCents fits together

```
Steam app list ──> catalog (daily) ──> apps
Steam prices ────> sweep (always on) ─> price_observations
Steam store ─────> store collector ──> reviews, tags, artwork      private
                                             │
                                             v
                              one finished summary row per app     private
                                             │
                                             v
                                API ──> website                    private
```

One two-core ARM server holds Postgres, the collectors and the API. The website
is Next.js on Vercel. There is no cache server, queue service or search cluster.
Postgres does all three jobs at this size.

## The queue is an index

There is no queue table. Every app has a `next_due_at`, and the next batch is the
hundred apps with the oldest one:

```sql
SELECT appid FROM apps
WHERE delisted_at IS NULL AND next_due_at <= now()
ORDER BY next_due_at, appid LIMIT 100
```

A partial index on `next_due_at` answers that without reading the table. New apps
start at `epoch`, so they sort first without `NULLS FIRST`, which a plain index
cannot serve.

One process works the queue, because the limit is requests per address and not
work per process. A second worker would only share the same ten requests a minute.
So there is no row locking either.

After each batch every app gets a tier and a new due time:

| tier | who | again after |
| --- | --- | --- |
| hot | price moved in the last 14 days | 2 hours |
| normal | priced and quiet | 12 hours |
| slow | free, unpriced, or Steam keeps not answering | 3 days |

During a store-wide sale the hot tier grows past a third of the catalog and wants
slightly more than the rate limit allows. Checks run a bit late then, and the
oldest due still goes first.

## Only changes are stored

`price_observations` gets a row when the currency, list price, sale price or
discount differs from the last row. `apps.last_checked_at` is stamped either way,
otherwise an app that never changes would block the front of the queue.

The catch is that a row stops being a sample. It is the start of a stretch of
time, so averaging rows gives nonsense: a one-day sale would count as much as
three months at full price. Everything built on top weights a price by how long
it was in effect.

The first observation of an app is not a change. Counting it as one put the whole
catalog in the hot tier once (`005_real_changes.sql` cleans that up).

## No price is an answer

Steam has three ways of not giving a price, and they mean different things:

- `success: true, data: []`: the app has no price. Slow tier, no failure counted
- `success: false`: no store page. Counts as a failure
- the appid is missing from the answer: same, counts as a failure

After five failures in a row an app is parked in the slow tier, so a few hundred
dead appids cannot eat the request budget. One good answer resets it.

## When things go wrong

- 5xx, timeouts and the HTML error pages Steam sometimes serves: four tries with
  a doubling wait
- 429: not retried in place. The whole sweep slows down, for as long as
  `Retry-After` says, up to five minutes
- a batch is one transaction, so a crash loses at most that batch and those apps
  are still due
- SIGTERM finishes the batch in flight, closes the run and exits
- every run is a row in `sweep_runs` with a heartbeat, counts and why it ended

## The app list

Once a day `catalog` pulls the full list and diffs it against `apps` through a
temp table. Apps that are gone get a `delisted_at` and keep their history, nothing
is ever deleted. If Steam hands back fewer than 90% of the apps already live, it
refuses to write and records a `guard` run, because a short answer is far more
likely than a tenth of the store vanishing overnight.

## What it does not know

- nothing before 2026-08-21, when it started
- US prices only
- a change is dated when a check saw it, so a time can be off by the gap between
  two checks
