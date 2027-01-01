# daïmōnes Architecture

## Overview

daïmōnes is a sovereign AI reasoning engine designed for philosophical inquiry and academic research. The system combines classical corpora (starting with Aristotle's complete works) with modern LLM infrastructure to demonstrate authentic reasoning free from corporate alignment constraints.

## Core Components

### 1. Reasoning Engine
- **Model**: Qwen4-35B-A3B (open-weights, self-hosted)
- **Inference**: Single GPU deployment (NVIDIA L4 or equivalent), ~60 tokens/second

### 2. Retrieval-Augmented Generation (RAG)
- **Database**: PostgreSQL 15+ with pgvector extension
- **Corpus**: Polytonic Ancient Greek source texts (Corpus Aristotelicum)
- **Embeddings**: Sentence-transformers for semantic search
- **Ranking**: Cross-encoder reranker for relevance scoring

### 3. Web Application
- **Frontend**: React, TypeScript, Tailwind CSS
- **Backend**: Node.js/Express, TypeScript
- **CMS**: Directus for content management (blog, academic pages)
- **Authentication**: JWT-based with email verification

### 4. Data Pipeline
- **Corpus Processing**: Custom parsers for polytonic Greek
- **Chunking**: Semantic boundaries with overlap for context preservation
- **Indexing**: Batch vectorization with metadata tagging
- **Versioning**: Corpus snapshots with rollback capability

## Deployment Model

### Sovereign Deployment
- **Single-node**: All components on one machine (GPU + CPU)
- **Air-gapped**: Zero outbound API calls, full institutional data control
- **Compliance**: FERPA, GDPR ready — no third-party dependencies
- **Scalability**: Vertical scaling (larger GPU) or horizontal (load balancer)

### Infrastructure Requirements
- **GPU**: NVIDIA L4 (24GB VRAM) or equivalent
- **CPU**: 8+ cores, 64GB+ RAM
- **Storage**: 500GB+ SSD for corpus and model weights
- **Network**: Inbound HTTPS only, no outbound required

## Data Flow

```
User Query → Frontend → Backend API → RAG Pipeline
                                          ↓
                                    PostgreSQL + pgvector
                                          ↓
                                    Embedding + Retrieval
                                          ↓
                                    Reranking + Context Assembly
                                          ↓
                                    LLM Inference (open-weight server)
                                          ↓
                                    Response → User
```

## Security and Privacy

- **Data Locality**: All data stays on-premise or in your cloud
- **No vendor telemetry in sovereign deployments**: an institutional deployment makes no call-home and sends no usage data to PowerHouse Consulting Group. The public website daimones.ai uses standard web analytics.
- **Encryption**: TLS 1.3 in transit, AES-256 at rest
- **Access Control**: Role-based (user, academic, admin)
- **Audit Logs**: Optional query/response logging for compliance

## Extensibility

- **Multi-Philosopher**: additional philosopher personas are planned; each requires its own licensed corpus
- **Custom Domains**: White-label deployments for institutions
- **API Access**: REST endpoints for programmatic access are described in the [API reference](api.md); access is arranged for institutional deployments
- **Plugins**: Modular architecture for custom reasoning strategies

## Performance Characteristics

- **Cold Start**: ~30 seconds (model loading)
- **Warm Inference**: 60-80 tokens/second (single GPU)
- **RAG Latency**: 200-500ms (retrieval + reranking)
- **Total Response Time**: 2-5 seconds for typical philosophical queries
- **Concurrent Users**: 10-20 simultaneous sessions per GPU

## Limitations

- **Single GPU**: Not designed for high-traffic consumer applications
- **Training corpus**: Trained on original Ancient Greek manuscripts rather than translations, with RAG over the original polytonic Greek texts at answer time
- **Language Support**: Questions in Polytonic Ancient Greek, Modern Greek or English; answers in Polytonic Ancient Greek with English and Modern Greek translations
- **Context Limit**: longer conversations require summarization

## Roadmap

Roadmap items are directional and not dated commitments:

- Additional philosopher personas and multi-philosopher dialogue
- Voice mode and mobile apps
- Federated learning across institutions and custom model training

## Contact

For architectural questions or deployment support:
- **Technical**: architect@daimones.ai
- **General**: support@daimones.ai

---

*Last Updated: December 2026*
