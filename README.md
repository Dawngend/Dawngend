<h1 align="center">Dawn Andrei Pamesa</h1>

<p align="center">
  <b>Data science student building ML models, data pipelines and Python backends</b>
</p>

<p align="center">
  <a href="https://dawn-andrei-pamesa.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Visit-0B5FFF?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://dawn-andrei-pamesa.vercel.app/Dawn_Andrei_Pamesa_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-0B5FFF?style=for-the-badge" alt="Resume"></a>
  <a href="https://www.linkedin.com/in/dawn-andrei-pamesa"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:andreipamesa20@gmail.com"><img src="https://img.shields.io/badge/Email-andreipamesa20@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Based_in-Philippines_·_Open_to_Remote-2E7D32?style=for-the-badge" alt="Location">
</p>

---

### About

Computer Science student (Data Science specialization) at FEU Institute of Technology and a 100% SM Foundation Scholar, graduating July 2028.

Most of my work sits at the layer people skip: quantizing models so they fit real VRAM budgets, isolating vector namespaces so RAG stops leaking context between subjects, and writing async backends that survive concurrency. I care more about latency, data integrity, and hardware limits than about how the UI looks.

Currently an **AI and Business Innovation Management Trainee at Snowtee** (full-time, remote, since Dec 2026) and **Co-Founder / Lead Backend Engineer at Dzuka Agri**.

