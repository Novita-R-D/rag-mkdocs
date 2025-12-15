# Grant Schema Reference

The 31-column grant schema for the CRF extraction system.

## Core Table Schema

| # | Column | Type | Description |
|---|--------|------|-------------|
| 1 | `id` | TEXT | UUID primary key |
| 2 | `year` | INTEGER | Grant year (1977-2030) |
| 3 | `reference_id` | TEXT | Format: YY-NNNNNNNN (e.g., 24-12345678) |
| 4 | `application_name` | TEXT | Project/application title |
| 5 | `applicant_title` | TEXT | Dr, Prof, A/Prof, Mr, Ms |
| 6 | `applicant_first_name` | TEXT | Chief Investigator first name |
| 7 | `applicant_last_name` | TEXT | Chief Investigator last name |
| 8 | `career_status_early_career` | TEXT | "Yes" or "No" |
| 9 | `phone` | TEXT | Phone number |
| 10 | `mobile` | TEXT | Mobile number |
| 11 | `email` | TEXT | Email address |
| 12 | `administering_institution` | TEXT | Institution name (canonical) |
| 13 | `associate_investigators` | TEXT | Comma-separated names |
| 14 | `duration` | TEXT | "1 Year", "2 Year", "3 Year" |
| 15 | `research_category` | TEXT | Research category |
| 16 | `amount_funded_exc_gst` | REAL | Amount funded (AUD) |
| 17 | `discipline` | TEXT | Research discipline |
| 18 | `key_pillar` | TEXT | **SINGULAR**: Health, Education, or Welfare |
| 19 | `key_area` | TEXT | Specific research area |
| 20 | `summary_of_purpose` | TEXT | Project summary (2024-2026 only) |
| 21 | `acquittal_status` | TEXT | Acquittal status |
| 22 | `research_impact` | TEXT | Research impact/findings |
| 23 | `publications` | TEXT | Publications from grant |
| 24 | `impact_factor_rating` | TEXT | Journal impact ratings |
| 25 | `additional_breakthroughs` | TEXT | Other breakthroughs |
| 26 | `additional_revenue_yn` | TEXT | Additional revenue? Yes/No |
| 27 | `additional_revenue_amount` | REAL | Additional revenue (AUD) |
| 28 | `future_career_achievements` | TEXT | Career outcomes |
| 29 | `feature_project` | TEXT | Featured project status |
| 30 | `unnamed_29` | TEXT | Reserved |
| 31 | `unnamed_30` | TEXT | Reserved |

## Metadata Columns

| Column | Type | Description |
|--------|------|-------------|
| `significance` | TEXT | Research significance |
| `confidence_score` | REAL | LLM-reported confidence |
| `extraction_confidence` | REAL | Adjusted confidence after validation |
| `source_documents` | TEXT | JSON array of source doc IDs |
| `source_files` | TEXT | Comma-separated file paths |
| `validation_status` | TEXT | pending/approved/rejected/duplicate |
| `created_at` | TEXT | ISO timestamp |
| `updated_at` | TEXT | ISO timestamp |

## SQL Schema

```sql
CREATE TABLE grants (
    id TEXT PRIMARY KEY,
    year INTEGER,
    reference_id TEXT,
    application_name TEXT,
    applicant_title TEXT,
    applicant_first_name TEXT,
    applicant_last_name TEXT,
    career_status_early_career TEXT,
    phone TEXT,
    mobile TEXT,
    email TEXT,
    administering_institution TEXT,
    associate_investigators TEXT,
    duration TEXT,
    research_category TEXT,
    amount_funded_exc_gst REAL,
    discipline TEXT,
    key_pillar TEXT,
    key_area TEXT,
    summary_of_purpose TEXT,
    acquittal_status TEXT,
    research_impact TEXT,
    publications TEXT,
    impact_factor_rating TEXT,
    additional_breakthroughs TEXT,
    additional_revenue_yn TEXT,
    additional_revenue_amount REAL,
    future_career_achievements TEXT,
    feature_project TEXT,
    unnamed_29 TEXT,
    unnamed_30 TEXT,
    significance TEXT,
    confidence_score REAL,
    extraction_confidence REAL,
    source_documents TEXT,
    source_files TEXT,
    validation_status TEXT DEFAULT 'pending',
    created_at TEXT,
    updated_at TEXT
);

-- Indexes for common queries
CREATE INDEX idx_grants_reference_id ON grants(reference_id);
CREATE INDEX idx_grants_year ON grants(year);
CREATE INDEX idx_grants_last_name ON grants(applicant_last_name);
CREATE INDEX idx_grants_validation_status ON grants(validation_status);
```

