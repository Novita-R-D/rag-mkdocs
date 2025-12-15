# Database Module

`src/rag_extraction/database.py`

SQLite database ORM for storing grant records, researchers, institutions, and review queues.

## Overview

The database module provides:

- **5 Dataclasses**: Grant, Researcher, Institution, ReviewQueueItem, ExtractionFeedback
- **1 Manager Class**: Database (connection pooling, CRUD operations)
- **Schema**: Auto-initialized with indexes for common queries

## Dataclasses

### Grant

The core 31-column schema-compliant grant record:

```python
@dataclass
class Grant:
    id: str                           # UUID primary key
    year: Optional[int]               # Grant year (1977-2030)
    reference_id: Optional[str]       # Format: YY-NNNNNNNN
    application_name: Optional[str]   # Project title
    applicant_title: Optional[str]    # Dr, Prof, A/Prof
    applicant_first_name: Optional[str]
    applicant_last_name: Optional[str]
    career_status_early_career: Optional[str]  # Yes/No
    phone: Optional[str]
    mobile: Optional[str]
    email: Optional[str]
    administering_institution: Optional[str]
    associate_investigators: Optional[str]     # Comma-separated
    duration: Optional[str]                    # 1 Year/2 Year
    research_category: Optional[str]
    amount_funded_exc_gst: Optional[float]
    discipline: Optional[str]
    key_pillar: Optional[str]         # SINGULAR: Health/Education/Welfare
    key_area: Optional[str]
    summary_of_purpose: Optional[str] # 2024-2026 only
    acquittal_status: Optional[str]
    research_impact: Optional[str]
    publications: Optional[str]
    impact_factor_rating: Optional[str]
    additional_breakthroughs: Optional[str]
    additional_revenue_yn: Optional[str]
    additional_revenue_amount: Optional[float]
    future_career_achievements: Optional[str]
    feature_project: Optional[str]
    unnamed_29: Optional[str]         # Reserved
    unnamed_30: Optional[str]         # Reserved
    significance: Optional[str]
    confidence_score: Optional[float]
    extraction_confidence: Optional[float]
    source_documents: Optional[str]   # JSON array
    source_files: Optional[str]       # Comma-separated paths
    validation_status: Optional[str]  # pending/approved/rejected/duplicate
    created_at: str
    updated_at: str
```

### Researcher

Canonical researcher entity for entity resolution:

```python
@dataclass
class Researcher:
    id: str
    canonical_name: str
    orcid: Optional[str]
    email: Optional[str]
    created_at: str
```

### Institution

Canonical institution entity:

```python
@dataclass
class Institution:
    id: str
    canonical_name: str
    institution_type: Optional[str]  # university/hospital/research_institute
    created_at: str
```

### ReviewQueueItem

Human review queue entry:

```python
@dataclass
class ReviewQueueItem:
    id: str
    grant_id: Optional[str]
    extraction_confidence: float
    needs_fields: List[str]          # Fields needing attention
    review_reason: str               # low_confidence/entity_ambiguous/duplicate
    source_file: str
    status: str                      # pending/approved/rejected/edited
    reviewer_notes: Optional[str]
    created_at: str
    reviewed_at: Optional[str]
```

### ExtractionFeedback

Active learning feedback for improving extraction:

```python
@dataclass
class ExtractionFeedback:
    id: str
    grant_id: Optional[str]
    source_file: Optional[str]
    original_values: Dict[str, Any]
    corrected_values: Dict[str, Any]
    feedback_type: str               # correction/validation/rejection
    document_type: Optional[str]
    reviewer_id: Optional[str]
    created_at: datetime
```

## Database Class

### Initialization

```python
from rag_extraction.database import Database, Grant

# Auto-initializes schema
db = Database(db_path="data/grants.db", auto_init=True)

# Or manual initialization
db = Database(db_path="data/grants.db", auto_init=False)
db.init_schema()
```

### Grant Operations

```python
# Insert/Update
grant = Grant(
    year=2024,
    reference_id="24-12345678",
    applicant_first_name="John",
    applicant_last_name="Smith",
    amount_funded_exc_gst=50000.0
)
db.insert_grant(grant)
db.upsert_grant(grant)  # Insert or update

# Query
grant = db.get_grant(grant_id)
grants = db.get_grants_by_reference_id("24-12345678")
grants = db.get_grants_by_year(2024)
all_grants = db.get_all_grants()
pending = db.get_all_grants(status="pending")

# Update status
db.update_grant_status(grant_id, "approved")
db.approve_grant(grant_id)
db.mark_grant_duplicate(duplicate_id, primary_id)

# Counts
count = db.get_grant_count()
approved_count = db.get_approved_count()
```

### Review Queue Operations

```python
from rag_extraction.database import ReviewQueueItem

# Add to queue
item = ReviewQueueItem(
    grant_id=grant.id,
    extraction_confidence=0.65,
    needs_fields=["amount_funded_exc_gst"],
    review_reason="low_confidence",
    source_file="path/to/file.md"
)
db.add_to_review_queue(item)

# Query queue
pending = db.get_pending_reviews(limit=50)
all_items = db.get_review_queue(status="pending", limit=100)
item = db.get_review_item(item_id)

# Update
db.update_review_status(item_id, "approved", notes="Verified correct")

# Bulk operations
count = db.bulk_approve_high_confidence(threshold=0.95)
db.reset_review_queue()
```

### Statistics

```python
# Basic stats
stats = db.get_stats()
# {
#   "total_grants": 500,
#   "pending_grants": 100,
#   "approved_grants": 350,
#   "pending_reviews": 50,
#   "researchers": 200,
#   "institutions": 15,
#   "feedback_count": 25
# }

# Comprehensive stats with distribution
stats = db.get_statistics()
# Includes: confidence_distribution, by_year, approved, rejected
```

## Schema SQL

Key indexes for performance:

```sql
CREATE INDEX idx_grants_reference_id ON grants(reference_id);
CREATE INDEX idx_grants_year ON grants(year);
CREATE INDEX idx_grants_last_name ON grants(applicant_last_name);
CREATE INDEX idx_grants_validation_status ON grants(validation_status);
CREATE INDEX idx_review_queue_status ON review_queue(status);
CREATE INDEX idx_researcher_variants ON researcher_name_variants(variant);
CREATE INDEX idx_institution_variants ON institution_name_variants(variant);
```

## Usage Example

```python
from rag_extraction.database import init_database, get_session, Grant

# Initialize (creates tables if not exist)
db = init_database("data/my_grants.db")

# Or get existing session
db = get_session()

# Insert a grant
grant = Grant(
    year=2024,
    reference_id="24-12345678",
    applicant_first_name="Jane",
    applicant_last_name="Doe",
    administering_institution="University of Adelaide",
    amount_funded_exc_gst=75000.0,
    key_pillar="Health",
    confidence_score=0.92
)

db.insert_grant(grant)

# Query and update
retrieved = db.get_grant(grant.id)
db.approve_grant(grant.id)

# Get statistics
print(db.get_stats())
```
