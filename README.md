# KrishiSync — National Geo-Intelligent Harvest & Procurement Portal

> **Decoding Procurement Delays** — Empowering Indian farmers by mitigating APMC/e-NAM procurement uncertainties, forecasting optimal harvest windows, and optimizing agricultural inputs through a unified, accessible web portal.

**Live Website:** <https://mingfey.github.io/KrishiSync/>

## Preview

### 1. Geo-Intelligent Farm Dashboard
*Active farm & crop profile, real-time harvest readiness, IMD weather risk alerts, regional mandi rates vs. MSP, 7-day price/weather outlook, and unified action plan.*

![KrishiSync Geo-Intelligent Farm Dashboard](./Screenshot%202026-12-14%20203346.png)

### 2. All-India Interactive GIS Map
*Switchable Terrain & Relief, Satellite + Labels, and Street Atlas views across all 28 States & 8 Union Territories, paired with a live location inspector and nearby APMC/e-NAM mandis.*

![KrishiSync All-India Interactive GIS Map](./Screenshot%202026-12-14%20203437.jpg)

### 3. Expandable Navigation Menu & Accessibility Quick Tools
*Top-left collapsible navigation drawer with keyboard shortcuts (`Alt+1`–`Alt+4`, `Alt+V`), KrishiVoice multilingual audio, Read Current Page Aloud, accessibility settings, and quick language switcher.*

<p align="left">
  <img src="./Screenshot%202026-12-14%20203503.png" alt="KrishiSync Expandable Navigation Menu and Quick Tools" width="340" />
</p>

## The Problem

Indian farmers face a connected decision-making gap across crop planning, weather shifts, harvesting, and mandi procurement:

* **Operational Bottlenecks:** 7–10 day wait times at traditional APMC mandis due to unorganized scheduling and manual slotting.
* **Data Fragmentation:** Critical data from IMD (weather), ISRO Bhuvan (GIS/soil), e-NAM (market pricing), and ICAR (agronomy) remain isolated across separate silos.
* **Climate & Spoilage Risk:** Delayed awareness of rapid weather shifts and open-air waiting at mandis lead to post-harvest spoilage and distress selling.
* **Digital & Language Barriers:** Limited regional-language audio guidance and complex interfaces restrict access for rural and small-scale farmers.

## Key Features

### 1. Geo-Intelligent Farm Dashboard
* **Dynamic Farm & Crop Profile:** Configure crop type, sowing date, and land area (auto-converted between Acres and Hectares) with regional crop recommendations for all 36 States & Union Territories.
* **Real-Time Decision KPIs:** Tracks the Optimal Harvest Window, Harvest Readiness gauge, IMD Weather & Rain Risk warnings, Top Regional Mandi Rate vs. MSP, and pre-allocated mandi wait times.
* **7-Day Outlook & Unified Action Plan:** Interactive Chart.js visualization pairing 7-day mandi price forecasts with rainfall probability, alongside clear Harvest, Market, and Input actions.

### 2. All-India Interactive GIS Map
* **Complete National Coverage:** Covers all **28 States and 8 Union Territories** using TopoJSON boundary dissolution (`topojson.merge`) for a clean, clutter-free All-India view with smooth drill-down into individual districts.
* **Multi-Layer Base Maps:** Switch seamlessly between **Terrain & Relief**, **Satellite + Labels**, and **Street Atlas** (Esri ArcGIS tiles with automatic CartoDB failover), plus toggleable boundaries and data overlays (Mandi Wait, Soil Moisture, Rainfall Risk).
* **Accessible Alternative:** Includes keyboard-accessible State/District dropdowns and instant search alongside the interactive Leaflet map, with one-click **Confirm & Go to Dashboard** sync.

### 3. Live APMC / e-NAM Mandi Rates & Scannable QR Gate Passes
* **Live Queue & Rate Comparison:** Compare nearby APMC/e-NAM procurement hubs by distance, modal rate vs. MSP, queue load, estimated wait time, and open slots.
* **Independent ISO/IEC 18004 QR Gate Passes:** Book multiple procurement slots where every confirmed booking locks an immutable, unique, scannable QR code rendered on a high-DPI canvas with a standard 4-module white quiet zone.
* **Pass Management & Persistence:** All booked passes persist locally (`localStorage`) with individual **Enlarge / Full Pass**, **Download PNG**, **Print**, **Inspect QR JSON Payload**, and **Cancel** actions.

