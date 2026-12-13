# 🔭 Yamunanagar Sky Calendar (AstroMaster 130EQ)

A lightweight, bilingual (**English / हिंदी**) daily astronomical observing calendar for 
**Yamunanagar, Haryana, India** (`30.13° N, 77.27° E`, IST), covering 
**December 13, 2026 – December 31, 2027**. Built specifically for the 
**Celestron AstroMaster 130EQ** (130 mm aperture, 650 mm focal length, f/5 Newtonian), it combines precomputed ephemeris data with live atmospheric weather.

---

## ✨ Key Features

- **Night-by-Night Observing Calendar (Dec 2026 – Dec 2027):** Each date covers that evening through the next morning, displaying sunset/sunrise,
- astronomical darkness windows, Moon illumination, rise/set times, and lunar crater viewing tips along the terminator.
- **Planets, Deep-Sky Objects & Events:**
  - **7 Planets:** Mercury, Venus, Mars, Jupiter, Saturn, Uranus, and Neptune with observing windows, peak altitude, and compass direction.
  - **36 Deep-Sky Objects (DSOs):** 9 nebulae, 6 galaxies, 16 open/globular clusters, and 5 double stars.
  - **Special Events & Conjunctions:** Meteor showers, planetary oppositions, Mercury elongations, close Moon–planet conjunctions, and the **August 2, 2027 partial solar eclipse**.
- **Live Night-Sky Weather & Haze Scoring:**
  - Pulls 16-day hourly forecasts (total + low/mid/high cloud cover, visibility, temperature, humidity, dew-point spread, wind, and rain probability) and 5-day air-quality haze data (PM2.5 and Aerosol Optical Depth).
  - Computes an overall night stargazing score (`0–100`), highlights the clearest observing hour, and flags **dew risk**, **mount-vibration wind**, and **heavy smog/haze**.
- **Per-Object Visibility Chances (`%`) & Top Picks:** Estimates each target's visibility percentage using AstroMaster 130EQ detectability, target altitude, moonlight interference, and hourly weather at the object's best viewing time, surfacing the top 5 targets for the night.
- **Real-Time Solar Weather Monitor:**
  - **Live Satellite Imagery Switcher:** NASA SDO AIA Multi-band Composite (`211/193/171 Å`), Hot Flare EUV (`131 Å`), Chromosphere/Prominence (`304 Å`), White-light Sunspots (`HMI`), and NASA/ESA SOHO `LASCO C2` Coronagraph—with automatic fallback to NOAA GOES SUVI imagery.
  - **Live Space Weather Metrics:** Active sunspot region table (AR number, heliographic location, spot count/area, magnetic class, and C/M/X flare probabilities), GOES X-ray flux class, NOAA R/S/G storm scales, 3-day space weather forecast, and planetary Kp index.
- **AstroMaster 130EQ Equipment Guide:** Per-object eyepiece, 2× Barlow, and filter recommendations plus a collapsible gear checklist.
- **Bilingual UI & Zero Dependencies:** Instant **English / हिंदी** toggle with `localStorage` persistence; pure HTML, CSS, and vanilla JavaScript with no build step or API keys required.

---

## 🛰️ Live Data Sources

| Data Type | Provider / Endpoint | Coverage |
| :--- | :--- | :--- |
| **Hourly Weather & Clouds** | [Open-Meteo Forecast API](https://open-meteo.com/) (ECMWF / NOAA models) | Current + 16 days |
| **PM2.5 & Aerosol Haze (AOD)** | [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) (ESA Copernicus CAMS) | 5 days |
| **Active Regions, X-Ray Flux, Kp & Scales** | [NOAA SWPC](https://services.swpc.noaa.gov/) (`solar_regions.json`, `xrays-6-hour.json`, `noaa-scales.json`, `noaa-planetary-k-index.json`) | Real-time + 3-day forecast |
| **Live Solar Imagery** | [NASA SDO](https://sdo.gsfc.nasa.gov/), [NASA/ESA SOHO](https://soho.nascom.nasa.gov/), & NOAA GOES SUVI (fallback) | Near real-time |

---

## 📁 Project Structure

```text
.
├── index.html   # Complete UI, weather/solar API integration, visibility scoring, and 130EQ guide
└── data.json    # Precomputed daily ephemeris (Dec 2026 – Dec 2027) for Yamunanagar (IST)
```

---

## 🚀 Running Locally or Deploying

Because the app fetches `data.json` via `fetch()`, opening `index.html` directly via `file://` will be blocked by browser CORS policies. Run it through any local server or static host:

### Local Server
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

### GitHub Pages
1. Ensure the main file is named `index.html` (lowercase) alongside `data.json` in the repository root.
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to `Deploy from a branch`, **Branch** to `main`, and folder to `/ (root)`, then click **Save**.

---

## ⚠️ Solar Observing Safety

Never point the AstroMaster 130EQ or its finderscope at the Sun without a **certified ISO 12312-2 full-aperture (130 mm) front solar filter** securely mounted over the front of the tube and the finderscope capped. Never use eyepiece-mounted solar filters.
