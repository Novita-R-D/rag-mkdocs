# Field Extractor Module

`src/rag_extraction/field_extractor.py`

RAG-based field extraction from grant documents using LLM.

## Overview

The field extractor:

1. Classifies the document type
2. Retrieves relevant chunks from ChromaDB
3. Builds context with type-specific hints
4. Calls LLM for structured extraction
5. Validates and scores confidence
6. Routes low-confidence to review queue

## Key Classes

### ExtractionContext

Context assembled for LLM extraction:

```python
@dataclass
class ExtractionContext:
    document_id: str
    document_type: DocumentType
    source_file: str
    chunks: List[str]              # Retrieved text chunks
    chunk_ids: List[str]           # ChromaDB chunk IDs
    relevance_scores: List[float]  # Similarity scores (0-1)
```

### FieldExtractionResult

Result from field extraction:

```python
@dataclass
class FieldExtractionResult:
    grant: Grant                      # Extracted Grant object
    confidence: float                 # Overall confidence (0-1)
    extraction_context: ExtractionContext
    raw_llm_response: str             # Raw LLM output
    warnings: List[str]               # Validation warnings
    needs_review: bool                # Should go to review queue?
    review_reason: Optional[str]      # Why review needed
```

## FieldExtractor Class

### Initialization

```python
from rag_extraction.field_extractor import FieldExtractor
from rag_extraction.llm_backends import get_llm_backend

# With default LLM backend
extractor = FieldExtractor()

# With specific backend
llm = get_llm_backend("gemini")
extractor = FieldExtractor(llm_backend=llm)

# Full configuration
extractor = FieldExtractor(
    llm_backend=llm,
    chroma_persist_dir="./data/chroma",
    collection_name="crf_grants",
    embedding_model="sentence-transformers/all-MiniLM-L6-v2",
    min_confidence_auto=0.85,    # Auto-approve above this
    min_confidence_review=0.50   # Reject below this
)
```

### Configuration Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `llm_backend` | None (creates Gemini) | LLM backend to use |
| `chroma_client` | None | Existing ChromaDB client |
| `chroma_persist_dir` | "data/chroma_rag" | ChromaDB directory |
| `collection_name` | "crf_grants" | Collection name |
| `embedding_model` | "all-MiniLM-L6-v2" | Sentence transformer |
| `min_confidence_auto` | 0.85 | Auto-approve threshold |
| `min_confidence_review` | 0.50 | Minimum for review |

### Extracting from Documents

```python
# Extract from document content
results = extractor.extract_from_document(
    content=document_text,
    filename="Smith_Acquittal.md",
    n_chunks=5
)

for result in results:
    print(f"Grant: {result.grant.applicant_last_name}")
    print(f"Confidence: {result.confidence:.2f}")
    print(f"Needs review: {result.needs_review}")

    if result.warnings:
        print(f"Warnings: {result.warnings}")
```

### Retrieving Context

```python
# Get relevant chunks for a query
context = extractor.retrieve_context(
    query="cancer research Smith 2024",
    source_file="optional/filter.md",
    n_results=5
)

print(f"Document type: {context.document_type.value}")
print(f"Chunks retrieved: {len(context.chunks)}")

for i, (chunk, score) in enumerate(zip(context.chunks, context.relevance_scores)):
    print(f"\nChunk {i} (relevance: {score:.3f}):")
    print(chunk[:200] + "...")
```

### Extracting from Context

```python
# Manual context creation
context = ExtractionContext(
    document_id="custom-id",
    document_type=DocumentType.INDIVIDUAL_ACQUITTAL_FORM,
    source_file="test.md",
    chunks=["chunk1 content...", "chunk2 content..."],
    chunk_ids=["id1", "id2"],
    relevance_scores=[0.95, 0.87]
)

result = extractor.extract_from_context(
    context=context,
    additional_context="Year: 2024"  # Extra info to include
)
```

## Multi-Grant Documents

Documents like Grant Award Lists contain multiple grants:

