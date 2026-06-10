# float-the-james

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) slash command that checks James River conditions in Richmond, VA to decide if it's a good day to float.

Pulls real-time data from 6 USGS gauges, NWS weather forecasts, and [How's the James](https://howsthejamesrva.com) to give you a go/no-go tubing verdict.

## What it does

- Reads all 6 mainstem James River USGS gauges from Buchanan to Richmond
- Detects upstream water pulses (rain in Lynchburg takes 2-3 days to reach RVA)
- Checks Richmond + upstream weather, wind speed/direction, and rain forecasts
- Estimates tube float times per route adjusted for water level and wind
- Gives a GO / MARGINAL / NO GO verdict with route recommendation
- Optionally texts you the summary via iMessage (macOS)

## Install

Copy `float.md` into your Claude Code commands directory:

```bash
# Global (available in all projects)
cp float.md ~/.claude/commands/float.md

# Project-specific
cp float.md .claude/commands/float.md
```

## Use

```
/float              # check conditions for this weekend
/float 6/14         # check for a specific date
/float tomorrow     # relative dates work too
```

## Example output

```
JAMES RIVER FLOAT REPORT — Saturday 6/13/2026

UPSTREAM GAUGES (downstream order)
  Buchanan:     2.35 ft /   629 cfs [steady]  — 3-4 days out
  Holcomb Rock: 4.31 ft /   961 cfs [steady]  — 2-3 days out
  Bent Creek:   2.75 ft /   662 cfs [steady]  — 2 days out
  Scottsville:  3.08 ft / 1,400 cfs [steady]  — 1.5 days out
  Cartersville: 0.98 ft / 1,330 cfs [steady]  — 1 day out
  > Westham:    3.73 ft / 1,320 cfs [falling] — FLOAT GAUGE
  Water temp:   82.6 F

PULSE CHECK: Flat across all 6 gauges — no wave building. No help coming.

WEATHER (Saturday 6/13)
  High: 92 F
  Rain: 0% — sunny
  Storms: no
  Wind: W 5 mph — slight tailwind, negligible
  Upstream rain: Wed 70-80% but light (0.1-0.25 in). Not enough to raise levels.

FLOAT ESTIMATES (at 3.73 ft — low water)
  Huguenot > Pony Pasture:  ~2.5 mi  | tube ~2.5-3 hr  | tailwind helps
  Pony Pasture > Reedy Crk: 3.8 mi   | tube ~5-6 hr    | slow, lots of dragging
  Reedy Crk > 14th St:      2.3 mi   | tube ~3-3.5 hr  | rapids concentrate flow
  Full run (PP > 14th):     6.1 mi   | tube ~7-9 hr    | all-day commitment

VERDICT: MARGINAL / NO GO
  3.73 ft and falling. More walking than floating at this level.
  Best play: hang at Pony Pasture, swim rapids, beers on rocks.
  If you must float: Reedy Crk > 14th St is least affected by low water.
```

## Gauges

| Gauge | USGS Site | Travel to RVA |
|-------|-----------|---------------|
| Buchanan | [02019500](https://waterdata.usgs.gov/monitoring-location/USGS-02019500/) | ~3-4 days |
| Holcomb Rock | [02025500](https://waterdata.usgs.gov/monitoring-location/USGS-02025500/) | ~2-3 days |
| Bent Creek | [02026000](https://waterdata.usgs.gov/monitoring-location/USGS-02026000/) | ~2 days |
| Scottsville | [02029000](https://waterdata.usgs.gov/monitoring-location/USGS-02029000/) | ~1.5 days |
| Cartersville | [02035000](https://waterdata.usgs.gov/monitoring-location/USGS-02035000/) | ~1 day |
| Westham (Richmond) | [02037500](https://waterdata.usgs.gov/monitoring-location/USGS-02037500/) | You are here |

## iMessage notifications (optional)

On macOS, the command can text you the summary via iMessage. Create `~/.claude/.env.local`:

```bash
FLOAT_PHONE_NUMBER=+15551234567
```

If the env var isn't set, the text offer is skipped silently. See `float.md` for full setup details.

## Adapt for your river

This is built for Richmond but works for any river. Swap the USGS site numbers, adjust thresholds, update NWS coordinates, and change the routes. See the customization section in `float.md`.

## License

MIT
