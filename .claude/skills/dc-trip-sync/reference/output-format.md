# DC Trip Sync, Output Format

People are grouped by presence (see the skill's classify-presence step) so the
reader can tell who is a safe plan from who needs a verifying glance.

## Trip doc

If the user keeps a trip doc, write or replace a `DC Connections` section per city
in it. Replace any existing section for the same city rather than appending a
duplicate.

```markdown
## DC Connections: Lisbon (Sep 14-21)
_Enriched 2026-09-01. Refresh suggested after 7 days._

### Confirmed there during your dates
- **[Jane Doe](https://dc.dynamitecircle.com/profile/JaneDoe)** - VP of Operations
  at a 600-person logistics firm. Potential client. Visiting Sep 10-24.
  Shared DC events: DCMEX 2026.

### Home-based here (verify they are around)
- **[Marco Ruiz](https://dc.dynamitecircle.com/profile/MarcoRuiz)** - bootstrapped
  founder, trail runner. Potential friend. Home chapter Lisbon; current location
  blank, so probably around but unverified.

### DC events during your trip
- **A DC event in town** - dates. Attendees confirmed in town are tagged above.

### Regional
- DC <city> chapter: <member count> members, <upcoming trips> upcoming trips. <chapter URL>
- The chapter has a member thread and a WhatsApp group, both reached from the chapter page (the API does not return them directly).
- Junto: <city> has a DC chapter, so consider organizing a junto, a small DC peer meetup, while you are there.
```

## Per-person line

- The name is a markdown link to the person's DC profile URL.
- Include the matched lens (potential client, potential friend, or shared topic) and
  a short reason.
- State the presence guess: a visiting window, or "home chapter <city>" with a
  current-location read, or event-attendee status.
- If the person attended past DC events the reader also attended, append
  "Shared DC events: ...". Omit when there is no shared history.

## Presence groups

Use whichever of these groups have people, in this order:

- **Confirmed there during your dates** - visiting with an overlapping window, or an
  attendee of a DC event in the window.
- **Home-based here (verify they are around)** - `reason: local`. Note the
  current-location read: likely there, likely away, or unverified.

Order by match fit within each group.

## No trip doc

Write the same structure as a chat reply instead of into a file. Keep the presence
groups. If no match profile is configured, omit the potential-client and
potential-friend labels and surface DC's own ranked picks and "why to meet"
paragraphs plainly.
