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
  <img alt="DOI" src="https://img.shields.io/badge/DOI-TBD-lightgrey">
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
cd ../frontend
npm install
```

## 🚀 Usage

Start the backend from the `backend` folder (with the virtual environment activated):

```bash
uvicorn app:app --reload --port 8000
```

The backend runs on `http://127.0.0.1:8000`.

Start the frontend from the `frontend` folder:

```bash
npm run serve
```

The dashboard is available at `http://localhost:8080`.

### Basic run example

1. Enter the URL of a web page, e.g. `https://www.tugraz.at/home`.
2. Select the visitor location (e.g. Austria) and the hosting location (e.g. Canada).
3. Press **Analyze**.

After the analysis, the dashboard shows the estimated emissions, the carbon rating and the resource breakdown. The results of the three measurement scenarios can be displayed by selecting the **Initial Load**, **Full Scroll** or **Without Third Parties** tab.

<p align="center">
  <img alt="EcoWeb dashboard (part 1)" width="800" src="docs/images/dashboard1.png">
  <img alt="EcoWeb dashboard (part 2)" width="800" src="docs/images/dashboard2.png">
</p>

## 🧪 Testing

The backend is covered by unit tests written with pytest for the REST API, the data collection engine and the carbon estimation engine. Run them from the project root folder (with the virtual environment activated):

```bash
pytest
```

This also prints a test coverage report for the backend.

The tests are run automatically with GitHub Actions on every push and pull request.


```

## 📄 Reference papers

[1] Sustainable Web Design. [Estimating Digital Emissions](https://sustainablewebdesign.org/estimating-digital-emissions/) (Sustainable Web Design Model, version 4).

[2] Ember. [Yearly Electricity Data](https://ember-energy.org/data/yearly-electricity-data/).

## 🔑 License

This software is distributed under the European Union Public Licence v. 1.2 (EUPL-1.2). The licence can be found in the [LICENSE](LICENSE) file.

## Disclaimer

This software is provided as-is, and there are no guarantees that it fits your purposes or that it is bug-free. The calculated values are estimates based on the SWDM v4 model and not direct measurements of energy consumption. Use it at your own risk!
