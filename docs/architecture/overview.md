# Architecture Overview

The RAG Grant Extraction System is organized into 4 main component layers with 12 Python modules.

## Component Layers

| Layer | Modules | Purpose |
|-------|---------|---------|
| **Storage & Data Model** | `database.py` | 8 dataclasses, SQLite ORM |
| **Document Pipeline** | `ingestion.py`, `document_classifier.py`, `field_extractor.py` | RAG + LLM extraction |
| **Entity Management** | `entity_resolver.py`, `neo4j_graph.py` | Fuzzy matching, knowledge graph |
| **Data Quality & Output** | `deduplicator.py`, `cross_doc_matcher.py`, `export.py` | Dedup, merge, export |
| **Orchestration** | `pipeline.py` | End-to-end coordination |
| **Supporting** | `llm_backends.py`, `extraction_prompts.py` | LLM abstraction, prompts |

## System Architecture Diagram

```mermaid
graph TB
    subgraph Input["Input Layer"]
        MD[Markdown Files<br/>439 documents]
    end

    subgraph Ingestion["Ingestion Layer"]
        DI[DocumentIngester]
        DC[DocumentClassifier]
        CH[ChromaDB<br/>110K chunks]
    end

    subgraph Extraction["Extraction Layer"]
        FE[FieldExtractor]
        LLM[LLMBackend<br/>Gemini/Claude/Ollama]
    end

    subgraph Resolution["Resolution Layer"]
        ER[EntityResolver]
        GD[GrantDeduplicator]
        NEO[Neo4j Graph<br/>optional]
    end

    subgraph Storage["Storage Layer"]
        DB[(SQLite<br/>grants.db)]
        RQ[Review Queue]
    end

    subgraph Output["Output Layer"]
        EXP[GrantExporter]
        CSV[CSV Export<br/>31 columns]
    end

    MD --> DI
    DI --> DC
    DC --> CH
    CH --> FE
    FE --> LLM
    LLM --> ER
    ER --> NEO
    ER --> GD
    GD --> DB
    GD --> RQ
    DB --> EXP
    EXP --> CSV
```

## Storage Technologies

| Technology | Purpose | Data Stored |
|------------|---------|-------------|
| **ChromaDB** | Vector storage | Document chunks with embeddings |
| **SQLite** | Relational data | Grants, researchers, institutions, review queue |
| **Neo4j** | Knowledge graph | Entity relationships (optional) |

## Pipeline Stages

```mermaid
stateDiagram-v2
    [*] --> INGESTION
    INGESTION --> CLASSIFICATION
    CLASSIFICATION --> EXTRACTION
    EXTRACTION --> ENTITY_RESOLUTION
    ENTITY_RESOLUTION --> DEDUPLICATION
    DEDUPLICATION --> REVIEW
    REVIEW --> EXPORT
    EXPORT --> [*]

    EXTRACTION --> REVIEW: Low Confidence
    ENTITY_RESOLUTION --> REVIEW: Ambiguous Match
    DEDUPLICATION --> REVIEW: Uncertain Duplicate
```

## Key Design Decisions

### 1. Multi-Backend LLM Support
Abstract `LLMBackend` class allows swapping between Gemini, Claude, and Ollama without code changes.

### 2. Blocking for Efficiency
Entity resolver and deduplicator use "blocking" (grouping by year/name prefix) to avoid O(n²) comparisons.

### 3. Confidence-Based Routing
All extractions include confidence scores. Items below threshold automatically queue for human review.

### 4. Ground Truth Integration
Entity resolver loads canonical data from Airtable exports for fuzzy matching reference.
