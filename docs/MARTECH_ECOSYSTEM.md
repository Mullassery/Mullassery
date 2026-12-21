# MarTech & Customer Data Ecosystem

Architecture reference for the customer-data and activation stack: who owns what, how the systems hand off to each other, where consent is enforced, and how data-subject requests flow.

[← Back to profile](../README.md)

## Components and ownership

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

## How they work as a team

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

## Data-subject requests and erasure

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

## Web data in the MarTech stack: MudFish and QuillSift

MudFish and QuillSift are the stack's web-data layer: MudFish crawls, QuillSift turns pages into data, and PyTagManager audits tags on top of both. Each also works on its own, outside tag work.

| Repo | What it does |
|---|---|
| [QuillSift](https://github.com/Mullassery/QuillSift) | Rust-native, self-hosted scraping: SSRF-guarded fetching, MudFish-backed crawling, deterministic HTML → Markdown/text/JSON, schema-validated LLM extraction, Python bindings, and a CLI. |
| [MudFish](https://github.com/Mullassery/MudFish#who-its-for--use-cases) | Rust-native async crawler: bounded budgets, post-resolution SSRF protection, robots.txt and per-host politeness, resumable crawls, and opt-in headless-Chrome rendering; Python bindings via PyO3. [PyPI](https://pypi.org/project/mudfish/). |

## Crawling the same pages again: change tracking (in review, not yet released)

Most MarTech web work re-crawls the same URLs: nightly tag monitoring, release checks, migrations, price and catalog tracking. These additions make repeat crawls cheap and say what actually changed. Each project still works on its own; together they share one on-disk format.

| Project | Adds |
|---|---|
| **MudFish** | A snapshot store: every crawl is kept as a run, nothing is overwritten. Unchanged pages are revalidated (`304`) instead of downloaded. `mudfish diff` names each page's change: new, removed (404/410), no longer linked, blocked, unavailable, recovered, content / metadata / links changed, redirected, or not reached in a capped crawl. Erasure requests purge a page's stored content. |
| **QuillSift** | `extract_changed` reads a snapshot store and calls the model only for pages whose input changed. `diff_extractions` compares results field by field and says why each changed: the page, the content scope, the schema, the model, settings or prompt. Erasures made in MudFish carry over to the extraction store. |
| **PyTagManager** | Opt-in `--snapshot-store` records audits in MudFish's format. `diff --snapshot-store` tells a missing tag apart from a page that is now 404, blocked or redirected. An optional QuillSift check compares the values a page shows with what its dataLayer sends. Renders are never reused, because tags come from scripts that change independently of the page. |
| **PyTagShield** | Audits server-side GTM: reads the server container's tags, and checks them against PyTagManager's browser tags with the same rules (`overlap.double_count` when the browser sends a GA4 id directly and a server tag sends it again). With `pytagshield[web]`, MudFish shows which pages bypass the server container and QuillSift checks the privacy policy names every vendor a server tag sends to. |

**One audit, one report.** `pytagmanager site-audit` runs the chain (MudFish → QuillSift → PyTagManager → PyTagShield, plus Lighthouse CI) and writes one ranked report; on a rerun it marks findings new, still open or resolved, and compares Lighthouse medians with the last audit. PyTagManager and PyTagShield are audit tools: neither replaces GTM. Their job is to put clear tagging issues in front of the people who fix them: missing tags, too many tags, conflicting tags, and tags present but not configured, from the homepage through the order pages to the thank-you page, at desktop and mobile sizes. [OmniPilot](https://github.com/Mullassery/OmniPilot) is the optional way to run the same journeys in the Android and iOS apps.

Typical uses: nightly tag-health audits that download only changed pages; before/after diffs around a release or GTM publish; redirect and removal tracking during a migration; daily price, SKU and currency accuracy checks that re-run the model only for changed pages; and "when did this page change?" timelines.

