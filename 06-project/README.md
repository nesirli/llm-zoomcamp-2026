# Final Project

**[MetaScholar](https://github.com/nesirli/meta-scholar):** RAG-based question answering over the metagenomics & microbiome literature. Ask a question, get an answer grounded in PubMed abstracts, with citations.

**Live demo:** https://nasirnesirli.com/portfolio/metascholar/app (`admin` / `password`)

Built as a separate repo rather than nested here, so it can stand on its own as a portfolio project. See its [README](https://github.com/nesirli/meta-scholar#readme) for architecture, setup, and evaluation details.

**Status:** ✅ complete and deployed. Hybrid (keyword + pgvector) retrieval, cited answers, LLM-as-a-judge evaluation, a Streamlit interface, and a monitoring dashboard, running on Coolify behind a reverse proxy.
