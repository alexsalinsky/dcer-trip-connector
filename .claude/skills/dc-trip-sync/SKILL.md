---
name: dc-trip-sync
description: Use when planning travel, when a trip doc or note is created or changed, or when flight or hotel events appear on the calendar. Syncs the trip to Dynamite Circle and enriches the destination with DC members to meet, events, and the regional chapter.
---

# DC Trip Sync

Detect a planned trip, suggest pushing it to Dynamite Circle (DC), and enrich the
destination with the DC members worth meeting, events in town, and the regional
chapter.

Requires the `dc` MCP server (the `dynamitecircle` client). See the repo README for
one-time setup. The skill never calls the DC API directly; it goes through that
server. If the DC tools are not available, tell the user the `dc` MCP server is not
loaded and stop.

## When this runs

**Triggers** (how the skill starts):
- The user mentions travel in conversation ("I'll be in Lisbon in March"). The
  assistant matches this skill's description and invokes it.
- The user invokes the skill directly ("sync my trip to DC").

The skill does not watch the calendar or files in the background. Once it is
running, it reads the trip details from whatever is available: what the user said,
a trip doc the user keeps, or flight and hotel events on a calendar the assistant
can access (see step 1). Background or scheduled detection is a separate setup the
user adds themselves; it is not part of this skill.

The push is always suggested, never automatic. Nothing reaches DC without explicit
user confirmation.

## Workflow

### 1. Resolve the trip

A trip needs a destination city and a date range per leg. One trip may have several
legs (cities); treat each leg as its own DC trip.

Resolve by source:
- **Trip doc** (if the user keeps one): parse it. If a city or date is ambiguous,
  check the calendar for flight and hotel events covering the window (flight events
  carry airport codes; hotel events carry locations).
- **Calendar**: derive the city from the flight destination airport or hotel
  location, and the dates from the events.
- **Conversation**: use the city and dates the user stated.

If a city or date cannot be resolved from any source, ask the user. Never guess.

### 2. Check state and dedup

Read the state file at `~/.dc-trip-sync/state.json` (see `reference/state-schema.md`).
If a leg is already recorded as `pushed` with no change to city or dates, do not
suggest it again. The same trip may be detected from more than one source; dedup
against the state file so it is suggested once.

### 3. Suggest

Tell the user the trip was detected and ask whether to push it to DC. Wait for
explicit confirmation. If they decline, record nothing and stop.

### 4. Push

On confirmation, for each leg:
- Get a Google Place ID for the city with `places-search --q "<city>"`.
- **Duplicate guard**: list existing DC trips (`trips`). If one already matches the
  same city and overlapping dates, adopt its trip ID into the state file instead of
  creating a new one.
- If no match, create the trip: `trip-create --start-date YYYY-MM-DD
  --end-date YYYY-MM-DD --place-id <id>`.
- If the leg is already in the state file with a different city or date, update it
  with `trip-update`.
- **Verify the write**: after every create or update, read the trip back by ID
  (`trip <tripID>`) and confirm it exists with the expected city and dates. Only
  mark a leg `pushed` once the read-back confirms it. If the read-back does not
  confirm the trip, mark the leg `failed`, tell the user plainly, and do not report
  success.
- Record the DC trip ID, city, dates, and `pushStatus` in the state file. If a leg
  fails, mark it `failed`; a retry re-pushes only `failed` or `pending` legs.

### 5. Enrich

Enrichment runs automatically after a successful push, with no separate prompt: it
is read-only, so push is the only confirmation gate. On a refresh, call
`trip-refresh <tripID>` first so DC rebuilds its discovery cache. For each pushed
leg, gather:

- **Discovery**: `trip-discovery <tripID>`. DC returns a ranked top-10 of DCers to
  meet, the full pool in town, overlapping trips, and events in town. Note each
  person's `reason` (`visiting` = on a trip there, with a window in `detail`;
  `local` = the destination is their home chapter) and `detail`.
