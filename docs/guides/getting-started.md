# Getting Started

Quick start guide for the RAG Grant Extraction System.

## Prerequisites

- Python 3.9+
- ChromaDB (for vector storage)
- Gemini API key (or Claude/Ollama)

## Installation

```bash
# Clone the repository
cd crf_v0.45.5_clone

# Install dependencies
pip install -r requirements.txt

# Set up environment
cp .env.example .env
# Edit .env with your API keys
```

## Environment Setup

Create a `.env` file:

```bash
# Required: At least one LLM backend
GEMINI_API_KEY=your-gemini-api-key
# ANTHROPIC_API_KEY=your-claude-api-key

# Optional: Neo4j for knowledge graph
# NEO4J_URI=bolt://localhost:7687
# NEO4J_USER=neo4j
# NEO4J_PASSWORD=password
```

## Quick Start

### Option 1: Using the Pipeline

```python
from dotenv import load_dotenv
load_dotenv()

from rag_extraction.pipeline import ExtractionPipeline, PipelineConfig

# Configure
config = PipelineConfig(
    documents_dir="./data/markdown",
    output_dir="./output",
    database_path="./output/grants.db",
    chroma_persist_dir="./output/chroma",
    llm_backend="gemini"
)

# Run
pipeline = ExtractionPipeline(config)
result = pipeline.run_full_pipeline()

print(f"Extracted {result.total_grants_extracted} grants")
print(f"Exported to: {result.export_path}")
```

### Option 2: Using Jupyter Notebooks

1. Start Jupyter: `jupyter notebook`
2. Open `notebooks/02_ingestion.ipynb` - Ingest documents
3. Open `notebooks/03_extraction.ipynb` - Extract fields

### Option 3: Step by Step

```python
from dotenv import load_dotenv
load_dotenv()

# Step 1: Ingest documents
from rag_extraction.ingestion import DocumentIngester

ingester = DocumentIngester(
    collection_name="crf_grants",
    use_persistent=True,
    persist_directory="./data/chroma"
)

results = ingester.ingest_directory("./data/markdown")
print(f"Ingested {len(results)} documents")

# Step 2: Extract fields
from rag_extraction.field_extractor import FieldExtractor
from rag_extraction.llm_backends import get_llm_backend

llm = get_llm_backend("gemini")
extractor = FieldExtractor(
    llm_backend=llm,
    chroma_persist_dir="./data/chroma"
)

# Extract from a specific document
content = open("./data/markdown/test_doc.md").read()
extraction_results = extractor.extract_from_document(content, "test_doc.md")

for result in extraction_results:
    print(f"Grant: {result.grant.applicant_last_name}")
    print(f"Confidence: {result.confidence:.2f}")

# Step 3: Save to database
from rag_extraction.database import Database

db = Database("./output/grants.db")
for result in extraction_results:
    db.upsert_grant(result.grant)

# Step 4: Export
from rag_extraction.export import GrantExporter

exporter = GrantExporter(database=db)
export_result = exporter.export_to_csv(
    db.get_all_grants(),
    "./output/grants.csv"
)
print(f"Exported {export_result.rows_exported} rows")
```

## Verify Installation

```python
# Check LLM backend availability
from rag_extraction.llm_backends import get_llm_backend

backend = get_llm_backend("gemini")
if backend.is_available:
    print("Gemini backend ready")
else:
    print("Gemini not available - check GEMINI_API_KEY")

# Check ChromaDB
from rag_extraction.ingestion import DocumentIngester

ingester = DocumentIngester(collection_name="test", use_persistent=False)
stats = ingester.get_collection_stats()
print(f"ChromaDB ready: {stats}")
```

## Directory Structure

```
crf_v0.45.5_clone/
├── src/
│   └── rag_extraction/       # Main package
│       ├── database.py       # SQLite ORM
│       ├── ingestion.py      # ChromaDB ingestion
│       ├── document_classifier.py
│       ├── field_extractor.py
│       ├── llm_backends.py
│       ├── entity_resolver.py
│       ├── deduplicator.py
│       ├── pipeline.py       # Main orchestrator
│       └── export.py
├── notebooks/
│   ├── 02_ingestion.ipynb    # Document ingestion
│   └── 03_extraction.ipynb   # Field extraction
├── data/
│   ├── markdown/             # Input documents
│   └── chroma/               # Vector database
├── output/
│   ├── grants.db             # SQLite database
│   └── grants.csv            # Exported data
└── .env                      # API keys
```

## Common Issues

### "GEMINI_API_KEY not found"

Make sure `.env` file exists and contains your API key:
```bash
GEMINI_API_KEY=your-api-key-here
```

And load it in Python:
```python
from dotenv import load_dotenv
load_dotenv()
```

### "ChromaDB collection conflict"

If you see embedding function conflicts:
```python
# Reset the collection
ingester = DocumentIngester(...)
ingester.reset_collection()
```

### "No grants extracted (0% confidence)"

Check that:
1. `.env` is loaded before using LLM
2. API key is valid
3. Document content is readable

```python
# Debug extraction
result = extractor.extract_from_document(content, "test.md")
print(f"Raw response: {result.raw_llm_response}")
```

## Next Steps

- [Configuration Guide](configuration.md) - Customize settings
- [Architecture Overview](../architecture/overview.md) - Understand the system
- [Module Documentation](../modules/pipeline.md) - API reference
