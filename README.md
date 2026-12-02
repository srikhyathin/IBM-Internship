# Context-Aware Smart Farming Decision Agent

A retrieval-augmented generation (RAG) advisory system that combines agricultural domain knowledge with contextual user inputs to deliver accurate, source-grounded crop-management recommendations.

## Key Features
- **FAISS Dense Vector Search:** Indexes agricultural knowledge corpora using semantic chunking (512 tokens, 15% overlap) for fast, relevant passage retrieval.
- **Low-Latency Retrieval:** Optimized vector lookup routines achieving **sub-120ms** query execution.
- **Hallucination Mitigation:** Implements deterministic confidence-score threshold gating and source-passage attribution to ensure reliable, auditable responses.
- **Modular Architecture:** Separates document ingestion, vector indexing, prompt orchestration (LangChain), and response validation.

## Tech Stack
- **Language:** Python
- **AI / RAG:** LangChain, FAISS, LLMs
- **Validation:** Confidence-score threshold gating & source attribution

## Architecture Overview
1. **Ingestion & Chunking:** Documents are split into 512-token semantic chunks with 15% overlap.
2. **Vector Indexing:** Embeddings are indexed in FAISS for similarity search.
3. **Retrieval & Gating:** Top-k passages are retrieved (<120ms) and filtered against a confidence threshold before LLM response generation.

## Setup & Usage
```bash
# Clone the repository
git clone https://github.com/srikhyathin/<your-repo-name>.git
cd <your-repo-name>

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Add your API keys to .env

# Run the application
python main.py
```

## Author
**Sri Khyathi Nagendla**  
[LinkedIn](https://www.linkedin.com/in/sri-khyathi-nagendla-a1002820a/) | [GitHub](https://github.com/srikhyathin)
