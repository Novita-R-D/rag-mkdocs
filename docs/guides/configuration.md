# Configuration Guide

Complete configuration options for the RAG Grant Extraction System.

## Environment Variables

### Required

```bash
# At least one LLM backend API key
GEMINI_API_KEY=your-gemini-api-key
ANTHROPIC_API_KEY=your-claude-api-key  # Alternative
```

### Optional

```bash
# Neo4j Knowledge Graph
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=password

# Airtable ground truth directory
AIRTABLE_DIR=/path/to/airtable/exports
```

## Pipeline Configuration

### PipelineConfig Options

```python
from rag_extraction.pipeline import PipelineConfig

config = PipelineConfig(
    # Required paths
    documents_dir="./data/markdown",    # Source documents
    output_dir="./output",              # Output directory
    database_path="./output/grants.db", # SQLite path
    chroma_persist_dir="./output/chroma", # ChromaDB path

    # LLM Settings
    llm_backend="gemini",       # gemini, claude, or ollama
    llm_model=None,             # Override default model

    # Processing
    batch_size=10,              # Documents per batch
    min_extraction_confidence=0.7,  # Min confidence for extraction
    min_entity_confidence=0.85,     # Min for entity matching
    force_reingest=False,           # Re-ingest existing docs

    # Review Thresholds
    auto_approve_threshold=0.95,    # Auto-approve above this
    require_review_below=0.80,      # Require review below this

    # Features
    enable_entity_resolution=True,  # Run entity resolution
    enable_deduplication=True,      # Run deduplication
    enable_neo4j=False,             # Use Neo4j graph

    # Neo4j (if enabled)
    neo4j_uri="bolt://localhost:7687",
    neo4j_user="neo4j",
    neo4j_password="password"
)
```

## LLM Backend Configuration

### Gemini

```python
from rag_extraction.llm_backends import GeminiBackend

backend = GeminiBackend(
    api_key=None,              # Uses GEMINI_API_KEY env var
    model="gemini-2.5-flash"   # Default model
)
```

Available models:
- `gemini-2.5-flash` (default, faster)
- `gemini-2.0-flash`
- `gemini-pro`

### Claude

```python
from rag_extraction.llm_backends import ClaudeBackend

backend = ClaudeBackend(
    api_key=None,              # Uses ANTHROPIC_API_KEY
    model="claude-sonnet-4-20250514"  # Default
)
```

Available models:
- `claude-sonnet-4-20250514` (recommended)
- `claude-3-opus-20240229`
- `claude-3-haiku-20240307`

### Ollama (Local)

```python
from rag_extraction.llm_backends import OllamaBackend

backend = OllamaBackend(
    model="llama3.1",          # Default
    base_url="http://localhost:11434"
)
```

Requires Ollama running:
```bash
ollama serve
ollama pull llama3.1
```

## Ingestion Configuration

### DocumentIngester Options

```python
from rag_extraction.ingestion import DocumentIngester

ingester = DocumentIngester(
    # ChromaDB Connection
    chroma_host="localhost",   # Server host
    chroma_port=8000,          # Server port
    collection_name="crf_grants",  # Collection name

    # Persistence
    use_persistent=True,       # Persist to disk
    persist_directory="./data/chroma",

    # Chunking
    chunk_size=1500,           # Target chunk size (chars)
    chunk_overlap=200          # Overlap between chunks
)
```

### Chunking Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `chunk_size` | 1500 | Target chunk size in characters |
| `chunk_overlap` | 200 | Overlap for context continuity |

Adjust based on document type:
- **Dense text**: Larger chunks (2000+)
- **Tables**: Smaller chunks (1000)
- **Forms**: Smaller chunks (800-1000)

## Field Extractor Configuration

