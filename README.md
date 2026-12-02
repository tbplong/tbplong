<h1 align="center">Hi there, I'm Long</h1> <p align="center">
<b>Trần Bảo Phúc Long</b> · AI Engineer · Computer Science @ HCMUT </p> 
<p align="center"> <a href="https://github.com/tbplong"> <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=2F81F7&center=true&vCenter=true&width=640&lines=Time-Series+Forecasting+%26+Demand+Recovery;LLM+%2B+RAG+systems+for+Vietnamese;End-to-end+ML%3A+from+raw+data+to+serving" alt="Typing SVG" /> </a> </p> 
<p align="center"> <a href="mailto:tbplong@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a> <a href="https://www.linkedin.com/in/tbplong/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a> </p>

---

### About me

- Computer Science student at **HCM City University of Technology (HCMUT – VNU-HCM)**
- Algorithm Engineer with hands-on experience building, training, and evaluating **ML & deep learning pipelines**
- Focus areas: **time-series forecasting**, **LLM + RAG** systems
- Interested in AI systems, **model optimization**, and efficient deep learning execution on specialized hardware

**Awards**

- **1st Runner-Up** — SkyTrack Hackathon 2026 *(Oct 2026)*
- **Top 3, SGS Campus** — RMIT Hackathon 2026 *(Oct 2026)*
- **Comprehensive Excellent Student Award** — HCMUT *(2024–2025)*

---

### Experience

**Algorithm Engineer** · kSynerX Vietnam · *Mar 2026 – Sep 2026*

- Built an end-to-end modular **retail forecasting system** — from raw data ingestion and high-performance processing with **Polars** to production API serving across distributed microservices
- Integrated **PyPOTS** deep learning models to impute missing time-series data and reconstruct latent demand during stockouts
- Benchmarked multi-model pipelines (**LightGBM, XGBoost, PyTorch**), tracked experiments with **MLflow**, and deployed low-latency inference endpoints with **FastAPI**

---

### Featured projects

| Project | Description | Stack |
|---|---|---|
| [**Journie**](https://github.com/tbplong/journie-be) | AI travel itinerary planner that turns a free-text Vietnamese travel request into a realistic day-by-day itinerary (HCMUT Specialized Project, team of 3; I built the backend & AI and deployed the system). A **Gemini** chatbot extracts trip constraints with JSON-schema output, Pydantic validation and rule-based repair (**83.6%** exact match on our test set) and answers questions grounded on our place data; hybrid place retrieval combines **pg_trgm**, full-text search and **pgvector** semantic search; an **Iterated Local Search** solver for the orienteering problem with time windows plans daily routes (avg **2.9%** gap to best-known solutions vs **10.0%** for OR-Tools on 304 benchmark instances). [Live demo](https://journie-travel.vercel.app/) | Python · FastAPI · Gemini · PostgreSQL · pgvector · OR-Tools · OSRM · Docker · Vercel |
| [**RetailForecast**](https://github.com/tbplong/RetailForecast) | End-to-end retail demand forecasting engine producing **168-hour** forecasts. Hybrid **XGBoost + Amazon Chronos-2** ensemble with a learned meta-model; **SAITS, DLinear & TimesNet** to recover censored demand during stockouts; evaluated with MAE, RMSE, WAPE and bias; served as independent **Ray Serve** services behind a **FastAPI** endpoint. | Python · XGBoost · Chronos-2 · PyTorch · Ray Serve · FastAPI · Streamlit |
| [**VCM-B**](https://github.com/tbplong/VCM-B) | Vietnamese question-answering system built for the **VNPT AI Hackathon 2025**. Combines rule-based question routing, **RAG** with Vietnamese embedding and reranking models, context extraction and specialized reasoning workflows, with local LLM inference through LM Studio's OpenAI-compatible API for testing. Scored **0.8125** on the RAG track and **0.7333** on the Multi-domain track. | Python · ChromaDB · sentence-transformers · underthesea · LM Studio |
| [**DeepLearningHub**](https://github.com/nat50/DeepLearningHub) | NLP text classification on the **1.4M-sample Yahoo Answers** dataset (10 topics). Trained **BiLSTM** and **BERT** models and compared accuracy, precision, recall, F1, inference latency, parameter count and model size. [Demo](https://nat50.github.io/DeepLearningHub/) | Python · PyTorch · Transformers |
| [**PokemonClassification**](https://github.com/tbplong/PokemonClassification) | Predicts whether a Pokémon is Legendary from its base stats, with engineered features (dual-type, Mega Evolution). Logistic Regression reaches **0.98 ROC-AUC**; the analysis shows why accuracy (94%) is misleading when only 8% of Pokémon are Legendary (majority-class baseline ≈ 92%). | Python · scikit-learn · pandas |

---

### Tech stack

- **Languages:** Python, C++, SQL, TypeScript
- **Machine Learning & Deep Learning:** PyTorch, scikit-learn, XGBoost, LightGBM, PyPOTS, MLflow, Hugging Face, ChromaDB, Gemini API
- **Data Engineering & Processing:** Polars, Pandas, NumPy, DuckDB, PostgreSQL (pgvector), Dagster, ETL Pipelines, Data Imputation
- **Optimization & Routing:** OR-Tools, OSRM, Iterated Local Search
- **Serving & Tools:** FastAPI, Ray Serve, Streamlit, Docker, Caddy, Vercel, NestJS, GitHub Actions, Git, Linux