## Field Validation Rules

### Required Fields (affect confidence)

| Field | Impact on Confidence |
|-------|---------------------|
| `applicant_last_name` | -15% if missing |
| `year` | -10% if missing |

### Validated Fields

| Field | Valid Values | Action |
|-------|--------------|--------|
| `key_pillar` | Health, Education, Welfare | Auto-fix if close match |
| `year` | 1977-2030 | -20% confidence if out of range |
| `amount_funded_exc_gst` | $1,000 - $500,000 | -5% if unusual |
| `career_status_early_career` | "Prof" should be "No" | Auto-correct |

## Field Sources by Document Type

| Document Type | Available Fields |
|---------------|------------------|
| **Grant Award Lists** | year, CI name, institution, project, amount |
| **Annual Acquittal Summary** | year, CI, institution, amount allocated, amount expended |
| **Individual Acquittal Form** | reference_id, CI, AIs, institution, amount, outcomes |
| **Final Report** | reference_id, CI, title, outcomes, publications |
| **Application Submission** | 95 columns (full applicant data) |
| **Board Summary** | reference_id, status updates |

## Python Dataclass

```python
@dataclass
class Grant:
    id: str = field(default_factory=lambda: str(uuid.uuid4()))
    year: Optional[int] = None
    reference_id: Optional[str] = None
    application_name: Optional[str] = None
    applicant_title: Optional[str] = None
    applicant_first_name: Optional[str] = None
    applicant_last_name: Optional[str] = None
    career_status_early_career: Optional[str] = None
    phone: Optional[str] = None
    mobile: Optional[str] = None
    email: Optional[str] = None
    administering_institution: Optional[str] = None
    associate_investigators: Optional[str] = None
    duration: Optional[str] = None
    research_category: Optional[str] = None
    amount_funded_exc_gst: Optional[float] = None
    discipline: Optional[str] = None
    key_pillar: Optional[str] = None
    key_area: Optional[str] = None
    summary_of_purpose: Optional[str] = None
    acquittal_status: Optional[str] = None
    research_impact: Optional[str] = None
    publications: Optional[str] = None
    impact_factor_rating: Optional[str] = None
    additional_breakthroughs: Optional[str] = None
    additional_revenue_yn: Optional[str] = None
    additional_revenue_amount: Optional[float] = None
    future_career_achievements: Optional[str] = None
    feature_project: Optional[str] = None
    unnamed_29: Optional[str] = None
    unnamed_30: Optional[str] = None
    significance: Optional[str] = None
    confidence_score: Optional[float] = None
    extraction_confidence: Optional[float] = None
    source_documents: Optional[str] = None
    source_files: Optional[str] = None
    validation_status: str = "pending"
    created_at: str = field(default_factory=lambda: datetime.now().isoformat())
    updated_at: str = field(default_factory=lambda: datetime.now().isoformat())
```

## CSV Export Format

The exported CSV maintains column order matching the Core Table:

```csv
year,reference_id,application_name,applicant_title,applicant_first_name,applicant_last_name,...
2024,24-12345678,Cancer Research,Dr,Jane,Smith,...
2023,23-87654321,Diabetes Study,Prof,John,Doe,...
```

## Reference ID Format

The reference ID follows the pattern: `YY-NNNNNNNN`

- `YY`: 2-digit year (e.g., 24 for 2024)
- `NNNNNNNN`: 8-digit sequence number

Examples:
- `24-12345678`
- `22-20669673`
- `19-00123456`

Regex pattern:
```python
r'(\d{2})-(\d{8})'  # Matches YY-NNNNNNNN
r'PROJECT\s+REFERENCE\s*#[:\s]*(\d+-?\d*)'  # Extracts from document
```
