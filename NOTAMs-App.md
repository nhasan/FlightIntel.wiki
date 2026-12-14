# NOTAMs: app

The NOTAM screens are written in Jetpack Compose with Material 3. The code is
in [`src/main/java/com/nadmm/airports/notams/`](https://github.com/nhasan/FlightIntel/tree/master/src/main/java/com/nadmm/airports/notams).
See the [overview](NOTAMs) for where the NOTAMs come from.

## Where the screens open

| From | Activity | Fragment | Shows |
|---|---|---|---|
| Airport details, **View NOTAMs** | `AirportNotamActivity` | `AirportNotamFragment` | every NOTAM at the airport's FAA identifier; local times in the airport's time zone |
| Navaid details, **View NOTAMs** | `NavaidNotamActivity` | `NavaidNotamFragment` | only NAV NOTAMs at the navaid's ident (an airport may share it) |
| An airport's key NOTAM, in its **Airport Info** ([below](#key-notams-on-the-airport-screen)) | `AirportNotamActivity` | `AirportNotamFragment` | the airport's NOTAMs |
| A NOTAM's **Show on map** chip | `NotamMapActivity` | `NotamMapFragment` | where the NOTAM is, on a map ([below](#the-map)) |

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
    geometry["NotamGeometry<br/>where it is, from its text"]
    map["NotamMapActivity, NotamMapFragment<br/>osmdroid"]
    screen["NotamScreen<br/>Compose"]
    frag --> vm
    vm --> repo --> parser
    vm --> seen
    frag --> screen
    screen --> display
    screen --> plain
    display --> geometry
    frag -- "Show on map" --> map
```

| Class | Does |
|---|---|
| `NotamRepository` | Fetches `https://api.flightintel.com/notams/{location}` into `NOTAM_{location}.json` in the app's external files folder `notam/`, through a `.part` file renamed when complete. A copy younger than 15 minutes serves unless a refresh is asked for. When a download fails, an older copy, kept up to a day, serves with the reason; with none, the screen says why. |
| `NotamParser` | Reads the API's list with Gson. Numbers given as strings (`"000"`) are read as numbers; times are ISO 8601. |
| `NotamItem` | A NOTAM as the screen shows it: number, ICAO twin, subject, text, times, restriction, schedule, Q-line parts, ICAO text, and the shapes of where it is. |
| `NotamGeometry` | Where a NOTAM is, as `NotamShape`s, from its text or else its Q-line ([below](#where-a-notam-is)); obstacle heights; distances, bearings and the middle of the shapes. Plain Kotlin, unit-tested. |
| `NotamMapActivity`, `NotamMapFragment` | The map: the NOTAM's shapes, and the airport when near, on OpenStreetMap through osmdroid, as the TFR map draws. |
| `NotamDisplay` | The rules below: subjects, timing, order, status wording, times, the subtitle, the schedule and Q-line wording, the text to copy or share. Plain Kotlin, unit-tested. |
| `NotamViewModel` | Loads through the repository; holds the screen's state. Survives rotation, so nothing is fetched again. |
| `NotamSeenStore` | Remembers each location's NOTAM keys (`classification:number`) in the `notams_seen` preferences, keyed by location and, for a navaid, its subject filter (`BOS/NAVAIDS`), so a navaid screen doesn't mark an airport's NOTAMs as new. Forgets a location not visited for 30 days. |
| `NotamPlainLanguage` | Writes out 134 FAA contractions (`TWY` → TAXIWAY, `U/S` → UNSERVICEABLE). Only words of their own, so idents, coordinates, `183FT` and pairs like `LNAV/VNAV` stay; terms pilots know (ILS, DA, PAPI, RNAV) are left alone. |
| `NotamScreen` | The Compose screen. |
| `NotamFragmentBase` | The fragments' common part: the toolbar title and subtitle, the Refresh and Plain language menu items, the settings, copy and share, and opening a NOTAM's map with the airport's position. |

## What the screen shows

### Title bar

- **Title:** the ident, `TTN NOTAMs`.
- **Subtitle:** the location's name and how fresh the NOTAMs are:
  `Trenton Mercer · 3 min ago`, kept current each minute. When it's too long
  for the bar, only the name is shortened, ending in `…`, so the age always
  shows. How many NOTAMs there are, the **All** chip shows.
- **Refresh** fetches again, as a pull down does.
- **Plain language** (checkable) writes out contractions; the choice is kept.

### Filter chips

Two rows, pinned above the list as it scrolls, with a line under them once
NOTAMs have scrolled beneath:

- **All**, **In effect** and **Upcoming**.
- **A chip for each group present**, such as `Runways 8` or
  `Taxiways and aprons 12`, shown only when there's more than one group, so
  never on a navaid's screen. One shows only that group; tapped again, all
  of them.

Each chip counts what it would show, given the other row's choice: with
**Runways** chosen, **All** counts the runway NOTAMs; with **Upcoming**
chosen, each group chip counts that group's upcoming ones. A chosen group
that a refresh leaves empty is let go.

### Groups

NOTAMs are grouped as the FAA groups its keywords, in this order. A NOTAM
with a Q-code is grouped by it, from its second and third letters (`MR` in
`QMRLC`), as ICAO's Doc 8126 defines them. Without one, or when it doesn't
say (`QXXXX`), it's grouped by the word its text starts with: the FAA keyword,
or for some NOTAMs from abroad, whose text is free, the first word.

| Group | Q-code subjects | First words |
|---|---|---|
| Runways | `MC MD MH MR MS MT MU MW`; runway lighting (`L`, but for those below) | `RWY` |
| Taxiways and aprons | `MG MK MN MO MP MX MY`; taxiway lights `LX LY` | `TWY`, `APRON` |
| Aerodrome | `MA MB MM`; `LB LD LG LR LW`; `FA FH FP` | `AD`, `AERODROME` |
| Procedures and charts | `P`; routes `AN AR` | `IAP`, `ODP`, `SID`, `STAR`, `VFP`, `CHART`, `DATA`, `ROUTE`, `TRIGGER` |
| Navaids | `I` (ILS, MLS), `G` (GNSS), `N` | `NAV`, `ILS` |
| Communications | `C` | `COM` |
| Airspace | `A` (but routes), `R` (restrictions), `W` (warnings, drones `WU`) | `AIRSPACE`, `SPECIAL`, `SECURITY`, `UNMANNED`, `UA`, `UAS`, `RPAS`, `RESTRICTED`, `DANGER` |
| Obstacles | `OB`, `OL` | `OBST`, `CRANE` |
| Services | `S`; `F` (but those above) | `SVC` |
| Other | the rest of `O` | anything else |

**FDC NOTAMs that don't start with their keyword:** NMS gives many FDC
NOTAMs (612 on 13 Dec 2026) without their keyword first, and with no Q-code.
When the first word isn't a keyword, the subject comes from, in order:

1. a keyword among the first six words, after a location: `AK..ROUTE`,
   `OI95 IAP`, `HPN STAR`, `MILFORD, MI..LASER` (Airspace); `SPECIAL IAP` is
   `IAP`;
2. an instrument procedure: `AIRPORT, CITY, ST.` first, with or without
   `U.S. DOD`, or `AMDT`, `ORIG`, `DEPARTURE`, `ARRIVAL`, `TAKEOFF MINIMUMS`,
   `PROCEDURE NA` near the start: Procedures and charts;
3. airway minimums: an ARTCC first (`ZME.`) or an airway with `MEA`, `MOCA`,
   `MRA` or `MCA`: Procedures and charts;
4. a flight restriction: Airspace;
5. ADS-B, ADS-R, TIS-B, FIS-B: Communications, as ICAO's Q-code `CB`; GPS,
   GNSS, WAAS: Navaids, as `G`.

All but 6 of the 612 found a group that way.

There's no lighting group: lighting NOTAMs come under runways, taxiways, the
aerodrome or obstacles. Each group shows its count and folds away when its
header is tapped.

### Order

In each group: NOTAMs in effect first, those with a **Closure** or
**Out of service** badge that apply now first (not one outside its scheduled
times), then the newest; then upcoming NOTAMs, the soonest
first. NOTAMs that have ended (a cached copy, or a screen left open) aren't
shown or counted.

### Each NOTAM

- **Header:** the number, the ICAO twin in brackets, and the location when
  it's another: `12/325 (A5421/26)`, `FDC 6/6816`, `11/014 · N87`.
- **Badges:**
  - **New**, for a NOTAM not seen on the last visit to the location (none on
    the first visit);
  - what's become of what it's about (below);
  - a status, kept current each minute: *Starts in 3 h*, *Ends in 40 min*
    (within a day), *In effect* or *Permanent*; for a NOTAM with a schedule
    that's understood ([below](#schedules)), *Active for 2 h*, or *Next in 5 h*
    in the colour of those not active.
- **Text**, as issued or in plain language; selectable.

The badge for what's become of what a NOTAM is about comes from the Q-code's
fourth and fifth letters, its condition, when it gives one of these:

| Badge | Conditions | Shown |
|---|---|---|
| **Closure** | `LC` | red, sorted first |
| **Out of service** | `AS` unserviceable, `AU` not available, `AW` withdrawn, `AC` withdrawn for maintenance, `CT` on test | red, sorted first |
| **Limited** | `LT` limited to, `LI` `LV` `LN` closed to IFR, VFR or at night, `LP` prohibited to, `LL` usable for a length or width, `LH` not for those heavier than | grey |
| **Active** | `CA` activated | grey |
| **Work in progress** | `HW` | grey |

Otherwise, the words of the text: **Closure** for `CLSD`, **Out of service**
for `U/S`, `OTS`, `UNUSBL` or `UNUSABLE`, each as a word of its own. When the
condition says it's back to normal (`AK` `AL` `AO` `AF` `AX` `CC` `CD` `CN` `HV`),
there's no badge, though the text may name what it was. So a runway closed
only to some aircraft, `RWY 06/24 CLSD TO ACFT WINGSPAN MORE THAN 79FT` with
`QMRLT`, reads **Limited**. The badge says *Closure* rather than *Closed*,
which beside the status could read as the NOTAM being closed.
- **Schedule:** `Schedule: SAT 1730-2359`. Where NMS gives a description and
  the ICAO form joined by `~`, only the ICAO form. When it's understood, its
  times are marked UTC and the window now or next follows in UTC or local
  time: `Schedule: DLY 0400-1300 UTC, next 14 Dec 04:00Z`.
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
- **Show on map**, a chip with the map icon, on each NOTAM whose location is
  known ([below](#the-map)): about a third of them.
- **Menu:** **Copy** and **Share** give the NOTAM as issued with its times;
  **Show ICAO format** (when there's ICAO text) sets out the whole NOTAM, Q-line
  and all, in monospace.

### Schedules

`NotamSchedule` reads a NOTAM's schedule (item D), in UTC, for the window
it's active in now, or the next, within its period. 12% of NOTAMs have one
(8,162 on 13 Dec 2026), and it understands 94% of them:

| Form | Examples |
|---|---|
| Daily times | `DLY 0900-1800`, `DAILY …`, `0900-1800`, `1100/2200`, `DLY BTN …`, several a day, past midnight (`1500-0030`) |
| Weekdays | `MON-FRI 1300-2100`, `SAT 1730-2359`, `FRI-MON …`, `EVERY TUE …`, days alone (`MON TUE WED`, all day) |
| Dates | `29 1700-0100, 31 1800-0200`, `15-17 …`, `DEC 01-30 …`, `DEC 29-JAN 02 …`: months and years from the NOTAM's start, bare dates running on as they wrap |
| All day, sun | `H24`; `SR-SS`, `SS-SR`, `HJ`, `HN`, at the Q-line's position (NOAA's formula) |
| Given outright | `2612131900 TO 2612141100 …` |

One it doesn't fully understand (exceptions such as `EXC HOL`, offsets such
as `SR MINUS30`, free text, sunrise with no position) is shown as text, and
the NOTAM as in effect, as before. The **In effect** and **Upcoming** chips go
by the NOTAM's dates, not its schedule.

### Field condition reports

`NotamFieldCondition` reads a field condition report (FICON), such as
`RWY 07R FICON 5/5/5 100 PCT 1/8IN WET SN 180FT WID REMAINDER 2IN WET SN OBS AT 2612132231.`:
its surface (`RWY 07R`, `TWY A`, `APRON ALL`), runway condition codes (`5/5/5`),
conditions made readable (`100% 1/8 in wet snow`: `%`, `in`, `ft`, `snow`, lower
case), braking action (`BA GOOD TO MEDIUM`), observation time (`OBS AT`), and
`COND NOT MNT` (not monitored until a time). All 745 reports in the data on
13 Dec 2026 parse. Its NOTAM adds two lines:

- `Field condition: 5/5/5, 100% 1/8 in wet snow …`
- `Observed 13 Dec 22:31Z, 3 h ago`, in UTC or local time, with
  `; not monitored until …` when that applies.

On the airport screen its key row reads `RWY 07R: 5/5/5, 100% 1/8 in wet snow…`,
with `Observed 3 h ago` as its status.

### When things go wrong

- A refresh that fails keeps the NOTAMs shown, with *Couldn't refresh: …*.
- With nothing to show, the screen says why and offers **Try again**.

### Settings it reads

| Setting | Key | Effect |
|---|---|---|
| Show local time | `show_local_time` | times in local time rather than UTC; read again when the screen comes back into view |
| Plain language | NOTAM screen menu | contractions written out |

## The map

### Where a NOTAM is

For a US NOTAM, the Q-line usually gives only the airport's position and
5 NM, even for an obstacle 20 NM away, so the text comes first: on
12 Dec 2026, 37% of NOTAMs gave positions there, as degrees, minutes and
seconds (`381759.60N0902415.30W`, `395714N 0824240W`).

| Shape | From the text | Example |
|---|---|---|
| **Circle** | a radius just before a position: `NM RADIUS OF`, `NAUTICAL MILE RADIUS OF`; abroad also `CIRCLE RADIUS 2000M AROUND`, `RADIUS 1KM CENTRE` | `6.5NM RADIUS OF 395714N0824240W` |
| **Line** | positions joined by `TO` or a dash, with `LINE` or `EITHER SIDE` just before them; or two joined positions | `0.2NM EITHER SIDE OF A LINE FM … TO … TO …` |
| **Area** | three or more positions joined by `TO` or a dash; or a list, by commas, semicolons or spaces, that ends where it began | `… TO … TO … TO POINT OF ORIGIN` |
| **Point** | any other position, such as an obstacle; each of a list that doesn't close | `OBST TOWER LGT (ASR 1252459) 381759.60N0902415.30W` |

- **Several shapes** in one NOTAM, as a TFR may define, each drawn.
- **No positions in the text:** the Q-line's circle (`coordinates`, `radius`),
  but only when its radius isn't the usual 5 NM nor a whole region (999).
- **Can't be placed:** positions given as a radial and distance from a navaid
  (`MXQ283028.5`) or by name. Those NOTAMs get no chip.

### What it shows

- **The title bar:** `NOTAM 12/002`, with the location's name, `Helena Rgnl`,
  or its ident for a NOTAM at another location.
- **Circles, areas and lines** in red, as the TFR map draws its areas.
- **Obstacles**, NOTAMs in the Obstacles group, as the FAA chart's symbol: a
  narrow inverted V with a dot at its base on the obstacle, taller from
  1,000 ft AGL as on the chart, with no rays for lights, since most obstacle
  NOTAMs are about lights that are out. Its heights, MSL with AGL in
  parentheses, `1,126' (999')`, as the obstacles screen gives them, from the
  text's `1126FT (999FT AGL)`, when the NOTAM names one obstacle. The label
  goes to the left of the symbol when it wouldn't fit on the right.
- **Other points** as red dots.
- **The airport** in blue with its ident, when it's within 30 NM of the NOTAM,
  so you can see where the NOTAM is from the field. The navaid screen
  doesn't pass a position, so its maps have none.
- **How far and which way:** a light blue dashed line to the NOTAM, labelled
  halfway with the distance and compass point, `2.8 NM WSW`, the compass point
  from the magnetic heading, as the obstacles screen gives it. Not shown
  within 0.5 NM of where it's measured from.
- **Measured from what the NOTAM names:** a NOTAM's note after its position,
  `(2.76NM SW HLN)`, says what it's measured from. Of the airports and navaids
  with that ident, the map takes the one at the distance stated (within 5% or
  0.15 NM), the airport when both are, as with a navaid on the field; so at
  HLN, where the FAA measures from the HLN VORTAC 1.2 NM east of the field,
  the line runs from `HLN VORTAC`, marked beside the airport. With no note, or
  no match, the line runs from the airport, to the NOTAM's point, its circle's
  centre, or the middle of the rest. Of 12,832 NOTAMs with such a note (13 Dec
  2026), the distance matched the airport for 12,035 (2,109 with a navaid on the
  field too), only a navaid for 47, and nothing for 750.
- **Colors** from `colors.xml`: `red_700` for what the NOTAM covers (the TFR
  map's too), `blue_800` for the airport and the label, `blue_300` for the
  line.
- **The fit:** everything shown, with a margin clear of the scale bar and the
  navigation bar the map runs under; a lone point gets at least 2 NM around
  it.

## Key NOTAMs on the airport screen

The airport screen lists, at the top of **Airport Info**, the NOTAMs that
matter most there, above **View NOTAMs**. `NotamDisplay.keyNotams()` picks:

- **closures and outages** (**Closure**, **Out of service**) of the runways,
  the aerodrome and its navaids, and runway **field condition** reports
  (FICON);
- that **apply now**, or start, or next become active by their schedule,
  **within a day**;
- not taxiway closures, **Limited** restrictions, ended NOTAMs, or outages of
  signs or taxiway lights (text naming `SIGN`, `HLDG PSN` or `TWY`, such as
  `RWY 04R HLDG PSN SIGN S SIDE LGT U/S`; a closure naming one stays).

Those applying now come first, then closures, outages and field conditions,
by subject, the soonest to apply first; at most six. Each row is the NOTAM,
cut at a word to about 70 characters and in plain language if that's on, with
below it, smaller, its status from `NotamDisplay.keyStatus()`: `Active for 2 h`, `Until 14 Dec
23:00Z`, `Permanent` or `From 15 Dec 14:00Z`, in UTC or the airport's time. A
field condition report is its surface and summary instead, with `Observed 3 h ago`
([above](#field-condition-reports)).
Each opens the airport's NOTAMs.

They come through `NotamRepository`, so the screen downloads them the first
time (or after 15 minutes) and the NOTAM screen then uses that copy; the rows
are added once they're in. With none, or none to be had, Airport Info is as
before: **View NOTAMs** and **View D-ATIS**.

## Pull-to-refresh with Compose

The activity's `SwipeRefreshLayout` asks whether the page can scroll up
before taking a downward drag. A view list tells it by starting a nested
scroll as the touch begins; a Compose list starts too late. So
`FragmentBase.canSwipeRefreshChildScrollUp()` lets a fragment answer, and
`FragmentActivityBase` asks the current fragment. The NOTAM fragment answers
from its list's scroll position, so a pull down mid-list scrolls it rather
than refreshing.

## Tests

`NotamDisplayTest` covers parsing what the API sends, subjects and badges
from the Q-code and from the text,
statuses and durations, the order, times in UTC and local (across daylight
saving), the subtitle, the shared text, new NOTAMs, ended ones, plain
language, schedules and Q-line details. `NotamGeometryTest` covers where a
NOTAM is, on real NOTAM texts: points, circles (metric too), areas, lists
that close, lines, several shapes in one, the Q-line's circle, what isn't a
position, nearness, obstacle heights, bearings, the middle of the shapes, and
reading and matching what a NOTAM says it's measured from. `NotamScheduleTest`
covers each schedule form, windows past midnight, the NOTAM's period, and what
isn't understood. `keyNotamsForTheAirportScreen` covers the airport screen's selection,
order, limit and statuses.
