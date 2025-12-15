# Deduplicator Module

`src/rag_extraction/deduplicator.py`

Identifies and manages duplicate grant records using multi-signal matching.

## Overview

The deduplicator:

- Uses blocking (year/name prefix) for efficient comparison
- Matches on multiple signals (reference ID, name, institution, amount, title)
- Calculates confidence levels for each duplicate pair
- Recommends actions (keep, merge, review)
- Supports automatic and human-in-the-loop deduplication

## Key Classes

### DuplicateConfidence Enum

```python
class DuplicateConfidence(Enum):
    EXACT = "exact"       # Reference ID match (1.0)
    HIGH = "high"         # Very likely (>0.95)
    MEDIUM = "medium"     # Probable (>0.85)
    LOW = "low"           # Possible (>0.70)
    UNLIKELY = "unlikely" # Probably not (<0.70)
```

### DuplicateCandidate

```python
@dataclass
class DuplicateCandidate:
    grant_a_id: str
    grant_b_id: str
    confidence: float              # 0.0-1.0
    confidence_level: DuplicateConfidence
    matching_signals: List[str]    # What matched
    recommended_action: str        # keep_a, keep_b, merge, review
```

### DeduplicationResult

```python
@dataclass
class DeduplicationResult:
    total_grants: int
    duplicate_pairs: List[DuplicateCandidate]
    exact_duplicates: int          # Count with EXACT confidence
    probable_duplicates: int       # HIGH + MEDIUM
    needs_review: int              # Pairs needing human review
    unique_grants: int             # Estimated unique count
```

## GrantDeduplicator Class

### Initialization

```python
from rag_extraction.deduplicator import GrantDeduplicator
from rag_extraction.database import Database

# With database
db = Database("./data/grants.db")
deduplicator = GrantDeduplicator(database=db)

# Standalone
deduplicator = GrantDeduplicator()

# Full configuration
deduplicator = GrantDeduplicator(
    database=db,
    name_similarity_threshold=0.85,
    title_similarity_threshold=0.80
)
```

### Finding Duplicates

```python
# From database
result = deduplicator.find_duplicates()

print(f"Total grants: {result.total_grants}")
print(f"Exact duplicates: {result.exact_duplicates}")
print(f"Probable duplicates: {result.probable_duplicates}")
print(f"Needs review: {result.needs_review}")
print(f"Estimated unique: {result.unique_grants}")

# From list of grants
grants = db.get_all_grants()
result = deduplicator.find_duplicates(grants, min_confidence=0.70)

# Process duplicate pairs
for dup in result.duplicate_pairs:
    print(f"\nDuplicate pair:")
    print(f"  Grant A: {dup.grant_a_id}")
    print(f"  Grant B: {dup.grant_b_id}")
    print(f"  Confidence: {dup.confidence:.2f} ({dup.confidence_level.value})")
    print(f"  Signals: {dup.matching_signals}")
    print(f"  Action: {dup.recommended_action}")
```

### Finding Duplicates for Single Grant

```python
# Check one grant against candidates
new_grant = Grant(
    year=2024,
    reference_id="24-12345678",
    applicant_first_name="John",
    applicant_last_name="Smith",
    administering_institution="University of Adelaide",
    amount_funded_exc_gst=50000.0
)

duplicates = deduplicator.find_duplicates_for_grant(
    grant=new_grant,
    candidates=None,  # Will query database for same year
    min_confidence=0.70
)

if duplicates:
    print(f"Found {len(duplicates)} potential duplicates")
    for dup in duplicates:
        print(f"  - {dup.grant_b_id}: {dup.confidence:.2f}")
```

### Comparing Two Grants

```python
# Direct comparison
candidate = deduplicator.compare_grants(grant_a, grant_b)

if candidate:
    print(f"Likely duplicates: {candidate.confidence:.2f}")
    print(f"Matched on: {candidate.matching_signals}")
else:
    print("Not duplicates")
```

### Merging Grants

```python
# Merge two grant records
merged = deduplicator.merge_grants(
    primary=grant_a,
    secondary=grant_b,
    prefer_primary=True  # Use primary values on conflict
)

# Merged grant has:
# - All fields from both (non-null takes precedence)
# - Combined source_files
# - Higher extraction_confidence
# - Updated timestamp
```

## Matching Signals

