# Pipeline Module

`src/rag_extraction/pipeline.py`

End-to-end orchestration of the RAG extraction pipeline.

## Overview

The pipeline module coordinates all extraction stages:

1. **INGESTION**: Load documents into ChromaDB
2. **EXTRACTION**: Extract fields using RAG + LLM
3. **ENTITY_RESOLUTION**: Resolve researchers and institutions
4. **DEDUPLICATION**: Identify and handle duplicates
5. **EXPORT**: Generate 31-column CSV output

## Pipeline Stages

```mermaid
stateDiagram-v2
    [*] --> INGESTION
    INGESTION --> EXTRACTION
    EXTRACTION --> ENTITY_RESOLUTION
    ENTITY_RESOLUTION --> DEDUPLICATION
    DEDUPLICATION --> EXPORT
    EXPORT --> [*]
```

## PipelineConfig

Configuration dataclass for pipeline settings:

```python
@dataclass
class PipelineConfig:
    # Required paths
    documents_dir: str          # Directory with markdown files
    output_dir: str             # Output directory for exports
    database_path: str          # SQLite database path
    chroma_persist_dir: str     # ChromaDB persistence directory

    # LLM settings
    llm_backend: str = "gemini"     # gemini/claude/ollama
    llm_model: Optional[str] = None # Model name override

    # Processing settings
    batch_size: int = 10
    min_extraction_confidence: float = 0.7
    min_entity_confidence: float = 0.85
    force_reingest: bool = False

    # Review settings
    auto_approve_threshold: float = 0.95
    require_review_below: float = 0.80

    # Feature flags
    enable_entity_resolution: bool = True
    enable_deduplication: bool = True
    enable_neo4j: bool = False
    neo4j_uri: Optional[str] = None
    neo4j_user: Optional[str] = None
    neo4j_password: Optional[str] = None
```

## StageResult

Result from each pipeline stage:

```python
@dataclass
class StageResult:
    stage: PipelineStage        # Which stage
    success: bool               # Did it succeed?
    items_processed: int        # Items handled
    items_failed: int           # Items that failed
    duration_seconds: float     # Time taken
    errors: List[str]           # Error messages
    warnings: List[str]         # Warning messages
    metadata: Dict[str, Any]    # Stage-specific data
```

## PipelineResult

Complete pipeline execution result:

```python
@dataclass
class PipelineResult:
    success: bool                           # Overall success
    start_time: datetime
    end_time: datetime
    stage_results: Dict[PipelineStage, StageResult]
    total_documents: int
    total_grants_extracted: int
    grants_pending_review: int
    grants_exported: int
    export_path: Optional[str]
```

## ExtractionPipeline Class

### Initialization

```python
from rag_extraction.pipeline import ExtractionPipeline, PipelineConfig

config = PipelineConfig(
    documents_dir="./data/markdown",
    output_dir="./output",
    database_path="./output/grants.db",
    chroma_persist_dir="./output/chroma",
    llm_backend="gemini"
)

pipeline = ExtractionPipeline(config)
```

### Running Individual Stages

```python
# Run ingestion only
ingestion_result = pipeline.run_ingestion()
print(f"Ingested {ingestion_result.items_processed} documents")

# Run extraction
extraction_result = pipeline.run_extraction()
print(f"Extracted {extraction_result.metadata['grants_extracted']} grants")

# Run entity resolution
resolution_result = pipeline.run_entity_resolution()

# Run deduplication
dedup_result = pipeline.run_deduplication()
print(f"Found {dedup_result.metadata['exact_duplicates']} exact duplicates")

# Run export
export_result = pipeline.run_export(filename="grants.csv")
print(f"Exported to: {export_result.metadata['filepath']}")
```

### Running Full Pipeline

```python
# Run all stages
result = pipeline.run_full_pipeline()

print(f"Success: {result.success}")
print(f"Total Documents: {result.total_documents}")
print(f"Grants Extracted: {result.total_grants_extracted}")
print(f"Pending Review: {result.grants_pending_review}")
print(f"Exported: {result.grants_exported}")

# Check individual stage results
for stage, stage_result in result.stage_results.items():
    status = "OK" if stage_result.success else "FAILED"
    print(f"  {stage.value}: {status}")
```

