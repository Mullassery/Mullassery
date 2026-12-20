<p align="center">
  <img src="https://raw.githubusercontent.com/Mullassery/Mullassery/main/assets/profile-banner.svg" alt="Georgi Mullassery — MarTech, customer data, and AI engineering" width="100%" />
</p>

# Georgi Mullassery

**MarTech Solutions Architect** · Customer Data Platforms · Data Engineering · AI Engineering
Bengaluru, India

[![Email](https://img.shields.io/badge/Email-mullassery@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mullassery@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-georgi--mullassery-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/georgi-mullassery/)
[![GitHub](https://img.shields.io/badge/GitHub-Mullassery-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Mullassery)
[![Product Hunt](https://img.shields.io/badge/Product%20Hunt-georgi__mullassery-DA552F?style=flat-square&logo=producthunt&logoColor=white)](https://www.producthunt.com/@georgi_mullassery/forums)

I build open-source tools for the parts of the customer-data stack that break quietly: tags that stop firing, consent that does not actually block, CRM data that drifts, and scripts that tax every page.

[Start here](#start-here) · [Open source](#open-source-by-category) · [Technologies](#technologies-i-work-with) · [Contact](#contact)

## Start here

| Project | What it does |
|---|---|
| **[PyTagManager](https://github.com/Mullassery/PyTagManager)** | Debug why GTM tags do not fire. Inspects containers, correlates runtime DOM → dataLayer → GTM → network in a real browser, audits consent and script performance, and generates reviewable fixes. [PyPI](https://pypi.org/project/pytagmanager/) |
| **[QuillSift](https://github.com/Mullassery/QuillSift)** | Rust-native, self-hosted scraping engine: SSRF-guarded fetching, deterministic HTML → Markdown/text/JSON, and schema-validated LLM extraction (OpenAI-compatible + Ollama). [PyPI](https://pypi.org/project/quillsift/) |
| **[PyTagShield](https://github.com/Mullassery/PyTagShield)** | Consent-aware, privacy-minimizing event pipeline with a Rust core and Python API. Validate, pseudonymize, minimize, and route events to GA4, Meta CAPI, PostHog, sGTM, or webhooks. [PyPI](https://pypi.org/project/pytagshield/) |
| **[Squid-CRM](https://github.com/Mullassery/Squid-CRM)** | Self-hostable CRM backend, API-compatible with Twenty. Rust + Axum + PostgreSQL + GraphQL/REST, multi-tenant, RBAC, custom objects, webhooks. Alpha. |

Also worth a look: **[OmniPilot](https://github.com/Mullassery/OmniPilot)** — verification-first mobile automation with evidence-backed results and an MCP server (Rust engine and iOS verified; the Android ADB/UIAutomator adapter is in progress) · **[TinyBridge](https://github.com/Mullassery/TinyBridge)** — a macOS-native Linux VM runtime that boots a real Ubuntu guest on Apple's Virtualization.framework · **[PyStreamXL](https://github.com/Mullassery/PyStreamXL)** — constant-memory Excel streaming with a Rust core.

## What I'm focused on

- **Measurement you can verify.** Tags, dataLayer contracts, consent, and the gap between "the tag fired" and "the event arrived correctly."
- **Customer data that stays usable.** Identity, segmentation, reverse ETL, and the pipeline reliability that CDPs depend on.
- **Local-first tooling.** Diagnostics that run on your machine, with honest confidence labels instead of fabricated certainty.

## About me

Solutions Architect with more than a decade of experience across IBM, Wipro, IPG Mediabrands, and others, designing and delivering enterprise-scale customer data, marketing technology, analytics, and AI-enabled solutions. Expertise in Customer Data Platforms (Adobe RT-CDP, Braze, mParticle, Segment CDP), event-driven architectures, cloud data platforms, customer journey orchestration, identity resolution, real-time activation, and data engineering on Google Cloud and Azure.

Outside of MarTech, I build systems-level software in Rust for fun, including a from-scratch AI-native OS kernel (the SHER OS family).

- **Background:** MBA, Jansons School of Business · B.Com, Mar Ivanios College
- **Exploring:** agentic AI for MarTech workflows, RAG architectures, and MCP-based agent tooling

## Data Pipeline Reliability Engineering

**An open-source ecosystem that detects, analyzes, validates and prevents failures across modern data platforms.**

A broken pipeline rarely fails in one place. A risky DAG, an untested dbt model, a late partition, a vulnerable library and a slow job can all end in the same wrong dashboard. These sixteen tools cover that whole path, from the pull request to the rows that reach a CRM. Each owns one job and works on its own. Together they produce one report and one pass/fail gate that can stop a release.

| Capability | The question it answers | Tools |
|---|---|---|
| **Pipeline analysis** | Will this DAG, dbt project or streaming job behave once deployed? | PyAirflowTester · PyDBTGuard · PyBeamGuard |
| **Data quality** | Is the data itself correct, fresh and complete, and can we test without production data? | StatGuardian · PySynthData |
| **Security & dependencies** | Are the libraries, APIs and hosts the pipeline relies on safe? | PyAPICheck · PyDeepMesh · PyDependencyCheck · PyNetworkIntel |
| **Reliability & impact** | Is it getting slower, and what breaks if this fails? | PyBlastRadius · PyPerfGuard |
| **Execution & observability** | What ran, what changed, and can we ship it? | PyTaskWireCheck · CodeAtlas |
| *Supporting: data movement & processing* | How does data get in, get enriched and get delivered? | PyReverseETL · PyStreamXL · PyWeatherEnriched |

### How they work together

```mermaid
flowchart LR
  PA["Pipeline analysis"] --> IN[("Shared inbox<br/>PAIF 1.0 findings")]
  DQ["Data quality"] --> IN
  SD["Security &<br/>dependencies"] --> IN
  PERF["PyPerfGuard,<br/>CodeAtlas"] --> IN
  MV["Data movement<br/>& processing"] --> IN
  IN <-- "adds how far each<br/>failure reaches" --> BR["PyBlastRadius"]
  IN --> TW["PyTaskWireCheck<br/>assure collect"]
  TW --> R["One report<br/>JSON · SARIF · HTML"]
  TW --> G{"One gate<br/>pass / fail"}
```

- **One findings format.** Every tool writes [PAIF 1.0](https://github.com/Mullassery/PyTaskWireCheck/blob/main/schemas/paif-1.0.schema.json) (Pipeline Assurance Interchange Format). No tool imports another, and they can run in any order.
- **One gate.** PyTaskWireCheck merges the findings and fails the build at the severity you choose. A report that is unreadable, or missing when you said to expect it, becomes a finding too.
- **Fix-first order.** Findings are ranked by severity, then by how far a failure would spread, as measured by PyBlastRadius.
- **One owner per question.** The [ownership map](https://github.com/Mullassery/PyTaskWireCheck/blob/main/docs/family/ownership.md) says which tool answers what, and covers eight pipeline phases from code to operations.

### Try it on a dbt project

The shared format and gate arrived in the 14 December 2026 versions. Most PyPI releases are still older, so install from GitHub for now (PyDBTGuard needs a Rust toolchain to build):

```bash
pip install "git+https://github.com/Mullassery/PyTaskWireCheck" \
            "git+https://github.com/Mullassery/PyDBTGuard" \
            "git+https://github.com/Mullassery/PyDeepMesh"

export PAIF_OUTPUT_DIR=.paif                             # the shared inbox
pydbtguard check . --format paif --output dbt.json       # reads target/manifest.json
pydeepmesh audit . --format paif --output deps.json      # reads your lockfiles and manifests
pytaskwirecheck assure collect --inbox .paif --format html --out-dir report
```

The last command writes `report/report.html` and exits 1 if any finding is high severity or worse. `pytaskwirecheck family` shows which tools are installed and which phases nothing covers yet.

### The tools

| Capability | Project | What it does |
|---|---|---|
| **Pipeline analysis** | [PyAirflowTester](https://github.com/Mullassery/PyAirflowTester#who-its-for--use-cases) | Static checks for Airflow DAGs and `airflow.cfg`: structure, retries, idempotency, SLA settings, and whether tasks that run dbt point at models that exist. |
| | [PyDBTGuard](https://github.com/Mullassery/PyDBTGuard#who-its-for--use-cases) | Finds dbt risk before deployment from local artifacts, with no warehouse connection: test coverage, failure prediction, contracts, undeclared PII and cost forecasts. |
| | [PyBeamGuard](https://github.com/Mullassery/PyBeamGuard#who-its-for--use-cases) | Static analysis for Beam, Flink and Spark jobs: hot keys, shuffle, state, windowing, checkpoints and cost. |
| **Data quality** | [StatGuardian](https://github.com/Mullassery/StatGuardian#who-its-for--use-cases) | Data contracts checked against real data: types, nulls, drift, anomalies, freshness, late events and slowly changing history. Rust core. |
| | [PySynthData](https://github.com/Mullassery/PySynthData#who-its-for--use-cases) | Synthetic relational test data from a schema, with valid foreign keys, constraints and a quality score. |
| **Security & dependencies** | [PyAPICheck](https://github.com/Mullassery/PyAPICheck#who-its-for--use-cases) | Security of the APIs a pipeline exposes or calls: OpenAPI linting, active tests, spec drift, and what an agent or token can reach. |
| | [PyDeepMesh](https://github.com/Mullassery/PyDeepMesh) | Vulnerability matching and SBOMs across Python, Rust, Node and containers, without running your code. |
| | [PyDependencyCheck](https://github.com/Mullassery/PyDependencyCheck#who-its-for--use-cases) | Why each Python dependency exists, who added it, and whether it is used, licensed and healthy. |
| | [PyNetworkIntel](https://github.com/Mullassery/PyNetworkIntel#who-its-for--use-cases) | Hosts and services on your network, their known CVEs, and what changed since the last scan. |
| **Reliability & impact** | [PyBlastRadius](https://github.com/Mullassery/PyBlastRadius) | Cross-system dependency graph from Terraform, Kubernetes, Airflow DAG files and traces. Simulates failure cascades and scores criticality. |
| | [PyPerfGuard](https://github.com/Mullassery/PyPerfGuard) | Measures runtime and resource use, and fails CI when a change is slower than its baseline or Git revision. |
| **Execution & observability** | [PyTaskWireCheck](https://github.com/Mullassery/PyTaskWireCheck) | Runs tasks locally with caching, retries and history, and provides the family's merged report and gate. No server. |
| | [CodeAtlas](https://github.com/Mullassery/CodeAtlas) | Maps a codebase's components and call graph, and shows what a pull request changes in the architecture. |
| *Supporting* | [PyReverseETL](https://github.com/Mullassery/PyReverseETL#who-its-for) | Syncs warehouse tables to CRMs, marketing tools and webhooks, re-checks consent per row, and reports rows sent, refused or held back. |
| | [PyStreamXL](https://github.com/Mullassery/PyStreamXL#who-its-for--use-cases) | Streams large Excel files row by row, and checks their columns and types before they are loaded. |
| | [PyWeatherEnriched](https://github.com/Mullassery/PyWeatherEnriched#who-its-for) | Adds observed historical weather and climate features to your data, and reports the rows it could not fill. |

## Open source, by category

Every project links straight to its **Use Cases** section where one exists — the fastest way to see whether it solves a problem you actually have. Status is stated plainly: if something is early-stage or has known gaps, the README says so.

> **Not sure which project you need?** Several tools share deliberately similar names — the `Py*Guard`, `Py*Check`, `Py*Hound`, and `Py*Mesh` families. Each of those repos opens with a short **"Which project do I need?"** table that maps common problems to the right tool.

### MarTech & Customer Data

Each repo does one job, works on its own, and hands off to the next over a public,
versioned contract. Nothing is shared in-process: if you only need segmentation, install
ClusterAudienceKit and stop there.

| Repo | Owns | Does not own |
|---|---|---|
| [PyTagManager](https://github.com/Mullassery/PyTagManager#use-cases) | Web tagging audit: the web GTM container and what the browser fires, in what order, with which values and by which path; consent audit; one report across the family (`site-audit`); a canonical `event.v1` with a UUID `event_id` | Replacing GTM; consent decisions, event delivery |
| [PyTagShield](https://github.com/Mullassery/PyTagShield) | Server-side tagging audit: the server-side GTM container, checked together with PyTagManager so the browser and server do not count the same event twice; where a deployment routes events through it, consent enforcement per event, pseudonymization and minimization, and routing to GA4, Meta CAPI, PostHog, sGTM, webhooks and PyCustomerHub | Replacing server-side GTM; Profiles, identity |
| [PyCustomerHub](https://github.com/Mullassery/PyCustomerHub#who-its-for--use-cases) | CDP: identity resolution, profiles, real-time audiences, consent-gated activation; Web/iOS/Android/JS/Python SDKs ([PyPI](https://pypi.org/project/pycustomerhub/)) | Device testing, CRM records, journeys (PyOutreach runs them) |
| [PyOutreach](https://github.com/Mullassery/PyOutreach) | Journey orchestration on Postgres alone: triggers, waits, branches, webhook steps, Email Studio, and email/push/SMS/WhatsApp sends with consent checked just before each one; one Rust binary plus a typed Python client ([PyPI](https://pypi.org/project/pyoutreach/)). Alpha | Profiles and consent decisions when PyCustomerHub is connected (it reads them, never copies) |
| [ClusterAudienceKit](https://github.com/Mullassery/ClusterAudienceKit#who-its-for) | Segmentation: RFM, clustering, churn/CLV, and warehouse SQL that matches its own classifier row for row | Delivering segments anywhere |
| [StatGuardian](https://github.com/Mullassery/StatGuardian#who-its-for--use-cases) | Data contracts: `.sg` rules and an HTTP `/validate` gate | Moving data |
| [PyReverseETL](https://github.com/Mullassery/PyReverseETL#who-its-for) | Activation: warehouse tables to Squid-CRM, Salesforce, HubSpot, Marketo, webhooks, with idempotency keys, dead letters and lineage | Building audiences |
| [Squid-CRM](https://github.com/Mullassery/Squid-CRM) | System of record: people, companies, custom objects, signed webhooks ([PyPI](https://pypi.org/project/squid-crm/)) | Consent decisions |
| [Voxora-Studio](https://github.com/Mullassery/Voxora-Studio) | Consented outbound voice campaigns: suppression, calling windows, retries, audit trail ([PyPI](https://pypi.org/project/voxora-orchestrator/)) | Consent decisions, CRM records (it writes call outcomes back as notes) |
| [OmniPilot](https://github.com/Mullassery/OmniPilot) | Mobile/web journey execution and on-screen verification; Python and JS/TS (`@omnipilot/client`) task clients | Reading analytics or CDP data |
| [PyConsent](https://github.com/Mullassery/PyConsent) | The shared `consent.v1` record and `evaluate()` (ALLOW / RESTRICT / DENY / UNKNOWN / REQUIRE_REVALIDATION), with conformance vectors that the Rust ports in PyTagShield, PyCustomerHub and PyReverseETL also pass ([PyPI](https://pypi.org/project/pyconsent/)) | Collecting consent; your CMP does that |
| [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore) | Processing declarations, i.e. records of processing activities (RoPA): legal basis, classification, retention decisions, DPIA screening, transfer and processor registers ([PyPI](https://pypi.org/project/pyprivacycore/)) | Deciding lawfulness |
| [PyDSR](https://github.com/Mullassery/PyDSR) | Data-subject requests: the `dsr.v1` contract with deadlines, signed per-system tasks, hash-chained evidence, the erasure registry ([PyPI](https://pypi.org/project/pydsr/)) | Each system's own data; systems act on it themselves |
| [MudFish](https://github.com/Mullassery/MudFish#who-its-for--use-cases) | Crawling and fetching for the stack, and the snapshot store that keeps every crawl so repeat crawls revalidate unchanged pages and report what changed per URL ([PyPI](https://pypi.org/project/mudfish/)) | Tag audits; extraction |
| [QuillSift](https://github.com/Mullassery/QuillSift) | Turning pages into data: deterministic HTML → Markdown/text/JSON and schema-validated LLM extraction, with stored results re-used for unchanged pages and field-level diffs over time ([PyPI](https://pypi.org/project/quillsift/)) | Crawling (MudFish); tag audits |

#### How they work as a team

```mermaid
flowchart LR
  PTM[PyTagManager] -- "POST /api/v1/event<br/>event_id + x-correlation-id" --> PTS[PyTagShield]
  PTS -- "pycustomerhub destination<br/>/v1/track, messageId = event_id" --> PCH[PyCustomerHub]
  SQ[Squid-CRM] -- "signed webhooks<br/>/v1/squid" --> PCH
  PCH -- "audience staging table<br/>+ execute-activation" --> PRX[PyReverseETL]
  CAK[ClusterAudienceKit] -- "export_segment_sql view" --> WH[(Warehouse)]
  MF[MudFish] -- "snapshot store" --> QS[QuillSift]
  QS -- "extracted fields" --> WH
  MF -. "crawls audits<br/>(snapshot store)" .-> PTM
  QS -. "page values<br/>(optional data check)" .-> PTM
  WH --> PRX
  SG[StatGuardian] -. "/validate gate (strict)" .-> PRX
  PRX -- "people / companies<br/>Idempotency-Key" --> SQ
  SQ -- "contacts" --> VX[Voxora-Studio]
  OP[OmniPilot] -. "drives the app; checks<br/>the profile in PCH" .-> PCH
  PCH -- "profiles, audiences,<br/>consent decisions" --> PO[PyOutreach]
  PRX -- "audience syncs /<br/>journey address" --> PO
  PTS -- "webhook destination<br/>/v1/sources/pytagshield" --> PO
  SQ -. "signed webhooks<br/>(only without PCH)" .-> PO
  OP -. "checks pushes arrive<br/>and taps are reported" .-> PO
```

| Hand-off | Contract | What makes it safe to retry |
|---|---|---|
| PyTagManager → PyTagShield | `POST /api/v1/event`; the response `status` is `accepted`, `partially_accepted`, `backpressure`, `rejected` or `unrouted` | The UUID `event_id` is kept by PyTagShield as its own id |
| PyTagShield → PyCustomerHub | `type: pycustomerhub` destination, a Segment-shaped `track` with the PCH write key | `messageId` = `event_id`; PCH uses it as the event id |
| Squid-CRM → PyCustomerHub | Squid-CRM envelope v1 webhooks to `/v1/squid`, HMAC `x-squid-signature` | Squid's durable delivery log and replay |
| ClusterAudienceKit → warehouse | `export_segment_sql("Champions", "postgresql", "rfm_scores")` | Pure SQL, same rule as `calculate_rfm` |
| PyCustomerHub → PyReverseETL | `POST /audiences/{id}/activate-via-reverse-etl` stages consented profiles, then runs `pyreverseetl execute-activation` | Consent is checked per profile before staging |
| StatGuardian → PyReverseETL | `execute-activation --statguardian-url`; any `error` or `blocking` violation stops the sync | Fails closed on network errors |
| PyReverseETL → Squid-CRM | `/rest/people`, `/rest/companies` creates | A stable `Idempotency-Key` per source record |
| Squid-CRM → Voxora | Contact sync through Voxora's Squid-CRM adapter | Consent and suppression stay in Voxora |
| OmniPilot → PyCustomerHub | [`verify-journey-reached-cdp.ts`](https://github.com/Mullassery/OmniPilot/tree/main/packages/omnipilot-client-js/examples) runs a journey on a device, then reads the test user's profile events | Client-generated UUID task ids |
| PyCustomerHub → PyOutreach | Signed webhooks to `/v1/webhooks/pycustomerhub` (`x-pch-signature`, HMAC over delivery id, timestamp and body): `event.resolved`, `audience.entered` / `exited`, `profile.merged`, `profile.erased` | An event's id is kept even after its data is archived, so a repeat delivery is recognised and ignored |
| PyOutreach → PyCustomerHub | `GET /profiles/{id}` when a step needs the profile (never stored); `POST /consent/decisions` before every message | If PCH does not answer, the message is held and retried, never sent on a guess |
| PyReverseETL → PyOutreach | Webhook activation reading PCH's `pyoutreach_audience_changes` view, to `/v1/sources/pyreverseetl/audience-changes` (`?seed=true` for the first load) | Rows carry only membership (`entered` / `exited` + `created_at`; other columns are dropped), and PyOutreach checks each against the last change it recorded for that profile and audience: a repeat is ignored, an older row is stale and dropped, and only a newer row that flips membership starts or exits a journey. The idempotency store just saves resending |
| MudFish → PyTagManager, QuillSift | MudFish snapshot store v1 (`docs/SNAPSHOT_FORMAT.md`): PyTagManager writes its audits with `--snapshot-store`; `mudfish diff` and QuillSift's `extract_changed` / `diff_extractions` read any conforming store | Runs and snapshots are never overwritten; extraction results are keyed by the exact model request, so a re-run reuses them instead of calling the model again |
| PyTagShield → PyOutreach | Webhook destination to `/v1/sources/pytagshield?identity=visitor` (analytics only) or `identity=customer` (events also reach journeys) | The UUID `event_id`; a repeat of the same id does nothing |
| Squid-CRM → PyOutreach | Without PCH only: Squid-CRM envelope v1 webhooks to `/v1/webhooks/squid-crm`, HMAC `x-squid-crm-signature` | Each change is dated: an older one never overwrites a newer one, and a repeat does nothing |

The same correlation id travels PyTagManager → PyTagShield → PyCustomerHub
(`x-correlation-id` and `context.correlation_id`), so one interaction can be traced across
the hops.

**Who decides consent.** Your CMP does. It sends `consent.v1` records, and each system that acts on data re-checks the purpose and the vendor at the moment it acts. Unknown consent is never permission. A withdrawal or an older revision cannot be overridden by a stale copy.

| Where | When it checks | How |
|---|---|---|
| PyTagShield | Each event, and again before each delivery attempt | Consent sent with the event can only narrow the stored record, never widen it. |
| PyCustomerHub | Each activation | The most restrictive record among a profile's merged CMP subjects wins. |
| PyOutreach | Just before each send, under the customer's lock | Restrictions, consent records, topic choices, contact limits and quiet hours; a withdrawal stops a message already being prepared. |
| PyReverseETL | Each record, immediately before export and on every replay | A suppressed record goes to the dead-letter queue with its reason. |
| Voxora | Before each dial | Telephony rules such as DND and calling windows stay separate. |
| PyTagManager | Audit only | Reports tags that fired against the record. |
| OmniPilot | Test only | Consent-journey scenarios (accept all, reject all, analytics only, withdraw advertising) tap through the banner on a device, then check PyTagShield's delivery log: a denied purpose must reach none of its destinations. |

Squid-CRM stores records, never consent decisions. ClusterAudienceKit segments; PyCustomerHub audiences are what get activated. ClusterAudienceKit marks each segment `analytical` or `activation`: only activation segments carry a purpose, filter members through `consent.v1`, and go into Squid-CRM write plans.

#### Data-subject requests and erasure

```mermaid
flowchart LR
  DSR[PyDSR] -- "dsr-task.v1, signed" --> PCH[PyCustomerHub]
  DSR -- "dsr-task.v1, signed" --> SQ[Squid-CRM]
  DSR -- "dsr-task.v1, signed" --> VOX[Voxora]
  DSR -- "tombstones" --> REG[(erasure registry)]
  REG -. "--erasure-policy" .-> PRX[PyReverseETL]
  REG -. "checked at collection" .-> PTS[PyTagShield]
  PPC[PyPrivacyCore declarations] -. "which systems" .-> DSR
  SG[StatGuardian] -. "privacy dsr-coverage" .-> PPC
```

PyDSR records the request and tracks the one-month deadline, then sends each system a signed task.

- **Systems act on their own data:**
  - PyCustomerHub, Squid-CRM and Voxora each export, correct, erase or restrict their own data and answer with an outcome.
  - Voxora answers `pending` while call recordings still sit with the telephony provider, and lists them for deletion there.
  - An Art. 17(3) exception must name its ground.
- **Erased people stay erased:**
  - PyDSR writes keyed tombstones before it sends any task.
  - PyReverseETL drops tombstoned people before export, never dead-letters them, and purges old dead-letter rows.
  - PyCustomerHub's worker drops events that carry erased identities.
  - Squid-CRM and Voxora refuse to re-create an erased email or phone.
  - PyTagShield suppresses events whose identifiers match the registry, at collection and again before delivery.

  So a warehouse refresh, a replay or an old dead-letter queue cannot bring the person back.
- **Evidence:** PyDSR's evidence log is hash-chained and holds no identifiers.
- **Declarations:** PyTagShield, PyCustomerHub, Squid-CRM, Voxora, PyReverseETL and ClusterAudienceKit each ship `privacy/processing.yaml`, validated by PyPrivacyCore in CI. `TODO` values (controller, contacts) are for each deployment to fill in; `pyprivacycore validate --deployment` fails until they are. StatGuardian checks that every declared system is reachable by PyDSR and that a dataset's columns match its declared data categories.
- **Restrictions and objections:** PyDSR 0.3 records Art. 18 restrictions and Art. 21 objections in its registry.
  - PyReverseETL (`--restriction-policy`) and ClusterAudienceKit (`consented_members(restrictions=...)`) leave those people out of activation.
  - Squid-CRM excludes them from audience exports.
  - PyCustomerHub blocks them at its consent gate, and Voxora stops dialling them.
- **Retention:** each storing repository ships `privacy/retention-targets*.yaml`.
  - `pyprivacycore retention-plan` turns the deployment's retention policy into cutoffs.
  - The repository applies them: `python -m voxora.retention`, `pyreverseetl retention`, `squid-crm-server retention`, `api retention` in PyCustomerHub.
  - Each run logs counts only. The periods are the deployment's decision.
- **Operations:** Voxora, PyReverseETL, PyCustomerHub and Squid-CRM share one set of commands:
  - `backup` / `restore`: AES-256-GCM, one format across the four. A restore re-applies erasures made after the backup was taken.
  - `config-export` / `config-import`: YAML with credentials redacted.
  - `privacy-check`: counts only.
  - `schedule`: runs these, the retention plan and other tools on a YAML schedule.
- **Breaches:** `pyprivacycore breach` keeps a stack-wide register:
  - the 72-hour Art. 33 reference point and the controller's decision;
  - notification drafts for a person to review and send;
  - a deadline check that a scheduler can run and alert on.
- **Call recordings:** Voxora queues provider recordings after an erasure or retention run and deletes them at Twilio. Recordings Voxora cannot reach are closed by hand.
- **Stack report:** `pyprivacycore report <privacy dirs...>` combines every declaration into one document:
  - the record of processing (RoPA), DPIA screening, processors and transfers;
  - the retention schedule and data flows;
  - a list of what each deployment still has to fill in.

  It restates the declarations. It does not establish that any processing is lawful.
- **Provenance:** MudFish pages and QuillSift output record source URL, fetch time, content SHA-256 and extractor version (plus model and schema hash for LLM output, and the stored extraction's id and whether it was reused).

**Run the team locally.** Start each service from its own README (PyCustomerHub needs
Postgres and Redpanda), then point the senders at the receivers: PyTagManager's
PyTagShield URL, a `pycustomerhub` destination in PyTagShield's YAML, a Squid-CRM webhook to
PCH's `/v1/squid`, and PyReverseETL's `--statguardian-url`. Each README's integration
section shows the exact config.

**Known gaps in the hand-offs**

- ClusterAudienceKit and PyTagManager publish Squid-CRM custom-object write plans, but no repo
  executes them yet. Squid's `/rest/{object}/upsert` now matches records on `isUnique`
  fields, so a plan keyed on such a field can be re-sent without duplicates.
- PyReverseETL updates existing Squid-CRM people and companies only with `update_existing`
  (3.6.2+, Squid-CRM `main`); the default stays create-only, where a changed record fails
  with a `409`.
- Voxora checks `consent.v1` records posted to its own API. Contacts synced from Squid-CRM
  carry no consent, because Squid-CRM has no consent API, so they stay `unknown` until the CMP
  posts a record. Call outcomes are written back to Squid-CRM as notes on the person.
- ClusterAudienceKit stores no personal data, so it has no DSR endpoint: segment
  outputs must be erased wherever a deployment keeps them.
- Erasure does not reach Kafka topic retention, object storage, or existing backups. Restores
  re-apply erasures and pruning ages backups out.

#### Web data in the MarTech stack: MudFish and QuillSift

MudFish and QuillSift are the stack's web-data layer: MudFish crawls, QuillSift turns pages into data, and PyTagManager audits tags on top of both. Each also works on its own, outside tag work.

| Repo | What it does |
|---|---|
| [QuillSift](https://github.com/Mullassery/QuillSift) | Rust-native, self-hosted scraping: SSRF-guarded fetching, MudFish-backed crawling, deterministic HTML → Markdown/text/JSON, schema-validated LLM extraction, Python bindings, and a CLI. |
| [MudFish](https://github.com/Mullassery/MudFish#who-its-for--use-cases) | Rust-native async crawler: bounded budgets, post-resolution SSRF protection, robots.txt and per-host politeness, resumable crawls, and opt-in headless-Chrome rendering; Python bindings via PyO3. [PyPI](https://pypi.org/project/mudfish/). |

#### Crawling the same pages again: change tracking (in review, not yet released)

Most MarTech web work re-crawls the same URLs: nightly tag monitoring, release checks, migrations, price and catalog tracking. These additions make repeat crawls cheap and say what actually changed. Each project still works on its own; together they share one on-disk format.

| Project | Adds |
|---|---|
| **MudFish** | A snapshot store: every crawl is kept as a run, nothing is overwritten. Unchanged pages are revalidated (`304`) instead of downloaded. `mudfish diff` names each page's change: new, removed (404/410), no longer linked, blocked, unavailable, recovered, content / metadata / links changed, redirected, or not reached in a capped crawl. Erasure requests purge a page's stored content. |
| **QuillSift** | `extract_changed` reads a snapshot store and calls the model only for pages whose input changed. `diff_extractions` compares results field by field and says why each changed: the page, the content scope, the schema, the model, settings or prompt. Erasures made in MudFish carry over to the extraction store. |
| **PyTagManager** | Opt-in `--snapshot-store` records audits in MudFish's format. `diff --snapshot-store` tells a missing tag apart from a page that is now 404, blocked or redirected. An optional QuillSift check compares the values a page shows with what its dataLayer sends. Renders are never reused, because tags come from scripts that change independently of the page. |
| **PyTagShield** | Audits server-side GTM: reads the server container's tags, and checks them against PyTagManager's browser tags with the same rules (`overlap.double_count` when the browser sends a GA4 id directly and a server tag sends it again). With `pytagshield[web]`, MudFish shows which pages bypass the server container and QuillSift checks the privacy policy names every vendor a server tag sends to. |

**One audit, one report.** `pytagmanager site-audit` runs the chain (MudFish → QuillSift → PyTagManager → PyTagShield, plus Lighthouse CI) and writes one ranked report; on a rerun it marks findings new, still open or resolved, and compares Lighthouse medians with the last audit. PyTagManager and PyTagShield are audit tools: neither replaces GTM. Their job is to put clear tagging issues in front of the people who fix them: missing tags, too many tags, conflicting tags, and tags present but not configured, from the homepage through the order pages to the thank-you page, at desktop and mobile sizes. [OmniPilot](https://github.com/Mullassery/OmniPilot) is the optional way to run the same journeys in the Android and iOS apps.

Typical uses: nightly tag-health audits that download only changed pages; before/after diffs around a release or GTM publish; redirect and removal tracking during a migration; daily price, SKU and currency accuracy checks that re-run the model only for changed pages; and "when did this page change?" timelines.

### Data Pipeline Reliability

Sixteen tools with a section of their own: see [Data Pipeline Reliability Engineering](#data-pipeline-reliability-engineering) above.

### LLM & AI Tooling

| Repo | What it does |
|---|---|
| [PyTokenCalc](https://github.com/Mullassery/PyTokenCalc#who-its-for--use-cases) | Token counting and cost estimation across OpenAI, Anthropic, Google, Cohere, Azure, HuggingFace, Ollama, and custom endpoints — with streaming/incremental counts, pricing overrides and drift warnings, and an optional MCP server. |
| [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager#who-its-for) | Multi-provider inference orchestrator (Anthropic, OpenAI, Gemini, OpenRouter, Ollama, vLLM) with complexity/privacy/cost routing, hard budget caps, retries/backoff, semantic caching, concurrent and async calls, hardware profiling, and MCP tools. |
| [PyStreamMCP](https://github.com/Mullassery/PyStreamMCP#who-its-for--use-cases) | Query planning, source discovery, and context optimization for AI agents — Python SDK, REST API, MCP tool server, multi-endpoint orchestration, framework adapters, and an HMAC-signed webhook event endpoint. |
| [PyContextFold](https://github.com/Mullassery/PyContextFold) | Local-first, structure-aware context optimization for LLMs (Rust core + Python/CLI): folds source code, docs, logs, and structured text into compact representations, with token budgets, repository packing, deterministic profiles, and loss always labeled. |
| [PyVectorHound](https://github.com/Mullassery/PyVectorHound#who-its-for) | Diagnostic layer for RAG pipelines: embedding-space and retrieval metrics, BM25/reranker diagnostics, LLM-judge faithfulness checks, root-cause recommendations, drift tracking, batch evaluation, HTML/JSON reports, and opt-in int8 quantization. |
| [PyAgentHound](https://github.com/Mullassery/PyAgentHound#who-its-for--use-cases) | Local-first AI-agent debugger: OpenTelemetry-compatible traces in SQLite, a causal execution graph, deterministic failure rules, ranked root causes, baseline diffs, safe replay, trace-based regression tests, a web UI, and optional Ollama explanations. |
| [PyStreamPDF](https://github.com/Mullassery/PyStreamPDF#who-its-for--use-cases) | PDFium-backed PDF parsing with token-budget-aware semantic chunking, dual-tier signed caching, encrypted-PDF permission handling, OCR/validation pipelines, exact or heuristic token counts, and an optional local MCP connector. |
| [PyStreamAI](https://github.com/Mullassery/PyStreamAI#who-its-for--use-cases) | ML deployment toolkit: canary/A-B routing, cost tracking and budgets, request scheduling, hot model reload, HTTP serving, ONNX Runtime inference, model-registry integrations, and real train/serve abstractions. |
| [PyInterviewBot](https://github.com/Mullassery/PyInterviewBot#who-its-for) | Voice-first AI interview platform (v0.1.3): Rust WebSocket gateway, Python ASR/LLM/TTS engine, and candidate/recruiter client. Runs entirely on local faster-whisper, Ollama, and Piper models; adaptive evidence graph, resume/JD rubrics. Enterprise IAM/RBAC (OIDC, SAML 2.0, SCIM) is designed but not implemented. AI service on PyPI as [`pyinterviewbot-ai` 0.1.3](https://pypi.org/project/pyinterviewbot-ai/) (Python 3.11+). |
| [OpenAnchor](https://github.com/Mullassery/OpenAnchor#who-its-for--use-cases) | In-process LLM token intelligence: 6D usage attribution, LangChain middleware, SQLite/in-memory stores, semantic caching, cost governance, and real OpenTelemetry span export. Privacy-safe defaults. |

### Systems & Runtimes

| Repo | What it does |
|---|---|
| [TinyBridge](https://github.com/Mullassery/TinyBridge#who-its-for--use-cases) | macOS-native Linux VM runtime on Apple's Virtualization.framework: real Ubuntu guest boot, VirtioFS directory sharing, snapshots, port forwarding, cloud-init seeding, and a daemon/CLI. The macOS backend is real and working; Windows/Linux backends are unimplemented scaffolding. Installed via [Homebrew tap](https://github.com/Mullassery/homebrew-tinybridge), not PyPI. |
| [TinyBridge-UI](https://github.com/Mullassery/TinyBridge-UI) | Native macOS SwiftUI client for TinyBridge: menu-bar control center, VM management windows, live/observed resource metrics, port-forwarding and config validation, and diagnostics with secret redaction. |
| [PrismNote](https://github.com/Mullassery/PrismNote#who-its-for--use-cases) | Jupyter-compatible data-science notebook: Rust/Axum backend, React frontend, 15+ code languages, SQL against local engines and 9+ databases (including 8 cloud warehouses), Docker-sandboxed execution, integrated Claude/OpenAI/Ollama assistance, and semantic notebook diff/merge. Installed via PyPI or [Homebrew tap](https://github.com/Mullassery/homebrew-prismnote). |

### SHER OS — an AI-native operating system, built from scratch (Rust)

A multi-repo, in-development OS project outside the MarTech day job. Most subsystems are currently a deliberate **simulation layer** — real Rust code with real tests, but in-memory/userspace behavior rather than real hardware I/O or a bootable kernel. Each repo's README states plainly what is real vs. simulated.

| Repo | What it does |
|---|---|
| [SHER-KERNEL](https://github.com/Mullassery/SHER-KERNEL#who-its-for--use-cases) | Userspace kernel prototype — 40 Rust crates covering a capability-based object model, priority scheduling, tiered memory bookkeeping, driver lifecycle/crash recovery, A/B transactional updates, zero-copy IPC, an AI subsystem, and Linux/POSIX name-level compatibility. Not bootable; simulation-backed. |
| [SHER-Graphics](https://github.com/Mullassery/SHER-Graphics#who-its-for--use-cases) | GPU abstraction and rendering — pure-Rust software GPU simulation with a capability-secured runtime, plus a real ash/Vulkan FFI backend verified against MoltenVK; Mesa/OpenGL compatibility is planned. |
| [SHER-Display](https://github.com/Mullassery/SHER-Display#who-its-for--use-cases) | Native display server, compositor, and window manager: damage-tracking compositor, per-output frame scheduling, scene graph, workspaces, focus/cursor routing, capability-based security, explicit session state, and Wayland/XWayland compatibility seams. Not yet a usable desktop. |
| [SHER-INPUT](https://github.com/Mullassery/SHER-INPUT#who-its-for--use-cases) | Canonical, backend-independent input event stream: real Linux/evdev backend, keyboard/pointer/touch/tablet/gamepad event model, global sequencing, capture and synthetic-input contracts, crash detection, and a hardware-free test harness. |
| [SHER-Aurora](https://github.com/Mullassery/SHER-Aurora#who-its-for--use-cases) | GNOME-style Rust design system: tokens, typography, Light/Dark/OLED/HDR themes, spring motion, sound events, 24 icons, automated WCAG contrast auditing, and 5 of 17 planned GTK4 widgets rendering real objects today. |
| [SHER-Process-Explorer](https://github.com/Mullassery/SHER-Process-Explorer#who-its-for--use-cases) | Evidence-based Linux process investigation: hand-rolled `/proc` parsing, strace/perf/bpftrace tracing, process intelligence, deterministic "why" findings, log/crash correlation, SQLite history daemon, `.deb`/`.rpm`/AUR packaging, and an egui desktop UI. |

### Robotics & Simulation

| Repo | What it does |
|---|---|
| [PyRoboStudio](https://github.com/Mullassery/PyRoboStudio) | Browser-based robotics visualization studio for the PyRobo* ecosystem: React 19 + dockview workspace, FastAPI sidecar with Foxglove WS, and read-only adapters for ROS 2 bags, LeRobot, PyRoboVision tracks, simulator worlds, PyNetworkIntel topology, and SyncFleet journals. Mission timeline, tracker debugger, and workspace export; read-only by design. Sidecar on [PyPI](https://pypi.org/project/pyrobostudio-sidecar/). |
| [PyRoboFrames](https://github.com/Mullassery/PyRoboFrames#who-its-for--use-cases) | Rust-backed ML dataloader for robot-learning datasets: native LeRobot v3.0, NumPy/Torch/MLX/JAX outputs, zero-copy frames, Apple Silicon hardware video decode, format conversion (HDF5, RLDS, MCAP, ROS 2 bags), and Hugging Face/S3/GCS loading. |
| [PyRoboReplay](https://github.com/Mullassery/PyRoboReplay#who-its-for--use-cases) | Forensic debugging and causal analysis for recorded robot missions: ROS 2 CDR decoding, mission replay/comparison, reality-gap and failure diagnosis, detection gaps, RGB+thermal fusion, Nav2 root-cause checks, and MCAP/Rerun export. |
| [PyRoboSimulator](https://github.com/Mullassery/PyRoboSimulator#who-its-for--use-cases) | Multi-agent world simulator with real MuJoCo physics, procedural warehouse/parking/urban worlds, RGB/depth/LiDAR/thermal sensors, Gymnasium/PettingZoo adapters, and a FastAPI backend with JWT auth/SSE. Gazebo and Isaac Sim backends are not implemented. |
| [PyRoboVision](https://github.com/Mullassery/PyRoboVision#who-its-for--use-cases) | Robot perception toolkit: Kalman + Hungarian multi-object tracking with occlusion handling, trajectory prediction, depth/3D/LiDAR/BEV occupancy utilities, IMU/GPS fusion, bring-your-own detector, ONNX export, and safety-constraint helpers. Citable via [Zenodo DOI 10.5281/zenodo.23698604](https://doi.org/10.5281/zenodo.23698604). |
| [PyTerrainMap](https://github.com/Mullassery/PyTerrainMap#who-its-for--use-cases) | Append-only multi-robot terrain store: H3 spatial indexing with confidence decay, HTTP/HTTPS API, terrain/mobility analysis, PostgreSQL persistence, ROS 2 sensor bridge, SLAM/3D reconstruction ops, and Gaussian-splat mapping (partially implemented). |
| [SyncFleet](https://github.com/Mullassery/SyncFleet) | Rust, SQLite-backed peer-to-peer state sync for fleets: mutual-TLS 1.3 with pinned certs and enrollment tokens, version-vector incremental replication, background peer sync with backoff, mDNS discovery, and policy-based conflict resolution (`remote_wins`/`local_wins`/`last_write_wins`/`merge_fields`). Full CRDTs and mDNS interface binding remain roadmap. [PyPI](https://pypi.org/project/syncfleet/) (CLI wrapper). |

### Browse everything

## Python packages

Installable from PyPI today:

| Package | Project | What it gives you |
|---|---|---|
| `pycustomerhub` | [PyCustomerHub](https://github.com/Mullassery/PyCustomerHub) | Python client for the self-hosted CDP |
| `pyconsent` | [PyConsent](https://github.com/Mullassery/PyConsent) | `consent.v1` contract and evaluation |
| `pyprivacycore` | [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore) | Processing registry, retention, DPIA screening (Python 3.9+) |
| `pydsr` | [PyDSR](https://github.com/Mullassery/PyDSR) | Data-subject request orchestration and erasure registry (Python 3.9+) |
| `squid-crm` | [Squid-CRM](https://github.com/Mullassery/Squid-CRM) | Python client for the CRM API |
| `mudfish` | [MudFish](https://github.com/Mullassery/MudFish) | Native crawling API and CLI, with page provenance |
| `quillsift` | [QuillSift](https://github.com/Mullassery/QuillSift) | Deterministic and LLM extraction, with provenance (Python 3.9+) |
| `pytagshield` | [PyTagShield](https://github.com/Mullassery/PyTagShield) | Consent-aware event pipeline with an erasure check (Python 3.10+) |
| `statguardian` | [StatGuardian](https://github.com/Mullassery/StatGuardian) | Data contracts; `statguardian[privacy]` adds declaration and DSR-coverage checks |
| `clusteraudiencekit` | [ClusterAudienceKit](https://github.com/Mullassery/ClusterAudienceKit) | Segmentation; analytical vs activation segments with `[consent]` |
| `syncfleet` | [SyncFleet](https://github.com/Mullassery/SyncFleet) | CLI wrapper for the Rust fleet-sync binary |
| `pyweatherenriched` | [PyWeatherEnriched](https://github.com/Mullassery/PyWeatherEnriched) | Weather-enrichment API (Python 3.10+) |
| `pyinterviewbot-ai` | [PyInterviewBot](https://github.com/Mullassery/PyInterviewBot) | ASR/LLM/TTS orchestration service (0.1.3, Python 3.11+) |
| `voxora-orchestrator` | [Voxora-Studio](https://github.com/Mullassery/Voxora-Studio) | FastAPI campaign/call control plane with a PyDSR endpoint (0.4.0, Python 3.9+) |
| `voxora-ai-runtime` | [Voxora-Studio](https://github.com/Mullassery/Voxora-Studio) | Deterministic mock agent runtime (0.2.0, Python 3.9+) |
| `voxora-voice-runtime` | [Voxora-Studio](https://github.com/Mullassery/Voxora-Studio) | Simulation-only Rust voice bridge / turn detection (0.1.0, Python 3.9+) |
| `pyrobostudio-sidecar` | [PyRoboStudio](https://github.com/Mullassery/PyRoboStudio) | Data sidecar for the visualization studio |

Every other published package, including the data pipeline family and `omnipilot`, is listed under [monthly downloads](#monthly-pypi-downloads). Most packages require Python 3.10+; installing with the system Python 3.9 will fail by design.

### Monthly PyPI downloads

**11,440 downloads in the last 30 days across 51 published packages** (snapshot: 20 December 2026).

| Family | Packages | Downloads, last 30 days | Most downloaded |
|---|---:|---:|---|
| MarTech & customer data | 11 | 4,822 | `pyprivacycore` (796), `mudfish` (774), `clusteraudiencekit` (719) |
| Data pipeline reliability | 17 | 3,265 | `pyreverseetl` (964), `statguardian` (597), `pyperfguard` (402) |
| AI & LLM | 13 | 2,083 | `voxora-orchestrator` (755), `pyvectorhound` (179), `pytokencalc` (175) |
| Robotics | 7 | 806 | `pyroboreplay` (219), `pyterrainmap` (133), `pyroboframes` (132) |
| Developer tools | 3 | 464 | `omnipilot` (241), `prismnote` (155), `omnipilot-client` (68) |
| **Total** | **51** | **11,440** | |

These count downloads, not users or active installations: CI runs and automated tools are included, and one person can download a package many times. Source: [PyPI Stats](https://pypistats.org/), which leaves out known mirrors. The totals above are a snapshot; the badges below are live.

#### Package health

Live badges for every package, most downloaded first: is it used, is it current, and does its CI pass? **Maintained** means a PyPI release and a commit on the default branch within the last 90 days, checked on 20 December 2026. It does not mean CI is green; the CI column shows that.

<details>
<summary><strong>MarTech &amp; customer data</strong> (11 packages)</summary>

| Package | Monthly downloads | Version | Python | License | CI | Status |
|---|---|---|---|---|---|---|
| [`pyprivacycore`](https://pypi.org/project/pyprivacycore/) ([repo](https://github.com/Mullassery/PyPrivacyCore)) | [![pyprivacycore monthly downloads](https://img.shields.io/pypi/dm/pyprivacycore?label=)](https://pypistats.org/packages/pyprivacycore) | [![pyprivacycore version](https://img.shields.io/pypi/v/pyprivacycore?label=)](https://pypi.org/project/pyprivacycore/) | ![pyprivacycore Python versions](https://img.shields.io/pypi/pyversions/pyprivacycore?label=) | ![pyprivacycore license](https://img.shields.io/pypi/l/pyprivacycore?label=) | [![pyprivacycore CI](https://github.com/Mullassery/PyPrivacyCore/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyPrivacyCore/actions/workflows/ci.yml) | Maintained |
| [`mudfish`](https://pypi.org/project/mudfish/) ([repo](https://github.com/Mullassery/MudFish)) | [![mudfish monthly downloads](https://img.shields.io/pypi/dm/mudfish?label=)](https://pypistats.org/packages/mudfish) | [![mudfish version](https://img.shields.io/pypi/v/mudfish?label=)](https://pypi.org/project/mudfish/) | ≥ 3.9 | ![mudfish license](https://img.shields.io/pypi/l/mudfish?label=) | [![mudfish CI](https://github.com/Mullassery/MudFish/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/MudFish/actions/workflows/ci.yml) | Maintained |
| [`clusteraudiencekit`](https://pypi.org/project/clusteraudiencekit/) ([repo](https://github.com/Mullassery/ClusterAudienceKit)) | [![clusteraudiencekit monthly downloads](https://img.shields.io/pypi/dm/clusteraudiencekit?label=)](https://pypistats.org/packages/clusteraudiencekit) | [![clusteraudiencekit version](https://img.shields.io/pypi/v/clusteraudiencekit?label=)](https://pypi.org/project/clusteraudiencekit/) | ![clusteraudiencekit Python versions](https://img.shields.io/pypi/pyversions/clusteraudiencekit?label=) | ![clusteraudiencekit license](https://img.shields.io/pypi/l/clusteraudiencekit?label=) | [![clusteraudiencekit CI](https://github.com/Mullassery/ClusterAudienceKit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/ClusterAudienceKit/actions/workflows/ci.yml) | Maintained |
| [`pytagshield`](https://pypi.org/project/pytagshield/) ([repo](https://github.com/Mullassery/PyTagShield)) | [![pytagshield monthly downloads](https://img.shields.io/pypi/dm/pytagshield?label=)](https://pypistats.org/packages/pytagshield) | [![pytagshield version](https://img.shields.io/pypi/v/pytagshield?label=)](https://pypi.org/project/pytagshield/) | ![pytagshield Python versions](https://img.shields.io/pypi/pyversions/pytagshield?label=) | ![pytagshield license](https://img.shields.io/pypi/l/pytagshield?label=) | [![pytagshield CI](https://github.com/Mullassery/PyTagShield/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyTagShield/actions/workflows/ci.yml) | Maintained |
| [`pydsr`](https://pypi.org/project/pydsr/) ([repo](https://github.com/Mullassery/PyDSR)) | [![pydsr monthly downloads](https://img.shields.io/pypi/dm/pydsr?label=)](https://pypistats.org/packages/pydsr) | [![pydsr version](https://img.shields.io/pypi/v/pydsr?label=)](https://pypi.org/project/pydsr/) | ![pydsr Python versions](https://img.shields.io/pypi/pyversions/pydsr?label=) | ![pydsr license](https://img.shields.io/pypi/l/pydsr?label=) | [![pydsr CI](https://github.com/Mullassery/PyDSR/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyDSR/actions/workflows/ci.yml) | Maintained |
| [`pytagmanager`](https://pypi.org/project/pytagmanager/) ([repo](https://github.com/Mullassery/PyTagManager)) | [![pytagmanager monthly downloads](https://img.shields.io/pypi/dm/pytagmanager?label=)](https://pypistats.org/packages/pytagmanager) | [![pytagmanager version](https://img.shields.io/pypi/v/pytagmanager?label=)](https://pypi.org/project/pytagmanager/) | ≥ 3.10 | ![pytagmanager license](https://img.shields.io/pypi/l/pytagmanager?label=) | [![pytagmanager CI](https://github.com/Mullassery/PyTagManager/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyTagManager/actions/workflows/ci.yml) | Maintained |
| [`pyconsent`](https://pypi.org/project/pyconsent/) ([repo](https://github.com/Mullassery/PyConsent)) | [![pyconsent monthly downloads](https://img.shields.io/pypi/dm/pyconsent?label=)](https://pypistats.org/packages/pyconsent) | [![pyconsent version](https://img.shields.io/pypi/v/pyconsent?label=)](https://pypi.org/project/pyconsent/) | ![pyconsent Python versions](https://img.shields.io/pypi/pyversions/pyconsent?label=) | ![pyconsent license](https://img.shields.io/pypi/l/pyconsent?label=) | [![pyconsent CI](https://github.com/Mullassery/PyConsent/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyConsent/actions/workflows/ci.yml) | Maintained |
| [`pyoutreach`](https://pypi.org/project/pyoutreach/) ([repo](https://github.com/Mullassery/PyOutreach)) | [![pyoutreach monthly downloads](https://img.shields.io/pypi/dm/pyoutreach?label=)](https://pypistats.org/packages/pyoutreach) | [![pyoutreach version](https://img.shields.io/pypi/v/pyoutreach?label=)](https://pypi.org/project/pyoutreach/) | ![pyoutreach Python versions](https://img.shields.io/pypi/pyversions/pyoutreach?label=) | ![pyoutreach license](https://img.shields.io/pypi/l/pyoutreach?label=) | [![pyoutreach CI](https://github.com/Mullassery/PyOutreach/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyOutreach/actions/workflows/ci.yml) | Maintained |
| [`quillsift`](https://pypi.org/project/quillsift/) ([repo](https://github.com/Mullassery/QuillSift)) | [![quillsift monthly downloads](https://img.shields.io/pypi/dm/quillsift?label=)](https://pypistats.org/packages/quillsift) | [![quillsift version](https://img.shields.io/pypi/v/quillsift?label=)](https://pypi.org/project/quillsift/) | ![quillsift Python versions](https://img.shields.io/pypi/pyversions/quillsift?label=) | ![quillsift license](https://img.shields.io/pypi/l/quillsift?label=) | [![quillsift CI](https://github.com/Mullassery/QuillSift/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/QuillSift/actions/workflows/ci.yml) | Maintained |
| [`squid-crm`](https://pypi.org/project/squid-crm/) ([repo](https://github.com/Mullassery/Squid-CRM)) | [![squid-crm monthly downloads](https://img.shields.io/pypi/dm/squid-crm?label=)](https://pypistats.org/packages/squid-crm) | [![squid-crm version](https://img.shields.io/pypi/v/squid-crm?label=)](https://pypi.org/project/squid-crm/) | ![squid-crm Python versions](https://img.shields.io/pypi/pyversions/squid-crm?label=) | ![squid-crm license](https://img.shields.io/pypi/l/squid-crm?label=) | [![squid-crm CI](https://github.com/Mullassery/Squid-CRM/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/Squid-CRM/actions/workflows/ci.yml) | Maintained |
| [`pycustomerhub`](https://pypi.org/project/pycustomerhub/) ([repo](https://github.com/Mullassery/PyCustomerHub)) | [![pycustomerhub monthly downloads](https://img.shields.io/pypi/dm/pycustomerhub?label=)](https://pypistats.org/packages/pycustomerhub) | [![pycustomerhub version](https://img.shields.io/pypi/v/pycustomerhub?label=)](https://pypi.org/project/pycustomerhub/) | ![pycustomerhub Python versions](https://img.shields.io/pypi/pyversions/pycustomerhub?label=) | ![pycustomerhub license](https://img.shields.io/pypi/l/pycustomerhub?label=) | [![pycustomerhub CI](https://github.com/Mullassery/PyCustomerHub/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyCustomerHub/actions/workflows/ci.yml) | Maintained |

</details>

<details>
<summary><strong>Data pipeline reliability</strong> (17 packages)</summary>

| Package | Monthly downloads | Version | Python | License | CI | Status |
|---|---|---|---|---|---|---|
| [`pyreverseetl`](https://pypi.org/project/pyreverseetl/) ([repo](https://github.com/Mullassery/PyReverseETL)) | [![pyreverseetl monthly downloads](https://img.shields.io/pypi/dm/pyreverseetl?label=)](https://pypistats.org/packages/pyreverseetl) | [![pyreverseetl version](https://img.shields.io/pypi/v/pyreverseetl?label=)](https://pypi.org/project/pyreverseetl/) | ![pyreverseetl Python versions](https://img.shields.io/pypi/pyversions/pyreverseetl?label=) | ![pyreverseetl license](https://img.shields.io/pypi/l/pyreverseetl?label=) | [![pyreverseetl CI](https://github.com/Mullassery/PyReverseETL/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyReverseETL/actions/workflows/ci.yml) | Maintained |
| [`statguardian`](https://pypi.org/project/statguardian/) ([repo](https://github.com/Mullassery/StatGuardian)) | [![statguardian monthly downloads](https://img.shields.io/pypi/dm/statguardian?label=)](https://pypistats.org/packages/statguardian) | [![statguardian version](https://img.shields.io/pypi/v/statguardian?label=)](https://pypi.org/project/statguardian/) | ![statguardian Python versions](https://img.shields.io/pypi/pyversions/statguardian?label=) | ![statguardian license](https://img.shields.io/pypi/l/statguardian?label=) | [![statguardian CI](https://github.com/Mullassery/StatGuardian/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/StatGuardian/actions/workflows/ci.yml) | Maintained |
| [`pyperfguard`](https://pypi.org/project/pyperfguard/) ([repo](https://github.com/Mullassery/PyPerfGuard)) | [![pyperfguard monthly downloads](https://img.shields.io/pypi/dm/pyperfguard?label=)](https://pypistats.org/packages/pyperfguard) | [![pyperfguard version](https://img.shields.io/pypi/v/pyperfguard?label=)](https://pypi.org/project/pyperfguard/) | ![pyperfguard Python versions](https://img.shields.io/pypi/pyversions/pyperfguard?label=) | ![pyperfguard license](https://img.shields.io/pypi/l/pyperfguard?label=) | [![pyperfguard CI](https://github.com/Mullassery/PyPerfGuard/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyPerfGuard/actions/workflows/ci.yml) | Maintained |
| [`pystreamxl`](https://pypi.org/project/pystreamxl/) ([repo](https://github.com/Mullassery/PyStreamXL)) | [![pystreamxl monthly downloads](https://img.shields.io/pypi/dm/pystreamxl?label=)](https://pypistats.org/packages/pystreamxl) | [![pystreamxl version](https://img.shields.io/pypi/v/pystreamxl?label=)](https://pypi.org/project/pystreamxl/) | ![pystreamxl Python versions](https://img.shields.io/pypi/pyversions/pystreamxl?label=) | ![pystreamxl license](https://img.shields.io/pypi/l/pystreamxl?label=) | [![pystreamxl CI](https://github.com/Mullassery/PyStreamXL/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyStreamXL/actions/workflows/ci.yml) | Maintained |
| [`pydependencycheck`](https://pypi.org/project/pydependencycheck/) ([repo](https://github.com/Mullassery/PyDependencyCheck)) | [![pydependencycheck monthly downloads](https://img.shields.io/pypi/dm/pydependencycheck?label=)](https://pypistats.org/packages/pydependencycheck) | [![pydependencycheck version](https://img.shields.io/pypi/v/pydependencycheck?label=)](https://pypi.org/project/pydependencycheck/) | ![pydependencycheck Python versions](https://img.shields.io/pypi/pyversions/pydependencycheck?label=) | ![pydependencycheck license](https://img.shields.io/pypi/l/pydependencycheck?label=) | [![pydependencycheck CI](https://github.com/Mullassery/PyDependencyCheck/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyDependencyCheck/actions/workflows/ci.yml) | Maintained |
| [`codeatlas-rs`](https://pypi.org/project/codeatlas-rs/) ([repo](https://github.com/Mullassery/CodeAtlas)) | [![codeatlas-rs monthly downloads](https://img.shields.io/pypi/dm/codeatlas-rs?label=)](https://pypistats.org/packages/codeatlas-rs) | [![codeatlas-rs version](https://img.shields.io/pypi/v/codeatlas-rs?label=)](https://pypi.org/project/codeatlas-rs/) | ≥ 3.9 | ![codeatlas-rs license](https://img.shields.io/pypi/l/codeatlas-rs?label=) | [![codeatlas-rs CI](https://github.com/Mullassery/CodeAtlas/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/CodeAtlas/actions/workflows/ci.yml) | Maintained |
| [`pynetworkintel`](https://pypi.org/project/pynetworkintel/) ([repo](https://github.com/Mullassery/PyNetworkIntel)) | [![pynetworkintel monthly downloads](https://img.shields.io/pypi/dm/pynetworkintel?label=)](https://pypistats.org/packages/pynetworkintel) | [![pynetworkintel version](https://img.shields.io/pypi/v/pynetworkintel?label=)](https://pypi.org/project/pynetworkintel/) | ![pynetworkintel Python versions](https://img.shields.io/pypi/pyversions/pynetworkintel?label=) | ![pynetworkintel license](https://img.shields.io/pypi/l/pynetworkintel?label=) | [![pynetworkintel CI](https://github.com/Mullassery/PyNetworkIntel/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyNetworkIntel/actions/workflows/tests.yml) | Maintained |
| [`pybeamguard`](https://pypi.org/project/pybeamguard/) ([repo](https://github.com/Mullassery/PyBeamGuard)) | [![pybeamguard monthly downloads](https://img.shields.io/pypi/dm/pybeamguard?label=)](https://pypistats.org/packages/pybeamguard) | [![pybeamguard version](https://img.shields.io/pypi/v/pybeamguard?label=)](https://pypi.org/project/pybeamguard/) | ![pybeamguard Python versions](https://img.shields.io/pypi/pyversions/pybeamguard?label=) | ![pybeamguard license](https://img.shields.io/pypi/l/pybeamguard?label=) | [![pybeamguard CI](https://github.com/Mullassery/PyBeamGuard/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyBeamGuard/actions/workflows/ci.yml) | Maintained |
| [`pyairflowtester`](https://pypi.org/project/pyairflowtester/) ([repo](https://github.com/Mullassery/PyAirflowTester)) | [![pyairflowtester monthly downloads](https://img.shields.io/pypi/dm/pyairflowtester?label=)](https://pypistats.org/packages/pyairflowtester) | [![pyairflowtester version](https://img.shields.io/pypi/v/pyairflowtester?label=)](https://pypi.org/project/pyairflowtester/) | ![pyairflowtester Python versions](https://img.shields.io/pypi/pyversions/pyairflowtester?label=) | ![pyairflowtester license](https://img.shields.io/pypi/l/pyairflowtester?label=) | [![pyairflowtester CI](https://github.com/Mullassery/PyAirflowTester/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyAirflowTester/actions/workflows/ci.yml) | Maintained |
| [`pyblastradius`](https://pypi.org/project/pyblastradius/) ([repo](https://github.com/Mullassery/PyBlastRadius)) | [![pyblastradius monthly downloads](https://img.shields.io/pypi/dm/pyblastradius?label=)](https://pypistats.org/packages/pyblastradius) | [![pyblastradius version](https://img.shields.io/pypi/v/pyblastradius?label=)](https://pypi.org/project/pyblastradius/) | ![pyblastradius Python versions](https://img.shields.io/pypi/pyversions/pyblastradius?label=) | ![pyblastradius license](https://img.shields.io/pypi/l/pyblastradius?label=) | [![pyblastradius CI](https://github.com/Mullassery/PyBlastRadius/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyBlastRadius/actions/workflows/ci.yml) | Maintained |
| [`pysynthdata`](https://pypi.org/project/pysynthdata/) ([repo](https://github.com/Mullassery/PySynthData)) | [![pysynthdata monthly downloads](https://img.shields.io/pypi/dm/pysynthdata?label=)](https://pypistats.org/packages/pysynthdata) | [![pysynthdata version](https://img.shields.io/pypi/v/pysynthdata?label=)](https://pypi.org/project/pysynthdata/) | ![pysynthdata Python versions](https://img.shields.io/pypi/pyversions/pysynthdata?label=) | ![pysynthdata license](https://img.shields.io/pypi/l/pysynthdata?label=) | [![pysynthdata CI](https://github.com/Mullassery/PySynthData/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PySynthData/actions/workflows/ci.yml) | Maintained |
| [`pydbtguard`](https://pypi.org/project/pydbtguard/) ([repo](https://github.com/Mullassery/PyDBTGuard)) | [![pydbtguard monthly downloads](https://img.shields.io/pypi/dm/pydbtguard?label=)](https://pypistats.org/packages/pydbtguard) | [![pydbtguard version](https://img.shields.io/pypi/v/pydbtguard?label=)](https://pypi.org/project/pydbtguard/) | ![pydbtguard Python versions](https://img.shields.io/pypi/pyversions/pydbtguard?label=) | ![pydbtguard license](https://img.shields.io/pypi/l/pydbtguard?label=) | [![pydbtguard CI](https://github.com/Mullassery/PyDBTGuard/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyDBTGuard/actions/workflows/ci.yml) | Maintained |
| [`pyweatherenriched`](https://pypi.org/project/pyweatherenriched/) ([repo](https://github.com/Mullassery/PyWeatherEnriched)) | [![pyweatherenriched monthly downloads](https://img.shields.io/pypi/dm/pyweatherenriched?label=)](https://pypistats.org/packages/pyweatherenriched) | [![pyweatherenriched version](https://img.shields.io/pypi/v/pyweatherenriched?label=)](https://pypi.org/project/pyweatherenriched/) | ![pyweatherenriched Python versions](https://img.shields.io/pypi/pyversions/pyweatherenriched?label=) | ![pyweatherenriched license](https://img.shields.io/pypi/l/pyweatherenriched?label=) | [![pyweatherenriched CI](https://github.com/Mullassery/PyWeatherEnriched/actions/workflows/tests.yml/badge.svg?branch=master)](https://github.com/Mullassery/PyWeatherEnriched/actions/workflows/tests.yml) | Maintained |
| [`pyapicheck`](https://pypi.org/project/pyapicheck/) ([repo](https://github.com/Mullassery/PyAPICheck)) | [![pyapicheck monthly downloads](https://img.shields.io/pypi/dm/pyapicheck?label=)](https://pypistats.org/packages/pyapicheck) | [![pyapicheck version](https://img.shields.io/pypi/v/pyapicheck?label=)](https://pypi.org/project/pyapicheck/) | ≥ 3.9 | ![pyapicheck license](https://img.shields.io/pypi/l/pyapicheck?label=) | [![pyapicheck CI](https://github.com/Mullassery/PyAPICheck/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyAPICheck/actions/workflows/ci.yml) | Maintained |
| [`pytaskwirecheck`](https://pypi.org/project/pytaskwirecheck/) ([repo](https://github.com/Mullassery/PyTaskWireCheck)) | [![pytaskwirecheck monthly downloads](https://img.shields.io/pypi/dm/pytaskwirecheck?label=)](https://pypistats.org/packages/pytaskwirecheck) | [![pytaskwirecheck version](https://img.shields.io/pypi/v/pytaskwirecheck?label=)](https://pypi.org/project/pytaskwirecheck/) | ![pytaskwirecheck Python versions](https://img.shields.io/pypi/pyversions/pytaskwirecheck?label=) | ![pytaskwirecheck license](https://img.shields.io/pypi/l/pytaskwirecheck?label=) | [![pytaskwirecheck CI](https://github.com/Mullassery/PyTaskWireCheck/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyTaskWireCheck/actions/workflows/ci.yml) | Maintained |
| [`codeatlas-bundle`](https://pypi.org/project/codeatlas-bundle/) ([repo](https://github.com/Mullassery/CodeAtlas)) | [![codeatlas-bundle monthly downloads](https://img.shields.io/pypi/dm/codeatlas-bundle?label=)](https://pypistats.org/packages/codeatlas-bundle) | [![codeatlas-bundle version](https://img.shields.io/pypi/v/codeatlas-bundle?label=)](https://pypi.org/project/codeatlas-bundle/) | ≥ 3.9 | ![codeatlas-bundle license](https://img.shields.io/pypi/l/codeatlas-bundle?label=) | [![codeatlas-bundle CI](https://github.com/Mullassery/CodeAtlas/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/CodeAtlas/actions/workflows/ci.yml) | Maintained |
| [`pydeepmesh`](https://pypi.org/project/pydeepmesh/) ([repo](https://github.com/Mullassery/PyDeepMesh)) | [![pydeepmesh monthly downloads](https://img.shields.io/pypi/dm/pydeepmesh?label=)](https://pypistats.org/packages/pydeepmesh) | [![pydeepmesh version](https://img.shields.io/pypi/v/pydeepmesh?label=)](https://pypi.org/project/pydeepmesh/) | ![pydeepmesh Python versions](https://img.shields.io/pypi/pyversions/pydeepmesh?label=) | ![pydeepmesh license](https://img.shields.io/pypi/l/pydeepmesh?label=) | [![pydeepmesh CI](https://github.com/Mullassery/PyDeepMesh/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyDeepMesh/actions/workflows/ci.yml) | Maintained |

</details>

<details>
<summary><strong>AI &amp; LLM</strong> (13 packages)</summary>

| Package | Monthly downloads | Version | Python | License | CI | Status |
|---|---|---|---|---|---|---|
| [`voxora-orchestrator`](https://pypi.org/project/voxora-orchestrator/) ([repo](https://github.com/Mullassery/Voxora-Studio)) | [![voxora-orchestrator monthly downloads](https://img.shields.io/pypi/dm/voxora-orchestrator?label=)](https://pypistats.org/packages/voxora-orchestrator) | [![voxora-orchestrator version](https://img.shields.io/pypi/v/voxora-orchestrator?label=)](https://pypi.org/project/voxora-orchestrator/) | ≥ 3.9 | not declared | [![voxora-orchestrator CI](https://github.com/Mullassery/Voxora-Studio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/Voxora-Studio/actions/workflows/ci.yml) | Maintained |
| [`pyvectorhound`](https://pypi.org/project/pyvectorhound/) ([repo](https://github.com/Mullassery/PyVectorHound)) | [![pyvectorhound monthly downloads](https://img.shields.io/pypi/dm/pyvectorhound?label=)](https://pypistats.org/packages/pyvectorhound) | [![pyvectorhound version](https://img.shields.io/pypi/v/pyvectorhound?label=)](https://pypi.org/project/pyvectorhound/) | ![pyvectorhound Python versions](https://img.shields.io/pypi/pyversions/pyvectorhound?label=) | ![pyvectorhound license](https://img.shields.io/pypi/l/pyvectorhound?label=) | [![pyvectorhound CI](https://github.com/Mullassery/PyVectorHound/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyVectorHound/actions/workflows/ci.yml) | Maintained |
| [`pytokencalc`](https://pypi.org/project/pytokencalc/) ([repo](https://github.com/Mullassery/PyTokenCalc)) | [![pytokencalc monthly downloads](https://img.shields.io/pypi/dm/pytokencalc?label=)](https://pypistats.org/packages/pytokencalc) | [![pytokencalc version](https://img.shields.io/pypi/v/pytokencalc?label=)](https://pypi.org/project/pytokencalc/) | ![pytokencalc Python versions](https://img.shields.io/pypi/pyversions/pytokencalc?label=) | ![pytokencalc license](https://img.shields.io/pypi/l/pytokencalc?label=) | [![pytokencalc CI](https://github.com/Mullassery/PyTokenCalc/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyTokenCalc/actions/workflows/ci.yml) | Maintained |
| [`voxora-ai-runtime`](https://pypi.org/project/voxora-ai-runtime/) ([repo](https://github.com/Mullassery/Voxora-Studio)) | [![voxora-ai-runtime monthly downloads](https://img.shields.io/pypi/dm/voxora-ai-runtime?label=)](https://pypistats.org/packages/voxora-ai-runtime) | [![voxora-ai-runtime version](https://img.shields.io/pypi/v/voxora-ai-runtime?label=)](https://pypi.org/project/voxora-ai-runtime/) | ≥ 3.9 | not declared | [![voxora-ai-runtime CI](https://github.com/Mullassery/Voxora-Studio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/Voxora-Studio/actions/workflows/ci.yml) | Maintained |
| [`pystreammcp`](https://pypi.org/project/pystreammcp/) ([repo](https://github.com/Mullassery/PyStreamMCP)) | [![pystreammcp monthly downloads](https://img.shields.io/pypi/dm/pystreammcp?label=)](https://pypistats.org/packages/pystreammcp) | [![pystreammcp version](https://img.shields.io/pypi/v/pystreammcp?label=)](https://pypi.org/project/pystreammcp/) | ![pystreammcp Python versions](https://img.shields.io/pypi/pyversions/pystreammcp?label=) | ![pystreammcp license](https://img.shields.io/pypi/l/pystreammcp?label=) | [![pystreammcp CI](https://github.com/Mullassery/PyStreamMCP/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyStreamMCP/actions/workflows/ci.yml) | Maintained |
| [`pystreampdf`](https://pypi.org/project/pystreampdf/) ([repo](https://github.com/Mullassery/PyStreamPDF)) | [![pystreampdf monthly downloads](https://img.shields.io/pypi/dm/pystreampdf?label=)](https://pypistats.org/packages/pystreampdf) | [![pystreampdf version](https://img.shields.io/pypi/v/pystreampdf?label=)](https://pypi.org/project/pystreampdf/) | ![pystreampdf Python versions](https://img.shields.io/pypi/pyversions/pystreampdf?label=) | ![pystreampdf license](https://img.shields.io/pypi/l/pystreampdf?label=) | [![pystreampdf CI](https://github.com/Mullassery/PyStreamPDF/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyStreamPDF/actions/workflows/ci.yml) | Maintained |
| [`voxora-voice-runtime`](https://pypi.org/project/voxora-voice-runtime/) ([repo](https://github.com/Mullassery/Voxora-Studio)) | [![voxora-voice-runtime monthly downloads](https://img.shields.io/pypi/dm/voxora-voice-runtime?label=)](https://pypistats.org/packages/voxora-voice-runtime) | [![voxora-voice-runtime version](https://img.shields.io/pypi/v/voxora-voice-runtime?label=)](https://pypi.org/project/voxora-voice-runtime/) | ![voxora-voice-runtime Python versions](https://img.shields.io/pypi/pyversions/voxora-voice-runtime?label=) | not declared | [![voxora-voice-runtime CI](https://github.com/Mullassery/Voxora-Studio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/Voxora-Studio/actions/workflows/ci.yml) | Maintained |
| [`pystreamai`](https://pypi.org/project/pystreamai/) ([repo](https://github.com/Mullassery/PyStreamAI)) | [![pystreamai monthly downloads](https://img.shields.io/pypi/dm/pystreamai?label=)](https://pypistats.org/packages/pystreamai) | [![pystreamai version](https://img.shields.io/pypi/v/pystreamai?label=)](https://pypi.org/project/pystreamai/) | ![pystreamai Python versions](https://img.shields.io/pypi/pyversions/pystreamai?label=) | ![pystreamai license](https://img.shields.io/pypi/l/pystreamai?label=) | [![pystreamai CI](https://github.com/Mullassery/PyStreamAI/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyStreamAI/actions/workflows/tests.yml) | Maintained |
| [`pyinferencemanager`](https://pypi.org/project/pyinferencemanager/) ([repo](https://github.com/Mullassery/PyInferenceManager)) | [![pyinferencemanager monthly downloads](https://img.shields.io/pypi/dm/pyinferencemanager?label=)](https://pypistats.org/packages/pyinferencemanager) | [![pyinferencemanager version](https://img.shields.io/pypi/v/pyinferencemanager?label=)](https://pypi.org/project/pyinferencemanager/) | ![pyinferencemanager Python versions](https://img.shields.io/pypi/pyversions/pyinferencemanager?label=) | ![pyinferencemanager license](https://img.shields.io/pypi/l/pyinferencemanager?label=) | [![pyinferencemanager CI](https://github.com/Mullassery/PyInferenceManager/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyInferenceManager/actions/workflows/tests.yml) | Maintained |
| [`pyagenthound`](https://pypi.org/project/pyagenthound/) ([repo](https://github.com/Mullassery/PyAgentHound)) | [![pyagenthound monthly downloads](https://img.shields.io/pypi/dm/pyagenthound?label=)](https://pypistats.org/packages/pyagenthound) | [![pyagenthound version](https://img.shields.io/pypi/v/pyagenthound?label=)](https://pypi.org/project/pyagenthound/) | ![pyagenthound Python versions](https://img.shields.io/pypi/pyversions/pyagenthound?label=) | ![pyagenthound license](https://img.shields.io/pypi/l/pyagenthound?label=) | [![pyagenthound CI](https://github.com/Mullassery/PyAgentHound/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyAgentHound/actions/workflows/ci.yml) | Maintained |
| [`pyinterviewbot-ai`](https://pypi.org/project/pyinterviewbot-ai/) ([repo](https://github.com/Mullassery/PyInterviewBot)) | [![pyinterviewbot-ai monthly downloads](https://img.shields.io/pypi/dm/pyinterviewbot-ai?label=)](https://pypistats.org/packages/pyinterviewbot-ai) | [![pyinterviewbot-ai version](https://img.shields.io/pypi/v/pyinterviewbot-ai?label=)](https://pypi.org/project/pyinterviewbot-ai/) | ≥ 3.11 | ![pyinterviewbot-ai license](https://img.shields.io/pypi/l/pyinterviewbot-ai?label=) | [![pyinterviewbot-ai CI](https://github.com/Mullassery/PyInterviewBot/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyInterviewBot/actions/workflows/ci.yml) | Maintained |
| [`openanchor`](https://pypi.org/project/openanchor/) ([repo](https://github.com/Mullassery/OpenAnchor)) | [![openanchor monthly downloads](https://img.shields.io/pypi/dm/openanchor?label=)](https://pypistats.org/packages/openanchor) | [![openanchor version](https://img.shields.io/pypi/v/openanchor?label=)](https://pypi.org/project/openanchor/) | ![openanchor Python versions](https://img.shields.io/pypi/pyversions/openanchor?label=) | ![openanchor license](https://img.shields.io/pypi/l/openanchor?label=) | [![openanchor CI](https://github.com/Mullassery/OpenAnchor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/OpenAnchor/actions/workflows/ci.yml) | Maintained |
| [`pycontextfold`](https://pypi.org/project/pycontextfold/) ([repo](https://github.com/Mullassery/PyContextFold)) | [![pycontextfold monthly downloads](https://img.shields.io/pypi/dm/pycontextfold?label=)](https://pypistats.org/packages/pycontextfold) | [![pycontextfold version](https://img.shields.io/pypi/v/pycontextfold?label=)](https://pypi.org/project/pycontextfold/) | ![pycontextfold Python versions](https://img.shields.io/pypi/pyversions/pycontextfold?label=) | ![pycontextfold license](https://img.shields.io/pypi/l/pycontextfold?label=) | [![pycontextfold CI](https://github.com/Mullassery/PyContextFold/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyContextFold/actions/workflows/tests.yml) | Maintained |

</details>

<details>
<summary><strong>Robotics</strong> (7 packages)</summary>

| Package | Monthly downloads | Version | Python | License | CI | Status |
|---|---|---|---|---|---|---|
| [`pyroboreplay`](https://pypi.org/project/pyroboreplay/) ([repo](https://github.com/Mullassery/PyRoboReplay)) | [![pyroboreplay monthly downloads](https://img.shields.io/pypi/dm/pyroboreplay?label=)](https://pypistats.org/packages/pyroboreplay) | [![pyroboreplay version](https://img.shields.io/pypi/v/pyroboreplay?label=)](https://pypi.org/project/pyroboreplay/) | ![pyroboreplay Python versions](https://img.shields.io/pypi/pyversions/pyroboreplay?label=) | ![pyroboreplay license](https://img.shields.io/pypi/l/pyroboreplay?label=) | [![pyroboreplay CI](https://github.com/Mullassery/PyRoboReplay/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Mullassery/PyRoboReplay/actions/workflows/ci.yml) | Maintained |
| [`pyterrainmap`](https://pypi.org/project/pyterrainmap/) ([repo](https://github.com/Mullassery/PyTerrainMap)) | [![pyterrainmap monthly downloads](https://img.shields.io/pypi/dm/pyterrainmap?label=)](https://pypistats.org/packages/pyterrainmap) | [![pyterrainmap version](https://img.shields.io/pypi/v/pyterrainmap?label=)](https://pypi.org/project/pyterrainmap/) | ![pyterrainmap Python versions](https://img.shields.io/pypi/pyversions/pyterrainmap?label=) | ![pyterrainmap license](https://img.shields.io/pypi/l/pyterrainmap?label=) | [![pyterrainmap CI](https://github.com/Mullassery/PyTerrainMap/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyTerrainMap/actions/workflows/ci.yml) | Maintained |
| [`pyroboframes`](https://pypi.org/project/pyroboframes/) ([repo](https://github.com/Mullassery/PyRoboFrames)) | [![pyroboframes monthly downloads](https://img.shields.io/pypi/dm/pyroboframes?label=)](https://pypistats.org/packages/pyroboframes) | [![pyroboframes version](https://img.shields.io/pypi/v/pyroboframes?label=)](https://pypi.org/project/pyroboframes/) | ![pyroboframes Python versions](https://img.shields.io/pypi/pyversions/pyroboframes?label=) | ![pyroboframes license](https://img.shields.io/pypi/l/pyroboframes?label=) | [![pyroboframes CI](https://github.com/Mullassery/PyRoboFrames/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyRoboFrames/actions/workflows/ci.yml) | Maintained |
| [`pyrobovision`](https://pypi.org/project/pyrobovision/) ([repo](https://github.com/Mullassery/PyRoboVision)) | [![pyrobovision monthly downloads](https://img.shields.io/pypi/dm/pyrobovision?label=)](https://pypistats.org/packages/pyrobovision) | [![pyrobovision version](https://img.shields.io/pypi/v/pyrobovision?label=)](https://pypi.org/project/pyrobovision/) | ![pyrobovision Python versions](https://img.shields.io/pypi/pyversions/pyrobovision?label=) | ![pyrobovision license](https://img.shields.io/pypi/l/pyrobovision?label=) | [![pyrobovision CI](https://github.com/Mullassery/PyRoboVision/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyRoboVision/actions/workflows/tests.yml) | Maintained |
| [`pyrobosimulator`](https://pypi.org/project/pyrobosimulator/) ([repo](https://github.com/Mullassery/PyRoboSimulator)) | [![pyrobosimulator monthly downloads](https://img.shields.io/pypi/dm/pyrobosimulator?label=)](https://pypistats.org/packages/pyrobosimulator) | [![pyrobosimulator version](https://img.shields.io/pypi/v/pyrobosimulator?label=)](https://pypi.org/project/pyrobosimulator/) | ![pyrobosimulator Python versions](https://img.shields.io/pypi/pyversions/pyrobosimulator?label=) | ![pyrobosimulator license](https://img.shields.io/pypi/l/pyrobosimulator?label=) | [![pyrobosimulator CI](https://github.com/Mullassery/PyRoboSimulator/actions/workflows/ci-cd.yaml/badge.svg?branch=main)](https://github.com/Mullassery/PyRoboSimulator/actions/workflows/ci-cd.yaml) | Maintained |
| [`pyrobostudio-sidecar`](https://pypi.org/project/pyrobostudio-sidecar/) ([repo](https://github.com/Mullassery/PyRoboStudio)) | [![pyrobostudio-sidecar monthly downloads](https://img.shields.io/pypi/dm/pyrobostudio-sidecar?label=)](https://pypistats.org/packages/pyrobostudio-sidecar) | [![pyrobostudio-sidecar version](https://img.shields.io/pypi/v/pyrobostudio-sidecar?label=)](https://pypi.org/project/pyrobostudio-sidecar/) | ≥ 3.12 | ![pyrobostudio-sidecar license](https://img.shields.io/pypi/l/pyrobostudio-sidecar?label=) | [![pyrobostudio-sidecar CI](https://github.com/Mullassery/PyRoboStudio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PyRoboStudio/actions/workflows/ci.yml) | Maintained |
| [`syncfleet`](https://pypi.org/project/syncfleet/) ([repo](https://github.com/Mullassery/SyncFleet)) | [![syncfleet monthly downloads](https://img.shields.io/pypi/dm/syncfleet?label=)](https://pypistats.org/packages/syncfleet) | [![syncfleet version](https://img.shields.io/pypi/v/syncfleet?label=)](https://pypi.org/project/syncfleet/) | ![syncfleet Python versions](https://img.shields.io/pypi/pyversions/syncfleet?label=) | ![syncfleet license](https://img.shields.io/pypi/l/syncfleet?label=) | [![syncfleet CI](https://github.com/Mullassery/SyncFleet/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/SyncFleet/actions/workflows/ci.yml) | Maintained |

</details>

<details>
<summary><strong>Developer tools</strong> (3 packages)</summary>

| Package | Monthly downloads | Version | Python | License | CI | Status |
|---|---|---|---|---|---|---|
| [`omnipilot`](https://pypi.org/project/omnipilot/) ([repo](https://github.com/Mullassery/OmniPilot)) | [![omnipilot monthly downloads](https://img.shields.io/pypi/dm/omnipilot?label=)](https://pypistats.org/packages/omnipilot) | [![omnipilot version](https://img.shields.io/pypi/v/omnipilot?label=)](https://pypi.org/project/omnipilot/) | ≥ 3.12 | not declared | [![omnipilot CI](https://github.com/Mullassery/OmniPilot/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/OmniPilot/actions/workflows/ci.yml) | Maintained |
| [`prismnote`](https://pypi.org/project/prismnote/) ([repo](https://github.com/Mullassery/PrismNote)) | [![prismnote monthly downloads](https://img.shields.io/pypi/dm/prismnote?label=)](https://pypistats.org/packages/prismnote) | [![prismnote version](https://img.shields.io/pypi/v/prismnote?label=)](https://pypi.org/project/prismnote/) | ![prismnote Python versions](https://img.shields.io/pypi/pyversions/prismnote?label=) | ![prismnote license](https://img.shields.io/pypi/l/prismnote?label=) | [![prismnote CI](https://github.com/Mullassery/PrismNote/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/PrismNote/actions/workflows/ci.yml) | Maintained |
| [`omnipilot-client`](https://pypi.org/project/omnipilot-client/) ([repo](https://github.com/Mullassery/OmniPilot)) | [![omnipilot-client monthly downloads](https://img.shields.io/pypi/dm/omnipilot-client?label=)](https://pypistats.org/packages/omnipilot-client) | [![omnipilot-client version](https://img.shields.io/pypi/v/omnipilot-client?label=)](https://pypi.org/project/omnipilot-client/) | ![omnipilot-client Python versions](https://img.shields.io/pypi/pyversions/omnipilot-client?label=) | ![omnipilot-client license](https://img.shields.io/pypi/l/omnipilot-client?label=) | [![omnipilot-client CI](https://github.com/Mullassery/OmniPilot/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/OmniPilot/actions/workflows/ci.yml) | Maintained |

</details>

[All repositories](https://github.com/Mullassery?tab=repositories) · Legacy combined Homebrew tap: [homebrew-formulas](https://github.com/Mullassery/homebrew-formulas) (superseded by the per-project taps above).

## Technologies I work with

<details>
<summary><strong>MarTech, data, cloud, AI, and infrastructure stack</strong></summary>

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

## How I build

- **State the real status.** READMEs distinguish shipped, planned, simulated, and known-broken work.
- **No fake stubs.** A feature is implemented or removed — not left pretending to work.
- **Show the evidence.** Tests, real browser runs, and confidence labels instead of confident guesses.
- **Keep it local-first.** Diagnostics should run on your machine, without sending telemetry to a service.

Portfolio-wide audits track **confirmed** and **unverified** issues separately. Unverified items stay documented until tested or disproven — they are not dismissed. See the [open issues register](https://github.com/Mullassery/Mullassery/blob/main/docs/internal/OPEN_ISSUES.md).

## Contact

- **Email:** [mullassery@gmail.com](mailto:mullassery@gmail.com)
- **LinkedIn:** [georgi-mullassery](https://www.linkedin.com/in/georgi-mullassery/)
- **GitHub:** [github.com/Mullassery](https://github.com/Mullassery)
- **Location:** Bengaluru, India

Always happy to talk customer data platforms, marketing data pipelines, tracking/consent audits, or the tooling that makes them reliable.

If a project here saves you time, a star on the repo helps other engineers find it.