Previously a Machine Learning Intern at FlyRank AI (Jul to Sep 2026). My capstone ranked 30,000 content items across 32 clients by decline risk, with a precision@1000 of 0.726 against a 0.542 base rate ([repo](https://github.com/Dawngend/FlyRank-Machine-Learning-Internship)). I was also a paid beta tester for AI coding agents at Bottomless (Agent Duel), Oct to Nov 2026. The winning code became six open-source projects I own in [dawn-projects](https://github.com/Dawngend/dawn-projects), with 701 passing tests across five of them.

**Open to remote and international roles** in data science, ML engineering, and backend architecture.

---

### Featured Work

**[Content Decay Ranking](https://github.com/Dawngend/FlyRank-Machine-Learning-Internship)** · FlyRank internship capstone · [paper](https://flyrank-ml-capstone.vercel.app)
Picks which 1,000 of 30,000 pages a content team should review first. The random forest reached 0.726 precision against a 0.542 base rate, tested on clients it had not seen.

**[Andy Router](https://github.com/Dawngend/andy-router)** · agent orchestration · [2-minute video](https://github.com/Dawngend/andy-router/blob/main/docs/walkthrough.mp4)
Routes each coding task to an agent and model, builds on an isolated git branch, has a different model family review it, runs the checks, and merges only small passing work. Anything big or risky stops for a human.
`Published benchmark from 166 real runs: 50 merged, 99 stopped for review, 17 failed.`

**[Andy Trader](https://github.com/Dawngend/andy-trader)** · paper-trading research harness
Logs each prediction before its outcome, settles it blind, and evaluates walk-forward. Six strategies were scored on about 2,800 settled out-of-sample predictions across eight instruments. None beat the base rate, so a skill gate keeps them out of the gated paper books. Paper trading only, no real money.

**Job Market Pipeline** · [case study](https://dawn-andrei-pamesa.vercel.app/work/job-market-pipeline)
Unattended daily ingestion pipeline over five public job sources. It keeps every posting it has seen in an append-only store: 10,205 rows first seen Aug 15 to Nov 4 2026, of which only 283 (2.8%) pass the eligibility filter.

**[Andy's Hub](https://andyhub.org)** · personal production system
Stateful RAG academic reviewer with automated subject classification and subject-scoped vector isolation in ChromaDB, so retrieval never bleeds across subjects. Hybrid text and OCR ingestion with local caching, deployed on GCP VMs behind Cloudflare Tunnels.
`Cut ingestion and retrieval latency by 95%+, running 24/7.`

**[ForgeAI](https://github.com/Dawngend/forgeai)** · AMD Developer Cloud Hackathon
Automated 7-phase model compression platform for AMD Instinct MI300X GPUs via ROCm: knowledge distillation, pruning, and INT8/FP8 quantization. An Optuna-powered Pareto frontier engine searches the accuracy against latency tradeoff, with an async FastAPI + aiosqlite + WebSockets backend for live cloud benchmarking.
`Cut VRAM consumption by 60%+ and doubled QPS throughput.`

**[Sophy](https://github.com/Dawngend/Runtime-Terrors-TECHSPRINT)** · ACM Techsprint Hackathon
Study engine built for low-connectivity regions. Dual-API orchestration pairs Groq/Llama 3.3 for generation with NVIDIA NIM/Qwen 2.5 for JSON structural validation, which removes malformed-output failures rather than retrying past them. Hybrid pdfplumber/pytesseract OCR fallback with disk caching keeps it usable offline.
`100% structurally validated output, sub-second document reprocessing.`

**[BANGON](https://github.com/TadeyRuk/eGov)** · eGovPH Hackathon 2026 · [live app](https://bangon-egov.vercel.app/)
PII-secure identity integration for a national digital-government superapp. Replaced legacy cross-agency query loops with a tamper-evident blockchain verification layer, plus device binding and strict AAA security logging (a GDPR-comparable identity and PII protection model).

**[Dzuka Agri](https://github.com/asapthugn/dzuka-agri)** · lablab.ai Band of Agents Hackathon · [live app](https://frontend-coral-zeta-57.vercel.app/)
Multi-agent agricultural intelligence for smallholder farmers across Africa. I built the backend REST APIs and real-time geospatial ingestion pipelines.
`Nominated for the We The Peoples Africa Awards.`

---

### Stack

**Core**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**ML and data** · PyTorch, scikit-learn, pandas, Optuna (Pareto search), quantization (INT8/FP8/INT4), pruning, knowledge distillation, ROCm

**LLM and RAG** · ChromaDB with metadata filtering, SentenceTransformers, LangChain, multi-agent orchestration, dual-API validation pipelines

**Backend** · FastAPI, Pydantic, WebSockets, REST, async Python (`mypy --strict`), Node.js

**Data and infra** · PostgreSQL/Supabase, SQLite/aiosqlite, Oracle PL/SQL, GCP VMs, Cloudflare Tunnels, Docker, CI/CD

**Frontend when needed** · Next.js (App Router, TypeScript), Tailwind CSS, Streamlit

**Also** · C++, Java, PHP, Assembly, Cisco networking (CCNA)

---

### Certifications

| Credential | Issuer | Year |
| :--- | :--- | :--- |
| [Data Scientist](https://www.datacamp.com/certificate/DS0027661726575) | DataCamp | 2026 |
| [AWS Certified AI Practitioner](https://www.udacity.com/certificate/e/1cab139c-3263-11f1-bfe9-77859ce8afc1) | AWS (via Udacity) | 2026 |
| IT Specialist, Python | Certiport (Pearson VUE) | 2026, valid to 2031 |
| [CCNA: Introduction to Networks](https://www.credly.com/badges/4f07580a-87d9-4846-a15d-fe5a8b4f756e) | Cisco Networking Academy | 2026 |
| [Cisco DevNet Associate Course](https://www.credly.com/badges/94c6e38c-5df4-458e-9d04-21108508c66c) | Cisco Networking Academy | 2026 |
| AWS Scholars badges (PartyRock, AI Productivity App) | Amazon Web Services | 2026 |

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Dawngend&show_icons=true&hide_border=true&theme=github_dark&hide_title=true" alt="GitHub stats" height="150">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Dawngend&layout=compact&hide_border=true&theme=github_dark&langs_count=6" alt="Top languages" height="150">
</p>

<p align="center">
  <sub>Reach me at <a href="mailto:andreipamesa20@gmail.com">andreipamesa20@gmail.com</a> or on <a href="https://www.linkedin.com/in/dawn-andrei-pamesa">LinkedIn</a>.</sub>
</p>
