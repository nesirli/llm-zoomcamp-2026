# Final Project: MetaScholar

**[MetaScholar](https://github.com/nesirli/meta-scholar)** is a RAG-based question answering system for metagenomics and microbiome literature. You ask a question in plain English, and the system answers using PubMed abstracts, with numbered citations.

**Live demo:** https://nasirnesirli.com/portfolio/metascholar/app  
**Login:** `admin` / `password`

The project lives in its own repo so it can stand alone as a portfolio piece. This page gives a short overview. For full setup, architecture, and evaluation details, see the [MetaScholar README](https://github.com/nesirli/meta-scholar#readme).

## What it does

MetaScholar answers research questions about metagenomics and the microbiome. Instead of relying only on what a language model remembers, it:

1. Searches a local corpus of about 9,900 PubMed abstracts.
2. Builds an answer from the retrieved abstracts.
3. Cites every claim with a source number, so you can trace it back to the paper.

If the answer is not in the retrieved context, the system says "I don't know" rather than making something up.

## Tech stack

| Layer | Tool |
|-------|------|
| User interface | Streamlit |
| Language model and embeddings | OpenAI API (`gpt-4o-mini`, `text-embedding-3-small`) |
| Vector store | PostgreSQL + `pgvector` with HNSW index |
| Retrieval | Keyword search + cosine similarity + Reciprocal Rank Fusion (RRF) |
| Data ingestion | NCBI E-utilities via `httpx` |
| Configuration | `pydantic-settings` |
| Packaging and deployment | `uv`, Docker, Docker Compose, Coolify |

## Key features

- **Hybrid retrieval**: combines keyword search and vector search. The two methods find mostly different papers, so fusing them gives better coverage than either one alone.
- **Grounded answers with citations**: responses cite `[1]`, `[2]`, and so on, mapped to PMIDs, titles, journals, and years.
- **LLM-as-a-judge**: every answer is scored for relevance as `RELEVANT`, `PARTLY_RELEVANT`, or `NON_RELEVANT` by a separate LLM call.
- **User feedback**: thumbs up / thumbs down buttons in the chat.
- **Monitoring dashboard**: shows total conversations, average latency, total cost, token usage, relevance breakdown, and user feedback stats.
- **Chat history**: sidebar with past conversations and a "New chat" button.

## Evaluation

The project measures quality in three ways:

1. **Retrieval comparison**: keyword vs. vector overlap on 10 representative queries.
2. **Hit Rate and MRR**: standard retrieval metrics scored against a generated ground-truth set of `(question, pmid)` pairs.
3. **Prompt A/B test**: two system prompts are compared with the LLM judge, and the winner is picked automatically.

Cost is tracked for every OpenAI call, and the judge retries on transient failures.

## Deployment

The app runs as a Docker Compose stack on Coolify, behind a Traefik reverse proxy at the subpath `/portfolio/metascholar/app`. Streamlit's `ROOT_PATH` is set so assets and WebSocket URLs work correctly under that subpath.

## Status

Complete and deployed. Hybrid retrieval, cited answers, automated evaluation, and monitoring are all live.
