# AI Engineering & LLM Infrastructure

Architecture reference for the LLM tooling family: responsibilities, ownership boundaries, contracts and privacy posture.

[← Back to profile](../README.md)

An ecosystem of open-source tools for the development, optimization, deployment, observability, and evaluation of Large Language Model (LLM) applications.

The ecosystem spans model inference orchestration, token intelligence, cost governance, context engineering, document processing, RAG diagnostics, agent observability, model serving, and applied AI systems. It is designed for developers, AI engineers, data scientists, and enterprise teams building production-grade LLM applications across cloud, hybrid, and local-first environments.

**Core capabilities**

- LLM inference orchestration and model routing
- Token intelligence and cost optimization
- Context engineering and knowledge processing
- RAG evaluation and retrieval diagnostics
- Agent tracing, debugging, and observability
- Model deployment and inference management
- MCP-based tool and agent integration
- Local-first and privacy-conscious AI applications

## 1. Core LLM Infrastructure & Intelligence

| Repo | Responsibility |
|---|---|
| [PyTokenCalc](https://github.com/Mullassery/PyTokenCalc#who-its-for--use-cases) | **Token Intelligence:** Token counting, cost estimation, pricing management, streaming counts, and token drift detection across LLM providers. |
| [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager#who-its-for) | **Inference Orchestration:** Multi-provider model routing, budget enforcement, retries, caching, concurrency, and hardware-aware inference. |
| [OpenAnchor](https://github.com/Mullassery/OpenAnchor#who-its-for--use-cases) | **LLM Usage Intelligence:** In-process usage attribution, cost governance, semantic caching, LangChain middleware, and OpenTelemetry integration. |
| [PyStreamAI](https://github.com/Mullassery/PyStreamAI#who-its-for--use-cases) | **Model Serving & Deployment:** Model serving, canary/A-B routing, scheduling, ONNX inference, model registry integration, and cost tracking. |

## 2. Context Engineering & Knowledge Processing

| Repo | Responsibility |
|---|---|
| [PyContextFold](https://github.com/Mullassery/PyContextFold) | **Context Optimization:** Local-first, structure-aware compression of source code, documentation, logs, and structured text within token budgets. |
| [PyStreamMCP](https://github.com/Mullassery/PyStreamMCP#who-its-for--use-cases) | **Agent Context Orchestration:** Query planning, source discovery, context optimization, multi-endpoint orchestration, and MCP integration. |
| [PyStreamPDF](https://github.com/Mullassery/PyStreamPDF#who-its-for--use-cases) | **Document Intelligence:** PDF parsing, semantic chunking, token-budget-aware extraction, OCR, validation, and local MCP integration. |

## 3. RAG & Retrieval Intelligence

| Repo | Responsibility |
|---|---|
| [PyVectorHound](https://github.com/Mullassery/PyVectorHound#who-its-for) | **RAG Diagnostics & Evaluation:** Embedding-space diagnostics, retrieval metrics, BM25/reranker analysis, faithfulness evaluation, drift detection, and root-cause recommendations. |

## 4. Agent Observability & Debugging

| Repo | Responsibility |
|---|---|
| [PyAgentHound](https://github.com/Mullassery/PyAgentHound#who-its-for--use-cases) | **Agent Observability:** Execution tracing, causal graphs, deterministic failure detection, root-cause analysis, replay, and trace-based regression testing. |

## 5. Applied AI Systems

| Repo | Responsibility |
|---|---|
| [PyInterviewBot](https://github.com/Mullassery/PyInterviewBot#who-its-for) | **Voice AI Applications:** Local-first voice interview platform integrating ASR, LLM reasoning, TTS, adaptive evidence graphs, and recruitment workflows. |

## Ecosystem architecture

```mermaid
flowchart TB
  subgraph ECO["LLM Tooling & Intelligence"]
    direction TB
    subgraph CORE["Core Infrastructure"]
      TC[PyTokenCalc]
      IM[PyInferenceManager]
      OA[OpenAnchor]
      SA[PyStreamAI]
    end
    subgraph CTX["Context Engineering"]
      CF[PyContextFold]
      SM[PyStreamMCP]
      SP[PyStreamPDF]
    end
    subgraph RAG["RAG Intelligence"]
      VH[PyVectorHound]
    end
    subgraph OBS["Agent Observability"]
      AH[PyAgentHound]
    end
    subgraph APP["Applied AI"]
      IB[PyInterviewBot]
    end
  end
  SHARED["Shared integration layer<br/>Python SDKs · REST APIs · MCP · OpenTelemetry · Local-first execution"]
  ECO --- SHARED
```

## Ownership boundaries

Each tool owns one job, and every shared concern has exactly one owner. If a tool needs something another tool owns, it calls that tool rather than building its own copy.

| Repo | Owns | Does not own (owner) |
|---|---|---|
| [PyTokenCalc](https://github.com/Mullassery/PyTokenCalc) | Token counting and tokenizer selection for every model; Model prices and cost calculation, including price freshness warnings; The `llm-usage.v1` record format and estimate-vs-actual reconciliation | Choosing or calling a model (PyInferenceManager); Attributing spend to teams, features or sessions (OpenAnchor); Enforcing budgets on live calls (PyInferenceManager) |
| [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager) | Choosing which provider and model serve a call (complexity, privacy and cost routing); Retries, fallback and per-call budget caps; The response (semantic) cache; Applying a consent decision to a call: run normally, run locally, or refuse | Prices and token counts (PyTokenCalc); Serving self-hosted models (PyStreamAI); Spend reports and attribution (OpenAnchor); Deciding consent (PyConsent) |
| [OpenAnchor](https://github.com/Mullassery/OpenAnchor) | Capturing calls an app makes directly, for example through LangChain middleware; Attributing usage and cost across dimensions (tenant, feature, session and more); Spend reports, alerts and recommendations | Prices and token counts (PyTokenCalc); Choosing a model or blocking a call (PyInferenceManager); Response caching (PyInferenceManager); Per-run debugging traces (PyAgentHound) |
| [PyStreamAI](https://github.com/Mullassery/PyStreamAI) | Deploying and serving self-hosted models: batching, scheduling, hot reload, ONNX Runtime; Canary and A/B rollout between versions of your own model; Compute (GPU-time) cost of the models it serves | Choosing between providers (PyInferenceManager); Token prices (PyTokenCalc); Response caching (PyInferenceManager); Spend attribution (OpenAnchor) |
| [PyContextFold](https://github.com/Mullassery/PyContextFold) | Shrinking content to fit a token budget, with every loss labelled; Repository packing; The `context-chunk.v1` record format | Parsing PDFs (PyStreamPDF); Deciding which sources to fetch (PyStreamMCP); Token counting (PyTokenCalc); Judging retrieval quality (PyVectorHound) |
| [PyStreamMCP](https://github.com/Mullassery/PyStreamMCP) | Deciding which sources an agent should query: query planning and source discovery; Fetching from several endpoints and returning what it found; MCP tools for agents to do this | Compressing what it fetched (PyContextFold); Parsing PDFs (PyStreamPDF); Calling models (PyInferenceManager); Crawling the web (MudFish) |
| [PyStreamPDF](https://github.com/Mullassery/PyStreamPDF) | Parsing PDFs (PDFium), OCR and encrypted-PDF permissions; Cutting PDFs into chunks at semantic boundaries; Caching parsed PDFs | Compressing chunks further (PyContextFold); Non-PDF sources (PyStreamMCP); Token counting (PyTokenCalc); Judging retrieval quality (PyVectorHound) |
| [PyVectorHound](https://github.com/Mullassery/PyVectorHound) | Judging retrieval quality: embedding and retrieval metrics, BM25 and reranker diagnostics, faithfulness checks; Drift in embeddings and retrieval results; Root causes and recommendations for weak retrieval | Producing chunks (PyStreamPDF / PyContextFold); Agent traces (PyAgentHound); Calling the judge model (PyInferenceManager); Drift in tabular data (StatGuardian) |
| [PyAgentHound](https://github.com/Mullassery/PyAgentHound) | Storing per-run agent traces and building the causal graph; Failure rules, ranked root causes, baseline diffs, replay and trace-based regression tests | Computing cost (PyTokenCalc; it reads `llm-usage.v1`); Spend reports (OpenAnchor); Judging retrieval quality (PyVectorHound); Emitting telemetry for other tools (each tool emits its own spans) |
| [PyInterviewBot](https://github.com/Mullassery/PyInterviewBot) | The interview product: voice pipeline, interview flow, rubrics, scoring and recruiter review; Candidate data it collects, and deleting it | General model routing (PyInferenceManager); Agent trace debugging (PyAgentHound); Consent decisions (PyConsent); Coordinating access and erasure across systems (PyDSR) |

**One owner per concern**

| Concern | Owner |
|---|---|
| Token counting and tokenizers | PyTokenCalc |
| Model prices and cost calculation | PyTokenCalc |
| `llm-usage.v1` record and reconciliation | PyTokenCalc |
| Choosing provider and model; retries; per-call budget caps | PyInferenceManager |
| Response (semantic) cache | PyInferenceManager |
| Serving self-hosted models; GPU cost | PyStreamAI |
| Usage attribution, spend reports, recommendations | OpenAnchor |
| Choosing and fetching sources for an agent | PyStreamMCP |
| Parsing PDFs into chunks | PyStreamPDF |
| Compressing content to a budget; loss labels; `context-chunk.v1` | PyContextFold |
| Retrieval quality and embedding drift | PyVectorHound |
| Agent traces, root causes, replay | PyAgentHound |
| Consent decisions | PyConsent (MarTech stack) |
| Coordinating access and erasure requests | PyDSR (MarTech stack); each tool erases its own stores through a PyDSR connector |
| Records of processing, retention periods, DPIA screening | PyPrivacyCore (MarTech stack) |
| Telemetry | Nobody: each tool emits its own `gen_ai.*` spans |
| PII detection and redaction in prompts, outputs, traces and chunks | PyPrivacyCore (MarTech stack), extending its field classification to free text; planned |

**Overlaps still in the code.** These predate the boundaries and are being handed to their owners:

- Prices in PyInferenceManager config and in PyStreamAI's `Pricing` move to PyTokenCalc.
- Response caches in OpenAnchor and PyStreamAI move to PyInferenceManager.
- OpenAnchor's `ModelSelector` hands model choice to PyInferenceManager.
- PyContextFold and PyStreamPDF count tokens through PyTokenCalc.
- PyStreamMCP's compression moves to PyContextFold.
- PyVectorHound's judge model calls go through PyInferenceManager.
- OpenAnchor's regex redaction in `privacy.py` moves to PyPrivacyCore.

## How they work together

Each tool runs on its own. Today the links between them are few, and the rest are planned as shared, versioned contracts, the way the MarTech tools hand off to each other.

**Works today**

- [PyContextFold](https://github.com/Mullassery/PyContextFold) has optional benchmark adapters for all nine other tools.
- [OpenAnchor](https://github.com/Mullassery/OpenAnchor) ships a copy of [PyTokenCalc](https://github.com/Mullassery/PyTokenCalc).
- [PyStreamPDF](https://github.com/Mullassery/PyStreamPDF) can call [PyStreamMCP](https://github.com/Mullassery/PyStreamMCP)'s quality validator.
- [PyAgentHound](https://github.com/Mullassery/PyAgentHound) ingests the same OpenTelemetry GenAI attributes that OpenAnchor exports.

**Planned contracts**

| Contract | Owner | Produced by | Used by |
|---|---|---|---|
| `llm-usage.v1`: one record per model call (tokens, cost, pricing version, trace IDs, attribution) | PyTokenCalc | PyInferenceManager, PyStreamAI | OpenAnchor, PyAgentHound, PyTokenCalc `reconcile` |
| One price list | PyTokenCalc | n/a | PyInferenceManager, PyStreamAI, OpenAnchor |
| `context-chunk.v1`: source, text, tokens, producer, loss label, PII flags | PyContextFold | PyStreamPDF, PyContextFold, PyStreamMCP | PyVectorHound, PyInferenceManager |
| OpenTelemetry GenAI attributes (`gen_ai.*`) on every model call | n/a | PyInferenceManager, PyStreamAI, OpenAnchor | PyAgentHound |

## Privacy, PII and consent

| Tool | Holds personal data today | What is in place | Planned |
|---|---|---|---|
| [PyAgentHound](https://github.com/Mullassery/PyAgentHound) | Full prompts and completions | Nothing yet: no redaction, retention limit or deletion | Hash-only by default, retention + `prune`, PyDSR erasure |
| [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager) | Cached model output | `PrivacyLevel::High` forces a local model; cache TTL | PyConsent gate per model provider, redaction before cloud calls, PyDSR erasure |
| [OpenAnchor](https://github.com/Mullassery/OpenAnchor) | Metadata; text only by opt-in | Content capture off by default, regex redaction, content hashes | PyPrivacyCore redaction, PyDSR erasure |
| [PyStreamPDF](https://github.com/Mullassery/PyStreamPDF), [PyStreamMCP](https://github.com/Mullassery/PyStreamMCP) | Cached document and source text | Cache TTLs | PII flags per chunk, PyDSR erasure |
| [PyInterviewBot](https://github.com/Mullassery/PyInterviewBot) | Candidate audio, transcripts, scores | Identity removed before scoring, session deletion, consent event | PyConsent records, PyDSR per candidate, DPIA (GDPR Art. 22, EU AI Act high-risk) |
| PyTokenCalc, PyContextFold | No | Stateless or counts only | n/a |

The privacy plumbing is planned to reuse the MarTech stack's [PyConsent](https://github.com/Mullassery/PyConsent) (with new AI purposes: `ai_processing`, `ai_third_party`, `ai_improvement`), [PyDSR](https://github.com/Mullassery/PyDSR) and [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore), which also owns PII detection and redaction for the family. Fully local execution (Ollama, vLLM, SQLite) remains the simplest way to keep data on your own machines.