```python
content = open("1985.md").read()
results = extractor.extract_from_document(content, "1985.md")

print(f"Found {len(results)} grants in document")

for i, result in enumerate(results):
    grant = result.grant
    print(f"\n{i+1}. {grant.applicant_last_name}")
    print(f"   Amount: ${grant.amount_funded_exc_gst:,.0f}" if grant.amount_funded_exc_gst else "   Amount: N/A")
    print(f"   Confidence: {result.confidence:.2f}")
```

### Section Splitting

Multi-grant documents are split based on type:

| Document Type | Split Pattern |
|---------------|---------------|
| GRANT_AWARD_LIST | Table rows starting with name |
| ANNUAL_ACQUITTAL_SUMMARY | Table rows |
| APPLICATION_SUBMISSION | `Application ID:` or `---` |
| BOARD_SUMMARY | `PROJECT REFERENCE #:` or numbered sections |

## Field Validation

The extractor validates extracted fields:

### Validation Checks

1. **Required Fields**: `applicant_last_name` presence (-0.15 confidence)
2. **Year**: Must be present (-0.10) and in range 1977-2030 (-0.20)
3. **key_pillar**: Must be "Health", "Education", or "Welfare" (-0.10)
4. **Amount**: Flags unusual values <$1000 or >$500,000 (-0.05)
5. **Early Career**: Fixes "Prof" marked as early career

### Confidence Adjustment

```python
# Example validation flow
initial_confidence = 0.82

# Check for missing last name
if not grant.applicant_last_name:
    confidence -= 0.15  # Now 0.67

# Check year range
if grant.year < 1977 or grant.year > 2030:
    confidence -= 0.20  # Would be 0.62

# Invalid key_pillar
if grant.key_pillar not in ["Health", "Education", "Welfare"]:
    confidence -= 0.10  # Would be 0.72

# Final: max(0.0, min(1.0, confidence))
```

## Review Routing

Based on final confidence:

| Confidence | Status | Action |
|------------|--------|--------|
| >= 0.85 | auto_approved | No review needed |
| 0.50 - 0.85 | pending | Optional review |
| < 0.50 | pending | Required review |

```python
result = extractor.extract_from_document(content, filename)

if result.needs_review:
    print(f"Review needed: {result.review_reason}")
    # low_confidence, medium_confidence, no_context, no_extraction

    # Add to review queue
    from rag_extraction.database import Database, ReviewQueueItem

    db = Database()
    item = ReviewQueueItem(
        grant_id=result.grant.id,
        extraction_confidence=result.confidence,
        needs_fields=result.warnings,
        review_reason=result.review_reason,
        source_file=result.extraction_context.source_file
    )
    db.add_to_review_queue(item)
```

## Usage Example

```python
from rag_extraction.field_extractor import FieldExtractor
from rag_extraction.llm_backends import get_llm_backend
from rag_extraction.database import Database

# Initialize
llm = get_llm_backend("gemini")
extractor = FieldExtractor(
    llm_backend=llm,
    chroma_persist_dir="./data/chroma",
    collection_name="crf_grants"
)
db = Database("./data/grants.db")

# Sample document
content = """
PROJECT REFERENCE #: 24-12345678

CHIEF INVESTIGATOR: Dr Jane Smith

ADMINISTERING INSTITUTION: University of Adelaide

PROJECT TITLE: Novel Cancer Immunotherapy Research

TOTAL GRANT: $75,000

RESEARCH OUTCOMES:
Our research demonstrated promising results in laboratory testing.
Published 3 peer-reviewed papers in high-impact journals.
"""

# Extract
results = extractor.extract_from_document(content, "Smith_Acquittal_2024.md")

for result in results:
    grant = result.grant
    print(f"Extracted Grant:")
    print(f"  Reference: {grant.reference_id}")
    print(f"  CI: {grant.applicant_first_name} {grant.applicant_last_name}")
    print(f"  Institution: {grant.administering_institution}")
    print(f"  Amount: ${grant.amount_funded_exc_gst:,.0f}" if grant.amount_funded_exc_gst else "  Amount: N/A")
    print(f"  Confidence: {result.confidence:.2f}")

    if result.warnings:
        print(f"  Warnings: {result.warnings}")

    # Save to database
    db.upsert_grant(grant)

    # Queue for review if needed
    if result.needs_review:
        print(f"  -> Queued for review: {result.review_reason}")
```
