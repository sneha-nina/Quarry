# RAG_PIPELINE.md

# AI & RAG Architecture

**Project:** Personalized Knowledge Database AI Engine (PKDAE)

**Document Version:** 1.0

**Status:** Draft

---

# Overview

The Personalized Knowledge Database AI Engine (PKDAE) uses a **Retrieval-Augmented Generation (RAG)** architecture to generate grounded, context-aware responses from a user's personal knowledge base.

Instead of relying solely on the language model's pretrained knowledge, the system retrieves relevant information from indexed documents and uses that context to generate accurate, citation-backed responses.

---

# RAG Pipeline

```text
                          User Query
                               │
                               ▼
                    Query Understanding
                               │
                               ▼
                      Query Preprocessing
                               │
                               ▼
                      Hybrid Retrieval
         ┌─────────────────┼─────────────────┐
         │                 │                 │
         ▼                 ▼                 ▼
   Vector Search      Keyword Search   Metadata Filter
      (Qdrant)        (PostgreSQL)
         └─────────────────┼─────────────────┘
                           ▼
              Reciprocal Rank Fusion (RRF)
                           │
                           ▼
                Cross-Encoder Reranking
                           │
                           ▼
                  Context Assembly Layer
                           │
                           ▼
                 Prompt Construction
                           │
                           ▼
                    Spring AI Gateway
                           │
                           ▼
                  Large Language Model
                           │
                           ▼
                 Grounded Response
                           │
                           ▼
                 Citation Generation
                           │
                           ▼
                      Final Response
```

---

# Document Processing Pipeline

Before documents become available for retrieval, they pass through an ingestion and indexing pipeline.

```text
Document Upload
        │
        ▼
Text Extraction
        │
        ▼
Cleaning
        │
        ▼
Chunking
        │
        ▼
Embedding Generation
        │
        ▼
Metadata Extraction
        │
        ▼
Vector Storage (Qdrant)
        │
        ▼
Ready for Retrieval
```

---

# Pipeline Components

## Query Understanding

Processes the user's query to identify intent and prepare it for retrieval.

---

## Hybrid Retrieval

Retrieves relevant information using multiple retrieval strategies:

* Semantic vector search
* Keyword search
* Metadata filtering

---

## Reciprocal Rank Fusion (RRF)

Combines results from multiple retrieval methods into a unified ranked list before reranking.

---

## Cross-Encoder Reranking

Improves retrieval quality by re-evaluating candidate documents based on semantic relevance to the user's query.

---

## Context Assembly

Selects the highest-ranked document chunks and prepares a structured context for the language model while respecting the model's context window.

---

## Prompt Construction

Builds the final prompt using:

* User query
* Retrieved context
* System instructions
* Citation references

---

## Spring AI Gateway

Spring AI provides a unified abstraction layer for communicating with different Large Language Models.

Supported providers include:

* OpenAI
* Gemini
* Ollama (Local)
* Future providers

---

## Response Generation

The language model generates a response using only the retrieved document context to reduce hallucinations and improve factual accuracy.

---

## Citation Generation

Every response includes references to the retrieved documents, allowing users to verify the generated information.

---

# Key Capabilities

* Retrieval-Augmented Generation (RAG)
* Hybrid Search
* Semantic Search
* Metadata Filtering
* Reciprocal Rank Fusion (RRF)
* Cross-Encoder Reranking
* Context-Aware Responses
* Citation-Based Answers
* Multi-turn Conversations

---

# Benefits

The RAG pipeline provides several advantages over traditional LLM-based chat systems:

* Responses are grounded in the user's own knowledge.
* Reduced hallucinations through retrieval-based generation.
* Citation-backed answers for improved trust and transparency.
* Better retrieval accuracy using hybrid search and reranking.
* Extensible architecture that supports future AI capabilities.

---

# Future Enhancements

Future versions of the AI pipeline may include:

* Timeline Intelligence
* Decision Memory
* Knowledge Graph Integration
* Adaptive Context Compression
* Personalized Retrieval Strategies
* Multi-Agent AI Workflows
