# NOTAMs: version history

What changed in each version of the NOTAM backend and screens, newest
first. Times are UTC. See the [overview](NOTAMs) for what each part does.

## nms-client

Images: [`pr0t0n/nms-client-flightintel`](https://hub.docker.com/r/pr0t0n/nms-client-flightintel),
tagged with each version and `latest`.

| Version | Merged | Deployed | Pull requests |
|---|---|---|---|
| 1.3.2 | 15 Dec 2026 | 15 Dec 13:44 | [#16](https://github.com/nhasan/nms-client/pull/16) |
| 1.3.1 | 14 Dec 2026 | 14 Dec 02:43 | [#13](https://github.com/nhasan/nms-client/pull/13) |
| 1.3.0 | 13 Dec 2026 | 13 Dec 12:13 | [#12](https://github.com/nhasan/nms-client/pull/12) |
| 1.2.1 | 13 Dec 2026 | 13 Dec 11:58 | [#11](https://github.com/nhasan/nms-client/pull/11) |
| 1.2.0 | 12 Dec 2026 | 12 Dec 16:27 | [#8](https://github.com/nhasan/nms-client/pull/8) |
| 1.1.2 | 12 Dec 2026 | 12 Dec | [#7](https://github.com/nhasan/nms-client/pull/7) |
| 1.1.1 | 11 Dec 2026 | 11 Dec | [#5](https://github.com/nhasan/nms-client/pull/5) |
| 1.1.0 | 11 Dec 2026 | 11 Dec | [#4](https://github.com/nhasan/nms-client/pull/4) |
| 1.0.0 | 11 Dec 2026 | 11 Dec, against staging | [#1](https://github.com/nhasan/nms-client/pull/1), [#2](https://github.com/nhasan/nms-client/pull/2) |

### 1.3.2: full loads back to under a minute

- **The staging table is analyzed before the merge.** Since 1.3.0 full loads
  took 742 s and 751 s, against 21-53 s before, and no change polls ran
  meanwhile. The load is staged in a temp table, which autovacuum never
  analyzes, so Postgres took it for nearly empty and ran 1.3.0's twin Q-line
  copy, a self-join, as a nested loop comparing every domestic NOTAM with every
  ICAO one. `ANALYZE notams_load` before the merge makes it a merge join. The
  first full load after the deploy (16 Dec 12:10) took 38 s for 77,427 NOTAMs.
- **The full load's log line** now ends with how long the merge took
  (`merged in 3.1 s`).

### 1.3.1: ICAO twins led by the location are paired

- **Pairing after change polls** now also matches an ICAO twin whose text is
  the location, a space, then the domestic text, as NMS writes many: `12/310`
  `NAV ILS RWY 07R CAT II NA` and `A8144/26` `ANC NAV ILS RWY 07R CAT II NA`.
  Before, both showed. The first poll after the deploy paired 31.

### 1.3.0: details kept, full loads spaced a day apart

- **Failed full loads wait a day.** None is tried within 24 hours of the last
  one tried, even a failed one, as it may count against NMS's once-a-day
  limit. Only while no NOTAMs have ever been loaded is a failed one retried
  after an hour. Each try is noted in `nms_sync_state.last_full_load_attempt`
  (a new column) before NMS is asked, so a restart remembers it.
- **Details kept through the full load.** The full load gives no ICAO text,
  and a Q-line mostly for international and military NOTAMs. A NOTAM now keeps
  any detail a change poll stored for it that the load lacks, while its text
  is the same.
- **Q-lines from ICAO twins.** A domestic NOTAM without a Q-line takes the one
  of the ICAO twin it names, after each full load and change poll. The first
  poll after the deploy gave 3,158 domestic NOTAMs a Q-line; those with one
  went from 3,143 to 6,339 of 21,361.

### 1.2.1: the full load works again

- **Fixed:** 1.2.0 read each translation's `formattedText` with
  `getElementText`, which fails on the XHTML in an HTML translation, so every
  production full load failed from 1.2.0's deploy on, and was retried hourly:
  five times between 07:56 and 10:57 on 13 Dec. Text is now read with its
  children's, and the HTML passed over. Change polls weren't affected, so
  NOTAMs stayed current.
- **The first full load** after the fix, at 11:58 on 13 Dec, stored 72,383
  NOTAMs, 49,534 with a Q-line and none with ICAO text, which answered what
  production's full load carries. It also moved the daily full load from
  about 06:55 to about 11:58.

### 1.2.0: schedule, Q-line and ICAO text

- **New columns** in `notams`, added to the existing table at start-up:
  `schedule`, `affectedfir`, `selectioncode`, `traffic`, `purpose`, `scope`,
  `minimumfl`, `maximumfl`, `coordinates`, `radius` and `icaotext`. From the
  full load's AIXM and the change polls' GeoJSON.
- **Q-line from the ICAO text:** parts NMS leaves out of its fields are taken
  from the ICAO text's `Q)` line.
- **The full load's log line** counts how many NOTAMs came with a Q-line and
  with ICAO text.
- **Known problem:** its full load failed on HTML translations; fixed in 1.2.1.

### 1.1.2: cross-over pairing

- **Pairing:** after each change poll, a domestic NOTAM and its ICAO twin
  (same location, text, start and end, one-to-one only) are linked by
  `xovernotamid` and `xovernotamaccountability`, as the full load links them,
  so FlightIntel-api shows the pair once.

### 1.1.1: decoded text

- **Character references decoded** in NOTAM text, such as `O&apos;HARE`, some
  escaped twice; zero-width spaces dropped; references to 128–159 read as
  Windows-1252. A one-off SQL fixed the NOTAMs already stored.

### 1.1.0: logging

- **One summary line per sync**, and each NOTAM changed, left out or removed
  at debug level, with Logback, to the console and to daily files in
  `NMS_LOG_DIR`, kept for `NMS_LOG_KEEP_DAYS` (14). `NMS_LOG_LEVEL` sets the
  level.
- **GPLv3 headers** on the sources, as FlightIntel has.

### 1.0.0: NMS instead of fns-client

- **The FAA's NMS API** replaces fns-client: OAuth 2 client credentials, a
  daily full load in AIXM 5.1, and change polls every 5 minutes in GeoJSON,
  into the same `notams` table fns-client kept. Follows the FAA's NMS-API
  documentation and limits.
- **`NMS_SKIP_LOCATIONS`** leaves out NOTAMs at chosen locations, for
  staging's test airports.
- **Staging, then production:** it ran against NMS staging first, then
  against production from the full load of 12 Dec 06:55, with no skip list.

### Not versioned

- [#6](https://github.com/nhasan/nms-client/pull/6): a copy of the server's
  `docker-compose.yml`, in `deploy/`.
- [#9](https://github.com/nhasan/nms-client/pull/9): `deploy/build.sh` and
  `deploy/deploy.sh`, to build and deploy the whole backend from scratch.
- [#10](https://github.com/nhasan/nms-client/pull/10): `build.sh` tags the
  D-ATIS client with its `pom.xml` version.

## FlightIntel-api

Images: [`pr0t0n/flightintel-api`](https://hub.docker.com/r/pr0t0n/flightintel-api).

| Version | Merged | Pull requests |
|---|---|---|
| 1.2.0 | 12 Dec 2026, deployed the same day | [#1](https://github.com/nhasan/FlightIntel-api/pull/1), [#2](https://github.com/nhasan/FlightIntel-api/pull/2), [#3](https://github.com/nhasan/FlightIntel-api/pull/3) |
| 1.1.0 | 2022; image `0.1`, 2024 | |

### 1.2.0

- **Detail fields** in `/notams`: `lastUpdated`, `schedule`, `affectedFIR`,
  `selectionCode`, `traffic`, `purpose`, `scope`, `minimumFL`, `maximumFL`,
  `coordinates`, `radius` and `icaoText`.
- **Node 26 LTS**, Express 5.3.0, pg 8.23.1 and config 5.0.1 (config 3 used
  `util.isRegExp`, which Node 24 removed).
- **CI** checks the sources and loads the routes on Node 26, in place of a
  `gulp` step that never existed.

## The app

The NOTAM screens' changes, on `master` and not yet in a release:

| Pull request | Merged | What changed |
|---|---|---|
| [#112](https://github.com/nhasan/FlightIntel/pull/112) | 14 Dec 2026 | Each key NOTAM's status below it on the airport screen, so the NOTAM has the row's width |
| [#111](https://github.com/nhasan/FlightIntel/pull/111) | 14 Dec 2026 | Field condition reports summarized (codes, conditions, braking action), with when they were observed and how long ago, on the card and in the airport screen's key NOTAMs |
| [#110](https://github.com/nhasan/FlightIntel/pull/110) | 13 Dec 2026 | Key NOTAMs on the airport screen, at the top of Airport Info: runway, aerodrome and navaid closures and outages and runway field conditions, applying now or within a day |
| [#109](https://github.com/nhasan/FlightIntel/pull/109) | 13 Dec 2026 | Scheduled NOTAMs: *Active for 2 h* or *Next in 5 h* from their schedule, its window now or next in UTC or local time, and a closure outside its hours not sorted first |
| [#104](https://github.com/nhasan/FlightIntel/pull/104) | 13 Dec 2026 | The map measures from the airport or navaid the NOTAM's note names, `(2.76NM SW HLN)`, at its stated distance, such as the HLN VORTAC; the title bar shows the location's name |
| [#103](https://github.com/nhasan/FlightIntel/pull/103) | 13 Dec 2026 | FDC NOTAMs that don't start with their keyword (612 of them) grouped by the keyword after a location, procedure and airway wording, flight restrictions, and ADS-B or GPS services |
| [#102](https://github.com/nhasan/FlightIntel/pull/102) | 13 Dec 2026 | The obstacle symbol and its heights in red again, a regression from #100 |
| [#101](https://github.com/nhasan/FlightIntel/pull/101) | 13 Dec 2026 | The pull-to-refresh spinner only while NOTAMs shown are refreshed, not on the first load; Try again shows the screen's own progress |
| [#100](https://github.com/nhasan/FlightIntel/pull/100) | 13 Dec 2026 | On the map, how far the NOTAM is from the airport and which way: a dashed line, `3.6 NM SW`, and in the title bar `3.6 NM SW of 2GC, heading 217° M`; the maps' colors from `colors.xml` (a new `red_700`, the TFR map's too) |
| [#99](https://github.com/nhasan/FlightIntel/pull/99) | 13 Dec 2026 | **Show on map:** a chip on each NOTAM whose location is known; circles, areas, lines and points from the text, obstacles as the chart symbol |
| [#98](https://github.com/nhasan/FlightIntel/pull/98) | 13 Dec 2026 | Groups and badges from the Q-code (Closure, Out of service, Limited, Active, Work in progress); a chip for each group; no count in the title bar; SN, PCT, WID and OBS written out |
| [#96](https://github.com/nhasan/FlightIntel/pull/96) | 12 Dec 2026 | Each NOTAM's schedule, the Q-line's unusual parts, and its ICAO text |
| [#95](https://github.com/nhasan/FlightIntel/pull/95) | 12 Dec 2026 | Plain language; ended NOTAMs hidden; the seen-NOTAMs key per location and subject |
| [#94](https://github.com/nhasan/FlightIntel/pull/94) | 12 Dec 2026 | Title bar with the ident and name, a Refresh button, filter chips pinned above the list |
| [#93](https://github.com/nhasan/FlightIntel/pull/93) | 12 Dec 2026 | Times in UTC or local, as the *Show local time* setting asks |
| [#92](https://github.com/nhasan/FlightIntel/pull/92) | 12 Dec 2026 | The NOTAM screen in Compose: grouped by subject, with badges and local times |
