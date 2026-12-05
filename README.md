# SISC IA: an AI analyst for Medellín's security data (case study)

> **This is a case study.** The production system is private because it runs on institutional data. This page documents what it does, how it is built and how it was evaluated. No code, data or infrastructure details are published.

**SISC IA** is a conversational analyst that lets the directors of Medellín's Security and Coexistence Information System (SISC) ask questions in plain Spanish and get **official figures, tables, charts, maps and evidence from police reports** in seconds, the same answers that used to take an analyst hours. I designed, built, evaluated and operate it end to end.

## What it can do

| Capability | Example question | What happens |
|---|---|---|
| Official figures | "How many homicides in the first half of 2026 vs 2025?" | A catalog of ~40 indicators, with the same business rules as the official weekly reports, queried from DuckDB |
| Tables, charts and maps | "Map of theft variation by neighborhood in Comuna 10" | Report-styled tables with traffic-light colors, yearly and monthly charts with projection, variation and heat maps down to city block |
| Police reports search | "Cases with a motorcycle and a firearm near the stadium last month" | Hybrid search over reports since 1999: BM25 + local multilingual embeddings fused with Reciprocal Rank Fusion, then an LLM pass that filters hundreds of candidates |
| Structured extraction | "How many victims under 18 in October?" | Reports converted into structured records (people with role, sex, age and origin; objects; places) with rule-based parsing plus LLM extraction with verified quotes |
| "What has been done here?" | "What has been done in this park this year?" | Joins operations, arrests, citations, recoveries and seizures for a place, with a map of every source |
| Restricted investigative tools | (investigator role only) | Role-based access to cross-checks against other official registries, delivered as PDF and Excel |
| Same-day data | "Homicides yesterday?" | Bridges the daily homicide bulletin into the figures until the official database catches up, with automatic reconciliation |

## Architecture

```mermaid
flowchart LR
    U[Director / analyst] -->|Spanish question| UI[Streamlit chat<br/>login, roles, 120 s cap]
    UI --> A[Claude agent<br/>tool-use loop]
    A --> T1[consultar_cifra<br/>~40 indicators]
    A --> T2[read-only SQL]
    A --> T3[generar_visual<br/>tables, charts, maps]
    A --> T4[hybrid report search<br/>BM25 + e5 embeddings, RRF]
    A --> T5[place / zone management view]
    T1 & T2 & T3 & T5 --> D[(DuckDB<br/>official bases since 2019)]
    T4 --> O[(OpenSearch + local<br/>embedding index)]
    P[R pipeline: Cerebro<br/>weekly Parquet kit] --> D
    H[Athena history<br/>back-fill] --> D
    B[Daily report export] --> O
```

- **Model routing:** a fast, cheap model answers by default; a stronger model serves senior users. Cost per answered question is about **USD 0.002–0.003** for figures and charts.
- **Single source of truth:** indicators reuse the definitions of the official R reporting pipeline ([Cerebro](https://github.com/jdtrujillo1015/cerebro-informes-seguridad)), so the bot and the printed reports always agree, including the weekly cut-off date.
- **Data freshness:** scheduled jobs reload the analytical base and the daily reports several times a day.
- **Guardrails:** read-only SQL, truncated text fields, role-based tools, a strict answer-length policy, and refusal of out-of-scope or adversarial requests.

## Evaluation-driven development

Every change goes through a regression suite before release. A deploy script refuses to publish unless the suite scores **at least 90%**, and every release is tagged so it can be rolled back.

![Evaluation progress](figures/evaluation_progress.png)

| Milestone | Result |
|---|---|
| First baseline (keyword search, 40 questions) | 48% |
| Hybrid retrieval + tools | 74% → 90%+ |
| Independent 100-question evaluation (data, charts, maps, cross-source questions, reports, colloquial language, traps) | **93.5%** (90 correct, 7 partial, 3 wrong), USD 0.38 for all 100 questions |
| Current regression suite (47 questions, 20+ categories) | ~90%, ~6 s average latency |

Each failure is reviewed by hand against the database, not only by an LLM judge, and turned into a new regression question.

## What I learned

- Retrieval design mattered more than prompt tuning: moving from keyword search to hybrid retrieval with tools was the largest jump.
- Reusing the official business rules (cut-off dates, label mappings, deduplication) was essential for directors to trust the numbers.
- Data quality issues surface fast in a chat interface; several were found and documented this way.

## Stack

Python · Anthropic Claude (tool use) · Streamlit · DuckDB · OpenSearch · sentence-transformers (e5) · PyArrow · folium · Playwright · R (upstream pipeline) · AWS Athena · Linux VPS with systemd timers · GitHub

> *Español:* SISC IA es un analista conversacional para los directivos del SISC de Medellín: responde con cifras oficiales, tablas, gráficos, mapas y evidencia de boletines. Este repositorio es un caso de estudio; el sistema y sus datos son privados.

Author: Juan David Trujillo
