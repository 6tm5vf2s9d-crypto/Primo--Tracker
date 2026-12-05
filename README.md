# Primo Tracker — All-Grass Advanced Edition

A personal lawn-management progressive web app (PWA). Supports common warm-season, cool-season, mixed and native lawn categories, with species-aware care notes. It is designed to be adaptable rather than prescribing one universal lawn program.

## Grass types in the profile
- Warm-season: Kikuyu, common couch/Bermuda, hybrid couch/Bermuda, buffalo/St Augustine, Zoysia, Queensland blue couch, carpet grass and centipede grass.
- Cool-season: perennial ryegrass, tall fescue, fine fescue, Kentucky bluegrass and bentgrass.
- Other: mixed grass lawn, native grass and other/not sure.

The Lawn Profile now displays a care guide for the selected grass type, covering indicative mowing approach, seasonal growth, irrigation considerations and management cautions. Heights and advice are broad starting points only; cultivar, local climate, soil, shade, use and equipment matter.

## Features
- 14-day weather forecast and daily high/low/rain/wind display.
- Growing degree day (GDD) calculator and adjustable Primo Maxx illustrative curve.
- Lawn profile with grass type, area, soil, sun exposure and goals.
- Species-aware care guide for supported grass categories.
- Maintenance task planner and seasonal guide.
- Weed and treatment log with label-safety reminders.
- Irrigation run-time calculator using measured precipitation rate, plus watering log.
- Renovation checklist.
- Granular and liquid fertiliser register and application history.
- Cumulative N, P₂O₅ and K₂O analytics.
- Local JSON backup and restore.

## Important limitations and safe use
- Species care notes are general horticultural guidance, not a diagnosis or a fertiliser/herbicide prescription. Exact cultivars and local conditions can materially change recommendations.
- Identify the grass and weed before applying herbicides. Read the current Australian product label for permitted turf species, rates, conditions, PPE and re-entry requirements. Never assume a product is safe for every grass type.
- Primo Maxx control percentages are an illustrative adjustable model, not a validated prediction for a particular turf species, cultivar or application method. Follow the current product label.
- Irrigation calculations use user-entered measured precipitation rate and are not a watering prescription. Follow local water restrictions.
- Fertiliser analytics interpret label values as N, P₂O₅ and K₂O. Liquid calculations use the editable density setting (default 1.00 g/mL).
- Data is stored in local browser storage on this device. Export backups regularly; clearing browser website data can erase records.
- Weather refresh requires internet. Open-Meteo attribution is included in the app; its free API is for non-commercial use.

## Deploy / update
Upload `index.html`, `manifest.webmanifest`, `sw.js` and `README.md` to the root of the GitHub Pages repository (same level, not inside a subfolder). The service-worker cache version is incremented to v2 so installed app users can receive the updated shell after reload.

Open the HTTPS GitHub Pages address in Safari and use Share → Add to Home Screen to install. Existing local records use the same `primoTrackerDataV1` storage key and should remain available in the same browser origin. Export a backup before updating as a precaution.

Weather data: https://open-meteo.com/
