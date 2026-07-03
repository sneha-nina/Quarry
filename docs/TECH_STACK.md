# TECH_STACK.md

# Technology Stack

**Project:** Personalized Knowledge Database AI Engine (PKDAE)

**Document Version:** 1.0

**Status:** Draft

---

# Overview

The Personalized Knowledge Database AI Engine is built using a modern, production-oriented technology stack that emphasizes scalability, maintainability, cloud-native deployment, event-driven architecture, and AI-powered knowledge retrieval.

The project combines enterprise Java backend development, modern frontend technologies, Retrieval-Augmented Generation (RAG), cloud infrastructure, and DevOps best practices.

---

# High-Level Technology Stack

| Layer                   | Technology                                                                                                           |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Architecture**        | Modular Monolith                                                                                                     |
| **Frontend**            | React + Tailwind CSS                                                                                                 |
| **Backend**             | Spring Boot (Java 21)                                                                                                |
| **Authentication**      | Spring Security + JWT + OAuth2                                                                                       |
| **Relational Database** | PostgreSQL                                                                                                           |
| **Vector Database**     | Qdrant                                                                                                               |
| **Messaging**           | Apache Kafka                                                                                                         |
| **Cache**               | Redis                                                                                                                |
| **Object Storage**      | Amazon S3                                                                                                            |
| **AI Framework**        | Spring AI                                                                                                            |
| **Embedding Models**    | BAAI/bge-large (default), OpenAI, Gemini (Pluggable)                                                                 |
| **AI Pipeline**         | Production-grade RAG (Hybrid Retrieval → RRF → Cross-Encoder Reranking → Context Assembly → LLM → Grounded Response) |
| **Containerization**    | Docker                                                                                                               |
| **Local Development**   | Docker Compose                                                                                                       |
| **Cloud Deployment**    | AWS (ECS, S3, RDS, IAM)                                                                                              |
| **CI/CD**               | GitHub Actions                                                                                                       |
| **Observability**       | Prometheus + Grafana + CloudWatch                                                                                    |
| **API Documentation**   | OpenAPI (Swagger)                                                                                                    |
| **Testing**             | JUnit 5, Mockito, Testcontainers, Postman                                                                            |
| **Build Tool**          | Maven                                                                                                                |
| **Version Control**     | Git + GitHub                                                                                                         |

---

# Architecture

## Modular Monolith

The application follows a **Modular Monolith** architecture where all business modules exist within a single deployable application while remaining logically separated.

Modules communicate through well-defined interfaces, making the application easier to develop, test, and maintain while allowing future migration to microservices if required.

---

# Frontend

## React + Tailwind CSS

The frontend provides a responsive and interactive user interface.

Responsibilities include:

* Authentication
* Dashboard
* Document Management
* Conversational AI Interface
* Search
* Analytics Dashboard
* User Settings

Tailwind CSS is used for rapid and consistent UI development.

---

# Backend

## Spring Boot (Java 21)

Spring Boot serves as the core backend framework responsible for:

* REST API development
* Business logic
* Authentication & Authorization
* Document management
* AI orchestration
* Event publishing
* Database communication
* Cloud service integration

Java 21 provides modern language features with Long-Term Support (LTS).

---

# Authentication

## Spring Security + JWT + OAuth2

Authentication and authorization are handled using Spring Security.

Features include:

* JWT-based authentication
* OAuth2 login support
* Role-Based Access Control (RBAC)
* Secure API protection

---

# Relational Database

## PostgreSQL

PostgreSQL stores structured application data including:

* Users
* Document metadata
* Conversations
* Permissions
* Audit logs
* System configuration

---

# Vector Database

## Qdrant

Qdrant stores document embeddings for semantic retrieval.

Responsibilities:

* Semantic Search
* Similarity Search
* Vector Storage
* Context Retrieval for RAG

---

# Messaging

## Apache Kafka

Kafka enables asynchronous communication between processing components.

Responsibilities:

* Document ingestion events
* Background processing
* AI pipeline orchestration
* Event-driven workflows

Kafka is introduced from the beginning of the project and expanded incrementally throughout development.

---

# Cache

## Redis

Redis improves application performance by caching frequently accessed data.

Used for:

* Session storage
* Retrieval cache
* Query cache
* Frequently accessed contexts

---

# Object Storage

## Amazon S3

Amazon S3 stores uploaded user documents.

Examples include:

* PDF files
* DOCX files
* Images
* Markdown files
* Notes
* Attachments

Only metadata is stored in PostgreSQL.

---

# AI Framework

## Spring AI

Spring AI provides a unified abstraction layer for interacting with Large Language Models.

Responsibilities:

* Prompt orchestration
* Model abstraction
* AI service integration
* Retrieval-Augmented Generation workflow

The abstraction allows switching between different LLM providers with minimal code changes.

---

# Embedding Models

## BAAI/bge-large (Default)

The system generates vector embeddings using pluggable embedding models.

Supported providers include:

* BAAI/bge-large (default)
* OpenAI Embeddings
* Gemini Embeddings

This allows flexibility in selecting embedding providers based on deployment requirements.

---

# AI Pipeline

## Production-grade Retrieval-Augmented Generation (RAG)

The conversational assistant is powered by a production-oriented Retrieval-Augmented Generation pipeline.

```text
User Query
      │
      ▼
Query Understanding
      │
      ▼
Hybrid Retrieval
(Vector Search + BM25 + Metadata Filtering)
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

This pipeline generates grounded responses using the user's knowledge base while minimizing hallucinations.

---

# Containerization

## Docker

Docker packages the application and its dependencies into portable containers, ensuring consistent execution across development and production environments.

---

# Local Development

## Docker Compose

Docker Compose manages the local development environment by orchestrating multiple services, including:

* Spring Boot
* PostgreSQL
* Redis
* Kafka
* Qdrant

---

# Cloud Deployment

## AWS

The production environment is deployed on AWS using services such as:

* Amazon ECS
* Amazon S3
* Amazon RDS
* IAM
* CloudWatch

---

# CI/CD

## GitHub Actions

GitHub Actions automates the software delivery pipeline.

The workflow includes:

* Build automation
* Unit testing
* Code quality checks
* Docker image creation
* Deployment automation

---

# Observability

## Prometheus

Collects application and infrastructure metrics.

## Grafana

Visualizes system metrics through dashboards.

## CloudWatch

Provides centralized logging, monitoring, and alerting for AWS resources.

---

# API Documentation

## OpenAPI (Swagger)

Automatically generates interactive REST API documentation for development and testing.

---

# Testing

## JUnit 5, Mockito, Testcontainers & Postman

Testing includes:

* Unit Testing
* Integration Testing
* API Testing
* Container-based Database Testing

---

# Build Tool

## Maven

Apache Maven manages project dependencies, build automation, testing, and packaging.

---

# Version Control

## Git + GitHub

Git is used for source control, while GitHub hosts the repository, manages collaboration, and integrates with the CI/CD pipeline.
