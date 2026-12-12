# NOTAMs: operations

How the NOTAM services run on the server, and how to deploy, check and
change them. See the [overview](NOTAMs) for what each part does.

## The server

`api.flightintel.com` runs everything in Docker, from
`~/sw/containers/docker-compose.yml`. A copy is kept in nms-client at
[`deploy/docker-compose.yml`](https://github.com/nhasan/nms-client/blob/main/deploy/docker-compose.yml);
refresh it after changing the server's file.

| Service | Image | Does |
|---|---|---|
| `postgres` | `postgres:latest` | The database; published on `127.0.0.1:5432` only, so only the server itself reaches it |
| `nms` | `pr0t0n/nms-client-flightintel` | Keeps the `notams` table current from NMS |
| `flightintel-api` | `pr0t0n/flightintel-api` | The app's API |
| `swag` | `lscr.io/linuxserver/swag` | HTTPS reverse proxy; a wildcard certificate for `flightintel.com` from Let's Encrypt, validated through Cloudflare DNS |
| `atis` | `pr0t0n/tdes-client-flightintel` | Keeps the `datis` table current |

They share the external Docker network `flightintel-net`.

### Settings and secrets

Secrets live only on the server, in the files the compose file names, never
in git:

| File | Holds |
|---|---|
| `nms-client/nms.env` (mode 600) | `NMS_BASE_URL`, `NMS_CLIENT_ID`, `NMS_CLIENT_SECRET`, `DB_PASSWORD`, `NMS_LOG_DIR` |
| `flightintel-api/default.json` | the API's database connection, mounted over the image's `/app/config` |
| `postgres/postgres.env` | the database password |
| `swag/dns-conf/cloudflare.ini` (mode 600) | the Cloudflare credentials for certificates |

`nms.env` points at NMS production. A copy of the staging settings is kept
beside it.

## Deploying

### nms-client

Build where there's room for Gradle (the server has 1 CPU and about 2 GB),
then package and push from the server, which is logged in to Docker Hub:

```sh
# On a development machine, from main
./gradlew test installDist
tar czf - Dockerfile build/install/nms-client | ssh api.flightintel.com \
  'cd ~/sw/nms-client-build && tar xzf - && docker build -t pr0t0n/nms-client-flightintel:1.2.0 .'

# On the server
docker tag pr0t0n/nms-client-flightintel:1.2.0 pr0t0n/nms-client-flightintel:latest
docker push pr0t0n/nms-client-flightintel:1.2.0
docker push pr0t0n/nms-client-flightintel:latest
cd ~/sw/containers && docker compose up -d --no-deps --force-recreate nms
```

A new version adds any new columns to `notams` as it starts. Watch its first
summary line (below).

### FlightIntel-api

There's no local Node: build the image on the server, and run npm (such as to
update dependencies) in a throwaway container:

```sh
docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/app" -w /app node:26-alpine npm install …
```

Before swapping images, keep the running one as a fallback tag, then tag the
new one `latest` and recreate:

```sh
docker tag pr0t0n/flightintel-api:latest pr0t0n/flightintel-api:pre-<change>
docker tag pr0t0n/flightintel-api:<new> pr0t0n/flightintel-api:latest
cd ~/sw/containers && docker compose up -d --no-deps --force-recreate flightintel-api
```

To go back, tag the fallback `latest` and recreate again. To try a new image
first without touching the live one, run it once on `flightintel-net` with the
real config mounted, and query it from inside the container with no port
published.

## Checking

**nms-client's log**, one line per sync:

```sh
docker logs --since 30m nms
tail -f ~/sw/containers/nms-client/logs/nms-client.log
```

For more, set `NMS_LOG_LEVEL=DEBUG` in `nms.env` and recreate the container.

**The API**, as the app sees it:

```sh
curl -s https://api.flightintel.com/notams/TTN | python3 -m json.tool | head
```

**The table:**

```sql
-- How many, how fresh
SELECT count(*), max(storedtimestamp) FROM notams;
SELECT * FROM nms_sync_state;

-- How many carry the details
SELECT count(*) FILTER (WHERE icaotext IS NOT NULL), count(*) FROM notams;

-- Domestic NOTAMs and ICAO twins still unpaired (should be 0 after a poll)
SELECT count(*) FROM notams d JOIN notams i
  ON d.classification = 'DOM' AND i.classification = 'INTL'
 AND d.xovernotamid IS NULL AND i.xovernotamid IS NULL
 AND d.locationdesignator = i.locationdesignator AND d.notamtext = i.notamtext
 AND d.validfromtimestamp IS NOT DISTINCT FROM i.validfromtimestamp
 AND d.validtotimestamp IS NOT DISTINCT FROM i.validtotimestamp;
```

Run SQL with `docker exec -i postgres psql -U postgres -d postgres`.

## Changing things

### Switching between NMS staging and production

1. Put the environment's credentials and `NMS_BASE_URL` in `nms.env`.
   Against staging, add `NMS_SKIP_LOCATIONS=JFK,PHX,ZAB,PND,HCT`: staging uses
   those as test airports, with made-up NOTAMs. Production needs none.
2. `DELETE FROM nms_sync_state;` so the next run is a full load: the two
   environments' NOTAM IDs differ. Mind the once-a-day full-load limit.
3. Recreate the `nms` container and watch for the full load's summary line.

### The FAA's limits

- Change polls: at most every 3 minutes in production (nms-client uses 5).
- Full loads: at most once in 24 hours. Production's runs about 06:55 UTC,
  24 hours after the first one.

## Known limitations

- **Change polls carry no cross-over link.** nms-client pairs domestic NOTAMs
  with their ICAO twins itself, but FDC NOTAMs with ICAO twins show twice
  until the next full load.
- **Details from the full load:** whether production's full load carries the
  schedule, Q-line and ICAO text shows in its log line; NOTAMs from change
  polls carry them.
- **NMS isn't authoritative** for NOTAMs outside the US.
