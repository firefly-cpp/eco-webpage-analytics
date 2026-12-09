<p align="center">
  <img alt="EcoWeb logo" width="150" src="frontend/src/assets/logo2.png">
</p>

<h1 align="center">
EcoWeb - Transparent, standards-aligned estimation of the carbon footprint of web pages
</h1>

<p align="center">
  <a href="https://github.com/firefly-cpp/eco-webpage-analytics/actions/workflows/tests.yml">
    <img alt="Backend tests" src="https://github.com/firefly-cpp/eco-webpage-analytics/actions/workflows/tests.yml/badge.svg">
  </a>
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
- visitor- and hosting-specific electricity carbon intensities based on Ember data 🌍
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

Linux / macOS:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
```

Windows:

```bash
cd backend
python -m venv .venv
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

## 🗂️ Project structure

```txt
backend/
├── app.py                                 → FastAPI backend (REST API)
├── website_data_collection_engine.py      → Measurement of web pages with Playwright
├── carbon_footprint_estimation_engine.py  → SWDM v4 carbon estimation and rating
├── data/ember_yearly.csv                  → Ember yearly electricity data
├── tests/                                 → Unit tests (pytest)
└── requirements.txt
frontend/
└── src/views/                             → Vue.js dashboard
docs/images/                               → Screenshots used in the README
.github/workflows/tests.yml                → Continuous integration (GitHub Actions)
```

This also prints a test coverage report for the backend.

The tests are run automatically with GitHub Actions on every push and pull request.

## 📄 Reference papers

[1] A. K. Feroz, H. Zo, A. Chiravuri, Digital Transformation and Environmental Sustainability: A Review and Research Agenda, Sustainability 13 (3) (2021) 1530. https://doi.org/10.3390/su13031530

[2] C. Freitag, M. Berners-Lee, K. Widdicks, B. Knowles, G. S. Blair, A. Friday, The Real Climate and Transformative Impact of ICT: A Critique of Estimates, Trends, and Regulations, Patterns 2 (9) (2021) 100340. https://doi.org/10.1016/j.patter.2021.100340

[3] A. de Vries, The Growing Energy Footprint of Artificial Intelligence, Joule 7 (10) (2023) 2191–2194. https://doi.org/10.1016/j.joule.2023.09.004

[4] L. Belkhir, A. Elmeligi, Assessing ICT Global Emissions Footprint: Trends to 2040 & Recommendations, Journal of Cleaner Production 177 (2018) 448–463. https://doi.org/10.1016/j.jclepro.2017.12.239

[5] J. Malmodin, D. Lundén, The Energy and Carbon Footprint of the Global ICT and E&M Sectors 2010–2015, Sustainability 10 (9) (2018) 3027. https://doi.org/10.3390/su10093027

[6] A. S. G. Andrae, T. Edler, On Global Electricity Usage of Communication Technology: Trends to 2030, Challenges 6 (1) (2015) 117–157. https://doi.org/10.3390/challe6010117

[7] R. Obringer, B. Rachunok, D. Maia-Silva, M. Arbabzadeh, R. Nateghi, K. Madani, The Overlooked Environmental Footprint of Increasing Internet Use, Resources, Conservation and Recycling 167 (2021) 105389. https://doi.org/10.1016/j.resconrec.2020.105389

[8] C. Preist, D. Schien, P. Shabajee, Evaluating Sustainable Interaction Design of Digital Services: The Case of YouTube, in: Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems (CHI), ACM, 2019, pp. 1–12. https://doi.org/10.1145/3290605.3300627

[9] R. Pereira, M. Couto, F. Ribeiro, R. Rua, J. Cunha, J. P. Fernandes, J. Saraiva, Ranking Programming Languages by Energy Efficiency, Science of Computer Programming 205 (2021) 102609. https://doi.org/10.1016/j.scico.2021.102609

[10] Green Software Foundation, Software Carbon Intensity (SCI) Specification, International Standard ISO/IEC 21031:2024, 2024. https://www.iso.org/standard/86612.html

[11] J. Aslan, K. Mayers, J. G. Koomey, C. France, Electricity Intensity of Internet Data Transmission: Untangling the Estimates, Journal of Industrial Ecology 22 (4) (2018) 785–798. https://doi.org/10.1111/jiec.12630

[12] O. Hulleberg, H. Landgraff Granum, S. Gullberg Hansen, M. Moen, C. Vicient Monllaó, Y. Inal, The Awareness and Practices of Web Developers Toward Sustainable Web Design, in: Design, User Experience, and Usability, Springer Nature Switzerland, Cham, 2023, pp. 134–145. https://doi.org/10.1007/978-3-031-35699-5_11

[13] Microsoft Corporation, Playwright for Python, 2020. https://playwright.dev/python/docs/library

[14] W3C, Navigation Timing Level 2, W3C Working Draft, 2026. https://www.w3.org/TR/navigation-timing-2/

[15] Sustainable Web Design, Estimating Digital Emissions: Sustainable Web Design Model Version 4, 2024. https://sustainablewebdesign.org/estimating-digital-emissions/

[16] Ember, Yearly Electricity Data, 2026. https://ember-energy.org/data/yearly-electricity-data/

[17] Ember, Electricity Data Methodology. https://files.ember-energy.org/public-downloads/ember_electricity_data_methodology.pdf

[18] Sustainable Web Design, Introducing Digital Carbon Ratings, 2024. https://sustainablewebdesign.org/digital-carbon-ratings/

[19] Vue.js Team, Vue.js Documentation, 2026. https://vuejs.org

[20] Mozilla Developer Network, HTML: HyperText Markup Language, 2026. https://developer.mozilla.org/en-US/docs/Web/HTML

[21] Mozilla Developer Network, CSS: Cascading Style Sheets, 2026. https://developer.mozilla.org/en-US/docs/Web/CSS

[22] Mozilla Developer Network, JavaScript Guide, 2026. https://developer.mozilla.org/en-US/docs/Web/JavaScript

## 🔑 License

This software is distributed under the European Union Public Licence v. 1.2 (EUPL-1.2). The licence can be found in the [LICENSE](LICENSE) file.

## Disclaimer

This software is provided as-is, and there are no guarantees that it fits your purposes or that it is bug-free. The calculated values are estimates based on the SWDM v4 model and not direct measurements of energy consumption. Use it at your own risk!

## 🎨 Credits

Logo: [Magnific – Flaticon](https://www.flaticon.com/free-icons/energy-saving)