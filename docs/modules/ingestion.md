# Ingestion Module

`src/rag_extraction/ingestion.py`

Document ingestion pipeline for loading markdown files into ChromaDB.

## Overview

The ingestion module handles:

- **Smart Chunking**: Section-aware document splitting
- **Document Classification**: Type detection via filename/content patterns
- **ChromaDB Storage**: Vector embedding and storage
- **Deduplication**: Content-hash based skip for re-runs

## Key Classes

### DocumentChunk

A chunk of document content with metadata:

```python
@dataclass
class DocumentChunk:
    content: str           # Chunk text
    chunk_index: int       # Position in document
    start_char: int        # Start character offset
    end_char: int          # End character offset
    metadata: Dict[str, Any] = field(default_factory=dict)
```

### IngestedDocument

Result of document ingestion:

```python
@dataclass
class IngestedDocument:
    doc_id: str                    # Content-hash based ID
    filename: str                  # Source filename
    filepath: str                  # Full path
    document_type: DocumentType    # Classified type
    classification_confidence: float
    num_chunks: int                # Number of chunks created
    total_chars: int               # Total character count
    ingested_at: datetime
    content_hash: str              # SHA256 hash (first 16 chars)
```

## DocumentIngester Class

### Initialization

```python
from rag_extraction.ingestion import DocumentIngester

# With persistent storage (recommended)
ingester = DocumentIngester(
    collection_name="crf_grants",
    use_persistent=True,
    persist_directory="./data/chroma"
)

# With ChromaDB server
ingester = DocumentIngester(
    chroma_host="localhost",
    chroma_port=8000,
    collection_name="crf_grants"
)

# In-memory (for testing)
ingester = DocumentIngester(
    collection_name="test_collection",
    use_persistent=False
)
```

### Configuration Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `chroma_host` | "localhost" | ChromaDB server host |
| `chroma_port` | 8000 | ChromaDB server port |
| `collection_name` | "crf_grants" | Collection name |
| `chunk_size` | 1500 | Target chunk size (chars) |
| `chunk_overlap` | 200 | Overlap between chunks |
| `use_persistent` | True | Use persistent storage |
| `persist_directory` | None | Directory for persistence |

### Ingesting Documents

```python
# Single document
result = ingester.ingest_document("path/to/doc.md")
if result:
    print(f"Ingested: {result.filename}")
    print(f"  Type: {result.document_type.value}")
    print(f"  Chunks: {result.num_chunks}")
    print(f"  Confidence: {result.classification_confidence:.2f}")
else:
    print("Skipped (already ingested)")

# Force re-ingestion
result = ingester.ingest_document("path/to/doc.md", force_reingest=True)

# Directory with progress
def progress(current, total, filename):
    print(f"Processing {current}/{total}: {filename}")

results = ingester.ingest_directory(
    directory="./data/markdown",
    pattern="*.md",
    recursive=True,
    force_reingest=False,
    progress_callback=progress
)

print(f"Ingested {len(results)} documents")
```

### Searching

```python
# Basic search
results = ingester.search(
    query="childhood cancer immunotherapy",
    n_results=5
)

for r in results:
    print(f"Score: {1 - r['distance']:.3f}")
    print(f"File: {r['metadata']['filename']}")
    print(f"Content: {r['content'][:200]}...")

# Filter by document type
from rag_extraction.document_classifier import DocumentType

results = ingester.search(
    query="grant acquittal",
    n_results=10,
    document_type=DocumentType.INDIVIDUAL_ACQUITTAL_FORM
)

# Filter by confidence
results = ingester.search(
    query="research outcomes",
    n_results=10,
    min_confidence=0.8
)
```

### Collection Management

```python
# Get statistics
stats = ingester.get_collection_stats()
print(f"Total chunks: {stats['total_chunks']}")
print(f"Collection: {stats['collection_name']}")
print(f"Type distribution: {stats['document_type_distribution']}")

# Reset collection (fresh start)
ingester.reset_collection()
```

## Smart Chunking

The ingester uses smart chunking to split at natural boundaries:

### Section Markers (Priority Order)

1. `\n## ` - H2 headers
2. `\n### ` - H3 headers
3. `\n---` - Horizontal rules
4. `\n\n\n` - Triple newlines
5. `\n| ` - Table starts

### Chunking Algorithm

```
1. Start at position 0
2. Calculate end position = start + chunk_size
3. If not at document end:
   a. Search for section markers in overlap region
   b. If found, split at marker
   c. Else search for paragraph break (\n\n)
   d. Else split at chunk_size
4. Move to next position with overlap
5. Ensure minimum forward progress (half chunk size)
6. Repeat until document end
```

### Example Chunk Output

A document of 5000 characters might produce:

```
Chunk 0: chars 0-1500     (intro + first section)
Chunk 1: chars 1300-2800  (overlap, ends at ## header)
Chunk 2: chars 2600-4100  (overlap, ends at table)
Chunk 3: chars 3900-5000  (final section)
```

## Metadata Stored

Each chunk includes metadata:

```python
{
    "filename": "grant_2024.md",
    "filepath": "/full/path/to/grant_2024.md",
    "document_type": "individual_acquittal_form",
    "classification_confidence": 0.92,
    "classification_method": "filename",
    "chunk_index": 0,
    "start_char": 0,
    "end_char": 1500,
    "content_hash": "a1b2c3d4e5f6...",
    "year_from_filename": 2024,  # If detected
    "reference_id": "24-12345678"  # If detected
}
```

## Factory Function

Create a fresh collection with guaranteed clean state:

```python
from rag_extraction.ingestion import create_fresh_collection

ingester = create_fresh_collection(
    persist_directory="./data/chroma_fresh",
    collection_name="crf_grants_new"
)

# Collection is empty, ready for ingestion
results = ingester.ingest_directory("./data/markdown")
```

## Usage Example

```python
from rag_extraction.ingestion import DocumentIngester

# Initialize
ingester = DocumentIngester(
    collection_name="crf_grants",
    use_persistent=True,
    persist_directory="./data/chroma",
    chunk_size=1500,
    chunk_overlap=200
)

# Ingest all markdown files
def show_progress(current, total, filename):
    pct = (current / total) * 100
    print(f"\r[{pct:5.1f}%] {filename[:50]:50}", end="")

print("Ingesting documents...")
results = ingester.ingest_directory(
    directory="./data/markdown",
    pattern="*.md",
    recursive=True,
    progress_callback=show_progress
)

print(f"\n\nIngested {len(results)} documents")

# Show statistics
stats = ingester.get_collection_stats()
print(f"Total chunks: {stats['total_chunks']}")
print("\nDocument types:")
for doc_type, count in stats['document_type_distribution'].items():
    print(f"  {doc_type}: {count}")

# Search for specific content
print("\nSearching for 'cancer research'...")
results = ingester.search("cancer research", n_results=3)
for r in results:
    print(f"  - {r['metadata']['filename']}")
```
