# DC Trip Sync, State Schema

The skill stores sync state at `~/.dc-trip-sync/state.json`. One entry per detected
trip, keyed by a stable trip key: the trip doc path if the user keeps one, or, when
there is no doc, `<destination-city>:<start-date>` (for example `lisbon:2026-09-14`).

```json
{
  "trips": {
    "lisbon:2026-09-14": {
      "legs": [
        {
          "city": "Lisbon",
          "start": "2026-09-14",
          "end": "2026-09-21",
          "dcTripId": "trip_abc123",
          "pushStatus": "pushed",
          "lastEnriched": "2026-09-01"
        }
      ]
    }
  }
}
```

- `city`, `start`, `end`: the resolved leg. `start` and `end` are ISO dates.
- `dcTripId`: the DC trip ID, or `null` before a successful push.
- `pushStatus`: one of `pending`, `pushed`, `failed`. A `failed` or `pending` leg is
  what a retry re-pushes.
- `lastEnriched`: ISO date of the last enrichment, or `null` if never enriched.
  Drives the 7-day staleness check.

The skill is the sole writer of this file. Create `~/.dc-trip-sync/` if it does not
exist. On a missing or unreadable file, treat state as empty (no trips recorded).

## Event history cache

The skill also keeps `~/.dc-trip-sync/event-history.json` for the shared-event-history
check: the user's past DC in-person events mapped to their attendee userID sets, plus
a `builtAt` ISO date. It is rebuilt when missing or older than 30 days. It is a
performance cache, not source of truth, and can be deleted safely.

```json
{
  "builtAt": "2026-09-01",
  "events": {
    "DCMEX 2026": ["3439", "1673", "4064"],
    "DCBKK 2025": ["3439", "2871"]
  }
}
```
