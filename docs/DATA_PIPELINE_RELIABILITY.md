# Data Pipeline Reliability Engineering

An open-source ecosystem that detects, analyzes, validates and prevents failures across modern data platforms.

[← Back to profile](../README.md)

A broken pipeline rarely fails in one place. A risky DAG, an untested dbt model, a late partition, a vulnerable library and a slow job can all end in the same wrong dashboard. These sixteen tools cover that whole path, from the pull request to the rows that reach a CRM. Each owns one job and works on its own. Together they produce one report and one pass/fail gate that can stop a release.

| Capability | The question it answers | Tools |
|---|---|---|
| **Pipeline analysis** | Will this DAG, dbt project or streaming job behave once deployed? | PyAirflowTester · PyDBTGuard · PyBeamGuard |
| **Data quality** | Is the data itself correct, fresh and complete, and can we test without production data? | StatGuardian · PySynthData |
| **Security & dependencies** | Are the libraries, APIs and hosts the pipeline relies on safe? | PyAPICheck · PyDeepMesh · PyDependencyCheck · PyNetworkIntel |
| **Reliability & impact** | Is it getting slower, and what breaks if this fails? | PyBlastRadius · PyPerfGuard |
| **Execution & observability** | What ran, what changed, and can we ship it? | PyTaskWireCheck · CodeAtlas |
| *Supporting: data movement & processing* | How does data get in, get enriched and get delivered? | PyReverseETL · PyStreamXL · PyWeatherEnriched |

## How they work together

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

## Try it on a dbt project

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

## The tools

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

