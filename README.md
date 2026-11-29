# nyceats-data

Public-data repository for the NYCEats iOS app. Serves static JSON over
GitHub Pages so the app can refresh event listings without an App Store
release.

## What's published

| Path | URL | Read by | Schema |
| --- | --- | --- | --- |
| `docs/v2/events.json` | https://pradygn.github.io/nyceats-data/v2/events.json | NYCEats 1.2.1 and later | v1 events envelope, full feed |
| `docs/v1/events.json` | https://pradygn.github.io/nyceats-data/v1/events.json | NYCEats 1.2.0 and older | v1 events envelope, legacy view |

The `docs/` folder is published by GitHub Pages. The path segment names which
app builds read the file:

- `/v2/` is the full feed. NYCEats 1.2.1 folds each multi-day event into one
  card per month.
- `/v1/` is the same feed, slot for slot, for builds that draw one card per
  row.

Since 2026-11-28 (EP00.T78 in the main repo) every upcoming row of an event
with two or more days in one month reads `2026-11-27` in `/v1/`, so those builds
hide it instead of drawing a card per day. NYC Restaurant Week is left alone,
since 1.2.0 already folds it. Rows keep their slots in both files, because the
app keys saved events by position.

## Schema (v1)

```jsonc
{
  "schema_version": 1,
  "generated_at": "2026-05-24T22:30:00Z",  // ISO 8601 UTC; powers "Updated Nm ago" in the app
  "ttl_seconds": 600,                       // soft expiry (informational; ETag is authoritative)
  "events": [
    {
      "event_id": 1,                        // integer; stable across publishes
      "event_date": "2026-01-20",           // free-form per AppEvent.parseSortDate
      "event_name": "NYC Restaurant Week",
      "event_desc": "Citywide prix-fixe …",
      "event_location": "Various …",
      "more_info": "official page: https://www.nyctourism.com/restaurant-week/"
    }
  ]
}
```

Field names match the `AppEvent` Swift struct 1:1, so the JSON path reuses
`AppEvent.parseSortDate` and `AppEvent.extractURL` unchanged.

## How updates flow

The source-of-truth CSV lives in the main NYCEats repo at
`NYCEats/NYCEats/Resources/2026_food_events.csv`. The publisher script
`tools/publish_events.py` (also in that repo) reads the CSV, validates each row,
and writes JSON to:

1. `NYCEats/NYCEats/Resources/events_fallback.json` — the bundled offline copy
   shipped with the next iOS build.
2. `../nyceats-data/docs/v2/events.json` — the full feed.
3. `../nyceats-data/docs/v1/events.json` — the legacy view of the same rows.

After running the publisher, commit and push this repo, and GitHub Pages
serves the update within about 60 seconds.

Typical workflow:

```bash
# In the main NYCEats repo:
uv run tools/publish_events.py

# Then in this repo:
git -C ../nyceats-data add docs/v1/events.json docs/v2/events.json
git -C ../nyceats-data commit -m "events: <one-line change>"
git -C ../nyceats-data push origin main
```

## Validation

Every push to `main` runs the workflow at `.github/workflows/validate.yml`.
It parses both feeds, checks their keys and types, and checks that v1 and v2
hold the same events in the same slots. A typo'd direct web-UI edit therefore
fails CI rather than serving a broken payload to clients.
