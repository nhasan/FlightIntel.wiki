# NOTAMs

FlightIntel shows the current NOTAMs for any US airport or navaid. This page
gives the whole picture: where the NOTAMs come from, how they reach the app,
and which page covers each part.

| Page | Covers |
|---|---|
| [Data pipeline](NOTAMs-Data-Pipeline) | `nms-client`: fetching NOTAMs from the FAA and keeping the database current |
| [API](NOTAMs-API) | FlightIntel-api: the endpoint the app calls |
| [App](NOTAMs-App) | The NOTAM screens in the Android app |
| [Operations](NOTAMs-Operations) | Running, deploying and checking it all on the server |
| [Version history](NOTAMs-Versions) | What changed in each version of nms-client, FlightIntel-api and the screens |

## What pilots see

From an airport's details, **View NOTAMs** opens the airport's NOTAMs; from a
navaid's details, the navaid's. The screen:

- groups NOTAMs by subject (Runways, Taxiways and aprons, Procedures and
  charts, Navaids, Airspace, Obstacles, …), from their Q-code or else their
  first word, each group able to fold away;
- marks each with badges: **Closure**, **Out of service**, **Limited**,
  **Active** or **Work in progress**, a status such as
  *In effect*, *Ends in 40 min* or *Starts in 3 d*, and **New** for NOTAMs
  added since the last visit;
- puts what's in effect first, closures and outages at the top;
- filters to all, in effect or upcoming, and to one subject;
- gives times in UTC or in the airport's local time, as the app's
  *Show local time* setting asks;
- shows a NOTAM's schedule, anything unusual in its Q-line (altitudes, IFR or
  VFR only, radius), and the whole NOTAM in ICAO format on request;
- can write out FAA contractions in plain language;
- lets each NOTAM be copied or shared.

## How it fits together

```mermaid
flowchart LR
    NMS["FAA NOTAM Management Service<br/>(NMS API)"]
    subgraph server["api.flightintel.com (Docker)"]
        nms["nms<br/>nms-client (Kotlin)"]
        pg[("postgres<br/>notams table")]
        api["flightintel-api<br/>Node 26, Express 5"]
        swag["swag<br/>HTTPS reverse proxy"]
    end
    subgraph app["Android app"]
        repo["NotamRepository<br/>(cache)"]
        vm["NotamViewModel"]
        ui["NotamScreen<br/>(Compose)"]
    end
    NMS -- "daily full load (AIXM)<br/>change polls every 5 min (GeoJSON)" --> nms
    nms -- "full load swap, upserts,<br/>clean-up, cross-over pairing" --> pg
    pg --> api
    api --> swag
    swag -- "GET /notams/{location}<br/>JSON list" --> repo
    repo --> vm --> ui
```

1. **`nms-client`** keeps the `notams` table in step with the FAA's
   NOTAM Management Service (NMS). Once a day it replaces every NOTAM from a
   full load; between full loads it polls for changes every five minutes.
   After each run it removes NOTAMs that have ended or been cancelled.
2. **FlightIntel-api** answers `GET /notams/{location}` with the NOTAMs at
   that location, as a JSON list, from the same table.
3. **The app** fetches that list, keeps it for 15 minutes, and lays it out.

The three parts share nothing but the table and the JSON: `nms-client`
fills the table as fns-client did before it, so the API and older apps
didn't have to change when the source did.

## Repositories

| Repository | Visibility | What |
|---|---|---|
| [nhasan/FlightIntel](https://github.com/nhasan/FlightIntel) | public | The app; NOTAM code in `src/main/java/com/nadmm/airports/notams/` |
| [nhasan/nms-client](https://github.com/nhasan/nms-client) | public | The service that fills the `notams` table; also keeps a copy of the server's `docker-compose.yml` in `deploy/` |
| [nhasan/FlightIntel-api](https://github.com/nhasan/FlightIntel-api) | public | The API; NOTAM route in `notams.js` |

Docker images: `pr0t0n/nms-client-flightintel` and `pr0t0n/flightintel-api`
on Docker Hub, tagged with the version and `latest`.

## History

- **Until July 2026** the table was filled by **fns-client**, the FAA's
  reference client for the Federal NOTAM System (FNS). It took a full copy
  from the FNS Initial Load (FIL) over SFTP, then updates as JMS messages over
  SWIM.
- **July 22, 2026:** every SWIM message started failing to parse, because
  FNS IDs had grown past what an int holds, so the table stopped updating.
  The parse was fixed in December, but FIL had been unreachable since
  September and the SWIM queue was shut down on December 3: the FAA is
  retiring FNS in favour of NMS.
- **December 2026:** `nms-client` was written to fill the same table from the
  NMS API. It was validated against NMS **staging** on December 7 and switched
  to **production** on December 12. fns-client's container has been removed.

## Terms of use

The FAA permits the NMS data to be redistributed, but it may not be called
"FAA data", and NMS isn't authoritative for NOTAMs outside the US.
