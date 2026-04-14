---
name: geospatial-dashboards
description: Build Palantir-style geospatial intelligence dashboards with real-time tracking (planes, satellites, vehicles), traffic cams, panoptic detection, and classified intel aesthetics. Use when creating situational awareness systems, OSINT tools, surveillance dashboards, or any project requiring map-based real-time data visualization with a military/intelligence aesthetic.
---

# Geospatial Intelligence Dashboards

Build "Google Earth + Palantir" style dashboards with real-time tracking, live camera feeds, and AI-powered detection.

**Inspired by:** Bilawal Sidhu (@bilawalsidhu) — Ex-Google PM (AR/VR & 3D Maps), TED Curator

## Workflow (Bilawal's Approach)

1. **Claude** — Ideate and drive architecture
2. **Codex** — Implement features via coding sessions
3. **Gemini** — Long context reviews, spatial tasks, multi-modal analysis

## Core Capabilities

### 1. Real-Time Tracking

| Data Type | Source | API |
|-----------|--------|-----|
| **Aircraft** | ADS-B Exchange, OpenSky | `opensky-network.org/api` |
| **Satellites** | N2YO, CelesTrak | `n2yo.com/api`, TLE data |
| **Ships** | AIS, MarineTraffic | `marinetraffic.com/api` |
| **Vehicles** | GPS fleet APIs | Various |

### 2. Live Camera Feeds

| Source | Coverage | API |
|--------|----------|-----|
| **Traffic Cams** | US cities | DOT APIs (TxDOT, Caltrans, etc.) |
| **Webcams** | Global | `windy.com/webcams` |
| **Public CCTV** | Various | OSINT sources |

### 3. Map Layers

| Provider | Use Case | Library |
|----------|----------|---------|
| **Mapbox GL JS** | Vector tiles, 3D terrain | `mapbox-gl` |
| **Deck.gl** | Large-scale data viz | `@deck.gl/core` |
| **CesiumJS** | 3D globe, satellite orbits | `cesium` |
| **Leaflet** | Simple 2D maps | `leaflet` |

### 4. AI/ML Integration

| Capability | Model | Use |
|------------|-------|-----|
| **Object Detection** | YOLOv8, DETR | Vehicles, people, objects |
| **Panoptic Segmentation** | SAM, Mask2Former | Everything detection |
| **VLM Analysis** | GPT-4V, Gemini | Scene understanding |

## Intelligence Aesthetic (SCIF Style)

### Color Palette

```css
:root {
  --bg-primary: #0a0a0a;
  --bg-secondary: #111111;
  --accent-green: #00ff41;      /* Classic terminal green */
  --accent-amber: #ffb000;       /* Amber/warning */
  --accent-red: #ff3333;         /* Alert/hostile */
  --accent-blue: #00b4ff;        /* Friendly/info */
  --text-primary: #e0e0e0;
  --grid-lines: rgba(0, 255, 65, 0.1);
}
```

### Typography

```css
font-family: 'JetBrains Mono', 'Fira Code', 'IBM Plex Mono', monospace;
text-transform: uppercase;
letter-spacing: 0.05em;
```

### UI Elements

- **CRT scan lines** — CSS overlay for retro monitor effect
- **FLIR palette** — Thermal imaging color scheme (white-hot, black-hot)
- **Grid overlays** — Military-style coordinate grids
- **Corner brackets** — `[ TARGET ACQUIRED ]` style framing
- **Blinking indicators** — Status lights, radar sweeps
- **Redacted text** — `█████` style censorship effects

### Example CRT Effect

```css
.crt-overlay {
  pointer-events: none;
  position: fixed;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    rgba(0, 0, 0, 0.15),
    rgba(0, 0, 0, 0.15) 1px,
    transparent 1px,
    transparent 2px
  );
}

.screen-flicker {
  animation: flicker 0.15s infinite;
}

@keyframes flicker {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.98; }
}
```

## Quick Start Stack

### Frontend

```bash
npx create-next-app@latest intel-dashboard --typescript --tailwind
cd intel-dashboard
npm install mapbox-gl @deck.gl/core @deck.gl/layers
npm install @turf/turf  # Geospatial analysis
```

### Basic Map Setup

```typescript
// components/IntelMap.tsx
import Map from 'react-map-gl';
import DeckGL from '@deck.gl/react';
import { ScatterplotLayer, ArcLayer } from '@deck.gl/layers';

export function IntelMap() {
  const layers = [
    new ScatterplotLayer({
      id: 'aircraft',
      data: flightData,
      getPosition: d => [d.longitude, d.latitude],
      getRadius: 5000,
      getFillColor: [0, 255, 65],
    }),
  ];

  return (
    <DeckGL
      initialViewState={INITIAL_VIEW}
      controller={true}
      layers={layers}
    >
      <Map mapStyle="mapbox://styles/mapbox/dark-v11" />
    </DeckGL>
  );
}
```

