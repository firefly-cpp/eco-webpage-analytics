<p align="center">
  <img alt="EcoWeb logo" width="150" src="frontend/src/assets/logo2.png">
</p>

<h1 align="center">
EcoWeb - Transparent, standards-aligned estimation of the carbon footprint of web pages
</h1>

<p align="center">
  <img alt="Python 3.11" src="https://img.shields.io/badge/python-3.11-blue">
  <img alt="Vue.js 3" src="https://img.shields.io/badge/Vue.js-3-42b883">
  <img alt="SWDM v4" src="https://img.shields.io/badge/model-SWDM%20v4-2ea44f">
  <a href="LICENSE">
    <img alt="License: EUPL-1.2" src="https://img.shields.io/badge/license-EUPL--1.2-blue">
  </a>
</p>

<p align="center">
  <a href="#-about">📋 About</a> •
  <a href="#-detailed-insights">✨ Detailed insights</a> •
  <a href="#-installation">📦 Installation</a> •
  <a href="#-usage">🚀 Usage</a> •
  <a href="#-testing">🧪 Testing</a> •
  <a href="#-project-structure">🗂️ Project structure</a> •
  <a href="#-reference-papers">📄 Reference papers</a> •
  <a href="#-license">🔑 License</a>
</p>

## 📋 About

EcoWeb is an open-source web-based tool that automatically measures an individual web page and estimates its greenhouse-gas emissions from the transferred data. The estimation is based on version 4 of the Sustainable Web Design Model (SWDM v4), which accounts for the energy use of data centres, networks and user devices, and takes the electricity carbon intensity of the selected visitor and hosting locations into account.

Each web page is measured in three controlled scenarios in a real Chromium browser: the initial load, a full scroll through the page, and a full scroll with third-party resources blocked. In addition, the images observed in each scenario are transcoded to WebP. In this way, the effect of lazy-loaded content, third-party resources and image optimization on the estimated emissions is measured rather than only suggested. The results are presented in a dashboard together with a digital carbon rating (A+ to F), a resource breakdown and optimization recommendations.

## ✨ Detailed insights

The current version includes (but is not limited to) the following functions:

- measuring a web page in a real Chromium browser using Playwright 🌐
- three measurement scenarios: initial load, full scroll and full scroll without third-party resources 🔄
- measuring the potential savings of transcoding images to WebP (quality 80) 🖼️
- estimating CO₂e emissions per visit and per 1,000 visits according to SWDM v4 🌱
- separate electricity carbon intensities for the visitor and hosting location, based on Ember yearly electricity data 🌍
- breakdown of emissions into data-centre, network, user-device and embodied emissions 📊
- digital carbon rating from A+ to F 🏷️
- resource breakdown (images, JavaScript, CSS, other) and optimization recommendations 💡
- recalculating the estimates for other locations without measuring the page again ⚡

## 📦 Installation

### Prerequisites

- Python 3.11
- Node.js and npm
- Git

Clone the repository:

```bash
git clone https://github.com/firefly-cpp/eco-webpage-analytics.git
cd eco-webpage-analytics
```

### Backend

Create and activate a virtual environment:

```bash
cd backend
python3 -m venv .venv
```

Linux / macOS:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

Install the dependencies and the Chromium browser used by Playwright:

```bash
pip install -r requirements.txt
playwright install chromium
```

### Frontend

```bash
cd frontend
npm install
```

## 🚀 Usage

### Running the dashboard

Start the backend from the `backend` folder (with the virtual environment activated):

```bash
uvicorn app:app --reload
```

The backend runs on `http://127.0.0.1:8000`.

Start the frontend from the `frontend` folder:

```bash
npm run serve
```

Open `http://localhost:8080` in your browser, enter the URL of a web page, select the visitor and hosting locations and press **Analyze**.

### Using the API

The backend exposes the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/locations` | List of available locations with their electricity carbon intensity and data year |
| `POST` | `/api/analyze` | Measures a web page in all three scenarios and estimates its emissions |
| `POST` | `/api/recalculate` | Recalculates the emissions of an existing measurement for other locations |

Example request:

```bash
curl -X POST http://127.0.0.1:8000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.tugraz.at", "visitor_location": "AUT", "hosting_location": "CAN"}'
```

Locations are given as ISO 3 country codes (e.g. `AUT`, `DEU`, `CAN`) or `WORLD`. The interactive API documentation is available at `http://127.0.0.1:8000/docs`.

## 🧪 Testing

The backend is covered by unit tests written with pytest. Run them from the project root folder (with the virtual environment activated):

```bash
pytest
```

This also prints a test coverage report for the backend.

## 🗂️ Project structure

```txt
backend/
├── app.py                                   → FastAPI backend (REST API)
├── website_data_collection_engine.py        → Measurement of web pages with Playwright
├── carbon_footprint_estimation_engine.py    → SWDM v4 carbon estimation and rating
├── data/ember_yearly.csv                    → Ember yearly electricity data
├── tests/                                   → Unit tests (pytest)
└── requirements.txt
frontend/
└── src/views/DashboardView.vue              → Vue.js dashboard
```

## 📄 Reference papers

[1] Sustainable Web Design. [Estimating Digital Emissions](https://sustainablewebdesign.org/estimating-digital-emissions/) (Sustainable Web Design Model, version 4).

[2] Ember. [Yearly Electricity Data](https://ember-energy.org/data/yearly-electricity-data/).

## 🔑 License

This software is distributed under the European Union Public Licence v. 1.2 (EUPL-1.2). The licence can be found in the [LICENSE](LICENSE) file.

## Disclaimer

This software is provided as-is, and there are no guarantees that it fits your purposes or that it is bug-free. The calculated values are estimates based on the SWDM v4 model and not direct measurements of energy consumption. Use it at your own risk!
