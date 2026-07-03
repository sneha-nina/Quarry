# ARCHITECTURE.md

# System Architecture

**Project:** Personalized Knowledge Database AI Engine (PKDAE)

**Document Version:** 1.0

**Status:** Draft

---

# Overview

The Personalized Knowledge Database AI Engine (PKDAE) follows a **Modular Monolith** architecture combined with an **event-driven processing pipeline**. The application is organized into independent modules within a single deployable service, allowing clear separation of responsibilities while keeping operational complexity low.

The system processes user documents through an asynchronous ingestion pipeline, indexes them for semantic retrieval, and generates grounded responses using a Retrieval-Augmented Generation (RAG) architecture.

---

# High-Level Architecture

```text
                        ┌───────────────────────┐
                        │   React Frontend      │
                        └──────────┬────────────┘
                                   │
                                   ▼
                  ┌────────────────────────────────┐
                  │ Spring Boot (Modular Monolith) │
                  ├────────────────────────────────┤
                  │ Authentication                 │
                  │ User Management                │
                  │ Document Management            │
                  │ Chat Service                   │
                  │ Search Service                 │
                  │ AI Orchestration               │
                  └──────────┬─────────────────────┘
                             │
      ┌──────────────┬────────┼───────────────┬──────────────┐
      ▼              ▼        ▼               ▼
 PostgreSQL     Amazon S3   Redis      Apache Kafka
      │                                 │
      └─────────────────────────────────┘
                    │
                    ▼
          Document Processing Pipeline
                    │
                    ▼
                 Qdrant
          (Vector Database)
                    │
                    ▼
          Production RAG Pipeline
                    │
                    ▼
             Spring AI + LLM
                    │
                    ▼
             Grounded Response
```

---

# Architecture Layers

## Presentation Layer

Provides the user interface for interacting with the platform.

Responsibilities:

* Authentication
* Dashboard
* Document management
* Conversational AI interface
* Search
* Analytics

---

## Application Layer

Implements the application's business logic.

Modules include:

* Authentication
* User Management
* Document Management
* Search
* Chat
* AI Orchestration

---

## Processing Layer

Responsible for asynchronous document processing.

Pipeline:

```text
Upload
   │
   ▼
Kafka Event
   │
   ▼
Document Parsing
   │
   ▼
Text Extraction
   │
   ▼
Chunking
   │
   ▼
Embedding Generation
   │
   ▼
Vector Indexing
```

---

## Storage Layer

The platform uses multiple storage technologies based on the type of data.

| Component  | Responsibility              |
| ---------- | --------------------------- |
| PostgreSQL | Structured application data |
| Amazon S3  | Original uploaded documents |
| Qdrant     | Vector embeddings           |
| Redis      | Cache and session storage   |

---

## AI Layer

The AI subsystem is based on a production-grade Retrieval-Augmented Generation (RAG) pipeline.

Workflow:

```text
User Query
      │
      ▼
Hybrid Retrieval
(Vector Search + BM25 + Metadata)
      │
      ▼
Reciprocal Rank Fusion (RRF)
      │
      ▼
Cross-Encoder Reranking
      │
      ▼
Context Assembly
      │
      ▼
Spring AI
      │
      ▼
Large Language Model
      │
      ▼
Grounded Response
      │
      ▼
Citation Generation
```

---

# Core Components

## Authentication

Handles user authentication and authorization using Spring Security, JWT, and OAuth2.

---

## Document Management

Manages document uploads, metadata, storage, and ownership.

---

## Event Processing

Coordinates asynchronous document ingestion and processing using Apache Kafka.

---

## Retrieval Engine

Retrieves relevant information using hybrid search and prepares context for the language model.

---

## Conversational AI

Generates grounded, citation-backed responses based on retrieved document context.

---

# Architectural Principles

The system is designed around the following principles:

* Modular Monolith architecture
* Event-driven processing
* Separation of concerns
* Secure-by-design
* Cloud-native deployment
* Scalable AI integration
* Observability from the beginning
* Incremental evolution without architectural rewrites

---

# Version 1 Scope

Version 1 includes:

* Secure user authentication
* Document ingestion
* Event-driven processing
* Semantic indexing
* Production-grade RAG
* Conversational AI
* Dockerized deployment
* AWS deployment
* CI/CD pipeline
* Monitoring and observability

Future intelligent modules such as LearnMind, Intelligent DSA Coach, Interview Preparation Assistant, and Career Intelligence will be built on top of this architecture without modifying the core platform.
