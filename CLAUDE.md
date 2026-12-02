# Project: Context-Aware Smart Farming Decision Agent

## Tech Stack & Architecture
- **Language:** Python 3.10+
- **Orchestration & Retrieval:** LangChain, FAISS vector store
- **Core Flow:** Document Ingestion → Semantic Chunking (512 tokens, 15% overlap) → FAISS Vector Search → Confidence-Score Gating → Grounded Response

## Coding & Engineering Standards
- Keep retrieval, prompt orchestration, and validation logic in separate, modular files.
- Always enforce deterministic confidence-score threshold gating before returning LLM outputs to prevent hallucinations.
- Log retrieval latency (target: <120ms for vector lookup) and source-passage attributions for every query.
- Use type hints and clear docstrings on all public functions.

## Verification Before Finishing
- Run end-to-end query tests on sample agricultural prompts to verify source grounding and latency.
- Ensure no API keys or secrets are hardcoded (use `.env` and `python-dotenv`).
