# NOTAMs: data pipeline (nms-client)

[nhasan/nms-client](https://github.com/nhasan/nms-client) is a small Kotlin
service (JVM 21) that keeps the `notams` table in step with the FAA's NOTAM
Management Service (NMS). It runs as the `nms` container on the server. See
the [overview](NOTAMs) for how it fits with the rest.

## The NMS API

| | |
|---|---|
| Production | `https://api-nms.aim.faa.gov` (the default) |
| Staging | `https://api-staging.cgifederal-aim.com` |
| Specification | NMS-API OpenAPI 1.0.18 |

- **Authentication:** OAuth 2 client credentials. `POST /v1/auth/token` with
  the client ID and secret as Basic authentication returns a bearer token good
  for about 30 minutes. nms-client renews it 5 minutes before it expires, and
  once more if NMS rejects it (401).
- **Full load:** `GET /nmsapi/v1/notams/il?allowRedirect=true` gives every
  current NOTAM as gzipped AIXM 5.1. NMS hands the file over from
  `/nmsapi/v1/content/{token}`, by a redirect or by naming it in a JSON reply,
  and that endpoint needs the bearer token too. The token is only ever sent
  to NMS's own host, never to another, such as a signed storage URL.
- **Changes:** `GET /nmsapi/v1/notams?lastUpdatedDate=…` with the header
  `nmsResponseFormat: GEOJSON` gives the NOTAMs changed since then, for up to
  24 hours back.
- **Limits:** in production, a change poll at most every 3 minutes and a full
  load at most once a day; in staging, one request a second. nms-client
  spaces every request at least 1.1 seconds apart, and retries network and
  server errors up to three times, waiting 2 seconds and doubling.

## Each run

`nms-client` runs one sync, sleeps for the poll interval (5 minutes), and
repeats. Each sync:

```mermaid
flowchart TD
    start([Sync]) --> plan{What's due?}
    plan -- "no full load yet,<br/>or 24 h since the last,<br/>or last poll over 23 h ago" --> full["Full load:<br/>stream AIXM into a staging table,<br/>swap it in"]
    plan -- otherwise --> poll["Change poll:<br/>changes since the last poll, less 1 min,<br/>upserted"]
    plan -- "a full load is needed<br/>but not yet allowed" --> wait[Wait, logging why]
    poll --> pair["Pair domestic NOTAMs<br/>with their ICAO twins,<br/>give them their twin's Q-line"]
    full --> clean
    pair --> clean
    wait --> clean
    clean["Remove ended and cancelled NOTAMs,<br/>and any at skipped locations"] --> log["Log one summary line"]
```

- **Full loads** happen when there's none yet, every 24 hours, or when the
  last change poll is more than 23 hours ago, as NMS keeps only 24 hours of
  changes. Never two within 24 hours: if one is needed but not yet allowed,
  the changes NMS does keep are taken, and the next full load fills in the
  rest.
- **A failed full load** waits a day too, from nms-client 1.3.0, as it may
  count against NMS's limit: none is tried within 24 hours of the last tried,
  nor of the last that worked. Only while no NOTAMs have ever been loaded is
  a failed one tried again after an hour. Each try is noted in
  `nms_sync_state` before NMS is asked, so a restart remembers it. (Before
  1.3.0 a failed one was retried hourly, which on 13 Dec 2026 meant five
  failed full loads against production; see below.)
- **The full load** is read as a stream into a temporary table, in batches of
  500, then swapped in within one transaction, so readers see the old NOTAMs
  until it commits. A load with fewer than half the NOTAMs held is refused, as
  the sign of a broken download, and the NOTAMs held are kept.
- **Details are kept** across the swap, from nms-client 1.3.0. The full load
  gives no ICAO text, and a Q-line mostly for ICAO NOTAMs only, so before the
  swap a NOTAM keeps any detail a change poll stored for it that the load
  lacks, while its text is the same. Then a domestic NOTAM without a Q-line
  takes its ICAO twin's, the twin it names by `xovernotamid` and
  `xovernotamaccountability`; change polls do the same after pairing. On
  13 Dec 2026, 3,159 domestic NOTAMs gained a Q-line that way.
- **Change polls** ask for the changes since the last poll less a minute's
  overlap, so a NOTAM updated as the last poll ran isn't missed. Each NOTAM is
  inserted or updated by its NMS ID, unless the copy held is newer
  (`updatedtimestamp`). A canceled NOTAM comes back with its
  `cancelationDate`, which becomes its end, so the clean-up removes it.
- **Clean-up** deletes NOTAMs that ended before now and those that aren't
  `ACTIVE` (cancelling NOTAMs, type C), then those at skipped locations.
  NMS's full load includes ended NOTAMs too; this removes them.

### Cross-over pairing

A domestic NOTAM that's also issued in ICAO form (ORD's `12/325` and
`A5421/26`, both "RWY 10L/28R CLSD") is linked to its twin by
`xovernotamid` and `xovernotamaccountability`, each naming the other. The API
uses that link to show the pair once, as `12/325 (A5421/26)`.

