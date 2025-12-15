# LLM Backends Module

`src/rag_extraction/llm_backends.py`

Abstract LLM backend supporting multiple providers: Google Gemini, Anthropic Claude, and Ollama.

## Overview

The LLM backends module provides:

- **Abstract Base Class**: `LLMBackend` defining the interface
- **3 Implementations**: GeminiBackend, ClaudeBackend, OllamaBackend
- **Factory Function**: `get_llm_backend()` for easy instantiation
- **Shared Prompts**: Extraction and classification prompt builders

## Class Hierarchy

```mermaid
classDiagram
    class LLMBackend {
        <<abstract>>
        +extract_fields(context, schema, doc_type)* ExtractionResult
        +classify_document(content)* ClassificationResult
        +calculate_confidence(extraction)* float
    }

    GeminiBackend --|> LLMBackend
    ClaudeBackend --|> LLMBackend
    OllamaBackend --|> LLMBackend
```

## Result Dataclasses

### ExtractionResult

```python
@dataclass
class ExtractionResult:
    fields: Dict[str, Any]    # Extracted field values
    confidence: float         # 0.0-1.0 confidence score
    raw_response: str         # Raw LLM response text
    model_used: str           # Model name used
    tokens_used: Optional[int] = None  # Token count (if available)
```

### ClassificationResult

```python
@dataclass
class ClassificationResult:
    document_type: str        # Document type string
    confidence: float         # 0.0-1.0 confidence
    raw_response: str         # Raw LLM response
```

## LLMBackend Abstract Class

### Interface Methods

```python
class LLMBackend(ABC):
    @abstractmethod
    def extract_fields(
        self,
        context: str,
        schema: Dict[str, Any],
        document_type: Optional[str] = None
    ) -> ExtractionResult:
        """Extract structured fields from document context"""
        pass

    @abstractmethod
    def classify_document(self, content: str) -> ClassificationResult:
        """Classify document type"""
        pass

    @abstractmethod
    def calculate_confidence(self, extraction: Dict[str, Any]) -> float:
        """Calculate confidence score for extraction"""
        pass
```

### Protected Helper Methods

```python
def _build_extraction_prompt(self, context, schema, doc_type) -> str:
    """Build prompt for field extraction"""

def _build_classification_prompt(self, content) -> str:
    """Build prompt for document classification"""

def _parse_json_response(self, response) -> Dict[str, Any]:
    """Parse JSON from LLM response, handling markdown blocks"""
```

## Backend Implementations

### GeminiBackend

Google's Gemini models via `google-generativeai`:

```python
from rag_extraction.llm_backends import GeminiBackend

# Initialize with API key from environment
backend = GeminiBackend()

# Or explicit API key and model
backend = GeminiBackend(
    api_key="your-api-key",
    model="gemini-2.5-flash"
)

# Check availability
if backend.is_available:
    result = backend.extract_fields(context, schema)
```

**Environment Variable**: `GEMINI_API_KEY` or `GOOGLE_API_KEY`

**Default Model**: `gemini-2.5-flash`

### ClaudeBackend

Anthropic's Claude models via `anthropic`:

```python
from rag_extraction.llm_backends import ClaudeBackend

backend = ClaudeBackend()

# Or explicit configuration
backend = ClaudeBackend(
    api_key="your-api-key",
    model="claude-sonnet-4-20250514"
)
```

**Environment Variable**: `ANTHROPIC_API_KEY`

**Default Model**: `claude-sonnet-4-20250514`

### OllamaBackend

Local models via Ollama server:

```python
from rag_extraction.llm_backends import OllamaBackend

backend = OllamaBackend()

# Or custom configuration
backend = OllamaBackend(
    model="llama3.1",
    base_url="http://localhost:11434"
)

# Check if Ollama is running
if backend.is_available:
    result = backend.classify_document(content)
```

**Default Model**: `llama3.1`

**Default URL**: `http://localhost:11434`

## Factory Function

Use `get_llm_backend()` for flexible backend creation:

```python
from rag_extraction.llm_backends import get_llm_backend

# By name
backend = get_llm_backend("gemini")
backend = get_llm_backend("claude")
backend = get_llm_backend("ollama")

# With custom model
backend = get_llm_backend("gemini", model="gemini-2.0-flash")

# With API key
backend = get_llm_backend("claude", api_key="sk-...")

# From config file
backend = get_llm_backend(config_path="config/llm_config.yaml")
```

## Grant Extraction Schema

The module exports `GRANT_EXTRACTION_SCHEMA` defining all extractable fields:

```python
GRANT_EXTRACTION_SCHEMA = {
    "year": "Grant year (4-digit integer)",
    "reference_id": "Grant reference ID (format: YY-NNNNNNNN)",
    "application_name": "Project/application title",
    "applicant_title": "Title (Dr, Prof, A/Prof, etc.)",
    "applicant_first_name": "Chief Investigator first name",
    "applicant_last_name": "Chief Investigator last name",
    "career_status_early_career": "Early career status (Yes/No)",
    "phone": "Phone number",
    "mobile": "Mobile number",
    "email": "Email address",
    "administering_institution": "Institution name",
    "associate_investigators": "Associate investigator names (comma-separated)",
    "duration": "Grant duration (1 Year/2 Year)",
    "research_category": "Research category",
    "amount_funded_exc_gst": "Amount funded excluding GST (numeric)",
    "discipline": "Research discipline",
    "key_pillar": "ONE of: Health, Education, Welfare",
    "key_area": "Specific research area",
    "summary_of_purpose": "Project summary (2024-2026 only)",
    "acquittal_status": "Acquittal status",
    "research_impact": "Research impact/findings summary",
    "publications": "Publications from grant",
    "significance": "Research significance"
}
```

## Confidence Calculation

All backends use the same confidence logic based on key field presence:

```python
def calculate_confidence(self, extraction: Dict[str, Any]) -> float:
    key_fields = [
        "year", "reference_id", "applicant_first_name",
        "applicant_last_name", "administering_institution",
        "amount_funded_exc_gst"
    ]

    filled = sum(1 for f in key_fields if extraction.get(f) is not None)
    base_confidence = filled / len(key_fields)

    # Boost for reference_id (strong identifier)
    if extraction.get("reference_id"):
        base_confidence = min(base_confidence + 0.15, 1.0)

    return round(base_confidence, 2)
```

## Usage Example

```python
from rag_extraction.llm_backends import get_llm_backend, GRANT_EXTRACTION_SCHEMA

# Initialize backend
backend = get_llm_backend("gemini")

# Classify a document
content = """
PROJECT REFERENCE #: 24-12345678
CHIEF INVESTIGATOR: Dr Jane Smith
TOTAL GRANT: $50,000
"""

classification = backend.classify_document(content)
print(f"Type: {classification.document_type}")
print(f"Confidence: {classification.confidence:.2f}")

# Extract fields
result = backend.extract_fields(
    context=content,
    schema=GRANT_EXTRACTION_SCHEMA,
    document_type=classification.document_type
)

print(f"Fields: {result.fields}")
print(f"Confidence: {result.confidence:.2f}")
```

## Configuration File

Example `config/llm_config.yaml`:

```yaml
backend: gemini  # or claude, ollama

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
