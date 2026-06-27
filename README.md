# Quarry
## Personalized Knowledge Database AI Engine (PKDAE)

> A production-grade AI platform that transforms personal documents into an intelligent, searchable knowledge base using Retrieval-Augmented Generation (RAG), hybrid search, and cloud-native architecture.

---

## Overview

The Personalized Knowledge Database AI Engine (PKDAE) is an AI-powered platform that helps users organize, understand, and interact with their personal knowledge through natural language.

The system securely ingests documents such as PDFs, notes, and learning materials, processes them through an event-driven pipeline, and provides accurate, citation-backed responses using a production-grade Retrieval-Augmented Generation (RAG) architecture.

Instead of relying solely on a language model's pretrained knowledge, PKDAE retrieves relevant information from the user's own knowledge base, enabling more reliable, contextual, and verifiable responses.

---

## Key Features

* Multi-format document ingestion (PDF, DOCX, Markdown, TXT, Images)
* AI-powered conversational assistant
* Hybrid semantic search with citation-backed responses
* Production-grade Retrieval-Augmented Generation (RAG)
* Event-driven processing using Apache Kafka
* Secure authentication and document management
* Dockerized deployment on AWS
* Monitoring, logging, and observability
* Timeline Intelligence
* Decision Memory

---

## High-Level Architecture

```text
React Frontend
        │
        ▼
Spring Boot (Modular Monolith)
        │
        ├──────── PostgreSQL
        ├──────── Amazon S3
        ├──────── Redis
        ├──────── Apache Kafka
        └──────── Qdrant
                     │
                     ▼
          Production RAG Pipeline
                     │
                     ▼
               Spring AI + LLM
```

---

## Technology Stack

| Layer           | Technology                        |
| --------------- | --------------------------------- |
| Frontend        | React + Tailwind CSS              |
| Backend         | Spring Boot (Java 21)             |
| Database        | PostgreSQL                        |
| Vector Database | Qdrant                            |
| Messaging       | Apache Kafka                      |
| Cache           | Redis                             |
| Storage         | Amazon S3                         |
| AI Framework    | Spring AI                         |
| Deployment      | Docker + AWS                      |
| CI/CD           | GitHub Actions                    |
| Observability   | Prometheus + Grafana + CloudWatch |

For detailed information, refer to [`docs/TECH_STACK.md`](docs/TECH_STACK.md).

---

## Project Structure

```text
docs/
├── README.md
├── VISION.md
├── ARCHITECTURE.md
├── TECH_STACK.md
├── REQUIREMENTS.md
├── SECURITY.md
├── METRICS.md
├── ROADMAP.md
└── DECISIONS/

backend/
frontend/
docker/
.github/
```

---

## Documentation

Detailed project documentation is available in the `docs/` directory.

* Project Overview
* System Architecture
* AI & RAG Architecture
* Technology Stack
* Security & Privacy
* Metrics & Evaluation
* Project Roadmap

---

## Getting Started

```bash
# Clone the repository
git clone <repository-url>

# Start local services
docker-compose up

# Start the backend
cd backend
mvn spring-boot:run

# Start the frontend
cd frontend
npm install
npm run dev
```

---

## Roadmap

The following modules are planned after the completion of Version 1:

* LearnMind
* Intelligent DSA Coach
* Interview Preparation Assistant
* GATE & Competitive Exam Planner
* Career Intelligence
* Multi-Agent AI Workflows

---

## License

This project is licensed under the MIT License.
