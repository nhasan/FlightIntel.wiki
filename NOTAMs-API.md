# NOTAMs: API (FlightIntel-api)

[nhasan/FlightIntel-api](https://github.com/nhasan/FlightIntel-api) is a small
Express service that answers the app's NOTAM and D-ATIS requests from the
database. It runs as the `flightintel-api` container behind the `swag` HTTPS
reverse proxy. See the [overview](NOTAMs) for how it fits with the rest.

## `GET /notams/{location}`

```
GET https://api.flightintel.com/notams/TTN
```

`location` is the FAA identifier, as the app has it: `TTN`, `ORD`, a navaid's
ident. Not the ICAO form (`KTTN` returns an empty list).

The answer is a JSON list, one object per NOTAM:

| Field | From column | Example |
|---|---|---|
| `classification` | `classification` | `DOM` |
| `notamID` | `notamid` | `12/325` |
| `xovernotamID` | `xovernotamid` | `A5421/26`, the ICAO twin |
| `location` | `locationdesignator` | `ORD` |
| `text` | `notamtext` | `RWY 10L/28R CLSD` |
| `effectiveStart`, `effectiveEnd` | `validfromtimestamp`, `validtotimestamp` | ISO 8601, UTC; `effectiveEnd` null for PERM |
| `estimatedEnd` | `validtoestimated` | `Y` or `N` |
| `issued`, `lastUpdated` | `issuedtimestamp`, `updatedtimestamp` | ISO 8601, UTC |
| `schedule` | `schedule` | `SAT 1730-2359` |
| `affectedFIR`, `selectionCode`, `traffic`, `purpose`, `scope` | the Q-line columns | `ZAU`, `QMRLC`, `IV`, `NBO`, `A` |
| `minimumFL`, `maximumFL`, `radius` | the Q-line columns | `"000"`, `"999"`, `"5"`, as strings |
| `coordinates` | `coordinates` | `4158N08754W` |
| `icaoText` | `icaotext` | the whole NOTAM in ICAO format |

A database error answers 500 with `{"error": "…"}`.

### Which NOTAMs

The query returns, from `notams`:

- NOTAMs **at the location**: domestic and FDC NOTAMs whether or not they
  have an ICAO twin, and others (such as `INTL`) only when they have none. So
  a domestic NOTAM and its linked ICAO twin show once, as the domestic one
  naming its twin. This is why `nms-client` pairs twins after change polls
  (see [cross-over pairing](NOTAMs-Data-Pipeline#cross-over-pairing)).
- NOTAMs **at other locations** whose twin's accountability is this
  location's ICAO form;
- that haven't ended, aren't a cancelling NOTAM's text (`NOTAMC`), and are
  `ACTIVE`;

ordered by end, latest first. The app sorts them its own way.

### Compatibility

The answer is still the plain list the app has always read. Fields added
later use the names the app's `Notam` class already had (`lastUpdated`,
`schedule`, `affectedFIR`, `selectionCode`, `traffic`, `purpose`, `scope`,
`minimumFL`, `maximumFL`, `radius`); the numbers come as strings, which its
adapter reads (`"000"` is 0). Older apps skip the fields they don't know
(`coordinates`, `icaoText`) and, for a NOTAM that has changed, append
"UPDATED: …" as their screen always did when `lastUpdated` was given.

## `GET /datis/{location}`

The airport's current D-ATIS, from the `datis` table that the D-ATIS client
(`atis` container) keeps.

## Implementation

| | |
|---|---|
| Runtime | Node 26 (the latest LTS), image `node:26-alpine` |
| Libraries | Express 5.3, pg 8.23, config 5.0 |
| Version | 1.2.0 |
| Image | `pr0t0n/flightintel-api`, tags `1.2.0` and `latest` |
| Database | Postgres as the `api` user, a member of `pg_read_all_data`, so it reads every table, new ones included, without grants |
| Settings | `config/default.json` in the image has empty values; the server mounts its real one over `/app/config` |

The files: `app.js` starts Express and mounts the routes; `notams.js` and
`datis.js` each hold a route and a database pool, which connects on first use.

CI (`.github/workflows/check.yml`) runs on every pull request and push to
`main`, on Node 26: `npm ci`, a parse check of every `*.js` file, and loading
the route modules, which catches a broken `require` without a database.
