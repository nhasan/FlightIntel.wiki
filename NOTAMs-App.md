# NOTAMs: app

The NOTAM screens are written in Jetpack Compose with Material 3. The code is
in [`src/main/java/com/nadmm/airports/notams/`](https://github.com/nhasan/FlightIntel/tree/master/src/main/java/com/nadmm/airports/notams).
See the [overview](NOTAMs) for where the NOTAMs come from.

## Where the screens open

| From | Activity | Fragment | Shows |
|---|---|---|---|
| Airport details, **View NOTAMs** | `AirportNotamActivity` | `AirportNotamFragment` | every NOTAM at the airport's FAA identifier; local times in the airport's time zone |
| Navaid details, **View NOTAMs** | `NavaidNotamActivity` | `NavaidNotamFragment` | only NAV NOTAMs at the navaid's ident (an airport may share it) |

Both activities keep the app's usual shell: the toolbar, pull-to-refresh and
the fragment back stack. The fragments host Compose content.

## How the code fits

```mermaid
flowchart LR
    frag["NotamFragmentBase<br/>title, subtitle, menu,<br/>settings, copy and share"]
    vm["NotamViewModel<br/>Loading / Loaded / Failed"]
    repo["NotamRepository<br/>download and cache"]
    parser["NotamParser<br/>Gson"]
    seen["NotamSeenStore<br/>NOTAMs seen last visit"]
    display["NotamDisplay, NotamItem<br/>subjects, status, order,<br/>times, details"]
    plain["NotamPlainLanguage"]
    screen["NotamScreen<br/>Compose"]
    frag --> vm
    vm --> repo --> parser
    vm --> seen
    frag --> screen
    screen --> display
    screen --> plain
```

| Class | Does |
|---|---|
| `NotamRepository` | Fetches `https://api.flightintel.com/notams/{location}` into `NOTAM_{location}.json` in the app's external files folder `notam/`, through a `.part` file renamed when complete. A copy younger than 15 minutes serves unless a refresh is asked for. When a download fails, an older copy, kept up to a day, serves with the reason; with none, the screen says why. |
| `NotamParser` | Reads the API's list with Gson. Numbers given as strings (`"000"`) are read as numbers; times are ISO 8601. |
| `NotamItem` | A NOTAM as the screen shows it: number, ICAO twin, subject, text, times, restriction, schedule, Q-line parts, ICAO text. |
| `NotamDisplay` | The rules below: subjects, timing, order, status wording, times, the subtitle, the schedule and Q-line wording, the text to copy or share. Plain Kotlin, unit-tested. |
| `NotamViewModel` | Loads through the repository; holds the screen's state. Survives rotation, so nothing is fetched again. |
| `NotamSeenStore` | Remembers each location's NOTAM keys (`classification:number`) in the `notams_seen` preferences, keyed by location and, for a navaid, its subject filter (`BOS/NAVAIDS`), so a navaid screen doesn't mark an airport's NOTAMs as new. Forgets a location not visited for 30 days. |
| `NotamPlainLanguage` | Writes out 130 FAA contractions (`TWY` → TAXIWAY, `U/S` → UNSERVICEABLE). Only words of their own, so idents, coordinates, `183FT` and pairs like `LNAV/VNAV` stay; terms pilots know (ILS, DA, PAPI, RNAV) are left alone. |
| `NotamScreen` | The Compose screen. |
| `NotamFragmentBase` | The fragments' common part: the toolbar title and subtitle, the Refresh and Plain language menu items, the settings, copy and share. |

## What the screen shows

### Title bar

- **Title:** the ident, `TTN NOTAMs`.
- **Subtitle:** the location's name, how many NOTAMs and how fresh:
  `Trenton Mercer · 27 · 3 min ago`, kept current each minute. When it's too
  long for the bar, only the name is shortened (`Phoenix Sky Har… · 0 · 12 min ago`),
  so the count and age always show.
- **Refresh** fetches again, as a pull down does.
- **Plain language** (checkable) writes out contractions; the choice is kept.

### Filter chips

**All**, **In effect** and **Upcoming**, each with its count, pinned above the
list as it scrolls, with a line under them once NOTAMs have scrolled beneath.

### Groups

NOTAMs are grouped by the FAA keyword their text starts with, in this order:

| Group | Keywords |
|---|---|
| Runways | `RWY` |
| Taxiways and aprons | `TWY`, `APRON` |
| Aerodrome | `AD` |
| Procedures and charts | `IAP`, `ODP`, `SID`, `STAR`, `VFP`, `CHART`, `DATA`, `ROUTE` |
| Navaids | `NAV` |
| Communications | `COM` |
| Airspace | `AIRSPACE`, `SPECIAL`, `SECURITY` |
| Obstacles | `OBST` |
| Services | `SVC` |
| Other | anything else, such as international NOTAMs |

There's no lighting keyword: lighting NOTAMs come under RWY, AD or OBST. Each
group shows its count and folds away when its header is tapped.

### Order

In each group: NOTAMs in effect first, those that close something or put it
out of service first, then the newest; then upcoming NOTAMs, the soonest
first. NOTAMs that have ended (a cached copy, or a screen left open) aren't
shown or counted.

### Each NOTAM

- **Header:** the number, the ICAO twin in brackets, and the location when
  it's another: `12/325 (A5421/26)`, `FDC 6/6816`, `11/014 · N87`.
- **Badges:**
  - **New**, for a NOTAM not seen on the last visit to the location (none on
    the first visit);
  - **Closed** (`CLSD`) or **Out of service** (`U/S`, `OTS`, `UNUSBL`,
    `UNUSABLE`), as words of their own;
  - a status, kept current each minute: *Starts in 3 h*, *Ends in 40 min*
    (within a day), *In effect* or *Permanent*.
- **Text**, as issued or in plain language; selectable.
- **Schedule:** `Schedule: SAT 1730-2359`. Where NMS gives a description and
  the ICAO form joined by `~`, only the ICAO form.
- **Q-line details**, only what isn't the usual: the levels when they aren't
  the surface to unlimited (`SFC – FL030`, `FL180 – UNL`), `IFR only` or
  `VFR only`, and a radius other than 5 NM.
- **Times:** `15 Dec 20:00Z – 15 Dec 21:00Z`, or with *Show local time* on,
  `15 Dec 15:00 EST – 15 Dec 16:00 EST`, each time with its own zone so a
  change to or from daylight saving reads right. Local means the airport's
  time zone, else the device's (the navaid screen). The year shows when it
  isn't this one; an estimated end is marked `est.`; a permanent NOTAM reads
  `– permanent`.
- **Issued**, and **updated** when it's changed since, in the same zone.
- **Menu:** **Copy** and **Share** give the NOTAM as issued with its times;
  **Show ICAO format** (when there's ICAO text) sets out the whole NOTAM, Q-line
  and all, in monospace.

### When things go wrong

- A refresh that fails keeps the NOTAMs shown, with *Couldn't refresh: …*.
- With nothing to show, the screen says why and offers **Try again**.

### Settings it reads

| Setting | Key | Effect |
|---|---|---|
| Show local time | `show_local_time` | times in local time rather than UTC; read again when the screen comes back into view |
| Plain language | NOTAM screen menu | contractions written out |

## Pull-to-refresh with Compose

The activity's `SwipeRefreshLayout` asks whether the page can scroll up
before taking a downward drag. A view list tells it by starting a nested
scroll as the touch begins; a Compose list starts too late. So
`FragmentBase.canSwipeRefreshChildScrollUp()` lets a fragment answer, and
`FragmentActivityBase` asks the current fragment. The NOTAM fragment answers
from its list's scroll position, so a pull down mid-list scrolls it rather
than refreshing.

## Tests

`NotamDisplayTest` covers parsing what the API sends, subjects, restrictions,
statuses and durations, the order, times in UTC and local (across daylight
saving), the subtitle, the shared text, new NOTAMs, ended ones, plain
language, schedules and Q-line details.