The full load gives the link; change polls don't, and nothing in them names
the twin. So after each change poll, nms-client pairs a `DOM` and an `INTL`
NOTAM, neither linked yet, at the same location, with the same text and the
same start and end, writing each one's number and accountability into the
other, as the full load would. The ICAO twin's text may be led by the location (`ANC NAV ILS RWY 07R CAT II NA`), as NMS writes many; from 1.3.1 that matches too. Only one-to-one matches are paired, so NOTAMs
that merely look alike never are. FDC NOTAMs, worded differently from their
twins, wait for the next full load. A link once made is kept when a later
change poll updates the NOTAM.

## Reading the two formats

| | Full load (AIXM 5.1) | Change polls (GeoJSON) |
|---|---|---|
| NMS ID | `NMS_ID_<n>` in `AIXMBasicMessage gml:id` | `NMS_ID_<n>` in `notam.id` |
| Text | `event:text` | `text` |
| NOTAM number | built from series, number, year and issue time, per classification: `07/144`, `6/3003`, `A0332/26`, `SW0012` | `number`, as NMS formats it |
| Classification | `fnse:classification` | `classification` |
| Times | the event's valid time, else `effectiveStart`/`End` | `effectiveStart`, `effectiveEnd` or, when sooner, `cancelationDate` |
| Estimated end | `indeterminatePosition="unknown"`, or EST | `estimated: "True"` |
| Cross-over link | `fnse:xovernotamID`, `fnse:xoveraccountID` | not given; paired as above |
| Schedule (item D) | `event:schedule` | `schedule` |
| Q-line | `event:affectedFIR`, `selectionCode`, `traffic`, `purpose`, `scope`, `minimumFL`, `maximumFL`, `coordinates`, `radius` | the same names, some spelled `affectedFir`, `minimumFl`, `maximumFl` |
| ICAO text | the ICAO translation's `event:formattedText` | the ICAO `notamTranslation`'s `formattedText` |

- **Classifications** are stored short, as the table always had them: `DOM`,
  `INTL`, `MIL`, `LMIL`, `FDC`, whether NMS spells them out (`DOMESTIC`) or
  not.
- **Text** is decoded: NMS leaves character references in it (`O&apos;HARE`),
  some escaped twice (`405&amp;#8209;681`), so they're decoded until nothing
  changes. Zero-width spaces are dropped, and references to 128–159 are read
  as Windows-1252 (`&#146;` is ’).
- **ICAO text** is decoded the same way, with plain newlines and no spaces at
  the ends of lines.
- **The Q-line:** NMS often leaves parts of it out of its fields while the
  ICAO text gives it whole (`Q) KZAU/QMRLC/IV/NBO/A/000/999/4158N08754W005`),
  so a missing part is taken from there.
- **Skipped messages:** a few NOTAMs, mostly foreign military, have their text
  only in an HTML translation; they're skipped, as fns-client skipped them.
- **HTML translations** hold XHTML in their `formattedText`. nms-client 1.2.0
  read it with `getElementText`, which fails on child elements, so every full
  load failed from its deploy until 1.2.1 (13 Dec 2026), which reads text
  with its children's and passes the HTML over.
- **What production's full load carries** (13 Dec 2026): 49,534 of 72,383
  NOTAMs had a Q-line, nearly all international and military NOTAMs, few
  domestic ones; none had ICAO text. ICAO text comes only from change polls.

## Tables

### `notams`

The columns fns-client created, filled the same way, then nms-client's own,
added to an existing table at start-up.

