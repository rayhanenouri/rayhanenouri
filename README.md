# Hi, I'm Rayhane

**Final-year engineering student (ENSIT, Tunisia) | AI agents, LLM orchestration, RAG**

I build AI agents and the backend services they rely on, and I bring hands-on experience from aviation maintenance (Tunisair Technics) and e-mobility embedded software (Pixii Motors).

Looking for a **4-6 month end-of-studies AI internship from January 2027** (Germany, France, Canada).

---

## Featured projects

### LeadEngine: multi-agent system in production
*07/2026 - 11/2026, internship at ABBK Physicsworks (company code, private repository)*

- 10-agent architecture: 1 coordinator, 1 LLM extractor (15 signals), 9 collector agents
- 25+ automated leads/day, -85% time spent, 1,200+ leads/month processed
- Backend: FastAPI + JWT, PostgreSQL + pgvector, Celery/Redis, Docker Compose
- **Tech:** Python, LangChain, CrewAI, Claude API

### [Aviation RAG](https://github.com/rayhanenouri/aviation-rag): assistant + MCP server for EASA technical documentation
*08/2026 - 12/2026 · [Guided demo](https://rayhanenouri.github.io/aviation-rag/)*

- Compared dense, hybrid (BM25 + embeddings) and hybrid + Cross-Encoder reranking on 40 questions: Hit@5 from 70% to 95%, MRR from 0.51 to 0.69
- Moved hybrid + reranking into the live pipeline: in-scope questions wrongly refused cut from 35% to 15% (46-case eval; 5 of 6 off-topic queries refused)
- Exposed the retrieval as an MCP server (search and document tools, stdio/HTTP, protocol tests in CI)
- **Tech:** Python, LangChain, ChromaDB, Sentence-Transformers, MCP, DeepEval, RAGAS, Groq, Docker, GitHub Actions

*Idea came from searching AMM/CMM documentation during my internship at Tunisair Technics.*

### [TurboPHM](https://github.com/rayhanenouri/cmaps-predictive-maintenance): predictive maintenance for turbofan engines
*07/2026 - 08/2026 · [Fleet report](https://rayhanenouri.github.io/cmaps-predictive-maintenance/) · [Dashboard](https://cmaps-predictive-maintenance.onrender.com/)*

- XGBoost on NASA C-MAPSS (21 sensors, 20,631 samples): 77% of RUL predictions within ±20 cycles, RMSE 18.9 (linear baseline 20.5)
- Isolation Forest anomaly detection (62% recall, 73% precision), Streamlit dashboard prioritizing 100 engines
- **Tech:** Python, scikit-learn, XGBoost, Streamlit, pytest, GitHub Actions

---

## Tech stack

**AI & agents:** Python, LangChain, LangGraph, CrewAI, Claude API, OpenAI SDK, RAG, DeepEval
**Backend:** FastAPI, PostgreSQL + pgvector, Celery/Redis, Docker Compose, REST APIs, JWT
**ML & data:** scikit-learn, XGBoost, Pandas, NumPy, Streamlit
**Embedded:** C/C++, Qt/QML, Raspberry Pi, GNSS/IMU sensor fusion, Linux

---

## Achievements

- National debate champion, JCI Tunisia (2024); Top 4 Africa & Middle East (Kigali, Rwanda)
- Shell Eco-Marathon 2025: electrical team member, electric car validated by Shell

## Languages

English (C1) · French (C1) · German (B1 telc, B2 exam Feb 2027) · Arabic (native)

## Contact

[LinkedIn](https://www.linkedin.com/in/rayhane-nouri-engineer/) · [Email](mailto:rayhanenouri.engineer@gmail.com)
