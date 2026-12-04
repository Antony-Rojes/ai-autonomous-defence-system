# TerraVision — AI Satellite Change Analysis

A geospatial intelligence platform that lets users select any region on an interactive map, retrieve historical satellite imagery, and run multimodal AI change detection to analyze environmental, urban, and terrain transformations.

---

## Overview

**TerraVision** combines interactive web mapping (**Leaflet.js** + **Leaflet.draw**), multi-source satellite imagery (**Google Earth Engine** with **NASA GIBS / MODIS** fallback), and **Groq Vision** (`llama-3.2-11b-vision-preview`) to generate structured before/after change reports—complete with quantitative metrics, severity ratings, and environmental impact summaries.

---

## Architecture

```mermaid
flowchart TD
    A[User Draws AOI Rectangle on Map] --> B[POST /api/images/fetch]
    B --> C[Node.js Image Service]
    C -->|Primary| D[Python GEE Microservice :5001<br/>Sentinel-2 SR Harmonized]
    C -->|Fallback| E[NASA GIBS / MODIS Terra<br/>No Auth Required]
    D --> F[Before & After Image URLs]
    E --> F
    F --> G[POST /api/analysis/compare]
    G --> H[Groq Vision API<br/>llama-3.2-11b-vision-preview]
    H --> I[Structured JSON Report<br/>Summary, Changes, Metrics, Severity]
```

---

## Satellite Image Sources

| Source | Dataset | Resolution | Coverage | Authentication |
| :--- | :--- | :---: | :---: | :--- |
| **Google Earth Engine** *(Primary)* | `COPERNICUS/S2_SR_HARMONIZED` (Sentinel-2) | `10 m/px` | 2015–present | `earthengine authenticate` |
| **NASA GIBS** *(Automatic Fallback)* | MODIS Terra CorrectedReflectance TrueColor | `~250 m/px` | 2000–present | None required |

- **Cloud Filtering:** GEE automatically selects the least-cloudy scene within the requested date range.
- **Zero-Config Fallback:** If the GEE microservice is offline or unauthenticated, the backend seamlessly falls back to NASA GIBS WMS imagery.

---

## AI Vision Pipeline

- **Primary Model:** `llama-3.2-11b-vision-preview` (via Groq API) — ingests paired before/after imagery and outputs structured JSON (`summary`, `changes[]`, `metrics{}`, `severity`, `environmental_impact`).
- **Text Fallback:** Automatically falls back to `llama-3.3-70b-versatile` if the vision model is unavailable.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript, Leaflet.js, Leaflet.draw, CartoDB Dark |
| **Backend** | Node.js, Express, Axios, Multer, `dotenv`, `cors` |
| **Geospatial Microservice** | Python, Flask, `earthengine-api`, Pillow, Requests |
| **AI Inference** | Groq SDK (`llama-3.2-11b-vision-preview`, `llama-3.3-70b-versatile`) |

---

## Repository Structure

```text
├── frontend/
│   ├── index.html                  # Main application UI
│   ├── css/style.css               # Application styles
│   └── js/
│       ├── app.js                  # Navigation & state management
│       ├── map.js                  # Leaflet map & rectangle AOI selector
│       └── analysis.js             # Image fetching & AI report rendering
├── backend/
│   ├── server.js                   # Express server entrypoint (port 3000)
│   ├── gee_server.py               # Flask microservice for Google Earth Engine (port 5001)
│   ├── package.json                # Node.js dependencies
│   ├── routes/
│   │   ├── images.js               # POST /api/images/fetch
│   │   └── analysis.js             # POST /api/analysis/compare
│   └── services/
│       ├── imageService.js         # GEE / NASA GIBS / Planetary Computer fetcher
│       └── analysisService.js      # Groq Vision comparison service
├── SETUP.md
├── .gitignore
└── README.md
```

---

## Getting Started

### 1. Prerequisites
- **Node.js** (v18+ recommended)
- **Python** (3.9+ if running the GEE microservice)
- **Groq API Key** *(required)* — create a free key at [console.groq.com/keys](https://console.groq.com/keys)
- **Google Earth Engine** *(optional)* — register at [earthengine.google.com](https://earthengine.google.com/)

### 2. Configure Environment
Create `backend/.env` (excluded from Git via `.gitignore`):
```env
GROQ_API_KEY=your_groq_api_key
PORT=3000
```

### 3. Run the Node.js Backend
```bash
cd backend
npm install
npm run dev
```
The server starts at `http://localhost:3000` and serves `frontend/` automatically.

### 4. Run the GEE Microservice *(Optional)*
```bash
cd backend
pip install earthengine-api flask Pillow requests
earthengine authenticate
python gee_server.py
```
The GEE bridge runs at `http://localhost:5001`. If skipped, the app uses NASA GIBS automatically.

---

## Example Regions to Analyze

| Location | Coordinates | Change Pattern |
| :--- | :---: | :--- |
| **Amazon Rainforest** | `-3°S, -60°W` | Deforestation & canopy loss |
| **Las Vegas** | `36°N, -115°W` | Rapid urban expansion |
| **Aral Sea** | `45°N, 59°E` | Surface water recession |
| **Dubai Coast** | `25°N, 55°E` | Coastal land reclamation |
| **Himalayan Glaciers** | `28°N, 86°E` | Glacial retreat |
| **Kerala Flood Zone** | `9°N, 76°E` | Flood inundation & recovery |

---

## Troubleshooting

- **`GROQ_API_KEY` not set:** Ensure `backend/.env` exists and defines `GROQ_API_KEY`.
- **`GEE not initialized`:** Run `earthengine authenticate` in your terminal, or omit `gee_server.py` to use the automatic NASA GIBS fallback.
- **Blank/cloudy imagery:** Try adjusting the date range or selecting a less cloud-covered region (coastlines and urban areas work best).
- **Port conflict:** Update `PORT` in `backend/.env` (e.g., `PORT=3001`).

---

## License

MIT
