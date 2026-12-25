# Gabriel Santiago Murillo Barragán

**AI & Data Engineer** · Production Agentic Systems · Multi-Cloud (GCP, Azure, AWS) · HealthTech

[Portfolio](https://portfolio-gabriel-murillo.vercel.app) · [Flagship Live Demo](https://clinical-trial-evidence-agent.vercel.app) · [LinkedIn](https://www.linkedin.com/in/gabriel-santiago-murillo01/) · [Email](mailto:santiagomurillob@gmail.com)

> Bogotá, Colombia (`UTC-5` · Direct US Time Zone Overlap) · English C1 · Open to US Remote Roles (`AI Engineer` · `Forward Deployed Engineer` · `Senior Data Engineer`) and **Agent Production Readiness** sprints.

---

## About

I am an **AI & Data Engineer** with a background in **Biomedical Engineering** (Universidad de los Andes) and **3 years of Medical School training**, bridging clinical rigor with production cloud and agentic engineering.

Currently serving as **Data & AI Engineer (Production)** at **Tech & Analytics Company** (`2026 – Present`), building production multi-agent systems with **Google ADK** and **MCP**, CI-gated **Agent Evals**, **LLM FinOps** (model routing and cost caps), role-based **permissions & guardrails**, and **GCP** data pipelines. Previously taught Python and data analysis to 100+ students at **FESNA** and led KPI-driven operational analytics at **Teleperformance**.

---

## Professional Activity

My day-to-day engineering work lives in private repositories under a separate work account, [@GabrielSMurillo001](https://github.com/GabrielSMurillo001): **4,100+ contributions** between December 2025 and December 2026, as counted by GitHub. The code is confidential; the projects below are public and can be reviewed in full.

---

## Tech Stack

| Domain | Technologies & Practices |
| --- | --- |
| **AI & Agentic Systems** | `Google ADK` · `MCP` · `Gemini` · `Claude` · `Agent Evals (CI)` · `LLM FinOps (Routing & Cost Caps)` · `Permissions & Guardrails` |
| **Cloud** | **GCP (primary):** `Cloud Run` · `Pub/Sub` · `Vertex AI` · **Azure:** `Azure Functions` · **AWS:** `Lambda` · `S3` |
| **Data** | `BigQuery` · `Dataform` · `PostgreSQL` · `Looker` · `SQL` |
| **Software & APIs** | `Python` · `TypeScript` · `React` · `Next.js` · `FastAPI` · `Docker` · `GitHub Actions` |
| **Applied ML & Domain** | `PyTorch` · `TensorFlow` · `Computer Vision` · `Audio Signal Processing` · `Explainable AI (Grad-CAM / Saliency)` · `ODE Modeling` |

---

## Featured Projects

### Flagship Project — [Clinical Trial Eligibility & Evidence Triage Agent (`clinical-trial-evidence-agent`)](https://github.com/GabrielSMurillo/clinical-trial-evidence-agent)
- **Live Demo:** [clinical-trial-evidence-agent.vercel.app](https://clinical-trial-evidence-agent.vercel.app) (**Vercel** frontend + **GCP Cloud Run** FastAPI + Google ADK backend)
- **What it does:** Production-oriented HealthTech multi-agent workbench built with **Google ADK 2.x**, **MCP Python SDK 2.x (`MCPServer`)**, **FastAPI**, **Next.js 15 / React 19**, deployed live on **Vercel + GCP Cloud Run** over public/synthetic data (`ClinicalTrials.gov v2`, `PubMed E-utilities`, `Synthea` schema).
- **Verified Production Controls:** **`13 / 13` CI Agent Evals (`100.0%`)** (eligibility, renal/pediatric exclusions, citation grounding, RBAC, PHI & prompt-injection blocks, FinOps budget caps) + **50+ pytest tests** passing in **GitHub Actions**.
- **Stack:** `Python 3.12` · `Google ADK` · `MCP` · `FastAPI` · `Next.js 15` · `Docker` · `Vercel` · `Cloud Run` · `GitHub Actions`

---

### [Client File Onboarding (`client-file-onboarding`)](https://github.com/GabrielSMurillo/client-file-onboarding)
- **Live Demo:** [Open the guided tour](https://client-file-onboarding-73e3x5mexq-uc.a.run.app) (**GCP Cloud Run**, synthetic data only)
- **What it does:** Maps client files with different headers, languages, and date formats to one member schema. It asks a person only about unclear columns, remembers their decisions, and loads each file once or not at all.
- **Reliability & Results:** Idempotent loads, retries, a dead-letter step with replay, and quarantine for bad rows. In CI evals over 10 synthetic layouts (86 columns), it accepted **60 columns without review, none of them wrong**, and sent 26 to a person.
- **Stack:** `Python` · `FastAPI` · `PostgreSQL` · `Docker` · `Cloud Run` · `GitHub Actions`

### [Clinical FHIR Lakehouse & Hybrid Search (`clinical-fhir-lakehouse`)](https://github.com/GabrielSMurillo/clinical-fhir-lakehouse)
- **What it does:** Models synthetic **FHIR R4** records (Synthea) with **dbt Core + DuckDB** through tested bronze, silver, and gold layers, then searches the visit summaries with **BM25 + embeddings** behind a **FastAPI** endpoint.
- **Measured Results:** Hybrid search reached **0.761 recall@5** and **0.788 MRR@10** over 40 questions whose correct answers come from SQL. It has the best overall average, while embeddings alone score higher on paraphrased questions. **GitHub Actions** fails if average retrieval quality drops below a set threshold.
- **Stack:** `Python` · `dbt Core` · `DuckDB` · `FastAPI` · `GitHub Actions`

### [Project Zero — Respiratory Sound Classifier for COPD (`proyecto-cero-epoc`)](https://github.com/GabrielSMurillo/proyecto-cero-epoc)
- **What it does:** End-to-end audio classification system and containerized **FastAPI** microservice detecting respiratory pathologies (including COPD biomarkers) from Mel-spectrograms via a **2D-CNN (EfficientNet-B0)**.
- **Verified Results:** **0.91 weighted F1-score** and **91% accuracy** (0.66 Healthy recall / 0.66 Pneumonia recall), outperforming Random Forest (`0.89` weighted F1) and 1D-CNN (`0.84` weighted F1) baselines.
- **Stack:** `Python` · `PyTorch` · `librosa` · `FastAPI` · `Docker`

### [Automated Ophthalmic Pathology Diagnosis (`diagnostico-oftalmico-cnn`)](https://github.com/GabrielSMurillo/diagnostico-oftalmico-cnn)
- **What it does:** Multi-class retinal fundus image classifier (`Cataract`, `Diabetic Retinopathy`, `Glaucoma`, `Normal`) using **EfficientNetB0** transfer learning and fine-tuning with **Explainable AI (XAI)** via Saliency Maps and Grad-CAM.
- **Verified Results:** **77% accuracy (`0.7661`)** and **0.76 weighted F1-score** across **637 test images** (macro avg precision `0.84`, recall `0.76`).
- **Stack:** `Python` · `TensorFlow / Keras` · `OpenCV` · `scikit-learn` · `Plotly`

### [Malaria Epidemiological Metapopulation Model (`malaria-epidemiological-model`)](https://github.com/GabrielSMurillo/malaria-epidemiological-model)
- **What it does:** Two-patch **Ross-Macdonald** compartmental ODE model simulating malaria transmission dynamics between urban and illegal-mining rural (`Bajamar`) zones in the Colombian Pacific under human migration flows (`τ`, `η`).
- **Implementation:** Coupled 9-equation differential system solved numerically in **Python** over a 650-day horizon.
- **Stack:** `Python` · `NumPy` · `SciPy (odeint)` · `Matplotlib`

### [Developer Portfolio (`portfolio-gabriel-murillo`)](https://github.com/GabrielSMurillo/portfolio-gabriel-murillo)
- **What it does:** Personal engineering portfolio and interactive project showcase deployed at [portfolio-gabriel-murillo.vercel.app](https://portfolio-gabriel-murillo.vercel.app).
- **Stack:** `Next.js 15` · `React 19` · `TypeScript` · `Tailwind CSS` · `Zod` · `Jest`
