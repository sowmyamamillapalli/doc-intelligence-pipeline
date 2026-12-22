# Contract Intelligence Pipeline

> Status: in progress

Turns messy commercial contracts into clean, schema-validated JSON records — and measures how well it does it.

- **Data:** [CUAD v1](https://www.atticusprojectai.org/cuad) — 510 commercial contracts, 41 expert-labelled clause categories (CC BY 4.0)
- **Planned stack:** Docling / LlamaParse (parsing), OpenAI & Anthropic structured outputs (extraction), Pydantic (validation), DuckDB (analytics), FastAPI + Docker (serving), Arize Phoenix (tracing)
- **Evals:** per-field precision & recall, broken down by field type, plus cost per document per parser

See [DECISIONS.md](DECISIONS.md) for every design choice and the evidence behind it.