| Signal | Confidence | Description |
|--------|------------|-------------|
| `reference_id_exact` | 1.0 | Same reference ID |
| `researcher_year_institution_amount` | 0.95 | All 4 signals match |
| `researcher_year_amount` | 0.85 | Name + Year + Amount |
| `researcher_year_title` | 0.75 | Name + Year + Similar title |
| `researcher_year_only` | 0.65 | Just Name + Year |

### Name Matching

```python
# Names are normalized before comparison:
# 1. Remove titles (Dr., Prof., A/Prof., etc.)
# 2. Remove qualifications (PhD, MD, FRACP, etc.)
# 3. Lowercase and normalize whitespace
# 4. Compare using rapidfuzz.WRatio

"Dr. John Smith PhD" -> "john smith"
"Prof. J. Smith" -> "j smith"
```

### Amount Matching

```python
# Amounts within 2% are considered equal
AMOUNT_TOLERANCE = 0.02

# $50,000 matches $50,500 (1% difference)
# $50,000 does NOT match $52,000 (4% difference)
```

### Title Matching

```python
# Titles use token_sort_ratio for order-independence
# Threshold: 0.80 (80% similarity)

"Cancer Treatment Research" matches "Research on Cancer Treatment"
```

## Blocking Strategy

To avoid O(n²) comparisons, grants are grouped by:

1. **Year blocks**: Only compare grants from same year
2. **Name blocks**: Group by first letter of last name

```python
# Example: 1000 grants across 10 years
# Without blocking: 1000 × 999 / 2 = 499,500 comparisons
# With year blocking: ~100 × 99 / 2 × 10 = 49,500 comparisons
```

## Recommended Actions

| Confidence | Action | Description |
|------------|--------|-------------|
| EXACT | keep_more_complete | Keep the one with more data |
| HIGH/MEDIUM | merge | Combine both records |
| LOW | review | Human decision needed |

## Quick Deduplication

Fast reference ID deduplication:

```python
from rag_extraction.deduplicator import deduplicate_by_reference_id

unique_grants, removed_count = deduplicate_by_reference_id(grants)

print(f"Original: {len(grants)}")
print(f"Unique: {len(unique_grants)}")
print(f"Removed: {removed_count}")
```

## Usage Example

```python
from rag_extraction.deduplicator import GrantDeduplicator, deduplicate_by_reference_id
from rag_extraction.database import Database, Grant

# Initialize
db = Database("./data/grants.db")
deduplicator = GrantDeduplicator(database=db)

# Get all grants
grants = db.get_all_grants()
print(f"Total grants: {len(grants)}")

# Quick dedup by reference ID first
unique, removed = deduplicate_by_reference_id(grants)
print(f"After reference ID dedup: {len(unique)} (removed {removed})")

# Full deduplication analysis
result = deduplicator.find_duplicates(unique)

print(f"\nDeduplication Analysis:")
print(f"  Exact duplicates: {result.exact_duplicates}")
print(f"  Probable duplicates: {result.probable_duplicates}")
print(f"  Needs review: {result.needs_review}")
print(f"  Estimated unique: {result.unique_grants}")

# Handle exact duplicates automatically
for dup in result.duplicate_pairs:
    if dup.confidence_level.value == "exact":
        # Determine which to keep
        grant_a = db.get_grant(dup.grant_a_id)
        grant_b = db.get_grant(dup.grant_b_id)

        # Count non-null fields
        a_fields = sum(1 for v in vars(grant_a).values() if v is not None)
        b_fields = sum(1 for v in vars(grant_b).values() if v is not None)

        if a_fields >= b_fields:
            db.mark_grant_duplicate(dup.grant_b_id, dup.grant_a_id)
            print(f"Marked {dup.grant_b_id} as duplicate of {dup.grant_a_id}")
        else:
            db.mark_grant_duplicate(dup.grant_a_id, dup.grant_b_id)
            print(f"Marked {dup.grant_a_id} as duplicate of {dup.grant_b_id}")

# Queue uncertain pairs for review
for dup in result.duplicate_pairs:
    if dup.recommended_action == "review":
        print(f"\nNeeds review: {dup.grant_a_id} vs {dup.grant_b_id}")
        print(f"  Confidence: {dup.confidence:.2f}")
        print(f"  Signals: {dup.matching_signals}")
```
