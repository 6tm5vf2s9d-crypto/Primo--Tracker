# Primo Tracker — personal iPhone PWA

## What is included
- 14-day Mandurah forecast, daily high/low/rain, current wind speed/direction.
- 10°C base GDD calculator.
- Primo Maxx application log with 5 / 15 / 30 mL per 100 m² presets and custom rate.
- Editable PGR GDD curve parameters.
- Granular and liquid fertiliser product register with N-P₂O₅-K₂O label percentages.
- Fertiliser application records, manual next date or repeat interval.
- Cumulative nutrient analytics, combined calendar, JSON backup/import.
- Local browser storage and offline app shell.

## Important limits
- PGR control percentages are an illustrative, adjustable model, not a validated kikuyu response prediction. Calibrate against observed growth on your lawn.
- The app's GDD calculation is daily mean temperature minus the 10°C base, floored at zero. It uses forecast daily highs/lows for current and forecast days. It does not yet download historical observed temperatures to backfill older dates; saved actual curves use the weather data available when loaded.
- Liquid fertiliser nutrient calculations use an editable density default of 1.00 g/mL. Change this to the product's density if known.
- Fertiliser NPK fields are interpreted as N, P₂O₅ and K₂O, matching common fertiliser labels.
- The user-entered Primo rates are recorded as requested, not verified or recommended application rates. Always follow the current Australian product label and check suitability for the turf species/site.
- Open-Meteo free API is for non-commercial use and requires attribution. Weather requires internet; app records remain on-device in this browser.
- Safari can clear local website data. Export JSON backups regularly.

## Install on iPhone
A PWA must be served from an HTTPS website to be installable from Safari. The files in this folder can be hosted as a private/unlisted static site, or served locally on a computer on the same network (local-network installation is less reliable and still needs a trusted HTTPS setup). The data itself is stored in Safari on the iPhone and is not uploaded by this app.

1. Upload the files to an HTTPS static host you control.
2. Open the HTTPS address in Safari on the iPhone.
3. Tap Share → Add to Home Screen.
4. Open Primo Tracker from the Home Screen.
5. Export a backup from Settings periodically.

Open-Meteo weather attribution: https://open-meteo.com/
