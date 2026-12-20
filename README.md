<div align="center">

# Idowu Thomas

**AI Engineer | Machine Learning Engineer | LLM Applications & RAG | Python, Deep Learning, NLP, MLOps**

I engineer LLM applications, RAG systems and machine learning models that automate document- and data-heavy work, backed by rigorous evaluation, built-in safeguards and automated deployment.

Former ML Intern @ FlyRank · Available for Full-Time & Contract Roles

<a href="https://www.linkedin.com/in/idowu-thomas-56819433b"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:ayanfeoluwadegoke@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://youtube.com/@thomasadegokeai"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" /></a>

</div>

---

## Selected Results

| 0.0% | 637 pages | 1.55× | 28 / 36 |
|:---:|:---:|:---:|:---:|
| silent errors across 130 invoices<br>**Ledgewise** | page-cited answers, eval-gated deploys<br>**CareAssist** | top-500 ranking lift on unseen clients<br>**FlyRank** | labelled attacks detected<br>**SWaT Anomaly Detection** |

---

## Featured Projects

> Live demonstrations run on free-tier hosting; the initial load may take up to a minute.

### Ledgewise: AI Invoice Processing with Human-in-the-Loop Review

Turns invoices (PDFs, phone photos, scans, Word, Excel, CSV) into validated accounting records. Built so that the AI never silently approves its own mistakes.

<a href="https://github.com/Thomasayanfeoluwa/LedgeWise"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Ledgewise source code" /></a>

- **Dual-reader consensus:** a Gemini vision extractor is cross-checked by a blind second reader from a different model family (Groq, with Cloudflare failover); evidence quotes are verified in code.
- **Deterministic safety:** 15 pure-code rules (arithmetic, currency, tax rates, duplicates, dates) run before anything is saved. Flagged records pause in PostgreSQL-backed LangGraph checkpoints for Approve / Reject / Modify, with an immutable audit log.
- **Measured on 215 cases:** 0.0% silent errors across 130 invoices (synthetic, phone-photo, 2012–2021 corporate, 2024–2026 multi-currency). Reader 1 field accuracy 97.1–100%; Reader 2 reached 95.7% and 98.0% on the two third-party benchmarks.
- **Grounded chat and integrations:** page-cited retrieval (pgvector, hit@3 = 1.000 on 40 questions), 0 wrong actions across 40 chat cases, 16 OAuth connectors including Xero and QuickBooks.
- **Production engineering:** Terraform-managed AWS (ECS Fargate, private RDS, S3), GitHub OIDC delivery, Langfuse tracing, 242 backend tests, CI security gates (gitleaks, pip-audit, Trivy).

`Python` `FastAPI` `LangGraph` `PostgreSQL + pgvector` `Gemini` `Groq` `React` `TypeScript` `Docker` `Terraform` `AWS`

<sub>Showcase system evaluated on synthetic and public benchmark data. Not yet piloted against a live corporate ledger.</sub>

### CareAssist: Citation-Grounded Health Information Assistant

Answers health questions from a 637-page medical textbook with exact page citations, and falls back to web search when the book does not cover a topic.

<a href="https://careassist-web.onrender.com"><img src="https://img.shields.io/badge/Live_Pilot-7C3AED?style=for-the-badge&logo=render&logoColor=white" alt="CareAssist live pilot" /></a>
<a href="https://github.com/Thomasayanfeoluwa/CareAssist-AI"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="CareAssist source code" /></a>

- **Grounded retrieval:** Pinecone vector search (`multilingual-e5-large`, 1024-d) with follow-up query rewriting. Every answer cites exact pages, with hoverable previews of the cited passage.
- **Relevance judge and web fallback:** an LLM scores retrieved passages 1–5; anything below 4 triggers a Tavily web search, so topically adjacent but incomplete passages never produce a confident answer.
- **Safety guardrails:** declines to give dosing, escalates emergencies such as chest pain to emergency services, keeps replies free of brand-name drug advice, and closes every answer with a clinician reminder.
- **Resilient generation:** Groq `gpt-oss-120b` with retries that honour the provider's `retry-after`, failing over to a different model family on OpenRouter.
- **Engineering:** FastAPI and React/TypeScript; 41 unit tests, Ruff, strict MyPy. GitHub Actions runs an automated evaluation (retrieval hit, citation grounding, dosage refusal, red-flag escalation, LLM-judged facts) and gates every Render deploy on it.

