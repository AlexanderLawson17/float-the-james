# /float — James River Float Check (Richmond, VA)

Check current James River conditions and weekend weather to decide if tubing is a go.

## Usage
```
/float
/float 6/14
/float 2026-06-14
/float tomorrow
```

Accepts a date (M/D, YYYY-MM-DD, or relative like "tomorrow"). If no date is specified, check conditions for the upcoming Saturday and Sunday. Use the date to calculate how many days out the target is, which determines which upstream gauges matter most for predicting levels.

---

## Steps

### Step 1: Fetch ALL upstream gauges (run in parallel)

Fetch gage height (ft) and discharge (cfs) from every James River mainstem USGS gauge. Use this URL pattern:
`https://waterdata.usgs.gov/nwis/uv?site_no=SITE_NO&PARAmeter_cd=00065,00060`

Gauges listed upstream → downstream with approximate travel time to Richmond:

| Gauge | USGS Site | Travel to RVA | Notes |
|-------|-----------|---------------|-------|
| **Buchanan** | 02019500 | ~3-4 days | Headwaters, first major gauge |
| **Holcomb Rock** (near Lynchburg) | 02025500 | ~2-3 days | Key rain catchment |
| **Bent Creek** | 02026000 | ~2 days | Between Lynchburg & Scottsville |
| **Scottsville** | 02029000 | ~1.5 days | Midpoint, good pulse indicator |
| **Cartersville** | 02035000 | ~1 day | Last upstream gauge before RVA |
| **Westham (Richmond)** | 02037500 | — | **This is the float gauge** |

Look for a **rising pulse** — if upstream gauges are significantly higher than downstream ones, water is on its way. Compare current readings to identify any wave propagating downstream.

### Step 2: How's the James

Fetch `https://howsthejamesrva.com` for the full site data:
- Current conditions (level, flow, water temp, condition rating)
- Best Days to Paddle forecast (ratings/scores for upcoming days)
- Float time estimates for Pony Pasture → Reedy Creek and Reedy Creek → 14th St
- Water quality / bacteria readings
- Note: site loads dynamically, WebFetch may not get live data. If so, report what the USGS gauges show.

### Step 3: Weather & Wind

**Richmond** — Fetch NWS forecast:
`https://forecast.weather.gov/MapClick.php?lat=37.540759&lon=-77.433932`
Get the target day(s) forecast — temps, precipitation chance, storms, heat advisories, **and wind speed/direction/gusts**.

**Lynchburg (upstream rain)** — Fetch NWS forecast:
`https://forecast.weather.gov/MapClick.php?lat=37.414&lon=-79.1428`
Check for rain in the next 1-3 days that could raise Richmond levels by the target float day.

**Buchanan (far upstream rain)** — Fetch NWS forecast:
`https://forecast.weather.gov/MapClick.php?lat=37.7318&lon=-79.6800`
Check for rain in the headwaters region (takes 3-4 days to reach RVA).

**Wind context for floating:** The James flows roughly west→east through Richmond. Wind impacts:
- E/SE wind (into your face) = slower float, harder paddling, annoying on flatwater
- W/NW wind (at your back) = faster float, helps push you downstream
- Calm / < 5 mph = negligible effect
- 10-15 mph = noticeable on open water, can stall a tube on flatwater sections
- 15+ mph with gusts = miserable in a tube, especially Huguenot Flatwater stretch

## Tubing Thresholds

| Level (Westham) | Verdict |
|-----------------|---------|
| < 3.5 ft | No go — too low, walking your tube |
| 3.5 - 4.0 ft | Marginal — lots of rock scraping, slow |
| 4.0 - 4.5 ft | Decent — some scraping but floatable |
| 4.5 - 5.5 ft | Ideal — enough cushion, good flow |
| 5.5 - 7.0 ft | Strong current — fun but respect the rapids |
| > 7.5 ft | Unsafe — do not go |

Water temp above 75°F = comfortable. Below 65°F = cold.

## Routes (experienced — will tube Class II-IV)

| Route | Distance | Class | Paddle Time (leisurely) | Tube Estimate | Notes |
|-------|----------|-------|------------------------|---------------|-------|
| Huguenot Flatwater → Pony Pasture | ~2.5 mi | Flatwater | ~1.5 hr | ~2-2.5 hr | Lazy float, slowest at low levels, most wind-exposed |
| Pony Pasture → Reedy Creek | 3.8 mi | I-II | 3h 40m | ~4-5 hr | The standard float, some rapids |
| Reedy Creek → 14th St Takeout | 2.3 mi | II-IV | 2h 13m | ~3 hr | Shortest but spiciest, Hollywood/Pipeline rapids |
| Pony Pasture → 14th St Takeout | 6.1 mi | I-II → II-IV | ~5-6 hr | ~6-8 hr | Full day, combines both sections |

Tube estimates assume current-only propulsion (no paddling) and add ~30-50% to paddle times depending on water level. Lower water = more time due to getting stuck on rocks.

## Output Format

Provide a concise report:

```
JAMES RIVER FLOAT REPORT — [date]

UPSTREAM GAUGES (↓ = downstream)
  Buchanan:     X.XX ft / XXX cfs   [rising/falling/steady] — 3-4 days out
  Holcomb Rock: X.XX ft / XXX cfs   [rising/falling/steady] — 2-3 days out
  Bent Creek:   X.XX ft / XXX cfs   [rising/falling/steady] — 2 days out
  Scottsville:  X.XX ft / X,XXX cfs [rising/falling/steady] — 1.5 days out
  Cartersville: X.XX ft / X,XXX cfs [rising/falling/steady] — 1 day out
  ► Westham:    X.XX ft / X,XXX cfs [rising/falling/steady] — FLOAT GAUGE
  Water temp:   XX°F

PULSE CHECK: [Is there a wave moving downstream? e.g., "Scottsville 40% higher than
  Westham — expect bump in ~1.5 days" or "Flat across all gauges — no help coming"]

WEATHER ([target day])
  High: XX°F
  Rain: XX% chance
  Storms: [yes/no, timing]
  Wind: XX mph [direction] gusting XX — [impact: tailwind/headwind/crosswind/calm]
  Upstream rain (Buchanan/Lynchburg): [summary + when it would arrive at RVA]

FLOAT ESTIMATES (at current level)
  Huguenot → Pony Pasture:  ~2.5 mi  | tube ~X-X hr  | [wind impact]
  Pony Pasture → Reedy Crk: 3.8 mi   | tube ~X-X hr  | [wind impact]
  Reedy Crk → 14th St:      2.3 mi   | tube ~X hr    | [wind impact]
  Full run (PP → 14th):     6.1 mi   | tube ~X-X hr  | [wind impact]

VERDICT: [GO / MARGINAL / NO GO]
  [1-2 sentence explanation]
  Best route: [recommendation based on level + wind]
```

## iMessage Notifications (optional, macOS only)

After the report, the command can offer to text you a summary via iMessage. This requires:

1. **macOS** with Messages.app configured for iMessage
2. **Accessibility permissions** for osascript (System Settings > Privacy > Accessibility)
3. **A `.env.local` file** with your phone number (never committed to git)

### Setup

Create `~/.claude/.env.local` (or `.env.local` in your project root):

```bash
# /float — iMessage notification number
FLOAT_PHONE_NUMBER=+15551234567
```

The command reads `FLOAT_PHONE_NUMBER` from `~/.claude/.env.local` at runtime. If the file or variable doesn't exist, the text offer is silently skipped and the report is displayed normally.

Add `.env.local` to your `.gitignore`:
```
.env*.local
```