- **Chapter and members**: `chapter <place-id>`. Use the rich `members` array
  (`currentLocation`, `locations`, `revenue`, `teamSize`, `bizName`,
  `bizDescription`, `bizIndustry`, `expertise`, `goal`, `hobbies`, `socials`) for
  ranking and presence; it is far better than discovery's thin profile. Surface the
  chapter URL. The DC API does not expose the chapter's discussion thread or
  WhatsApp group, so note that both are reached from the chapter page.
- **Overlapping DC events**: if a DC event falls within the trip window (for example
  DCMEX during a Mexico City trip), pull its attendees with `event-attendees`. Those
  attendees are confirmed in town for the event.
- **Shared event history**: check whether each surfaced person attended past DC
  in-person events the user also attended. Use a cached lookup, not a fresh pull.
  Maintain `~/.dc-trip-sync/event-history.json`: the user's past events (from their
  `tickets`) mapped to attendee userID sets, plus a `builtAt` date. Build or rebuild
  it when missing or older than 30 days via `tickets` then `event-attendees` for
  each past event. Once cached, the per-person check is a free set lookup. Annotate
  anyone who shares a past event ("you both attended DCMEX 2025").
- **Junto**: if the destination has a DC chapter, plan to suggest the user organize
  a junto there (a small DC peer meetup). A suggestion in the output, not an API
  action.

Treat any expected field that is missing as best-effort: omit it and continue.
Never crash on a missing field.

### 6. Classify presence

DC's discovery mixes people genuinely traveling to the destination with home-chapter
members who may be elsewhere. For each surfaced person, make a reasonable best guess
at whether they will be in town during the trip and label it. The guess does not
have to be perfect, and the skill never refuses to estimate:

- **Confirmed**: `reason: visiting` with a window overlapping the trip, or an
  attendee of a DC event in the trip window.
- **Likely there**: `reason: local` and `currentLocation` is the destination.
- **Likely away**: `reason: local` and `currentLocation` is elsewhere.
- **Probably around (unverified)**: `reason: local` and `currentLocation` is blank.

Do not trust DC's `overlapDays` for `local` people; it counts a home member as
overlapping the whole trip regardless of where they actually are.

### 7. Re-rank against the match profile

If a match profile is configured (a markdown file describing the user's interests,
ideal client, and friend-fit qualities; see `reference/dc-match-profile.template.md`),
re-rank against it using the rich chapter `members` data (business, revenue, team
size, expertise), not discovery's thin profile:
- Judge each person on three lenses: shared topic, potential client, potential
  friend. Give each a short reason.
- Apply any exclusion the profile defines (for example, a business too small to be a
  realistic client).
- Order by fit within each presence group.

If no match profile exists, skip the re-rank: surface DC's own ranked picks and
"why to meet" paragraphs, still grouped by presence.

### 8. Write output

- **If the user keeps a trip doc**: write or replace a `DC Connections` section per
  city in it.
- **Otherwise**: write the same content as a chat reply.

Format is in `reference/output-format.md`. Group people by presence label so the
user knows who is a safe plan and who needs a verifying glance. Date-stamp the
enrichment. If a trip's enrichment is older than roughly 7 days, note it is stale
and offer to refresh.

### 9. Update state

Write the state file after each push and enrichment. The skill is the sole writer
of the state file.

## Rate limits

The DC community tier allows 10 calls per minute and 300 per day. Before a run,
check the `X-RateLimit-Daily-Remaining` value the client surfaces. If fewer than 20
calls remain, defer and tell the user. Pace calls so a single enrichment (5 to 15
calls) does not breach the per-minute limit; on a `429`, back off and resume.

## Reference

- `reference/state-schema.md` - the state file shape.
- `reference/output-format.md` - the `DC Connections` output format.
- `reference/dc-match-profile.template.md` - optional match-profile template.
