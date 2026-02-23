# 🚀 Project Overview: Hybrid RAG System with Intent Detection & Hallucination Guardrails

This project implements a high-precision **Retrieval-Augmented Generation (RAG)** pipeline designed for professional customer support. It uniquely bridges the gap between classical Machine Learning and modern LLM orchestration to ensure every AI response is factual, context-aware, and verifiable.

---

### 🛠 Core Components & Implementation

* **Hybrid Architecture**: The system integrates an **XGBoost Intent Classifier** (trained on the Bitext 27K dataset) to categorize queries before the RAG process begins, ensuring the pipeline is aware of the business domain.
* **Two-Stage Retrieval Strategy**:
    * **Phase 1 (Vector Search)**: Utilizes **Qdrant Vector Database** with `all-MiniLM-L6-v2` embeddings to perform an initial broad search across documents.
    * **Phase 2 (Reranking)**: Employs **FlashRank (Cross-Encoder)** to re-evaluate the top results, filtering noise and providing only the most relevant context to the LLM.
* **Local LLM Generation**: Uses **Llama 3.2 (3B-Instruct)** running locally via `LlamaCpp`. This ensures 100% data privacy and eliminates API costs while maintaining high-quality conversational output.
* **Semantic Evaluation Engine**: Features a custom-built **Groundedness Check** that performs sentence-level semantic similarity analysis between the AI's response and the source documents to detect and quantify hallucinations.

---
