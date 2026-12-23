### 👤 Hi there, I'm Anastasia 👋

> *Software Engineer driven by music, fast cars, and low-latency code.*

* 📍 Based in Spain
* 🏎️ Building real-time telemetry engines and high-throughput backend services
* 🤝 Looking to collaborate on: Data streaming platforms, WebSocket architecture & telemetry tooling
* 💬 Ask me about: everything
* 🏎️ Favorite tracks: Spa-Francorchamps, Nürburgring

I didn't start in a CS classroom. I learned to code because I wanted to build real, dynamic systems. Coming from a background in operations and executive support, I naturally gravitate toward speed, rhythm, and precision in software engineering.

**What I bring to the table:**
- 🏎️ **Backend Architecture:** Designing high-throughput, rate-limit resilient telemetry engines with Python & FastAPI.
- ⚡ **Real-Time Web:** Delivering sub-second data streaming straight to crisp frontend UIs using WebSockets & JavaScript.
- 🛠️ **Production Mindset:** Containerizing apps with Docker and managing efficient database schemas (PostgreSQL / SQLite).

---

### 🛠️ Featured Builds

### 🛰️ [ASTRAEA](https://github.com/ksbn/neo-project): a planetary-defence control room for near-Earth asteroids

A deployed, multi-user web app that tracks near-Earth asteroids from NASA's open data, flags close passes,
shows them in 3D, and uses an AI analyst that proposes but never acts without a person's approval.
**Live: [astrarea.cc](https://astrarea.cc)** (Google sign-in)

- **Data pipeline:** NASA NeoWs ingestion three times a day on a GitHub Actions schedule; idempotent and validated,
  into PostgreSQL with dbmate migrations and CI checks for unsafe ones. Rule-based alert scoring and Keplerian orbital maths.
- **API and UI:** contract-first FastAPI (OpenAPI 3.1 written first, every response tested against it), `Idempotency-Key`
  on writes. No-build ES modules dashboard and a three.js viewport with real sunlight, the Moon and the planets.
- **AI:** an LLM agent (Groq) with read-only tools proposes objects to watch; a person approves every change, and the
  rules take over if the model fails. An MCP server (10 tools, OAuth) lets Claude, ChatGPT or Cursor use the app.
- **Ops:** Cloud Run and Neon; CI/CD with Workload Identity Federation, migrations before deploy, smoke test, then
  promote. Secret Manager, Trivy scans, OpenTelemetry into Grafana Cloud, and 19 [ADRs](https://github.com/ksbn/neo-project/tree/main/docs/adr).

`Python 3.14` `FastAPI` `PostgreSQL 18` `three.js` `Docker` `Cloud Run` `GitHub Actions` `OpenTelemetry` `Grafana` `MCP`


* **🏎️ [F1 Race Tracker](https://130.61.249.113.sslip.io/)**  
  *Motorsport Data & Telemetry Platform* — 100ms WebSocket state engine, track map, weather analytics & session replays. *(Python, FastAPI, WebSockets, JS, Docker)*

* **💳 [Bill Splitter](https://pet-project-bill-split.vercel.app/)**  
  *Expense Engine* — Quick expense partition utility. *(JS)*

* **❄️ [Ski Snow Tracker](https://ski-snow-app-44nceeyd2bhpfjx2npehba.streamlit.app/)**  
  *Mountain Conditions Streamer* — Real-time desktop app tracking snow depths & resort weather. *(Python)*

* **🥩 [Amino Plate](https://calc-my-protein-amino-app.vercel.app/)**  
  *Nutritional Profile Analyzer* — Web tool tracking protein and essential amino acid balances. *(JS, HTML)*

* **💼 [Job Tracker](https://job-tracker-six-snowy.vercel.app/)**  
  *Pipeline Manager* — Dashboard for organizing application pipelines. *(JS)*

* **🎙️ [Voice AI Assistant](https://voice-assistant-gray.vercel.app/)**  
  *Voice Interface* — Interactive voice-command processing platform. *(JS, HTML)*


### 🛠️ Tech Stack & Tools

**Languages & Backend Architecture**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Data & APIs**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=flat-square)
![OpenAPI](https://img.shields.io/badge/OpenAPI_3.1-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)
![REST](https://img.shields.io/badge/REST_API-005571?style=flat-square)

**AI & Agents**
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=claude&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![LLM Agents](https://img.shields.io/badge/LLM_Agents-6E40C9?style=flat-square)
![OAuth](https://img.shields.io/badge/OAuth_2.1-3C3C3D?style=flat-square)

**Cloud & DevOps**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Google Cloud Run](https://img.shields.io/badge/Google_Cloud_Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

**Observability & Quality**
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square)

---

### 📬 **Reach out:** [LinkedIn](https://www.linkedin.com/in/anastasiia-hlushkova-735475145/) • [Email](mailto:glushkova.a.y@gmail.com)

---

### 🏂 Snowboarder Slalom Contribution Grid

<div align="center">
  <img src="https://raw.githubusercontent.com/ksbn/ksbn/output/github-snowboard-slalom.svg" alt="Snowboarder Slalom Grid" />
</div>
</p>