### 4. ICAR Crop & ISRO Bhuvan Soil Advisory
* **ISRO Bhuvan 4×4 Sub-Field Grid:** Keyboard-navigable 16-sector parcel viewer supporting **NDVI**, **Soil Moisture**, and **N-P-K** modes.
* **Precision Fertilizer Calculator:** Calculates exact total and per-acre **Urea, DAP, MOP, and Organic Compost** dosages calibrated to farm acreage and soil pH.
* **Irrigation & IPM Pest Monitor:** Stage-wise irrigation guidelines and weather-calibrated Organic IPM & ICAR preventive remedies.

### 5. KrishiVoice — 8-Language Hybrid Audio & Voice Engine
* **8 Indian Languages:** Full UI translation and native-script voice advisories in **English, Hindi (हिन्दी), Malayalam (മലയാളം), Tamil (தமிழ்), Telugu (తెలుగు), Marathi (मराठी), Kannada (ಕನ್ನಡ), and Punjabi (ਪੰਜਾਬੀ)**.
* **3-Tier Audio Reliability:** Automatically uses matched device native voices when available, seamlessly switches to Cloud Regional TTS audio with sentence chunking for regional scripts, and includes an offline fallback.
* **Live Karaoke Captions & Commands:** Highlights spoken sentences in real time, supports `0.75x / 1.0x / 1.25x` playback speed, one-click `🔊 Listen` buttons across cards, and voice/chip navigation commands.

### 6. Accessibility & Institutional UX (WCAG 2.1 AA / GIGW 3.0)
* **Top-Left Expandable 3-Bar Navigation:** Clean, collapsible menu with live active-page badge and outside-click/`Esc` dismissal.
* **Accessibility Preferences Modal:** Persistent controls for **Text Scaling (`90%`–`130%`)**, **High Contrast Mode (WCAG AAA)**, **Easy-Read Spacing**, **Large 52px Touch Targets**, and **Reduced Motion**, plus screen-reader `aria-live` announcements and a Skip-to-Main-Content link.

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Alt + M` | Expand / Contract Top-Left Navigation Menu |
| `Alt + 1` | Open **Dashboard** |
| `Alt + 2` | Open **India GIS Map** |
| `Alt + 3` | Open **Mandi & Slot Booking** |
| `Alt + 4` | Open **Crop & Soil Advisory** |
| `Alt + V` | Open **KrishiVoice** Multilingual Audio Drawer |
| `Esc` | Close active menu, drawer, or modal |

## Tech Stack

* **Architecture:** Zero-build, single-file responsive web application (`index.html`) optimized for lightweight rural bandwidth and GitHub Pages hosting.
* **UI & Styling:** HTML5, Tailwind CSS (CDN), IBM Plex Sans, Merriweather, and Google Noto Sans Indian script fonts, Lucide Icons.
* **GIS & Mapping:** Leaflet.js `1.9.4`, TopoJSON Client `3.1.0`, Esri ArcGIS & CartoDB tile layers, India TopoJSON district boundaries.
* **Charts & QR Encoding:** Chart.js `4.4.1`, `qrcode-generator` `1.4.4` (ISO/IEC 18004).
* **Voice & Accessibility:** Web Speech API (`SpeechSynthesis` & `SpeechRecognition`), Cloud Regional TTS failover, WAI-ARIA landmarks & live regions.

## Running Locally

Because KrishiSync is a self-contained web application with no build step required:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mingfey/KrishiSync.git
   cd KrishiSync
   ```

2. **Launch locally:**
   * Open `index.html` directly in any modern browser, or
   * Serve via a local static server (recommended for full map & audio support):
     ```bash
     npx serve .
     # or
     python3 -m http.server 8000
     ```

3. Visit `http://localhost:8000` in your browser.

## Data Sources & Research References

* **ISRO Bhuvan & Google Earth Engine** — Spatial GIS mapping, terrain profiles, and localized soil parameters (`bhuvan.nrsc.gov.in`, `earthengine.google.com`)
* **IMD (India Meteorological Department) & OpenWeather** — Climate tracking, rainfall risk, and weather alerts
* **e-NAM (National Agriculture Market) & APMC** — Live market pricing, MSP benchmarks, and procurement slot alignment (`enam.gov.in`)
* **ICAR (Indian Council of Agricultural Research) & Soil Health Card** — Agronomy rules, NPK dosage logic, and IPM pest management (`icar.org.in`, `soilhealth.dac.gov.in`)

## Project Info

* **Event:** Smart India Hackathon (SIH) 2026
* **Theme:** Agriculture, FoodTech & Rural Development
* **Category:** Software
* **Team:** **SYNTAX ERRORISTS** (`{404};; Decoding Procurement Delays`)
* **Live Portal:** <https://mingfey.github.io/KrishiSync/>