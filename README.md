<p align="center">
  <img src="https://raw.githubusercontent.com/Mullassery/Mullassery/main/assets/profile-banner.svg" alt="Georgi Mullassery — MarTech, customer data, and AI engineering" width="100%" />
</p>

# Georgi Mullassery

**MarTech Solutions Architect** · Customer Data Platforms · Data Engineering · AI Engineering

*Designing enterprise customer data platforms, intelligent marketing ecosystems and reliable engineering infrastructure.*

📍 Bengaluru, India

[![Email](https://img.shields.io/badge/Email-mullassery@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mullassery@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-georgi--mullassery-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/georgi-mullassery/)
[![GitHub](https://img.shields.io/badge/GitHub-Mullassery-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Mullassery)
[![Product Hunt](https://img.shields.io/badge/Product%20Hunt-georgi__mullassery-DA552F?style=flat-square&logo=producthunt&logoColor=white)](https://www.producthunt.com/@georgi_mullassery/forums)

**MarTech & CDP** · **Data Engineering** · **AI Engineering** · **Systems Software**

I architect and build enterprise customer-data ecosystems, marketing technology platforms and engineering tools that solve real-world data, automation and infrastructure problems.

My professional focus is Customer Data Platforms (CDPs), Customer 360, identity resolution, real-time data activation, marketing automation and enterprise MarTech architecture. Alongside that work, I build open-source tools for data pipeline reliability, AI infrastructure, privacy engineering, developer tooling and systems software.

I build software that is testable, observable, modular and genuinely useful.

[Expertise](#areas-of-expertise) · [MarTech & CDP](#1-martech--customer-data-platforms) · [Data Engineering](#2-data-engineering--pipeline-reliability) · [AI Engineering](#3-ai-engineering--llm-infrastructure) · [Systems](#4-systems-engineering--developer-infrastructure) · [Robotics](#5-robotics--simulation) · [Stack](#technology-stack) · [Contact](#connect)

## Areas of expertise

| Domain | Focus |
|---|---|
| **MarTech & Customer Data Platforms** | CDP, Customer 360, identity resolution, audience segmentation, journey orchestration and real-time activation |
| **Marketing Data Infrastructure** | Tag management, event collection, server-side tracking, consent enforcement and marketing analytics |
| **Data Engineering** | ETL/ELT, data pipelines, orchestration, data contracts, quality and lineage |
| **AI Engineering** | LLM infrastructure, RAG, agent orchestration, inference management and MCP |
| **Privacy & Security Engineering** | Consent governance, data minimization, data-subject requests, retention and API security |
| **Systems Engineering** | Rust, distributed systems, virtualization, developer infrastructure and robotics |

## 1. MarTech & Customer Data Platforms

*My primary professional specialization.*

An interconnected ecosystem of open-source tools covering the customer-data lifecycle — from data collection and consent enforcement to identity resolution, audience management, customer engagement and activation. Each repo does one job, works on its own, and hands off to the next over a public, versioned contract.

```mermaid
flowchart LR
  subgraph COLLECT["Collect & measure"]
    PTM[PyTagManager]
    PTS[PyTagShield]
  end
  subgraph UNIFY["Unify & segment"]
    PCH[PyCustomerHub<br/>CDP]
    CAK[ClusterAudienceKit]
  end
  subgraph ACTIVATE["Activate & engage"]
    PRX[PyReverseETL]
    PO[PyOutreach]
    SQ[Squid-CRM]
    VX[Voxora Studio]
  end
  subgraph GOVERN["Consent & privacy"]
    PC[PyConsent]
    PPC[PyPrivacyCore]
    DSR[PyDSR]
  end
  PTM --> PTS --> PCH
  CAK --> PRX
  PCH --> PRX --> SQ
  PCH --> PO
  SQ --> VX
  GOVERN -. "consent.v1 · dsr-task.v1" .-> UNIFY
  GOVERN -. "checked before every send" .-> ACTIVATE
```

**Full architecture:** ownership boundaries, every hand-off contract, where consent is enforced, and the data-subject request flow are documented in **[docs/MARTECH_ECOSYSTEM.md](docs/MARTECH_ECOSYSTEM.md)**.

### Customer data platform & marketing infrastructure

| Project | Engineering focus |
|---|---|
| [PyCustomerHub](https://github.com/Mullassery/PyCustomerHub#who-its-for--use-cases) | Self-hosted CDP: identity resolution, customer profiles, real-time audiences and consent-aware activation; Web, iOS, Android, JS and Python SDKs |
| [PyTagManager](https://github.com/Mullassery/PyTagManager#use-cases) | GTM container analysis, tag debugging, browser-based measurement validation and tracking audits |
| [PyTagShield](https://github.com/Mullassery/PyTagShield) | Consent-aware event collection, pseudonymization, data minimization and server-side event routing (Rust core) |
| [PyOutreach](https://github.com/Mullassery/PyOutreach) | Customer journey orchestration: triggers, branching, waits and email/push/SMS/WhatsApp engagement. Alpha |
| [ClusterAudienceKit](https://github.com/Mullassery/ClusterAudienceKit#who-its-for) | RFM segmentation, clustering, churn prediction, CLV and audience intelligence |
| [PyReverseETL](https://github.com/Mullassery/PyReverseETL#who-its-for) | Warehouse-to-CRM activation: synchronization, retries, idempotency and lineage |
| [Squid-CRM](https://github.com/Mullassery/Squid-CRM) | Self-hostable CRM with multi-tenancy, RBAC, custom objects and APIs (Rust). Alpha |
| [Voxora Studio](https://github.com/Mullassery/Voxora-Studio) | Voice engagement infrastructure: consented campaign orchestration and conversational AI runtime |
| [OmniPilot](https://github.com/Mullassery/OmniPilot) | Mobile and web automation with evidence-backed journey execution and verification |

### Privacy, consent & governance

| Project | Engineering focus |
|---|---|
| [PyConsent](https://github.com/Mullassery/PyConsent) | Shared `consent.v1` contract and purpose-based consent evaluation |
| [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore) | Privacy governance: processing records, retention, DPIA screening and compliance declarations |
| [PyDSR](https://github.com/Mullassery/PyDSR) | Data-subject request orchestration, erasure workflows and evidence tracking |

### Web data & content intelligence

| Project | Engineering focus |
|---|---|
| [QuillSift](https://github.com/Mullassery/QuillSift) | Deterministic web extraction, structured content parsing and schema-validated LLM extraction |
| [MudFish](https://github.com/Mullassery/MudFish#who-its-for--use-cases) | Rust-native asynchronous web crawling, content discovery and change tracking |

> **Architecture objective:** modular, interoperable customer-data infrastructure that addresses capabilities found across enterprise platforms such as Adobe Experience Platform, mParticle, Segment, Braze and enterprise CRM ecosystems.

## 2. Data Engineering & Pipeline Reliability

Tools that improve the reliability, quality, security and observability of modern data platforms — from source dependencies and orchestration to transformation, validation, execution and downstream activation. Every tool writes one shared findings format, and PyTaskWireCheck merges them into one report and one pass/fail release gate. **Details:** [docs/DATA_PIPELINE_RELIABILITY.md](docs/DATA_PIPELINE_RELIABILITY.md).

| Project | Engineering focus |
|---|---|
| [PyAirflowTester](https://github.com/Mullassery/PyAirflowTester#who-its-for--use-cases) | Airflow DAG and dbt analysis, dependency graphs, risk scoring and pipeline validation |
| [PyDBTGuard](https://github.com/Mullassery/PyDBTGuard#who-its-for--use-cases) | dbt test intelligence, historical failure analysis and deployment risk |
| [StatGuardian](https://github.com/Mullassery/StatGuardian#who-its-for--use-cases) | Data contracts, schema validation, statistical drift and anomaly detection |
| [PyBeamGuard](https://github.com/Mullassery/PyBeamGuard#who-its-for--use-cases) | Static analysis and pre-flight validation for Beam, Flink and Spark |
| [PySynthData](https://github.com/Mullassery/PySynthData#who-its-for--use-cases) | Synthetic relational data generation and statistical data quality |
| [PyBlastRadius](https://github.com/Mullassery/PyBlastRadius) | Dependency analysis, failure propagation and infrastructure blast-radius intelligence |
| [PyTaskWireCheck](https://github.com/Mullassery/PyTaskWireCheck) | Local-first dependency-aware task orchestration, merged reports and release gate |
| [PyDependencyCheck](https://github.com/Mullassery/PyDependencyCheck#who-its-for--use-cases) | Dependency vulnerability, provenance and software supply-chain analysis |
| [PyDeepMesh](https://github.com/Mullassery/PyDeepMesh) | Cross-ecosystem dependency graphs and attack-surface intelligence |
| [PyPerfGuard](https://github.com/Mullassery/PyPerfGuard) | Benchmarking and performance regression detection |
| [PyStreamXL](https://github.com/Mullassery/PyStreamXL#who-its-for--use-cases) | Memory-efficient Excel processing with a Rust core |
| [CodeAtlas](https://github.com/Mullassery/CodeAtlas) | Codebase architecture analysis, dependency mapping and architectural change intelligence |
| [PyAPICheck](https://github.com/Mullassery/PyAPICheck#who-its-for--use-cases) | API security, authorization analysis and specification drift |
| [PyNetworkIntel](https://github.com/Mullassery/PyNetworkIntel#who-its-for--use-cases) | Network discovery, topology mapping and vulnerability intelligence |
| [PyWeatherEnriched](https://github.com/Mullassery/PyWeatherEnriched#who-its-for) | Historical weather enrichment and analytical feature engineering |

## 3. AI Engineering & LLM Infrastructure

Reusable infrastructure for AI applications, intelligent agents, retrieval systems and model orchestration. **Ownership boundaries, contracts and privacy posture:** [docs/AI_ENGINEERING_ECOSYSTEM.md](docs/AI_ENGINEERING_ECOSYSTEM.md).

| Project | Engineering focus |
|---|---|
| [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager#who-its-for) | Multi-provider LLM inference, cost-aware routing and budget enforcement |
| [PyTokenCalc](https://github.com/Mullassery/PyTokenCalc#who-its-for--use-cases) | Token estimation, model pricing and inference cost intelligence |
| [PyStreamMCP](https://github.com/Mullassery/PyStreamMCP#who-its-for--use-cases) | MCP-based source discovery, context orchestration and query planning |
| [PyContextFold](https://github.com/Mullassery/PyContextFold) | Local-first context optimization and token-efficient repository analysis |
| [PyVectorHound](https://github.com/Mullassery/PyVectorHound#who-its-for) | RAG evaluation, embedding diagnostics and retrieval quality analysis |
| [PyAgentHound](https://github.com/Mullassery/PyAgentHound#who-its-for--use-cases) | Agent execution tracing, causal debugging and deterministic replay |
| [PyStreamAI](https://github.com/Mullassery/PyStreamAI#who-its-for--use-cases) | ML model serving, deployment and inference operations |
| [PyStreamPDF](https://github.com/Mullassery/PyStreamPDF#who-its-for--use-cases) | PDF extraction, semantic chunking and document processing |
| [PyInterviewBot](https://github.com/Mullassery/PyInterviewBot#who-its-for) | Voice-first AI interview platform with local ASR, LLM and TTS components |
| [OpenAnchor](https://github.com/Mullassery/OpenAnchor#who-its-for--use-cases) | LLM usage attribution, cost governance and observability |

## 4. Systems Engineering & Developer Infrastructure

Rust-native software, operating-system concepts, virtualization and local-first engineering environments.

### Systems & runtimes

| Project | Engineering focus |
|---|---|
| [TinyBridge](https://github.com/Mullassery/TinyBridge#who-its-for--use-cases) | Native macOS Linux virtualization on Apple's Virtualization.framework |
| [TinyBridge-UI](https://github.com/Mullassery/TinyBridge-UI) | Native SwiftUI management interface for Linux virtual machines |
| [PrismNote](https://github.com/Mullassery/PrismNote#who-its-for--use-cases) | Jupyter-compatible engineering notebook with a Rust backend and React frontend |

### SHER OS — AI-native operating system research

An experimental, multi-repository initiative exploring a Rust-based kernel architecture, graphics, display, process management, input systems and AI-native computing.

[SHER-KERNEL](https://github.com/Mullassery/SHER-KERNEL#who-its-for--use-cases) · [SHER-Graphics](https://github.com/Mullassery/SHER-Graphics#who-its-for--use-cases) · [SHER-Display](https://github.com/Mullassery/SHER-Display#who-its-for--use-cases) · [SHER-INPUT](https://github.com/Mullassery/SHER-INPUT#who-its-for--use-cases) · [SHER-Aurora](https://github.com/Mullassery/SHER-Aurora#who-its-for--use-cases) · [SHER-Process-Explorer](https://github.com/Mullassery/SHER-Process-Explorer#who-its-for--use-cases)

These projects are under development. Most subsystems are currently a deliberate simulation layer; each repository separates implemented functionality from simulation-backed components and planned features.

## 5. Robotics & Simulation

Robotics software infrastructure: perception, simulation, mission analysis and multi-agent systems.

| Project | Engineering focus |
|---|---|
| [PyRoboStudio](https://github.com/Mullassery/PyRoboStudio) | Robotics visualization, datasets and mission analysis |
| [PyRoboFrames](https://github.com/Mullassery/PyRoboFrames#who-its-for--use-cases) | Robotics dataset loading and high-performance frame processing |
| [PyRoboReplay](https://github.com/Mullassery/PyRoboReplay#who-its-for--use-cases) | Mission replay, forensic debugging and causal analysis |
| [PyRoboSimulator](https://github.com/Mullassery/PyRoboSimulator#who-its-for--use-cases) | Multi-agent robotics simulation and sensor environments |
| [PyRoboVision](https://github.com/Mullassery/PyRoboVision#who-its-for--use-cases) | Object tracking, perception, sensor fusion and trajectory prediction |
| [PyTerrainMap](https://github.com/Mullassery/PyTerrainMap#who-its-for--use-cases) | Spatial terrain intelligence and multi-robot mapping |
| [SyncFleet](https://github.com/Mullassery/SyncFleet) | Rust-based peer-to-peer fleet state synchronization |

**Preprint:** [PyRoboVision: A Modular Python Framework for Multi-Object Tracking, Trajectory Prediction, and Robotic Perception](https://doi.org/10.5281/zenodo.23698604) (Zenodo, October 2026)

## Technology stack

**MarTech & Customer Data Platforms**
Adobe Experience Platform · Real-Time CDP · Customer Journey Analytics · Adobe Journey Optimizer · Braze · mParticle · Segment · Customer 360 · Identity Resolution · Reverse ETL

**Data Engineering & Analytics**
Python · SQL · Apache Airflow · dbt · Apache Kafka · Apache Flink · Apache Beam · PySpark · BigQuery · Snowflake · Databricks · Microsoft Fabric

**AI & Machine Learning**
LLMs · RAG · LangChain · LangGraph · LlamaIndex · Hugging Face · Ollama · Vector Databases · MCP · Model Inference · Agent Orchestration

**Programming & Systems**
Python · Rust · TypeScript · JavaScript · Swift · SQL

**Cloud & Infrastructure**
GCP · Azure · AWS · Docker · Kubernetes · Terraform · Linux · PostgreSQL · Redis

<details>
<summary><strong>Full tool list</strong>: data platforms, RAG, agents, MCP, IaC, identity, IoT</summary>

**MarTech & Customer Data Platforms**
Adobe RT-CDP, Braze, mParticle, Segment CDP, customer journey orchestration, identity resolution, real-time activation, Hightouch / Reverse ETL

**Data Warehousing & Engineering**
BigQuery, Snowflake, Databricks (PySpark), Microsoft Fabric, Azure Data Factory, Airbyte / Fivetran, dbt, Apache Airflow, Apache Kafka, Apache Flink (PyFlink), InfluxDB, Telegraf, Datadog

**Cloud & Data Platforms**
GCP, Azure, AWS · Google Cloud Storage, Azure Blob Storage / ADLS, Amazon S3, MinIO

**AI — RAG & Application Development**
LangChain, LangGraph, LlamaIndex, Chainlit / OpenWebUI, LangSmith, DSPy, BM25 + vector similarity + reranking, context engineering, Ragas + DeepEval, Pinecone, Weaviate, ChromaDB, pgvector, Qdrant, Milvus

**AI — Agent Automation**
Temporal, Langflow, n8n + Node.js, FastAPI, Firecrawl, Tavily, SerpAPI, Twilio, Claude Agent SDK, OpenAI Agent SDK, Google Agent SDK, Ollama, scheduled and background agents

**AI — Autonomous Code Generation**
Claude Code, Cursor, Replit, Codex, Hermes Agent, OpenCode, Lovable, OpenRouter

**MCP & Model Platforms**
Model Context Protocol, Hugging Face, AWS Bedrock, Azure AI Foundry, GCP Vertex AI (Model Garden)

**Infrastructure as Code & Containers**
Terraform, Docker, Docker Compose, Azure Kubernetes Service (AKS), NGINX Ingress

**Identity & Security**
Entra ID / Azure AD, Azure Key Vault, Azure AI Search, incoming/outgoing guardrails

**IoT, Messaging & Robotics**
Raspberry Pi 5, ESP32, MQTT (Eclipse / RabbitMQ), Node-RED, AWS IoT Core, AWS IoT SiteWise, CoAP, edge processing, industrial IoT

</details>

## Open source & Python packages

I publish reusable Python libraries and Rust-powered engineering tools: **51 packages on PyPI, 11,440 downloads in the last 30 days** (snapshot: 20 December 2026; downloads include CI and automated installs, so they are not a count of users).

- [Python packages, download snapshots and live package-health badges](docs/PACKAGES.md)
- [PyPI profile](https://pypi.org/user/Mullassery/)
- [All GitHub repositories](https://github.com/Mullassery?tab=repositories)

Each repository has its own installation instructions, documentation, architecture, tests and release information. Several tools share similar names (the `Py*Guard`, `Py*Check` and `Py*Hound` families); each of those repos opens with a short **"Which project do I need?"** table.

## Engineering principles

- **Architecture before implementation.** Define responsibilities, interfaces and contracts first.
- **Reliability by design.** Account for retries, failures, idempotency and recovery.
- **Security and privacy as requirements.** Access control, consent and data minimization are engineering requirements, not add-ons.
- **Evidence-driven development.** Validate features through tests, reproducible runs and observable results.
- **Modularity.** Independent components that work alone and integrate through explicit contracts.
- **Transparency.** Clearly distinguish implemented, experimental, simulated and planned functionality — no fake stubs.
- **Open-source quality.** Documentation, automated tests, versioning and reproducible builds.

Portfolio-wide audits track **confirmed** and **unverified** issues separately; see the [open issues register](https://github.com/Mullassery/Mullassery/blob/main/docs/internal/OPEN_ISSUES.md).

## Professional background

Solutions Architect with more than a decade of experience across enterprise technology, marketing technology, customer data platforms, analytics and cloud data solutions, at IBM, Wipro, IPG Mediabrands and other enterprise environments.

My architectural specialization includes:

- Enterprise Customer Data Platforms and Customer 360
- Adobe Experience Platform and Real-Time CDP
- Marketing automation and customer journey orchestration
- Identity resolution and real-time customer activation
- Enterprise data architecture and cloud data engineering on Google Cloud and Azure
- Privacy-aware customer data processing

**Education:** MBA, Jansons School of Business · B.Com, Mar Ivanios College

## Connect

- **Email:** [mullassery@gmail.com](mailto:mullassery@gmail.com)
- **LinkedIn:** [georgi-mullassery](https://www.linkedin.com/in/georgi-mullassery/)
- **GitHub:** [github.com/Mullassery](https://github.com/Mullassery)
- **Location:** Bengaluru, India

Happy to discuss enterprise MarTech architecture, Customer Data Platforms, data engineering, AI infrastructure, open-source software and systems engineering.

---

<p align="center"><em>Architecting customer-data ecosystems. Building reliable engineering infrastructure. Exploring what comes next.</em></p>
