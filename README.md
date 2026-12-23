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
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Data Protocols & DevOps**
![SSE / WebSockets](https://img.shields.io/badge/Data_Streaming-SSE_%2F_WebSockets-red?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

---

### 📬 **Reach out:** [LinkedIn](https://www.linkedin.com/in/anastasiia-hlushkova-735475145/) • [Email](mailto:glushkova.a.y@gmail.com)

---

### 🏂 Snowboarder Slalom Contribution Grid

<div align="center">
  <img src="https://raw.githubusercontent.com/ksbn/ksbn/output/github-snowboard-slalom.svg" alt="Snowboarder Slalom Grid" />
</div>
</p>
