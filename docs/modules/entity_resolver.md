# Entity Resolver Module

`src/rag_extraction/entity_resolver.py`

Resolves and links entities (researchers, institutions) across documents using fuzzy matching.

## Overview

The entity resolver:

- Cleans and normalizes names (removes titles, qualifications)
- Matches researchers using multiple signals (reference ID, year, institution)
- Normalizes institutions to canonical names
- Integrates with Neo4j knowledge graph (optional)
- Loads ground truth from Airtable exports

## Key Classes

### MatchConfidence Enum

```python
class MatchConfidence(Enum):
    HIGH = "high"        # >= 0.95
    MEDIUM = "medium"    # >= 0.85
    LOW = "low"          # >= 0.70
    UNCERTAIN = "uncertain"  # < 0.70
```

### ResearcherMatch

```python
@dataclass
class ResearcherMatch:
    query_name: str                    # Original input name
    matched_name: Optional[str]        # Resolved canonical name
    researcher_id: Optional[str]       # ID if matched to known entity
    confidence: float                  # 0.0-1.0
    confidence_level: MatchConfidence
    matching_signals: List[str]        # How match was made
    alternatives: List[Tuple[str, float]]  # Other possible matches
```

### InstitutionMatch

```python
@dataclass
class InstitutionMatch:
    query_name: str
    canonical_name: Optional[str]
    institution_id: Optional[str]
    confidence: float
    confidence_level: MatchConfidence
```

### EntityResolutionResult

```python
@dataclass
class EntityResolutionResult:
    researcher_match: ResearcherMatch
    institution_match: InstitutionMatch
    associate_matches: List[ResearcherMatch]
    needs_review: bool
    review_reasons: List[str]
```

## EntityResolver Class

### Initialization

```python
from rag_extraction.entity_resolver import EntityResolver

# Basic initialization
resolver = EntityResolver()

# With Neo4j graph
from rag_extraction.neo4j_graph import Neo4jKnowledgeGraph

graph = Neo4jKnowledgeGraph(
    uri="bolt://localhost:7687",
    user="neo4j",
    password="password"
)
resolver = EntityResolver(neo4j_graph=graph)

# Full configuration
resolver = EntityResolver(
    neo4j_graph=graph,
    researcher_threshold=0.85,    # Minimum for match
    institution_threshold=0.80,
    use_cache=True
)
```

### Loading Ground Truth

Load canonical entities from Airtable exports:

```python
# Load from Airtable directory
stats = resolver.load_ground_truth("/path/to/airtable")
print(f"Loaded {stats['researchers']} researchers")
print(f"Loaded {stats['institutions']} institutions")
print(f"Loaded {stats['aliases']} aliases")

# Check if loaded
if resolver.is_ground_truth_loaded():
    print("Ground truth ready")
```

### Resolving Researchers

```python
# Basic resolution
match = resolver.resolve_researcher("Dr. John Smith")
print(f"Matched: {match.matched_name}")
print(f"Confidence: {match.confidence:.2f} ({match.confidence_level.value})")
print(f"Signals: {match.matching_signals}")

# With context for better matching
match = resolver.resolve_researcher(
    name="Dr. John Smith",
    year=2024,
    institution="University of Adelaide",
    reference_id="24-12345678"
)

# Check for alternatives
if match.alternatives:
    print("Possible alternatives:")
    for alt_name, alt_score in match.alternatives:
        print(f"  - {alt_name}: {alt_score:.2f}")
```

### Resolving Institutions

```python
# Institution normalization
match = resolver.resolve_institution("adelaide uni")
print(f"Canonical: {match.canonical_name}")  # "University of Adelaide"
print(f"Confidence: {match.confidence:.2f}")

# Common aliases handled automatically
resolver.resolve_institution("SAHMRI")  # -> "SAHMRI"
resolver.resolve_institution("SA Health and Medical Research Institute")  # -> "SAHMRI"
resolver.resolve_institution("RAH")  # -> "Royal Adelaide Hospital"
```

### Resolving Associates

```python
# Parse and resolve comma-separated list
matches = resolver.resolve_associates(
    associates_str="Jane Doe, Bob Johnson, Mary Williams",
    year=2024,
    institution="University of Adelaide"
)

for match in matches:
    print(f"{match.query_name} -> {match.matched_name} ({match.confidence:.2f})")
```