### Skip Stages

```python
from rag_extraction.pipeline import PipelineStage

# Skip ingestion (already done)
result = pipeline.run_full_pipeline(
    skip_stages=[PipelineStage.INGESTION]
)

# Skip multiple stages
result = pipeline.run_full_pipeline(
    skip_stages=[
        PipelineStage.INGESTION,
        PipelineStage.ENTITY_RESOLUTION
    ]
)
```

### Progress Callback

```python
def progress_callback(stage: str, current: int, total: int):
    if total > 0:
        pct = (current / total) * 100
        print(f"{stage}: {current}/{total} ({pct:.1f}%)")
    else:
        print(f"{stage}: {current} processed")

pipeline.set_progress_callback(progress_callback)
result = pipeline.run_full_pipeline()
```

### Get Pipeline Status

```python
status = pipeline.get_pipeline_status()
# {
#   "database": {
#     "total_grants": 500,
#     "pending_review": 50
#   },
#   "chromadb": {
#     "total_chunks": 110000,
#     "collection_name": "crf_grants",
#     "document_type_distribution": {...}
#   },
#   "entity_resolver": {
#     "known_researchers": 200,
#     "known_institutions": 15
#   }
# }
```

## Factory Function

Quick pipeline creation with defaults:

```python
from rag_extraction.pipeline import create_default_pipeline

pipeline = create_default_pipeline(
    documents_dir="./data/markdown",
    output_dir="./output",
    llm_backend="gemini"
)

result = pipeline.run_full_pipeline()
```

## Document Type Filtering

Extract only specific document types:

```python
from rag_extraction.document_classifier import DocumentType

# Extract only individual acquittal forms and final reports
result = pipeline.run_extraction(
    document_types=[
        DocumentType.INDIVIDUAL_ACQUITTAL_FORM,
        DocumentType.FINAL_REPORT
    ]
)
```

## Low Confidence Handling

Grants below `require_review_below` threshold are automatically queued:

```python
config = PipelineConfig(
    # ...
    auto_approve_threshold=0.95,  # Auto-approve above this
    require_review_below=0.80,    # Require review below this
)

# Grants with confidence:
# >= 0.95: auto_approved
# 0.80 - 0.95: pending (optional review)
# < 0.80: pending (required review, added to queue)
```

## CLI Usage

The module can be run directly:

```bash
python -m rag_extraction.pipeline ./data/markdown ./output
```

## Complete Example

```python
from rag_extraction.pipeline import ExtractionPipeline, PipelineConfig

# Configure pipeline
config = PipelineConfig(
    documents_dir="/path/to/markdown/files",
    output_dir="/path/to/output",
    database_path="/path/to/output/grants.db",
    chroma_persist_dir="/path/to/output/chroma",
    llm_backend="gemini",
    enable_entity_resolution=True,
    enable_deduplication=True,
    force_reingest=False  # Skip already-ingested files
)

# Create pipeline
pipeline = ExtractionPipeline(config)

# Add progress callback
pipeline.set_progress_callback(
    lambda s, c, t: print(f"  {s}: {c}/{t}" if t > 0 else f"  {s}: {c}")
)

# Run full pipeline
print("Starting extraction pipeline...")
result = pipeline.run_full_pipeline()

# Report results
print(f"\n{'='*50}")
print("Pipeline Complete!")
print(f"  Success: {result.success}")
print(f"  Duration: {(result.end_time - result.start_time).total_seconds():.1f}s")
print(f"  Documents: {result.total_documents}")
print(f"  Grants Extracted: {result.total_grants_extracted}")
print(f"  Pending Review: {result.grants_pending_review}")
print(f"  Exported: {result.grants_exported}")

if result.export_path:
    print(f"  Export File: {result.export_path}")

# Check for errors
for stage, sr in result.stage_results.items():
    if sr.errors:
        print(f"\n{stage.value} Errors:")
        for error in sr.errors[:5]:
            print(f"  - {error[:100]}")
```