`Python` `FastAPI` `RAG` `Pinecone` `Groq` `OpenRouter` `React` `TypeScript` `GitHub Actions` `Render`

<sub>Closed educational pilot, not a medical device. Automated checks verify grounding and safety behaviour on a small case set; they do not establish clinical correctness, and clinical sign-off is outstanding.</sub>

### FlyRank ML Internship: Content Opportunity Scoring

A screening queue that ranks content pages by likelihood of impression decay so editors can prioritise review. Machine Learning track capstone, October 2026.

<a href="https://thomasayanfeoluwa.github.io/flyrank-internship/"><img src="https://img.shields.io/badge/Project_Paper-0F766E?style=for-the-badge&logo=github&logoColor=white" alt="FlyRank project paper" /></a>
<a href="https://github.com/Thomasayanfeoluwa/flyrank-internship"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="FlyRank source code" /></a>

- **Client-held-out evaluation:** five-fold cross-validation grouped by client (21,758 pages, 30 clients), so every page is scored by a model that never saw its client.
- **Measured lift:** a rule baseline, Logistic Regression and HistGradientBoosting compared on the same population. Logistic Regression reached top-500 precision of 0.794 against a 51.4% base rate (1.55× lift, 95% CI 1.22–1.87) on unseen clients.
- **Leakage and sensitivity checks:** explicit tests for label-window overlap, population rules and random-split optimism.

`Python` `Scikit-learn` `Pandas` `NumPy`

<sub>Single anonymised snapshot; most measured skill comes from 90-day features that overlap the label window. Directional decision support for human review, not a forecast.</sub>

### SWaT Industrial Anomaly Detection

A study of nine detection methods on multivariate telemetry from the Secure Water Treatment testbed, deployed as a monitoring prototype using the selected TCN autoencoder.

<a href="https://swat-anomaly-monitor-system.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-7C3AED?style=for-the-badge&logo=render&logoColor=white" alt="SWaT live demo" /></a>
<a href="https://youtu.be/KsfToradzcA"><img src="https://img.shields.io/badge/Video_Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="SWaT video demo" /></a>
<a href="https://github.com/Thomasayanfeoluwa/multivariate-telemetry-anomaly-detection"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="SWaT source code" /></a>

- **Normal-only training:** the autoencoder learns from normal operation; attack labels are reserved for offline evaluation.
- **Event-level results:** 28 of 36 labelled attack scenarios detected; 2,528 false-positive validation observations consolidated into 73 false-alarm periods.
- **Reproducibility:** a seven-test audit re-scored 181,031 sequences between research and serving code, with a maximum score difference of 5.2 × 10⁻⁸ and zero alert-flag disagreements.
- **Application:** FastAPI and PyTorch backend, React/TypeScript frontend with sensor views, alert history, feature attribution and replay up to 50× speed.

`Python` `PyTorch` `Scikit-learn` `FastAPI` `React` `TypeScript`

<sub>Replays historical testbed data. A research prototype, not a live-plant control system; an alert is a signal to investigate, not proof of an attack.</sub>

---

## Technical Skills

| | |
|:--|:--|
| **Languages** | Python, SQL, TypeScript |
| **ML & Data** | PyTorch, TensorFlow, scikit-learn, Hugging Face, Pandas, NumPy, time-series and anomaly detection, recommenders |
| **GenAI & Agents** | RAG (pgvector, Pinecone), LangGraph, LangChain, LlamaIndex, Model Context Protocol, LLM evaluation and routing, Langfuse, LangSmith |
| **Backend & Frontend** | FastAPI, Flask, React, Vite, Streamlit, REST APIs, PostgreSQL |
| **Cloud & MLOps** | Docker, AWS (ECS Fargate, RDS, S3), Terraform, GitHub Actions CI/CD, MLflow, Render, Vercel, Linux, Git |
