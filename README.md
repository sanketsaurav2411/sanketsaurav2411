<div align="center">

<img src="./assets/hero-banner.svg" alt="Sanket Saurav — Applied AI, HPC and Systems Engineering" width="100%" />

<br /><br />

[![Portfolio](https://img.shields.io/badge/Portfolio-Live_Site-14B8A6?style=for-the-badge&logo=cloudflare&logoColor=white)](https://sanketsaurav-me.sanketsaurav.workers.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sanket--saurav-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sanket-saurav/)
[![Email](https://img.shields.io/badge/Email-sanket.sam01%40gmail.com-1E293B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sanket.sam01@gmail.com)

</div>

---

I work across **Applied AI**, **High-Performance Computing**, **Quantitative Finance**, and **Enterprise Decision Systems** — bridging first-principles research, profiling, and production software engineering.

| `66.9M` Flows Profiled | `241.2×` Parquet I/O Speedup | `4` Microservice Repos | `9` Quant Finance Modules | `3M+` Annotated CV Points |
| :---: | :---: | :---: | :---: | :---: |
| *BigFlow-NIDS v2 (`FlowPulse_v2`)* | *`629.56 s → 2.61 s` 2-col scan* | *TariffFlow AI v4 architecture* | *`₹1,000 Cr` simulated optimizer* | *Central Silk Board field API* |

<br />

<div align="center">
  <img src="./assets/systems-topology.svg" alt="End-to-end engineering pipeline" width="100%" />
</div>

---

### Featured Systems & Technical Case Studies

| System | Domain & Attribution | Engineering Summary & Verified Evidence | Repositories |
| :--- | :--- | :--- | :--- |
| **FlowPulse v2 & Dashboard** | **HPC & Performance**<br />`Public · Original` | Profiled & accelerated all **66,935,021** network flows (`55` cols, `268` streaming batches) without downsampling. Diagnosed `93.8%` CSV parse bottleneck (`534.99 s / 570.41 s`), built fused Numba `@njit` + `C11 / OpenMP` `restrict` kernels (`3.77×` @ 4T), and achieved **`241.2×`** faster 2-column Parquet scans (`2.61 s` median, `25.62M rows/s`) with **0** CSV/Parquet discrepancy (`5/5` tests). | [`FlowPulse_v2`](https://github.com/sanketsaurav2411/FlowPulse_v2)<br />[`FlowPulse_dashboard_v2`](https://github.com/sanketsaurav2411/FlowPulse_dashboard_v2) |
| **TariffFlow AI v4** | **Agentic AI & RAG**<br />`Public · 5-Member Capstone` | Indian ITC-HS 2022 customs classification & duty engine split across **4 microservices**. Queries **3 ChromaDB collections** (`2,515` vectors, `1024-dim` `BAAI/bge-m3` via ONNX INT8) with Stateful Agent V1.7 (zero-trust firewall, multimodal PDF/image invoice parsing, SQLite memory, Gemini adjudication, `ddgs` trade search). | [`Master`](https://github.com/sanketsaurav2411/TariffFlow-AI-master_v4) · [`AI`](https://github.com/sanketsaurav2411/TariffFlow-AI-ai_v4)<br />[`Backend`](https://github.com/sanketsaurav2411/TariffFlow-AI-backend_v4) · [`Frontend`](https://github.com/sanketsaurav2411/TariffFlow-AI-frontend_v4) |
| **NovaFin** | **Quantitative Finance**<br />`Private · Academic Simulation` | 9-module IIT Bombay MLF decision chain over synthetic datasets (`seed=42`): Credit PD/ECL (`0.752` ROC-AUC), Fraud Bayes cost optimization (`0.805` ROC-AUC), Ledoit-Wolf equity MVO (`20.97%` net CAGR, `1.02` Sharpe, `15 bps`/leg cost), Black-Scholes Greeks hedging, and `₹1,000 Cr` board stress testing (`12.80%` return, `1.36` Sharpe). | *Private Repository* |
| **Silkworm Egg Classification & Counting** | **Computer Vision**<br />`Govt. Research Internship` | Automated sericulture viability counting across **3M+ annotated points** (`1,086` microscopic `512×512` images; `200–700` eggs/card; hatched/unhatched/dead). Combined **Meta SAM** and **YOLOv8 / YOLO-NAS** (PyTorch & TensorFlow) behind a server inference API integrated with a mobile field app. | *Non-Public Institutional Work (Central Silk Board)* |
| **VoxStudio** | **GenAI & Audio**<br />`Private · Original` | Long-form multi-speaker AI voice studio with deterministic chunk planning, timestamp synchronization, server-side Gemini synthesis proxy, IndexedDB persistence, and browser WAV/MP3 assembly (`lamejs`). | *Private Repository* |

---

### Deep-Dive Engineering Notes

<details>
<summary><b>FlowPulse v2 — Verified Benchmark Summary (66,935,021 Flows · BigFlow-NIDS v2)</b></summary>

<br />

| Stage / Experiment | Baseline | Optimized | Verified Result |
| :--- | :--- | :--- | :--- |
| **I/O Projection (3 repeats)** | Full CSV (`629.56 s` median) | 2-Col Parquet (`2.61 s` median) | **`241.2×`** faster (`25.62M rows/s`) |
| **Stage Profiling (`cProfile`)** | CSV read/parse `534.99 s` (`93.8%`) | Parquet decode `13.45 s` | Staged E2E `570.41 s → 62.39 s` |
| **Numba `@njit` Fusion** | Parquet Pandas `245.87 s` | Parquet `@njit` `32.01 s` | `2.09M rows/s` end-to-end (`16.23 s` compute) |
| **C11 / OpenMP `IN_BYTES`** | C11 Serial `0.283 s` | OpenMP `restrict` 4T `0.075 s` | **`3.77×`** speedup; diagnosed `14×` 8T spin-wait collapse |

</details>

<details>
<summary><b>TariffFlow AI v4 — 4-Repository Microservice Breakdown & Team Attribution</b></summary>

<br />

Built collaboratively by a 5-member IIT Bombay ePGD capstone team (Sanket Saurav, Rishabh Aggarwal, Ashwini Joshi, Kshitiz Saxena, Prashant Tiwari):

- **Master Orchestrator (`:8000`)** — Persisted ChromaDB v0.80 (`itc_document_chunks`, `itc_gris`, `itc_rulings`), Playwright CAAR rulings scraper, research notebooks, and unified `local_runner.py` supervisor.
- **FastAPI AI Engine (`:8001`)** — ONNX INT8 `BAAI/bge-m3` embeddings, Hierarchical RAG v0.80, Stateful Agent V1.7 (SQLite session state, multimodal invoice parser, landed-cost calculator, zero-trust firewall).
- **Express Gateway (`:4000`)** — JWT auth, Firebase Google Sign-In verification, rate limiting, and Multer multipart document uploads.
- **React 19 + Vite UI (`:5173`)** — Classification chat workspace, invoice upload, Markdown adjudication reports, and duty breakdown view.

</details>

<details>
<summary><b>NovaFin — Quantitative Safeguards & Backtest Methodology (Synthetic Educational Data)</b></summary>

<br />

- *Disclaimer: All datasets are synthetic educational datasets (`random_seed = 42`); results represent controlled academic simulations, not live trading returns.*
- **Data-Quality & Leakage Gates:** Enforced a strict unit dictionary across INR Lakh/Raw/Share scales, excluded intraday OHLC indicators where only `~47.8%` satisfied high/low bounds, and hard-quarantined `Future_Return_100ms` / `Future_Price_100ms` in HFT microstructure experiments.
- **Validation Discipline:** Stratified/repeated CV (M1/M4), chronological fraud split with `₹10k/₹500` cost curve (M3: test cost cut `₹14.40L → ₹9.15L`), expanding walk-forward with 21-day purge/embargo (M5/M6), day-block splits (M7), and grouped-by-underlying splits (M8).

</details>

---

### Technical Capabilities

| Capability Domain | Engineering Focus | Core Stack |
| :--- | :--- | :--- |
| **AI, RAG & Agentic Systems** | Hierarchical retrieval, ONNX INT8 serving, stateful tool agents, zero-trust firewalls | `LangGraph`, `ChromaDB`, `BAAI/bge-m3`, `ONNX Runtime`, `Gemini`, `FastAPI` |
| **HPC & Data Engineering** | `cProfile` stage decomposition, Roofline/Amdahl, `C11/OpenMP`, columnar projection | `C / OpenMP`, `Numba`, `Apache Parquet`, `PyArrow`, `PySpark`, `Airflow` |
| **Computer Vision & DL** | Dense small-object segmentation/counting, COCO/VOC pipelines, field API deployment | `Meta SAM`, `YOLOv8 / YOLO-NAS`, `PyTorch`, `TensorFlow`, `U-Net` |
| **Quantitative Finance & ML** | Calibrated PD/ECL, walk-forward backtesting, Ledoit-Wolf MVO, VaR/CVaR stress tests | `Scikit-Learn`, `XGBoost`, `LightGBM`, `SHAP`, `SciPy`, `Black-Scholes` |
| **Full-Stack & Enterprise** | Auth gateways, interactive benchmark UIs, global supply-chain planning models | `Python`, `TypeScript`, `React 19`, `Express.js`, `Django`, `o9 Platform` |

---

### Experience & Education

- **Senior Consultant — o9 Solutions, Inc.** *(Apr 2026 – Present)* · **Consultant** *(Jun 2024 – Mar 2026)* — End-to-end enterprise demand, supply, material/inventory, procurement, and financial planning architectures for global retail & supply-chain operations.
- **Data Science Intern — Central Silk Board, Ministry of Textiles, Govt. of India** *(Apr 2023 – Aug 2023)* — Automated silkworm egg classification & counting (`3M+` annotations, Meta SAM + YOLO-NAS/v8, mobile-connected inference API).
- **ePGD in Artificial Intelligence & Data Science — IIT Bombay** *(2025 – 2026)*
- **B.E. in Computer Science & Engineering — CMR Institute of Technology, Bengaluru** *(2020 – 2024)* · GDSC Core Team · GSSoC '23 Contributor

---

<div align="center">
  <sub>If you're exploring my repositories below, start with <a href="https://github.com/sanketsaurav2411/FlowPulse_v2">FlowPulse_v2</a> or <a href="https://github.com/sanketsaurav2411/TariffFlow-AI-master_v4">TariffFlow-AI-master_v4</a>.</sub>
</div>
