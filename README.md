    ### Data Engineer, AI Engineer & ML Researcher | UTC Compiègne (France)

    [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chung.tran@etu.utc.fr)
    [![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TrAChg)
    [![Live Demo — Marianne
    Chat](https://img.shields.io/badge/Live_Demo-Marianne_Chat-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://marianne-chat.vercel.app/)

    ---

    ### Target
    > **Actively seeking a 6-Month Final-Year Internship (Stage de Fin d'Études — TN10) in Applied ML, AI Research, or Data Engineering**
    > **Availability:** February 2027 (6 months; enrolled through August 2027)
    > **Location:** Paris / Île-de-France, Lille, Lyon, or relocation across France

    ---

    ### About Me
    - Double-degree Computer Science student at **Université de Technologie de Compiègne (UTC)**: **Engineering Degree (Data & AI)** + **Master 2 Research in Computer Science
    (AOS — Machine Learning & System Optimization)**.
    - I bridge **Data Engineering** (lakehouse architectures, PySpark, dbt, Snowflake, low-latency serving) with **AI & Statistical ML** (LLMs, Hybrid RAG, multimodal retrieval,
    Bayes-optimal multi-label inference, conformal prediction, and MLOps).
    - Focused on production reliability: deterministic builds (`uv`, Docker), strict typing (`mypy`, TypeScript), automated test suites (`pytest`, Vitest), and CI/CD.

    ---

    ### Technical Stack

    | Domain | Technologies & Frameworks |
    |---|---|
    | **AI & Machine Learning** | PyTorch, LightGBM, XGBoost, Scikit-Learn, Hugging Face, LLMs, Hybrid RAG (RAPTOR, GraphRAG), Multimodal CLIP, OpenCV, MLflow |
    | **Data Engineering** | Databricks, PySpark, Delta Lake (ACID, CDC), Snowflake, dbt, PostgreSQL, Redis, ChromaDB, SQL |
    | **Backend & Frontend** | FastAPI (Async / SSE), Uvicorn, React 19, TypeScript, Vite, Tailwind CSS |
    | **DevOps & Tooling** | `uv`, Docker, Git, GitHub Actions, GitLab CI, Ruff, Mypy (`strict`), Pytest, Vitest |
    | **Languages** | Python (Advanced), SQL, TypeScript/JS, Go, Bash |

    ---

    ### Featured Projects

    #### [Marianne Chat — Production Multimodal AI Chatbot](https://github.com/TrAChg/marianne-chat) · [Live Demo](https://marianne-chat.vercel.app/)
    *Zero-login full-stack AI chatbot with a 100% pure black-and-white borderless French institutional (DSFR) interface.*
    - **Stack:** Python, FastAPI (SSE), React 19, TypeScript, Tailwind CSS, SQLite (Async), `uv`, Docker, GitHub Actions.
    - **Real-Time Streaming & Resilience:** Token-by-token SSE streaming with `AbortController` cancellation, automatic multi-model **Gemini / Gemma fallback** on quota
    exhaustion, TTFT telemetry, and Render cold-start recovery.
    - **Multimodal & Security:** Session-isolated image/PDF upload and in-app preview (IDOR-protected endpoints, `X-Frame-Options` / `nosniff` headers, trusted-proxy
    sliding-window rate limiting), Light/Dark DSFR themes, and Markdown/PDF export — deployed live on **Render & Vercel**.

    #### [Personal AI-Copilot](https://github.com/TrAChg/personal-ai-copilot)
    *Autonomous Multi-Agent System & Hybrid Retrieval Engine.*
    - **Stack:** Python, ChromaDB, GraphRAG, RAPTOR, React, TypeScript, SQLite.
    - Multi-scale hybrid RAG combining ChromaDB dense vectors, 3-tier RAPTOR trees (Leaf → Cluster → Root), and GraphRAG at **< 15 ms** semantic query latency.
    - Heading-aware semantic Markdown chunker handling large documents (2 MB+).
    - Autonomous 5-gate verification pipeline (Code → Test → Review → WebAudit → Deploy) improving end-to-end validation reliability by **+56%**.

    #### [GallicaLens — Multimodal Semantic Search for Historical Archives](https://github.com/TrAChg/news-search)
    *End-to-end AI & Data Engineering platform to discover and semantically search BnF Gallica historical newspaper illustrations.*
    - **Stack:** FastAPI, PyTorch, ChromaDB, OpenCV, Multilingual CLIP ViT-B/32, Docker.
    - **Data Engineering:** Automated IIIF ingestion pipeline with exponential retry backoff and rate limiting.
    - **Computer Vision:** Content-aware layout detector using Laplacian edge variance and midtone distribution to filter out text blocks and scan artifacts.
    - **Multimodal Search:** Cross-lingual vector retrieval supporting queries in **French, English, and Vietnamese** at **< 40 ms** latency.

    #### [Data Warehouse & Smart Mobility BI Platform](https://github.com/TrAChg/NF26_Smart_T)
    *Big Data ingestion, dimensional modeling (constellation schema), and incremental analytics engineering.*
    - **Stack:** PySpark, dbt, Snowflake, SQL, Python, Power BI.
    - Distributed multi-source ingestion and unification across 6 global cities (Paris, New York, Shanghai, etc.) using **PySpark**.
    - Designed a constellation schema with conformed dimensions for urban mobility and CO₂ emissions KPIs.
    - Built incremental **dbt** transformations on **Snowflake**, cutting analytical compute time by **65%** and feeding decision dashboards in Power BI.

    #### [ShortestLink — High-Throughput Data & Caching Infrastructure](https://github.com/TrAChg/shortest-link)
    *Low-latency backend & high-frequency caching service.*
    - **Stack:** Python, FastAPI, Redis, Async PostgreSQL, Docker Compose.
    - High-throughput lookup engine achieving **sub-millisecond (< 1 ms)** read latency via a Redis **Cache-Aside** pattern.
    - Bijective **Base62** encoding guaranteeing **0% collisions** with non-blocking asynchronous telemetry via `BackgroundTasks`.
