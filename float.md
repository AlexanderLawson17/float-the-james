# /float — James River Float Check (Richmond, VA)

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) slash command that checks real-time James River conditions across 6 USGS gauges, weather forecasts, and upstream rain to give you a go/no-go tubing verdict for Richmond's Fall Line.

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

Gauges listed upstream to downstream with approximate travel time to Richmond:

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
- Float time estimates for Pony Pasture to Reedy Creek and Reedy Creek to 14th St
- Water quality / bacteria readings
- Note: site loads dynamically, WebFetch may not get live data. If so, report what the USGS gauges show.

### Step 3: Weather

**Richmond** — Fetch NWS forecast:
`https://forecast.weather.gov/MapClick.php?lat=37.540759&lon=-77.433932`
Get the target day(s) forecast — temps, precipitation chance, storms, heat advisories.

**Lynchburg (upstream rain)** — Fetch NWS forecast:
`https://forecast.weather.gov/MapClick.php?lat=37.414&lon=-79.1428`
Check for rain in the next 1-3 days that could raise Richmond levels by the target float day.

**Buchanan (far upstream rain)** — Fetch NWS forecast:
`https://forecast.weather.gov/MapClick.php?lat=37.7318&lon=-79.6800`
Check for rain in the headwaters region (takes 3-4 days to reach RVA).

## Tubing Thresholds

| Level (Westham) | Verdict |
|-----------------|---------|
| < 3.5 ft | No go — too low, walking your tube |
| 3.5 - 4.0 ft | Marginal — lots of rock scraping, slow |
| 4.0 - 4.5 ft | Decent — some scraping but floatable |
| 4.5 - 5.5 ft | Ideal — enough cushion, good flow |
| 5.5 - 7.0 ft | Strong current — fun but respect the rapids |
| > 7.5 ft | Unsafe — do not go |

Water temp above 75F = comfortable. Below 65F = cold.

## Routes (Richmond Fall Line)

- **Huguenot Flatwater to Pony Pasture** — Lazy flatwater, slowest at low levels
- **Pony Pasture to Reedy Creek** — 3.8 mi, Class I-II, the standard float
- **Pony Pasture to 14th St Takeout** — 6.1 mi, Class I-II then II-IV (Hollywood/Pipeline rapids), full day
- **Reedy Creek to 14th St** — 2.3 mi, Class II-IV only, shortest but spiciest

## Output Format

Provide a concise report:

```
JAMES RIVER FLOAT REPORT — [date]

UPSTREAM GAUGES (downstream order)
  Buchanan:     X.XX ft / XXX cfs   [rising/falling/steady] — 3-4 days out
  Holcomb Rock: X.XX ft / XXX cfs   [rising/falling/steady] — 2-3 days out
  Bent Creek:   X.XX ft / XXX cfs   [rising/falling/steady] — 2 days out
  Scottsville:  X.XX ft / X,XXX cfs [rising/falling/steady] — 1.5 days out
  Cartersville: X.XX ft / X,XXX cfs [rising/falling/steady] — 1 day out
  > Westham:    X.XX ft / X,XXX cfs [rising/falling/steady] — FLOAT GAUGE
  Water temp:   XX F

PULSE CHECK: [Is there a wave moving downstream? e.g., "Scottsville 40% higher than
  Westham — expect bump in ~1.5 days" or "Flat across all gauges — no help coming"]

WEATHER ([target day])
  High: XX F
  Rain: XX% chance
  Storms: [yes/no, timing]
  Upstream rain (Buchanan/Lynchburg): [summary + when it would arrive at RVA]

VERDICT: [GO / MARGINAL / NO GO]
  [1-2 sentence explanation]
  Best route: [recommendation based on level]
```

## Customization

This command is built for Richmond, VA but you can adapt it for any river system by:

1. Swapping the USGS site numbers for your local gauges
2. Adjusting the tubing thresholds for your river's characteristics
3. Updating the NWS forecast coordinates for your area
4. Modifying the routes section for your local put-in/take-out spots

Find USGS gauge stations at: https://waterdata.usgs.gov/nwis