### Full Grant Resolution

```python
result = resolver.resolve_grant_entities(
    chief_investigator="Dr. John Smith",
    institution="adelaide uni",
    year=2024,
    reference_id="24-12345678",
    associates="Jane Doe, Bob Johnson"
)

print(f"CI: {result.researcher_match.matched_name}")
print(f"Institution: {result.institution_match.canonical_name}")
print(f"Associates: {[a.matched_name for a in result.associate_matches]}")

if result.needs_review:
    print(f"Review needed: {result.review_reasons}")
```

## Matching Strategies

Resolution tries multiple strategies in order:

| Strategy | Confidence | Signals |
|----------|------------|---------|
| Reference ID + Graph lookup | 0.95 | `reference_id_match:24-12345678` |
| Name + Year + Institution | 0.85 × name_sim | `name_year_institution:2024:Adelaide` |
| Name + Year | 0.75 × name_sim | `name_year:2024` |
| Fuzzy name match | variable | `fuzzy_name_match` |
| New researcher | 1.00 | `new_researcher` |

## Institution Aliases

Built-in institution normalization:

```python
CORE_INSTITUTION_ALIASES = {
    # University of Adelaide
    "adelaide uni": "University of Adelaide",
    "the university of adelaide": "University of Adelaide",
    "ua": "University of Adelaide",

    # University of South Australia
    "unisa": "University of South Australia",

    # Flinders
    "flinders": "Flinders University",
    "flinders uni": "Flinders University",

    # SAHMRI
    "sahmri": "SAHMRI",
    "sa health and medical research institute": "SAHMRI",

    # Hospitals
    "rah": "Royal Adelaide Hospital",
    "wch": "Women's and Children's Hospital",
    "qeii": "Queen Elizabeth Hospital",

    # Historical mappings
    "adelaide children's hospital": "Women's and Children's Hospital",
}
```

## Registering New Entities

```python
# Register new researcher
researcher_id = resolver.register_researcher(
    name="New Researcher",
    email="new.researcher@uni.edu.au",
    orcid="0000-0001-2345-6789"
)

# Register new institution
institution_id = resolver.register_institution(
    name="New Research Institute",
    institution_type="research_institute"
)
```

## Statistics

```python
stats = resolver.get_stats()
print(f"Known researchers: {stats['known_researchers']}")
print(f"Known institutions: {stats['known_institutions']}")
print(f"Cached researcher lookups: {stats['cached_researcher_resolutions']}")
print(f"Cached institution lookups: {stats['cached_institution_resolutions']}")
```

## Usage Example

```python
from rag_extraction.entity_resolver import EntityResolver

# Initialize and load ground truth
resolver = EntityResolver(
    researcher_threshold=0.85,
    institution_threshold=0.80
)
resolver.load_ground_truth("./data/airtable")

# Example grant data
grant_data = {
    "chief_investigator": "Prof. John Smith PhD",
    "institution": "Uni Adelaide",
    "year": 2024,
    "reference_id": "24-12345678",
    "associates": "Jane Doe, Bob Johnson"
}

# Resolve all entities
result = resolver.resolve_grant_entities(
    chief_investigator=grant_data["chief_investigator"],
    institution=grant_data["institution"],
    year=grant_data["year"],
    reference_id=grant_data["reference_id"],
    associates=grant_data["associates"]
)

# Check results
print("Entity Resolution Results:")
print(f"  CI: {grant_data['chief_investigator']}")
print(f"    -> {result.researcher_match.matched_name}")
print(f"    Confidence: {result.researcher_match.confidence:.2f}")
print(f"    Signals: {result.researcher_match.matching_signals}")

print(f"\n  Institution: {grant_data['institution']}")
print(f"    -> {result.institution_match.canonical_name}")
print(f"    Confidence: {result.institution_match.confidence:.2f}")

print(f"\n  Associates:")
for assoc in result.associate_matches:
    print(f"    - {assoc.query_name} -> {assoc.matched_name}")

if result.needs_review:
    print(f"\n  NEEDS REVIEW: {result.review_reasons}")
```
