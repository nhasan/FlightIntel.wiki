# NOTAMs: operations

How the NOTAM services run on the server, and how to deploy, check and
change them. See the [overview](NOTAMs) for what each part does.

## The server

`api.flightintel.com` runs everything in Docker, from
`~/sw/containers/docker-compose.yml`. The scripts and files that build and
deploy it are in nms-client's
[`deploy/`](https://github.com/nhasan/nms-client/tree/main/deploy)
([README](https://github.com/nhasan/nms-client/blob/main/deploy/README.md)).

| Service | Image | Does |
|---|---|---|
| `postgres` | `postgres:latest` | The database; published on `127.0.0.1:5432` only, so only the server itself reaches it |
| `nms` | `pr0t0n/nms-client-flightintel` | Keeps the `notams` table current from NMS |
| `flightintel-api` | `pr0t0n/flightintel-api` | The app's API |
| `swag` | `lscr.io/linuxserver/swag` | HTTPS reverse proxy; a wildcard certificate for `flightintel.com` from Let's Encrypt, validated through Cloudflare DNS |
| `atis` | `pr0t0n/tdes-client-flightintel` | Keeps the `datis` table current |

They share the external Docker network `flightintel-net`. Beside them, cron
runs the TFR loader (`~/sw/tfr/load_tfr.pl`) every 5 minutes; it writes
`tfr_list.xml` into SWAG's web folder, served at `https://api.flightintel.com/data/`.

### Settings and secrets

`deploy.sh` writes the settings from nms-client's `deploy/templates/` and a
secrets file laid out as
[`secrets.env.example`](https://github.com/nhasan/nms-client/blob/main/deploy/secrets.env.example).
Secrets live only on the server, in these files, never in git:

| File | Holds |
|---|---|
| `.env` | what the compose file leaves to the server: the domain, time zone, and SWAG's user |
| `postgres/postgres.env` (600) | the superuser's password, and the read-only `api` user's, which `postgres/initdb.d/init-user-db.sh` creates with the database |
| `nms-client/nms.env` (600) | `NMS_BASE_URL`, `NMS_CLIENT_ID`, `NMS_CLIENT_SECRET`, `DB_PASSWORD`, `NMS_LOG_DIR` |
| `flightintel-api/default.json` (600) | the API's database connection, mounted over the image's `/app/config` |
| `tdes-client/tdesClient.conf` (600) | the D-ATIS client's SWIM subscription and database connection |
| `swag/dns-conf/cloudflare.ini` (600) | the Cloudflare API token for certificates |

`nms.env` points at NMS production. Keep the secrets file itself safe, off
the server.

The server's compose file is the one in nms-client's `deploy/`, with the
domain, time zone and SWAG's user in `.env` beside it.

## Deploying

### A new server

You need Linux with Docker, its Compose plugin and cron; ports 80 and 443
open; the domain's DNS on Cloudflare with `api.<domain>` pointing at the
server; and the NMS, SWIM and Cloudflare credentials. Then, on the server:

```sh
git clone https://github.com/nhasan/nms-client.git
cd nms-client/deploy
cp secrets.env.example secrets.env && chmod 600 secrets.env
$EDITOR secrets.env
./deploy.sh --secrets secrets.env
```

`deploy.sh` checks what's needed (and names any Perl packages the TFR loader
lacks), writes the settings into `~/sw/containers`, creates the network,
pulls the images, starts Postgres and waits for it, starts the rest, installs
the TFR loader and its cron job, then waits for nms-client's first sync (a
full load, about 70,000 NOTAMs) and for the API to answer through SWAG, which
may take a few minutes to get its certificate.

### Releasing a new version

1. Merge the change, with the version bumped (`build.gradle.kts` for
   nms-client, `package.json` for FlightIntel-api, `pom.xml` for the D-ATIS
   client).
2. Build and push the image, from a machine with git, Docker and enough
   memory, logged in to Docker Hub. nms-client's Gradle build needs about
   1.5 GB, more than the server (1 CPU, 2 GB) can spare.

   ```sh
   ./build.sh --push nms-client        # or flightintel-api, tdes-client; none for all
   ```

   It tags the image with its version and `latest`.
3. On the server, pull and recreate what changed:

   ```sh
   ./deploy.sh --secrets secrets.env
   ```

   Settings that exist are kept; add `--force-config` to rewrite them from the
   templates and secrets, such as after a password changes.

A new nms-client version adds any new columns to `notams` as it starts.
Watch its first summary line (below).

### Rolling back

Point `latest` at the previous version, on Docker Hub and on the server, and
recreate the service:

```sh
# Back from nms-client 1.2.0 to 1.1.2, say
docker pull pr0t0n/nms-client-flightintel:1.1.2
docker tag pr0t0n/nms-client-flightintel:1.1.2 pr0t0n/nms-client-flightintel:latest
docker push pr0t0n/nms-client-flightintel:latest
cd ~/sw/containers && docker compose up -d --no-deps --force-recreate nms
```

Docker Hub keeps each version pushed: nms-client from 1.0.0, FlightIntel-api
from 1.2.0 (its only earlier tag is `0.1`, from 2024). A version can add
columns to `notams`; an older one leaves them as they are, so they can go
stale until the newer version runs again.

Moving Docker Hub's `latest` back too matters: otherwise the next `deploy.sh`
pulls the newer image again.

### Trying an image first

To try an image without touching the live one, run it once on
`flightintel-net` with the real config mounted, and query it from inside the
container with no port published:

```sh
docker run --rm -i --network flightintel-net \
  -v ~/sw/containers/flightintel-api:/app/config:ro --entrypoint sh pr0t0n/flightintel-api:<new> <<'EOF'
node app.js & sleep 2
wget -q -O - http://localhost:8000/notams/TTN | head -c 300
EOF
```

### Without Node or a JDK locally

`build.sh` needs neither. To run npm by hand, such as to update the API's
dependencies, use a throwaway container in the repository:

```sh
docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/app" -w /app node:26-alpine npm install …
```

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

1. Put the environment's credentials and `NMS_BASE_URL` in the secrets file,
   and rewrite the settings with `./deploy.sh --secrets secrets.env --force-config`
   (or edit `nms-client/nms.env` on the server directly).
2. Against staging, add `NMS_SKIP_LOCATIONS=JFK,PHX,ZAB,PND,HCT` to `nms.env`:
   staging uses those as test airports, with made-up NOTAMs. Production needs
   none, so the template doesn't have it.
3. `DELETE FROM nms_sync_state;` so the next run is a full load: the two
   environments' NOTAM IDs differ. Mind the once-a-day full-load limit.
4. Recreate the `nms` container and watch for the full load's summary line.

### The FAA's limits

- Change polls: at most every 3 minutes in production (nms-client uses 5).
- Full loads: at most once in 24 hours, failed ones included (nms-client
  1.3.0 holds to that). Production's runs about 11:58 UTC since 13 Dec 2026,
  when 1.2.1 fixed the failing full load; before, about 06:55 UTC.

## Known limitations

- **Change polls carry no cross-over link.** nms-client pairs domestic NOTAMs
  with their ICAO twins itself, but FDC NOTAMs with ICAO twins show twice
  until the next full load.
- **Details from the full load:** production's carries a Q-line for nearly
  all international and military NOTAMs but few domestic ones, and no ICAO
  text. A domestic NOTAM takes its ICAO twin's Q-line, and keeps what change
  polls stored (1.3.0); one with no twin, and no change since, has none, so
  the app groups it by its first word.
- **NMS isn't authoritative** for NOTAMs outside the US.
