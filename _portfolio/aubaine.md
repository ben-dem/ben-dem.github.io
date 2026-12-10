---
title: "Aubaine — AI real-estate buying assistant"
excerpt: "Built solo and in production: analyses property listings against French open data (sales, energy ratings, cadastre), RAG over property documents, LLM evals. FastAPI, PydanticAI, PostGIS, pgvector, Prefect."
collection: portfolio
featured: true
order: 1
---

[Aubaine](https://aubaine.fr) helps people buying a home in France decide on a listing and get through the purchase.

* **Listing analysis** against official open data: past property sales (DVF), energy performance ratings (DPE), cadastre. Market gap and rental yield are computed by deterministic PostGIS tools, not guessed by the model.
* **Conversational agent** (PydanticAI) guiding the buyer through the process, from the listing to document review (co-ownership minutes, technical diagnostics) with **RAG over property documents** (pgvector).
* **LLM evaluation suite** with Pydantic Evals before shipping changes.
* Data pipelines with Prefect, FastAPI backend, web front-end built with **Claude Code**. Deployed on Hetzner.

My first experience as a solo founder: I own the architecture and the data side end to end.
