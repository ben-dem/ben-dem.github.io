---
title: "Chess Coach — AI coach for Lichess players"
excerpt: "Stockfish analysis combined with RAG over chess theory, explicit abstention when the model doesn't know, local MCP server."
collection: portfolio
featured: true
order: 2
---

An AI chess coach that explains your games instead of just scoring them.

* Engine analysis with **Stockfish**, explained in plain language by an LLM.
* **RAG over chess theory** (pgvector) with **explicit abstention**: when the retrieved sources don't support an answer, the coach says so.
* Local **MCP server** so the coach can be used from any MCP client, with a deterministic fallback when no LLM is available.
