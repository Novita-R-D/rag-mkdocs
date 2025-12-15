# RAG Grant Extraction System

A comprehensive RAG-based system for extracting structured grant data from OCR-processed markdown documents.

## Overview

This system processes ~439 markdown documents from the Channel 7 Children's Research Foundation (CRF) and extracts them into a 31-column schema-compliant database.

```
┌─────────────────┐     ┌──────────────┐     ┌─────────────────────┐
│  Markdown Docs  │────>│  Ingestion   │────>│  ChromaDB Vectors   │
│  (439 files)    │     │  Pipeline    │     │  (110K chunks)      │
└─────────────────┘     └──────────────┘     └─────────────────────┘
                                                      │
                                                      v
┌─────────────────┐     ┌──────────────┐     ┌─────────────────────┐
│  LLM Extraction │<────│  Document    │<────│  Context Retrieval  │
│  (Gemini)       │     │  Classifier  │     │  (Semantic Search)  │
└─────────────────┘     └──────────────┘     └─────────────────────┘
         │
         v
┌─────────────────┐     ┌──────────────┐     ┌─────────────────────┐
│  Entity         │────>│  Deduplication│───>│  Export CSV         │
│  Resolution     │     │  Engine       │     │  (31 columns)       │
└─────────────────┘     └──────────────┘     └─────────────────────┘
```

## Key Features

- **Multi-Document Classification**: 7 document types with regex + LLM classification
- **RAG-based Extraction**: ChromaDB vector storage with semantic retrieval
- **Multiple LLM Backends**: Gemini, Claude, Ollama support
- **Entity Resolution**: Fuzzy matching + Neo4j knowledge graph
- **Deduplication**: Multi-signal duplicate detection
- **Human-in-the-Loop**: Review queue for low-confidence extractions

## Quick Start

```python
from rag_extraction import ExtractionPipeline, PipelineConfig

config = PipelineConfig(
    documents_dir="./data/markdown",
    output_dir="./output",
    database_path="./output/grants.db",
    chroma_persist_dir="./output/chroma",
    llm_backend="gemini"
)

pipeline = ExtractionPipeline(config)
result = pipeline.run_full_pipeline()

print(f"Extracted {result.total_grants_extracted} grants")
```

## Package Structure

| Module | Purpose |
|--------|---------|
| `database.py` | SQLite ORM with 8 dataclasses (Grant, Researcher, etc.) |
| `ingestion.py` | Document chunking and ChromaDB storage |
| `document_classifier.py` | 7-type document classification |
| `field_extractor.py` | RAG-based field extraction |
| `llm_backends.py` | Abstract LLM backend (Gemini, Claude, Ollama) |
| `entity_resolver.py` | Fuzzy matching for researchers/institutions |
| `deduplicator.py` | Multi-signal duplicate detection |
| `pipeline.py` | End-to-end orchestration |

## Document Types Supported

1. **Grant Award Lists** (1977-2000s): Year-based grant tables
2. **Annual Acquittal Summaries** (2001-2005): Excel-converted summaries
3. **Individual Acquittal Forms**: Single grant completion reports
4. **Final Reports**: Narrative research outcomes
5. **Application Submissions**: 95-column grant applications
6. **Board Summaries**: Board meeting grant updates