| Column | Type | Holds |
|---|---|---|
| `fnsid` | bigint, primary key | the number in the NMS ID |
| `notamid` | varchar(12) | the NOTAM as pilots know it: `12/325`, `6/3003`, `A5421/26` |
| `classification` | varchar(4) | `DOM`, `INTL`, `MIL`, `LMIL`, `FDC` |
| `locationdesignator` | varchar(12) | the location: `ORD` |
| `icaolocation` | varchar(12) | its ICAO form: `KORD` |
| `notamaccountability` | varchar(12) | the office accountable: `ORD`, `KORD`, `FDC` |
| `notamtext` | text | the text, decoded |
| `issuedtimestamp`, `updatedtimestamp` | timestamp, UTC | issued, last changed |
| `validfromtimestamp`, `validtotimestamp` | timestamp, UTC | in effect from, until; no end for PERM |
| `validtoestimated` | varchar(1) | `Y` when the end is an estimate |
| `status` | varchar(12) | `ACTIVE`, or `CANCELLED` for a cancelling NOTAM |
| `xovernotamid`, `xovernotamaccountability` | varchar(12) | the twin's number and accountability |
| `correlationid` | bigint | -1, as fns-client stored for full loads |
| `aixmnotammessage` | xml | null; nothing reads it |
| `storedtimestamp` | timestamp, UTC | when it was stored |
| `schedule` | text | item D, as NMS gives it: `SAT 1730-2359`, or `Daily:1100-0001~DLY 1100-0001` |
| `affectedfir`, `selectioncode`, `traffic`, `purpose`, `scope` | text | the Q-line's FIR, Q-code, traffic (`I`, `V`, `IV`), purpose and scope |
| `minimumfl`, `maximumfl` | text | the lower and upper flight levels: `000`, `999` for all |
| `coordinates`, `radius` | text | the centre and radius in NM: `4158N08754W`, `5` |
| `icaotext` | text | the whole NOTAM in ICAO format |

### `nms_sync_state`

One row: `last_poll` and `last_full_load`, when each last began, and from
1.3.0 `last_full_load_attempt`, when a full load was last tried, whether it
worked or not. Deleting the row makes the next run a full load.

## Settings

All from the environment, which on the server is `nms-client/nms.env`.

| Variable | Default | |
|---|---|---|
| `NMS_CLIENT_ID`, `NMS_CLIENT_SECRET` | | From the FAA, for the environment in `NMS_BASE_URL` |
| `NMS_BASE_URL` | production | Staging: `https://api-staging.cgifederal-aim.com` |
| `NMS_POLL_MINUTES` | 5 | At least 3, production's limit |
| `NMS_FULL_LOAD_HOURS` | 24 | At least 24 |
| `DB_URL` | `jdbc:postgresql://postgres:5432/postgres` | |
| `DB_USER` | `postgres` | |
| `DB_PASSWORD` | | |
| `NMS_SKIP_LOCATIONS` | | Locations whose NOTAMs are left out, FAA or ICAO, comma-separated. Used against staging, whose JFK, PHX, ZAB, PND and HCT held test NOTAMs; production needs none |
| `NMS_LOG_LEVEL` | `INFO` | `TRACE`, `DEBUG`, `INFO`, `WARN` or `ERROR` |
| `NMS_LOG_DIR` | | A folder for log files, as well as the console |
| `NMS_LOG_KEEP_DAYS` | 14 | Days of rotated log files to keep |

`nms-client --once` syncs once and exits, failing if the sync fails: handy for
trying new credentials.

## Logging

Each sync logs one line at `INFO`:

```
INFO Syncer - Changes since 2026-12-12T16:23:06Z: 42 changed, 42 stored, 4 paired with ICAO twins; removed 19 ended; 65,415 held; took 3.1 s
INFO Syncer - Full load (<why>): <n> stored (<n> with a Q-line, <n> with ICAO text), <n> unreadable; removed <n> ended; <n> held; took <s> s
```

`DEBUG` adds each NOTAM a change poll brings, leaves out or removes, by
number and location, and each request to NMS with its status and time (the
content token cut from the path). Token renewals, retries and failures are
logged at every level.

Logs go to the console, which Docker keeps. With `NMS_LOG_DIR` they also go
to `nms-client.log` there, rolled over daily (UTC) and at 10 MB; old files are
compressed, those older than `NMS_LOG_KEEP_DAYS` are deleted, and they take
200 MB at most.

## Tests

`./gradlew test` runs the parsers against NMS samples (the FAA's, and real
staging responses), and the sync against an embedded Postgres and a fake NMS:
full loads, change polls, tokens, limits, clean-up, cross-over pairing, text
decoding, the detail columns and logging.

`./gradlew test --tests '*LiveStagingTest' -Pnms.live=true` runs against NMS
staging with the credentials in a git-ignored `.env`. It uses the day's one
full load.
