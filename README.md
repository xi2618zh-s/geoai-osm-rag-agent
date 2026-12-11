# GeoAI

**An OSM RAG agent for spatial questions: natural-language place queries and evidence-checked service-coverage analysis**

[![Offline CI](https://github.com/xi2618zh-s/geoai-osm-rag-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/xi2618zh-s/geoai-osm-rag-agent/actions/workflows/ci.yml)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF)
![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-000000)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?logo=openstreetmap&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

English | [简体中文](README.zh-CN.md)

**[▶ View the live analysis](https://xi2618zh-s.github.io/geoai-osm-rag-agent/)** · [Run it locally](docs/LOCAL_DEMO.md) · [Architecture](docs/ARCHITECTURE.md) · [Case study](PORTFOLIO_CASE_STUDY.md)

Language models are good at understanding a spatial question but unreliable at doing the GIS. GeoAI separates the two: retrieval over OpenStreetMap documentation grounds *what* to look for, while a bounded plan of allow-listed, deterministic GIS tools does the calculation. Every number in the final report is rebuilt from execution evidence, and the result comes with a map, the data rows and downloads.

<p align="center">
  <img src="docs/assets/school_coverage.jpg" width="56%" alt="Saved school-coverage analysis for Lund">
  <img src="docs/assets/p5_workflow_result.png" width="40%" alt="Natural-language OSM query: cafes or restaurants in Lund">
</p>
<p align="center"><sub>Left: school-coverage analysis (public site). Right: natural-language OSM query workflow (local).</sub></p>

## Highlights

- **Grounded OSM retrieval:** hybrid lexical + dense retrieval over the OSM tag catalogue reaches **Recall@1 0.966 / MRR 0.980** on 205 English and Chinese queries.
- **Evidence-checked analysis:** the Lund school-coverage scenario passes **13/13** frozen public cases; it finds **11 grid cells with 178 children aged 5–9** more than 1 km from a school.
- **Bounded planning:** model-fronted spatial plans are checked before execution; the strict comparison scores **136/160** public and **34/48** sealed private tasks.

## How it works

```mermaid
flowchart TD
    Q["User question"] --> O["OSM place query"]
    Q --> S["Coverage question<br/>(form fields)"]
    O --> H["Retrieve OSM tag docs<br/>+ local LLM picks tags"]
    H --> E["Geocode, clip PBF,<br/>extract features"]
    E --> M["Map + GeoJSON + query trace"]
    S --> C["Verified population<br/>and school data"]
    C --> P["Bounded plan<br/>+ static checks"]
    P --> G["Allow-listed GIS tools<br/>+ output validation"]
    G --> R["Report rebuilt from evidence:<br/>map, table, CSV / GeoJSON"]
```

1. **Understand.** For place queries, documented OSM tags are retrieved and a local structured model chooses tags with grounding; it cannot invent tools or file paths.
2. **Plan.** Coverage questions become a bounded plan that is checked for data, coordinate systems and parameters before anything runs.
3. **Execute.** Allow-listed vector tools run in an isolated registry; geometry, CRS and metrics are validated.
4. **Report.** The report is rebuilt from execution evidence, so a fluent sentence cannot replace a missing number.

Population and public-transport adapters, six vector tools and bounded session edits are documented in the [architecture](docs/ARCHITECTURE.md) and [ADRs](docs/adr/).

## Example: school coverage in Lund

*Which populated grid cells around Lund are more than 1 km from a school and contain at least 10 children aged 5–9?*

Using 453 SCB population grid cells and 132 OSM school points, the saved analysis finds **11 cells with 178 children**. On the [public page](https://xi2618zh-s.github.io/geoai-osm-rag-agent/) you can toggle layers, inspect features, read the matching rows and download CSV or GeoJSON. The [analysis record](benchmarks/results/m12/m12a/formal_v1/scenario_report_m12a_A1.json) and [case report](benchmarks/results/m12/m12a/formal_v1/report.md) keep the evidence.

## Evaluation

| Evidence | Result | What it measures |
|---|---|---|
| [Bilingual retrieval](benchmarks/results/m03/public_eval/m03_phase2_public_eval_v1/hybrid_metrics.json) | Recall@1 0.966; MRR 0.980 | 205 public English/Chinese queries over the OSM tag catalogue |
| [School scenario](benchmarks/results/m12/m12a/formal_v1/report.md) | 13/13 frozen public cases | Scenario contracts, failure handling, reproducibility |
| [Spatial planner comparison](benchmarks/results/m11c_v2/M11C_V2_FINAL_REPORT.md) | 136/160 public; 34/48 sealed private | Strict scoring of results **and required steps** |

Methodology: [benchmarks](docs/BENCHMARKS.md) · Acceptance record: [verification](docs/VERIFICATION.md).

## Quick start

Python 3.10+. The school-coverage page needs no PBF, embeddings, Ollama or network access; the public snapshots are included.

```bash
git clone https://github.com/xi2618zh-s/geoai-osm-rag-agent.git
cd geoai-osm-rag-agent
python -m venv .venv
.venv/bin/python -m pip install -r requirements-demo.txt   # Windows: .venv\Scripts\python
.venv/bin/python scripts/run_demo.py
```

Open <http://127.0.0.1:8000/explore>, choose a distance (up to 2,000 m), an age band (`0-4`, `5-9`, `10-14`, `15-19`) and a minimum child count, then preview, run and download the report.

<details>
<summary><strong>Static site build and live OSM queries</strong></summary>

Build and serve the saved website with the standard library only:

```bash
python scripts/build_public_demo.py
python -m http.server 8080 --bind 127.0.0.1 --directory build/public_demo
```

The build uses an explicit file list and records source hashes. Live OSM place queries need Conda, Ollama and the Sweden PBF; see [the full environment guide](docs/LOCAL_DEMO.md#osm-place-queries). That path serves `/ui`, `/chat`, `/chat_simple`, `/workflow`, `/plan-preview`, `/plan-ui` and `/analysis-ui`. [Demo walkthrough](docs/DEMO.md) explains both experiences; regression commands are in [the local guide](docs/LOCAL_DEMO.md#verification).

</details>

<details>
<summary><strong>Limitations</strong></summary>

**Scope of the school analysis.** It answers a bounded question about the included snapshots. Distance is straight-line from grid polygon to school point, not a walking route. Whole cells must lie beyond the threshold, and edge cells are included, so totals are not Lund municipality's population. Distances above 2,000 m are upper bounds. School capacity, type and OSM completeness are unknown, and different OSM representations of one school may stay separate. Population reference date 2025-12-31; OSM header timestamp 2025-12-14 (original provider not verified).

**Evaluation.** These are small project-authored evaluations. The school oracle is a separate implementation by the same author, not independent labelling. Excluding the required-steps check, the dynamic planner and validation configurations score identically; the formal comparison triggered no replanning, and recovery evidence comes from separate fault-injection tests. Complex spatial relations remain a weakness. Transit analysis uses stop buffers and service frequency, not routing.

**Deployment.** The public site shows a saved analysis; new calculations run locally. Pages deployment does not by itself establish passing tests; offline CI does.

</details>

## Credits and license

The [case study](PORTFOLIO_CASE_STUDY.md) describes the inherited prototype, design choices and evidence. Design decisions are recorded in [ADRs](docs/adr/), with frozen protocols in [benchmark documentation](benchmarks/README.md).

Code is under the [MIT License](LICENSE). Data keeps its own licence: SCB population and Trafiklab/Samtrafiken GTFS fixtures use CC0 1.0; OSM point fixtures use ODbL 1.0, © OpenStreetMap contributors; OSM Wiki text and derived knowledge use CC BY-SA 2.0 with attribution in the knowledge directories. Synthetic fixtures and authored tasks use their recorded CC0 terms. External PBF and model downloads keep their providers' terms.
