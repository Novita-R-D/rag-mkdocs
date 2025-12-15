# Document Classifier Module

`src/rag_extraction/document_classifier.py`

Multi-strategy document type classification for CRF grant documents.

## Overview

The classifier identifies 7 document types using a 3-tier strategy:

1. **Filename patterns** (fastest, 0.90 confidence)
2. **Content regex patterns** (medium, 0.70-0.95 confidence)
3. **LLM fallback** (slowest, variable confidence)

## Document Types

```python
class DocumentType(Enum):
    GRANT_AWARD_LIST = "grant_award_list"           # 1977-2000s
    ANNUAL_ACQUITTAL_SUMMARY = "annual_acquittal_summary"  # 2001-2005
    INDIVIDUAL_ACQUITTAL_FORM = "individual_acquittal_form"
    FINAL_REPORT = "final_report"
    APPLICATION_SUBMISSION = "application_submission"   # 2021-2023
    BOARD_SUMMARY = "board_summary"
    UNKNOWN = "unknown"
```

| Type | Era | Key Indicator | Amount Column |
|------|-----|---------------|---------------|
| Grant Award Lists | 1977-2000s | Year.md files | AMOUNT RECOMMENDED |
| Annual Acquittal Summary | 2001-2005 | Excel-converted | Grant Allocated |
| Individual Acquittal Form | Various | PROJECT REFERENCE # | TOTAL GRANT |
| Final Report | Various | Final Report.md | None |
| Application Submission | 2021-2023 | 95 columns | None (requested) |
| Board Summary | Various | Board meeting | None |

## ClassificationResult

```python
@dataclass
class ClassificationResult:
    document_type: DocumentType
    confidence: float          # 0.0-1.0
    method: str                # 'filename', 'content_regex', 'llm'
    matched_pattern: Optional[str] = None
```

## DocumentClassifier Class

### Initialization

```python
from rag_extraction.document_classifier import DocumentClassifier

# Without LLM fallback (regex only)
classifier = DocumentClassifier(use_llm_fallback=False)

# With LLM fallback
from rag_extraction.llm_backends import get_llm_backend

llm = get_llm_backend("gemini")
classifier = DocumentClassifier(
    llm_backend=llm,
    use_llm_fallback=True
)
```

### Basic Classification

```python
# Classify by filename
result = classifier.classify(content="", filename="1985.md")
print(f"Type: {result.document_type.value}")  # grant_award_list
print(f"Confidence: {result.confidence}")     # 0.90
print(f"Method: {result.method}")             # filename

# Classify by content
content = """
PROJECT REFERENCE #: 22-20669673
CHIEF INVESTIGATOR: Dr John Smith
TOTAL GRANT: $50,000
"""
result = classifier.classify(content=content)
print(f"Type: {result.document_type.value}")  # individual_acquittal_form
print(f"Confidence: {result.confidence}")     # 0.90
print(f"Method: {result.method}")             # content_regex

# Both filename and content
result = classifier.classify(
    content=content,
    filename="Smith_Acquittal.md",
    min_confidence=0.6
)
```

### Batch Classification

```python
documents = [
    ("content1...", "1985.md"),
    ("content2...", "Smith_Acquittal.md"),
    ("content3...", "report.md"),
]

results = classifier.classify_batch(documents, min_confidence=0.6)

for (content, filename), result in zip(documents, results):
    print(f"{filename}: {result.document_type.value} ({result.confidence:.2f})")
```

### Extraction Hints

Get type-specific extraction guidance:

```python
hints = classifier.get_extraction_hints(DocumentType.INDIVIDUAL_ACQUITTAL_FORM)

print(f"Method: {hints['extraction_method']}")
# form_field_extraction

print(f"Multi-grant: {hints['multi_grant']}")
# False

print(f"Amount column: {hints['amount_column']}")
# TOTAL GRANT

print(f"Priority fields: {hints['priority_fields']}")
# ['reference_id', 'applicant_first_name', 'applicant_last_name', ...]

print(f"Field patterns: {hints['field_patterns']}")
# {
#   'reference_id': r'PROJECT\s+REFERENCE\s*#[:\s]*(\d+-?\d*)',
#   'chief_investigator': r'CHIEF\s+INVESTIGATOR[:\s]*(.+?)(?:\n|$)',
#   'amount': r'TOTAL\s+GRANT[:\s]*\$?\s*([\d,]+)',
#   ...
# }
```

## Filename Patterns

Patterns matched against filename stem (no extension):