## Data Sources (Free/OSINT)

### Aircraft Tracking

```bash
# OpenSky Network (free, rate-limited)
curl "https://opensky-network.org/api/states/all?lamin=25&lamax=50&lomin=-125&lomax=-66"

# ADS-B Exchange (community)
curl "https://adsbexchange.com/api/aircraft/json"
```

### Satellite Tracking

```bash
# N2YO API (free tier)
curl "https://api.n2yo.com/rest/v1/satellite/above/41.702/-76.014/0/70/18/&apiKey=YOUR_KEY"

# CelesTrak TLE data (free)
curl "https://celestrak.org/NORAD/elements/gp.php?GROUP=active&FORMAT=tle"
```

### Traffic Cameras

```bash
# TxDOT (Texas)
curl "https://api.cctv.its.txdot.gov/cameras"

# Caltrans (California)  
curl "https://cwwp2.dot.ca.gov/data/d7/cctv/cctvStatusD07.json"
```

## Advanced Features

### Satellite Orbit Visualization (Cesium)

```typescript
import * as Cesium from 'cesium';
import * as satellite from 'satellite.js';

// Parse TLE and propagate orbit
const satrec = satellite.twoline2satrec(tleLine1, tleLine2);
const positions = [];

for (let i = 0; i < 1440; i++) { // 24 hours, minute intervals
  const date = new Date(Date.now() + i * 60000);
  const positionAndVelocity = satellite.propagate(satrec, date);
  const gmst = satellite.gstime(date);
  const position = satellite.eciToGeodetic(positionAndVelocity.position, gmst);
  positions.push(Cesium.Cartesian3.fromRadians(
    position.longitude,
    position.latitude,
    position.height * 1000
  ));
}
```

### Panoptic Detection Integration

```python
# Using Ultralytics YOLOv8
from ultralytics import YOLO

model = YOLO('yolov8x-seg.pt')  # Segmentation model

# Run on video stream
results = model.predict(
    source='rtsp://camera_feed',
    stream=True,
    conf=0.5,
    classes=[0, 1, 2, 3, 5, 7]  # person, bicycle, car, motorcycle, bus, truck
)
```

## Project Structure

```
intel-dashboard/
├── components/
│   ├── Map/
│   │   ├── IntelMap.tsx
│   │   ├── layers/
│   │   │   ├── AircraftLayer.tsx
│   │   │   ├── SatelliteLayer.tsx
│   │   │   └── TrafficCamLayer.tsx
│   │   └── overlays/
│   │       ├── CRTOverlay.tsx
│   │       └── GridOverlay.tsx
│   ├── Panels/
│   │   ├── TargetInfo.tsx
│   │   ├── StatusBar.tsx
│   │   └── AlertFeed.tsx
│   └── UI/
│       ├── Terminal.tsx
│       └── DataTable.tsx
├── hooks/
│   ├── useFlightData.ts
│   ├── useSatelliteData.ts
│   └── useTrafficCams.ts
├── lib/
│   ├── api/
│   │   ├── opensky.ts
│   │   ├── n2yo.ts
│   │   └── traffic.ts
│   └── utils/
│       ├── coordinates.ts
│       └── tle-parser.ts
└── styles/
    └── intel-theme.css
```

## Resources

### Bilawal Sidhu

- **Twitter:** @bilawalsidhu
- **Substack:** spatialintelligence.ai
- **YouTube:** Deep dives on spatial AI

### Key Articles

- "AI Can Now Build 3D Worlds… And Live Inside Them"
- "The Untold Story of Google Earth"
- "Gaussian Splatting the World with Satellite 3D"
- "Beyond the Blue Dot: Visual Positioning Systems"

### Libraries

| Library | Purpose |
|---------|---------|
| `mapbox-gl` | Vector tile maps |
| `deck.gl` | WebGL data visualization |
| `cesium` | 3D globe, satellites |
| `satellite.js` | TLE parsing, orbit propagation |
| `turf` | Geospatial analysis |
| `three.js` | 3D graphics |

## Tips

1. **Start simple** — Get a dark map with one data layer working first
2. **Real-time updates** — Use WebSockets or polling (5-30s intervals)
3. **Performance** — Deck.gl handles millions of points; cluster when zoomed out
4. **Aesthetics matter** — The "SCIF look" is half the appeal; invest in UI polish
5. **AI integration** — Add VLM analysis for camera feeds (describe what's happening)

## Example Projects to Study

- **FlightRadar24** — Aircraft tracking UI patterns
- **Marine Traffic** — Ship tracking, AIS visualization
- **SkyWatch** — Satellite imagery
- **Palantir Gotham** — Intelligence platform aesthetics (screenshots online)

---

*"Their 18 month implementation cycles are competing against someone with a laptop and two API keys."* — @Lat3ntG3nius
