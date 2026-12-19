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

### Data Pipeline Reliability & Quality

Sixteen tools that check a data pipeline from its code to its data, each owning one job, so
no two answer the same question ([who owns what](https://github.com/Mullassery/PyTaskWireCheck/blob/main/docs/family/ownership.md)). They hand findings to each other
as PAIF 1.0 files in one shared inbox (`PAIF_OUTPUT_DIR`), so they can run in any order:
`pytaskwirecheck assure collect` merges the inbox into one report and one pass/fail gate,
ranked by severity and then by how far each failure reaches (from PyBlastRadius). Every tool
answers `<tool> family`: which of the others are installed, which pipeline phases nothing
installed covers, and each tool's newest report in the inbox.

| Repo | What it does |
|---|---|
| [PyAirflowTester](https://github.com/Mullassery/PyAirflowTester#who-its-for--use-cases) | Static analysis for Airflow DAGs, dbt manifests, and `airflow.cfg` (33 rules) with a unified dependency graph, blast-radius/risk scoring, SARIF/JSON/HTML output, an optional dashboard, and OpenLineage runtime ingestion. |
| [PyAPICheck](https://github.com/Mullassery/PyAPICheck#who-its-for--use-cases) | API security discovery and authorization analysis: OpenAPI linting, Schemathesis active testing, spec drift, observed-vs-declared traffic checks, MCP/agent security graphs, behavioral baselining, Cedar policy generation, SARIF output, and remediation plans. |
| [StatGuardian](https://github.com/Mullassery/StatGuardian#who-its-for--use-cases) | Runtime data contracts in a declarative `.sg` DSL: schema validation, PSI/KS drift detection, anomaly checks, blocking severity tiers, Pandas/Polars/Delta/Iceberg inputs, and a Rust core. |
| [PyBeamGuard](https://github.com/Mullassery/PyBeamGuard#who-its-for--use-cases) | Static pre-flight analysis for Apache Beam, Flink, and Spark pipelines: 10 Beam analyzers plus Flink/Spark checks for hot keys, shuffle, state, checkpointing, windowing, join strategy, cost, and reliability, with YAML rules and CI gating. |
| [PyDBTGuard](https://github.com/Mullassery/PyDBTGuard#who-its-for--use-cases) | Pre-deployment dbt test intelligence from `manifest.json`/`run_results.json`: risk scoring, historical failure prediction, blast-radius mapping, coverage audits, cost estimates, diagnostics, and opt-in local SQLite/DuckDB/Postgres query checks. |
| [PyDependencyCheck](https://github.com/Mullassery/PyDependencyCheck#who-its-for--use-cases) | Python dependency intelligence: OSV vulnerability scanning, Git provenance (`why`/`trace`), unused-package detection, license compliance, health scoring, CI gating, and signed CycloneDX/SPDX SBOMs. |
| [PyDeepMesh](https://github.com/Mullassery/PyDeepMesh) | Multi-ecosystem dependency-graph, vulnerability, and attack-surface intelligence (Python, Rust, Node, containers) — manifests, lockfiles, Dockerfiles, Syft image scans, offline/live OSV matching, HTML graphs, SARIF + CycloneDX SBOMs. Static analysis only; never executes your code. |
| [PyNetworkIntel](https://github.com/Mullassery/PyNetworkIntel#who-its-for--use-cases) | LAN discovery and vulnerability intelligence built on `nmap -sV`: topology graphs (GraphML/d3), NVD CVE checks, optional SSH config capture, change tracking, NetBox export, Nuclei verification, reports/alerts, and an optional AI summary. |
| [PyTaskWireCheck](https://github.com/Mullassery/PyTaskWireCheck) | Local-first, dependency-aware task orchestration: DAG scheduling with bounded concurrency, content-addressed cache, retries, watch mode, SQLite run history, webhooks, and a CLI/TUI/Python API. No server, no daemon. |
| [PyStreamXL](https://github.com/Mullassery/PyStreamXL#who-its-for--use-cases) | Streams multi-sheet `.xlsx` files row-by-row in constant memory (Rust-backed), with streaming writes/appends, formula/comment extraction, conditional formatting, formula-cycle validation, and an optional REST server. |
| [PySynthData](https://github.com/Mullassery/PySynthData#who-its-for--use-cases) | Generates synthetic relational datasets from a schema with referential integrity, constraint enforcement, differential-privacy noise, streaming generation, quality scoring, schema inference, and Parquet/JSON/Pandas export. |
| [PyWeatherEnriched](https://github.com/Mullassery/PyWeatherEnriched#who-its-for) | Geocodes a location and fetches real observed historical weather, then engineers climate features (degree-days, rolling stats, anomaly z-scores, offline normals), with backfill, two-tier caching, OSM reverse geocoding, and urban-heat estimates. [PyPI](https://pypi.org/project/pyweatherenriched/) (Python 3.10+). |
| [PyBlastRadius](https://github.com/Mullassery/PyBlastRadius) | Dependency-graph blast-radius analysis, criticality scoring, and failure-cascade simulation, with real parsers for Terraform, Kubernetes manifests, OTLP traces, and Airflow DAG files, plus a CLI, REST API, and Graphviz export. Discovery through a running Airflow's API is not built. |
| [CodeAtlas](https://github.com/Mullassery/CodeAtlas) | Rust-native architecture maps for codebases — deterministic tree-sitter analysis across Python, Rust, Go, JS/TS, Java, PHP, and C#, component grouping, call-graph queries, PR architecture diffs, incremental caching, and Markdown/Mermaid/HTML/MDX/RST output. Optional LLM naming/descriptions. |
| [PyPerfGuard](https://github.com/Mullassery/PyPerfGuard) | Native benchmark runner and performance-regression guard (Rust): measures wall-clock and resource usage, compares against baselines and Git revisions, reports outliers, tracks local history, integrates with GitHub Actions, and enforces configurable regression policies in any CI — no hosted service. [PyPI](https://pypi.org/project/pyperfguard/): `pip install pyperfguard` installs the binary as a Python package. |
| [PyReverseETL](https://github.com/Mullassery/PyReverseETL#who-its-for) | Activation, the family's last step: syncs warehouse tables to Squid-CRM, Salesforce, HubSpot, Marketo and webhooks with idempotency keys, dead letters and lineage, and reports each run as PAIF (`execute --paif`), so a failed or blocked sync shows up in the merged report. Also listed under MarTech above. |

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

All sixteen Data Pipeline Reliability & Quality tools are on PyPI too: `codeatlas-rs`, `pyairflowtester`, `pydbtguard`, `pybeamguard`, `pyapicheck`, `statguardian`, `pyperfguard`, `pytaskwirecheck`, `pyblastradius`, `pydependencycheck`, `pydeepmesh`, `pynetworkintel`, `pysynthdata`, `pystreamxl`, `pyweatherenriched` and `pyreverseetl`. `omnipilot` (OmniPilot) is published as well. Most packages require Python 3.10+; installing with the system Python 3.9 will fail by design.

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