| Type | Pattern Examples |
|------|------------------|
| GRANT_AWARD_LIST | `^(19[789]\d\|200[0-9])$`, `\d{4}_grants` |
| ANNUAL_ACQUITTAL_SUMMARY | `\d{4}-\d{2}_[Aa]cquittal.*[Rr]esearch` |
| INDIVIDUAL_ACQUITTAL_FORM | `\d+_.*[Aa]cquittal`, `CRF-BRD.*[Aa]cquittal` |
| FINAL_REPORT | `[Ff]inal.*[Rr]eport`, `CRF.*grant.*\d+.*[Rr]eport` |
| APPLICATION_SUBMISSION | `GRANTS_submissions.*grant-application` |
| BOARD_SUMMARY | `CRF-BRD-\d{6}(?!.*[Aa]cquittal)` |

## Content Patterns

Patterns searched in first 5000 characters:

| Type | Pattern Examples |
|------|------------------|
| GRANT_AWARD_LIST | `AMOUNT\s+RECOMMENDED`, `C\.?I\.?\s*\|` |
| ANNUAL_ACQUITTAL_SUMMARY | `Grant\s+Allocated`, `Amount\s+Expended` |
| INDIVIDUAL_ACQUITTAL_FORM | `PROJECT\s+REFERENCE\s*#`, `TOTAL\s+GRANT` |
| FINAL_REPORT | `Final\s+Report`, `Key\s+Project\s+Outcomes` |
| APPLICATION_SUBMISSION | `Application\s+ID`, `Submission\s+Date` |
| BOARD_SUMMARY | `Board\s+Meeting`, `Agenda\s+Item` |

## Confidence Thresholds

| Method | Typical Confidence |
|--------|-------------------|
| Filename match | 0.90 |
| Content match (2 patterns) | 0.70 |
| Content match (3+ patterns) | 0.85-0.95 |
| LLM classification | Variable (0.0-1.0) |

## Extraction Hints by Type

### GRANT_AWARD_LIST

```python
{
    "priority_fields": ["year", "applicant_first_name", "applicant_last_name",
                       "administering_institution", "application_name",
                       "amount_funded_exc_gst"],
    "extraction_method": "table_parsing",
    "multi_grant": True,
    "amount_column": "AMOUNT RECOMMENDED"
}
```

### INDIVIDUAL_ACQUITTAL_FORM

```python
{
    "priority_fields": ["reference_id", "applicant_first_name", "applicant_last_name",
                       "administering_institution", "associate_investigators",
                       "amount_funded_exc_gst", "acquittal_status",
                       "research_impact", "publications"],
    "extraction_method": "form_field_extraction",
    "multi_grant": False,
    "amount_column": "TOTAL GRANT"
}
```

### APPLICATION_SUBMISSION

```python
{
    "priority_fields": ["year", "applicant_title", "applicant_first_name",
                       "applicant_last_name", "career_status_early_career",
                       "phone", "email", "administering_institution",
                       "application_name", "associate_investigators",
                       "duration", "research_category", "discipline",
                       "key_pillar", "key_area", "significance"],
    "extraction_method": "column_mapping",
    "multi_grant": True,
    "amount_column": None  # Applications have requested, not funded
}
```

## Usage Example

```python
from rag_extraction.document_classifier import DocumentClassifier, DocumentType
from rag_extraction.llm_backends import get_llm_backend

# Create classifier with LLM fallback
llm = get_llm_backend("gemini")
classifier = DocumentClassifier(llm_backend=llm, use_llm_fallback=True)

# Test classification
test_files = [
    ("", "1985.md"),
    ("", "2001-02_Acquittal_of_Research_Projects.md"),
    ("PROJECT REFERENCE #: 24-12345678\nCHIEF INVESTIGATOR: Dr Smith\nTOTAL GRANT: $50,000", "unknown.md"),
]

print("Classification Results:")
print("-" * 60)

for content, filename in test_files:
    result = classifier.classify(content, filename)

    print(f"File: {filename}")
    print(f"  Type: {result.document_type.value}")
    print(f"  Confidence: {result.confidence:.2f}")
    print(f"  Method: {result.method}")
    if result.matched_pattern:
        print(f"  Pattern: {result.matched_pattern[:50]}...")

    # Get extraction hints
    hints = classifier.get_extraction_hints(result.document_type)
    print(f"  Extraction: {hints['extraction_method']}")
    print(f"  Multi-grant: {hints['multi_grant']}")
    print()
```