```python
from rag_extraction.field_extractor import FieldExtractor

extractor = FieldExtractor(
    llm_backend=backend,
    chroma_persist_dir="./data/chroma",
    collection_name="crf_grants",

    # Embedding model
    embedding_model="sentence-transformers/all-MiniLM-L6-v2",

    # Confidence thresholds
    min_confidence_auto=0.85,   # Auto-approve above
    min_confidence_review=0.50  # Reject below
)
```

## Entity Resolver Configuration

```python
from rag_extraction.entity_resolver import EntityResolver

resolver = EntityResolver(
    neo4j_graph=None,          # Optional Neo4j connection

    # Matching thresholds
    researcher_threshold=0.85,  # Min similarity for researchers
    institution_threshold=0.80, # Min for institutions

    # Caching
    use_cache=True             # Cache resolved entities
)

# Load ground truth
resolver.load_ground_truth("/path/to/airtable")
```

## Deduplicator Configuration

```python
from rag_extraction.deduplicator import GrantDeduplicator

deduplicator = GrantDeduplicator(
    database=db,

    # Matching thresholds
    name_similarity_threshold=0.85,   # For researcher names
    title_similarity_threshold=0.80   # For project titles
)
```

## Confidence Thresholds

### Extraction Confidence

| Range | Status | Action |
|-------|--------|--------|
| >= 0.95 | High | Auto-approve |
| 0.85 - 0.95 | Medium | Optional review |
| 0.50 - 0.85 | Low | Requires review |
| < 0.50 | Too Low | Reject |

### Entity Match Confidence

| Range | Level | Action |
|-------|-------|--------|
| >= 0.95 | HIGH | Auto-match |
| 0.85 - 0.95 | MEDIUM | Use match |
| 0.70 - 0.85 | LOW | Flag alternatives |
| < 0.70 | UNCERTAIN | Require review |

## Neo4j Configuration (Optional)

Start Neo4j with Docker:

```bash
docker run -d \
  --name neo4j \
  -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/password \
  neo4j:latest
```

Configure in code:

```python
from rag_extraction.neo4j_graph import Neo4jKnowledgeGraph

graph = Neo4jKnowledgeGraph(
    uri="bolt://localhost:7687",
    user="neo4j",
    password="password"
)

# Use with entity resolver
resolver = EntityResolver(neo4j_graph=graph)
```

## Example Full Configuration

```python
from dotenv import load_dotenv
load_dotenv()

from rag_extraction.pipeline import ExtractionPipeline, PipelineConfig
from rag_extraction.llm_backends import get_llm_backend

# High-accuracy configuration
config = PipelineConfig(
    documents_dir="./data/markdown",
    output_dir="./output",
    database_path="./output/grants.db",
    chroma_persist_dir="./output/chroma",

    # Use Gemini for speed
    llm_backend="gemini",
    llm_model="gemini-2.5-flash",

    # Conservative thresholds
    min_extraction_confidence=0.75,
    min_entity_confidence=0.90,

    # Strict review requirements
    auto_approve_threshold=0.98,
    require_review_below=0.85,

    # Enable all features
    enable_entity_resolution=True,
    enable_deduplication=True,
    enable_neo4j=False,

    # Don't force re-ingestion
    force_reingest=False
)

pipeline = ExtractionPipeline(config)
```

## Configuration Files

### config/llm_config.yaml

```yaml
backend: gemini

gemini:
  model: gemini-2.5-flash
  api_key_env: GEMINI_API_KEY

claude:
  model: claude-sonnet-4-20250514
  api_key_env: ANTHROPIC_API_KEY

ollama:
  model: llama3.1
  base_url: http://localhost:11434
```

### config/extraction_config.yaml

```yaml
chunking:
  size: 1500
  overlap: 200

confidence:
  auto_approve: 0.95
  require_review: 0.80
  reject_below: 0.50

entity_resolution:
  researcher_threshold: 0.85
  institution_threshold: 0.80

deduplication:
  name_threshold: 0.85
  title_threshold: 0.80
  amount_tolerance: 0.02
```
