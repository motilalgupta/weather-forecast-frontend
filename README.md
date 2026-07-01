# Weather Station Readout

A lightweight, dependency-free frontend that consumes a local Spring Boot weather API and renders a live "station readout" style forecast — built with plain HTML, CSS, and JavaScript.

## Preview

Displays current conditions for a city plus a multi-day forecast, styled like a monsoon weather instrument panel with animated rain/icon states and min–avg–max temperature gauges.

## Features

- Fetches live data from `GET /weather/forecast?city={city}&days={days}`
- Hero section with city, region, current temperature, and condition
- Condition-aware animated SVG icons (sun, cloud, rain shower, heavy rain, thunderstorm, fog, snow) — no external image requests
- Per-day temperature gauge (min / avg / max) scaled relative to the forecast period
- City and day-count controls to refetch without touching code
- Graceful error handling with an inline status message if the API is unreachable

## Tech Stack

- HTML5
- CSS3 (custom properties, no framework)
- Vanilla JavaScript (no build step, no dependencies)
- Google Fonts: Fraunces, Inter, JetBrains Mono

## Project Structure

```
weather-ui/
├── index.html      # Page structure
├── style.css        # Design system, layout, animations
├── script.js         # API calls + rendering logic
├── icons.js          # Standalone SVG weather-icon library
└── README.md
```

## Getting Started

### Prerequisites

- The backend API running locally at `http://localhost:8080` (Spring Boot weather service)
- CORS enabled on the backend for the origin this page is served from
- A local static file server (do **not** open `index.html` directly via `file://` — some browsers block `fetch()` from file URLs)

### Run locally

```bash
# from the project folder
npx serve .
# or
python -m http.server 5500
```

Then open the printed local URL (e.g. `http://localhost:5500`) in your browser.

### Configuration

The API base URL is set at the top of `script.js`:

```js
const API_BASE = 'http://localhost:8080/weather/forecast';
```

Update this if your backend runs on a different host or port.

## Troubleshooting

- **Blank forecast / status shows a fetch error** — confirm the backend is running and reachable at the configured `API_BASE`, and that it sends CORS headers allowing this page's origin.
- **`ResourceAccessException` / connection timeout on the backend** — this is a backend-to-upstream-API network issue (e.g. DNS/ISP interference), not a frontend issue. See backend logs.

## License

Internal/personal project — no license specified.
