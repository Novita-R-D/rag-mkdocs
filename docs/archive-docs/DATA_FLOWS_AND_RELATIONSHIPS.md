# CRF Data Flows and Relationships

**Purpose:** Visual and textual mapping of all data flows, dependencies, and relationships in the CRF grants system

---

## DATA FLOW DIAGRAM

### Overall System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          RAW DATA SOURCES                           │
│                         (NEVER MODIFIED)                            │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ├─── Excel Files (32 files, 2008-2026)
                 │    └─> Grant submissions, budgets, outcomes
                 │
                 ├─── Word Docs (317 files)
                 │    └─> Acquittal reports, impact statements
                 │
                 ├─── PDF Files (517 files, 1973-2025)
                 │    └─> Historical documents, scanned reports
                 │
                 └─── OCR Processed (191 markdown files)
                      └─> Text extraction from scanned PDFs
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      INGESTION LAYER                                │
│              (Pipeline scripts: ingestion/*.py)                     │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ├─── comprehensive_fuzzy_ingester.py
                 │    └─> Handles inconsistent Excel formats
                 │    └─> Fuzzy column matching
                 │    └─> Entity detection (names, IDs, amounts)
                 │
                 ├─── data_importer.py
                 │    └─> Structured data import
                 │    └─> Schema validation
                 │
                 └─── crf_cli.py
                      └─> Command-line interface
                      └─> Manual data entry
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   CORE TABLE (SINGLE SOURCE OF TRUTH)               │
│        CRF_GRANTS_CORE_TABLE_SCHEMA_COMPLIANT.csv                   │
│                     522 grants × 54 fields                          │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ├─> Reference ID (PRIMARY KEY)
                 ├─> Year, Researcher Names, Project Details
                 ├─> Financial Data (CRITICAL ACCURACY)
                 ├─> Institutions, Categories
                 └─> Source Provenance (which files)
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      ENRICHMENT LAYER                               │
│              (Pipeline scripts: pipeline/*.py)                      │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ├─── 01_entity_resolution.py
                 │    └─> Deduplicate researchers
                 │    └─> Merge variant names
                 │    └─> Create canonical researcher IDs
                 │    │
                 │    ▼
                 │    RESEARCHER_MASTER_LIST (384 unique)
                 │
                 ├─── 04_local_enrichment.py
                 │    └─> ORCID lookup via OpenAlex API
                 │    └─> Email extraction
                 │    └─> Affiliation enrichment
                 │    │
                 │    ▼
                 │    RESEARCHER_ENRICHMENT_RESULTS_UPDATED.csv
                 │
                 ├─── real_enrichment_engine.py (VECTOR DATABASE)
                 │    │
                 │    ├─> Load OCR docs → ChromaDB (191 documents)
                 │    │   └─> Generate embeddings (384-D vectors)
                 │    │   └─> Persist to chroma_db/ (470MB)
                 │    │
                 │    ├─> For each grant:
                 │    │   ├─> Build semantic query
                 │    │   │   └─> Researcher name + Reference ID + Summary
                 │    │   ├─> Search top 5 related OCR docs
                 │    │   ├─> Extract publications:
                 │    │   │   ├─> DOI pattern matching
                 │    │   │   ├─> PMID extraction
                 │    │   │   └─> Citation parsing
                 │    │   └─> Rank by confidence
                 │    │
                 │    ▼
                 │    REAL_ENRICHMENT_RESULTS.csv (522 rows)
                 │    REAL_ENRICHMENT_RESULTS_detailed.json
                 │
                 └─── 06_quality_controlled_enrichment.py
                      └─> Data completeness scoring
                      └─> Tier assignment (Platinum/Gold/Silver/Bronze/Basic)
                      └─> Validation checks
                      │
                      ▼
                      CRF_GRANTS_CORE_TABLE_ENRICHED.csv
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      OUTPUT LAYER                                   │
│                  (Reports, Exports, Analytics)                      │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ├─> FINAL_STATISTICS_REPORT.txt
                 ├─> VALIDATION_REPORT.txt
                 ├─> Annual Funding Reports
                 ├─> Researcher Dashboards
                 └─> Publication Impact Metrics
```

---

## DATA RELATIONSHIPS

### Entity Relationship Diagram

```
┌──────────────────┐
│      GRANT       │ ◄──────┐
├──────────────────┤        │
│ Reference ID (PK)│        │ 1
│ Year             │        │
│ Application Name │        │
│ Amount (exc GST) │        │ Has
│ Amount (inc GST) │        │
│ Funding Status   │        │
│ Duration         │        │
└────┬─────────────┘        │
     │                      │
     │ 1                    │
     │                      │
     │ Led by            ┌──┴───────────────┐
     │                   │   RESEARCHER     │
     │                   ├──────────────────┤
     │         ┌────────►│ Full Name (PK)   │◄─────────┐
     │         │         │ ORCID            │          │
     │         │         │ Email            │          │
     │         │         │ Affiliation      │          │
     │         │         │ H-index          │          │
     │         │         └──────────────────┘          │
     │         │                                        │ N
     │         │                                        │
     │         │ N                                      │ Authored
     │         │ Assisted by                            │
     │         │ (Associate Investigators)              │
     ▼         │                                        │
┌────────────────┐                              ┌───────┴──────────┐
│ RESEARCHER_AI  │                              │   PUBLICATION    │
│ (Link Table)   │                              ├──────────────────┤
├────────────────┤                              │ DOI (PK)         │
│ Grant Ref (FK) │                              │ Title            │
│ Researcher (FK)│                              │ Journal          │
│ Role           │                              │ Year             │
└────────────────┘                              │ Authors          │
                                                │ PMID             │
                                                │ Citation Count   │
                                                └──────────────────┘
                                                        ▲
                                                        │
                                                        │ N
                                                        │
                                                        │ Resulted from
                                                        │
                                                        │ 1
                                                        │
                                                ┌───────┴──────────┐
                                                │GRANT_PUBLICATION │
                                                │  (Link Table)    │
                                                ├──────────────────┤
                                                │ Grant Ref (FK)   │
                                                │ DOI (FK)         │
                                                │ Confidence       │
                                                │ Extraction Source│
                                                └──────────────────┘

┌──────────────────┐
│   INSTITUTION    │
├──────────────────┤
│ Name (PK)        │
│ Type             │
│ Location         │
└────┬─────────────┘
     │ 1
     │
     │ Administers / Hosts
     │
     │ N
     ▼
[ GRANT ]  (shown above)
```

### Key Relationships Explained

**1. GRANT → RESEARCHER (Many-to-One)**
- Each grant has ONE Chief Investigator (CI)
- Stored in: `Grant applicant: last name`, `Grant applicant: first name`
- Foreign Key: Researcher full name (fuzzy matched)

**2. GRANT → RESEARCHERS (Many-to-Many)**
- Each grant can have MULTIPLE Associate Investigators (AIs)
- Stored in: `Associate Investigators` (comma-separated string)
- Requires parsing and entity resolution

**3. GRANT → PUBLICATIONS (Many-to-Many)**
- Each grant can result in MULTIPLE publications
- Each publication can acknowledge MULTIPLE grants (rare, but possible)
- Link table: REAL_ENRICHMENT_RESULTS.csv with confidence scores

**4. RESEARCHER → PUBLICATIONS (Many-to-Many)**
- Each researcher can author MULTIPLE publications
- Each publication can have MULTIPLE authors
- Verified via: Author name matching from DOI metadata

**5. GRANT → INSTITUTION (Many-to-One)**
- Each grant has ONE administering institution
- Each grant has ONE research institution (often same as administering)
- Stored in: `Administering institution`, `Research institution`

---

## DATA LINEAGE & PROVENANCE

### How Each Field Gets Its Value

| Field | Primary Source | Enrichment Source | Confidence |
|-------|---------------|-------------------|------------|
| **Reference ID** | Excel grant lists | OCR extraction (fallback) | High |
| **Year** | Excel, filename, project dates | | High |
| **Researcher Name** | Excel | Entity resolution (standardization) | High |
| **Email** | Excel (recent), ORCID profile | OpenAlex API | Medium |
| **ORCID** | Manual entry (rare) | OpenAlex API lookup | Medium-High |
| **Application Name** | Excel | OCR extraction (fallback) | High |
| **Amount (exc GST)** | Excel | Never enriched - only from source | **CRITICAL** |
| **Amount (inc GST)** | Excel | Calculated if missing (exc × 1.10) | High |
| **Funding Status** | Excel "Status" column | | High |
| **Publications** | OCR acquittal docs | Vector DB semantic search | Variable |
| **Publication DOIs** | OCR extraction | Crossref API validation | Medium-High |
| **Affiliation** | Excel, ORCID profile | OpenAlex API | Medium |
| **Discipline** | Excel category fields | Manual classification | Medium |
| **Impact Summary** | OCR acquittal docs | | Low-Medium |

### Provenance Tracking Example

```python
# Example grant with full provenance chain

Grant Reference: 24-36115164
├─ Reference ID: "24-36115164"
│  └─ Source: data/raw/CRF Grant Files/2024/2024 GRANTS MAIN submissions.xlsx, Row 15
│
├─ Researcher: "Dr Anya Arthurs"
│  ├─ Source (Name): Excel file, Row 15
│  ├─ Source (ORCID): OpenAlex API lookup (Nov 17, 2025)
│  └─ Source (Email): ORCID profile
│
├─ Amount (exc GST): $50,000.00
│  ├─ Source: Excel file, Column "Amount", Row 15
│  └─ Verification: Manual check ✓ (Nov 17, 2025)
│
├─ Amount (inc GST): $55,000.00
│  ├─ Source: Excel file, Column "Amount Inc GST", Row 15
│  └─ Verification: Calculated $50,000 × 1.10 = $55,000 ✓
│
└─ Publications: 20 DOIs found
   ├─ Source: Vector DB search of OCR documents
   ├─ Top match: "CRF-BRD-240507-4.3-Acquittal reports (1.0).md"
   │  └─ Semantic similarity: 0.87
   ├─ Extraction method: DOI regex pattern
   ├─ Confidence: High (DOI format valid, author match confirmed)
   └─ Verification: Random sample checked (Nov 17, 2025) ✓
```

---

## DATA DEPENDENCIES

### File Dependencies

```
CRF_GRANTS_CORE_TABLE_SCHEMA_COMPLIANT.csv
├─ REQUIRES: Raw Excel files (2008-2026)
├─ REQUIRES: OCR markdown files (optional, for historical grants)
└─ CREATES: Base for all enrichment

REAL_ENRICHMENT_RESULTS.csv
├─ REQUIRES: CRF_GRANTS_CORE_TABLE_SCHEMA_COMPLIANT.csv
├─ REQUIRES: chroma_db/ (vector database)
├─ REQUIRES: PROCESSED_MD_JSON/*.md (OCR docs)
└─ UPDATES: Publication DOIs in core table (optional)

RESEARCHER_ENRICHMENT_RESULTS_UPDATED.csv
├─ REQUIRES: Unique researcher list from core table
├─ REQUIRES: OpenAlex API access (internet)
├─ REQUIRES: ORCID API access (internet)
└─ UPDATES: ORCID, email in core table

CRF_GRANTS_CORE_TABLE_ENRICHED.csv
├─ REQUIRES: CRF_GRANTS_CORE_TABLE_SCHEMA_COMPLIANT.csv
├─ REQUIRES: REAL_ENRICHMENT_RESULTS.csv
├─ REQUIRES: RESEARCHER_ENRICHMENT_RESULTS_UPDATED.csv
└─ OUTPUT: Final enriched table (all data merged)
```

### Processing Order

**CRITICAL: Must follow this sequence**

```
Step 1: Raw Data Ingestion
├─ Excel → Core Table
├─ OCR → Markdown files
└─ Output: CRF_GRANTS_CORE_TABLE_SCHEMA_COMPLIANT.csv (522 grants)

Step 2: Entity Resolution
├─ Input: Core Table
├─ Process: Deduplicate researchers
└─ Output: Updated Core Table + Entity Resolution Log

Step 3: Researcher Enrichment
├─ Input: Unique researchers from Core Table
├─ Process: API lookups (OpenAlex, ORCID)
└─ Output: RESEARCHER_ENRICHMENT_RESULTS_UPDATED.csv

Step 4: Publication Enrichment
├─ Input: Core Table + OCR Markdown files
├─ Process: Vector DB semantic search
└─ Output: REAL_ENRICHMENT_RESULTS.csv

Step 5: Merge & Quality Control
├─ Input: Core Table + All Enrichment Results
├─ Process: Merge, validate, tier assignment
└─ Output: CRF_GRANTS_CORE_TABLE_ENRICHED.csv (FINAL)

Step 6: Reporting & Export
├─ Input: Enriched Table
├─ Process: Statistics, visualizations
└─ Output: Reports, dashboards, exports
```

**Warning:** Skipping steps or running out of order will cause:
- Missing data
- Incorrect relationships
- Orphaned records
- Validation failures

---

## DATA TRANSFORMATION EXAMPLES

### Example 1: Excel Row → Core Table Row

**Input (Excel):**
```
Column A: Reference Number: 24-36115164
Column B: Title: Dr
Column C: First Name: Anya
Column D: Surname: Arthurs
Column E: Project Title: Novel immunotherapy for pediatric cancer
Column F: Amount: 50000
Column G: Institution: University of Adelaide
Column H: Status: Funded
```

**Transformation Logic:**
```python
def transform_excel_to_core(excel_row):
    return {
        'Reference ID': clean_reference_id(excel_row['Reference Number']),  # "24-36115164"
        'Year': extract_year_from_ref_id(excel_row['Reference Number']),    # 2024
        'Grant applicant: Title': standardize_title(excel_row['Title']),    # "Dr"
        'Grant applicant: first name': excel_row['First Name'],             # "Anya"
        'Grant applicant: last name': excel_row['Surname'],                 # "Arthurs"
        'Application name': excel_row['Project Title'],                     # "Novel immunotherapy..."
        'Amount funded (ex GST)': parse_amount(excel_row['Amount']),        # 50000.00
        'Amount funded (inc GST)': calculate_gst(parse_amount(excel_row['Amount'])),  # 55000.00
        'Administering institution': standardize_institution(excel_row['Institution']),  # "University of Adelaide"
        'Funding status': map_status(excel_row['Status']),                  # "Funded"
        'Data sources': generate_source_path(excel_file, row_number),       # "data/raw/.../file.xlsx, Row 15"
        'Last updated': datetime.now().isoformat()                          # "2025-11-17T12:34:56"
    }
```

**Output (Core Table Row):**
```csv
24-36115164,2024,Dr,Anya,Arthurs,,,Novel immunotherapy for pediatric cancer,,,50000.00,55000.00,Funded,12,,,University of Adelaide,University of Adelaide,,,,,,,,,,,,,,,,,,,,,,,,,data/raw/CRF Grant Files/2024/2024 GRANTS MAIN submissions.xlsx|Row 15,1,2025-11-17T12:34:56,,,
```

### Example 2: Vector DB Search → Publications

**Input (Grant from Core Table):**
```python
grant = {
    'Reference ID': '24-36115164',
    'CI Name': 'Anya Arthurs',
    'Application name': 'Novel immunotherapy for pediatric cancer',
    'Summary': 'Investigating T-cell therapies for childhood leukemia...'
}
```

**Vector DB Search Process:**
```python
# Step 1: Build semantic query
query = f"{grant['CI Name']} {grant['Reference ID']} {grant['Summary'][:200]}"
# "Anya Arthurs 24-36115164 Investigating T-cell therapies for childhood leukemia..."

# Step 2: Search ChromaDB
results = chroma_collection.query(
    query_texts=[query],
    n_results=5  # Top 5 most relevant documents
)

# Step 3: Extract publications from matched documents
for doc, metadata in zip(results['documents'][0], results['metadatas'][0]):
    dois = extract_dois(doc)  # Regex: r'10\.\d{4,}/[^\s]+'
    pmids = extract_pmids(doc)  # Regex: r'PMID:?\s*(\d{7,8})'
    # ...
```

**Output (REAL_ENRICHMENT_RESULTS row):**
```csv
24-36115164,2024.0,Anya Arthurs,3,0,3,10.1038/s41467-024-12345-6; 10.1016/j.cell.2024.03.015; 10.1182/blood.2024000123,,,0000-0002-1234-5678,https://openalex.org/A1234567890
```

**Detailed JSON:**
```json
{
  "ref_id": "24-36115164",
  "year": 2024.0,
  "ci_name": "Anya Arthurs",
  "publications": [
    {
      "doi": "10.1038/s41467-024-12345-6",
      "source": "document_extraction",
      "confidence": "high",
      "document": "CRF-BRD-240507-4.3-Acquittal reports (1.0).md",
      "semantic_score": 0.87
    },
    {
      "doi": "10.1016/j.cell.2024.03.015",
      "source": "document_extraction",
      "confidence": "high",
      "document": "CRF-BRD-240507-4.3-Acquittal reports (1.0).md",
      "semantic_score": 0.87
    },
    {
      "doi": "10.1182/blood.2024000123",
      "source": "document_extraction",
      "confidence": "medium",
      "document": "2024_grant_outcomes.md",
      "semantic_score": 0.72
    }
  ],
  "dois": ["10.1038/s41467-024-12345-6", "10.1016/j.cell.2024.03.015", "10.1182/blood.2024000123"],
  "pmids": [],
  "orcid": "0000-0002-1234-5678",
  "openalex_id": "https://openalex.org/A1234567890"
}
```

---

## CRITICAL DATA FLOWS

### Financial Data Flow (HIGHEST ACCURACY REQUIREMENT)

```
Source Excel File
├─ Column: "Amount" or "Funding Amount" or "Total ex GST"
│  └─ Read as STRING first (preserve precision)
│  └─ Remove: "$", ",", whitespace
│  └─ Convert to Decimal (2 decimal places)
│  └─ Validate: > 0, < $1,000,000 (sanity check)
│
├─ Store in Core Table: "Amount funded (ex GST)"
│  └─ Data type: FLOAT with 2 decimal precision
│  └─ Source tracking: File path + row number
│
├─ Calculate "Amount funded (inc GST)"
│  └─ IF year >= 2000: exc_gst × 1.10
│  └─ IF year < 2000: exc_gst × 1.00 (no GST)
│  └─ Round to 2 decimal places
│
├─ Validation Checks:
│  ├─ Check: inc_gst ≈ exc_gst × 1.10 (±$0.01)
│  ├─ Check: Both values present or both missing
│  ├─ Check: Values match source file (random sample)
│  └─ Flag any discrepancies for manual review
│
└─ Output: Both amounts in Core Table with provenance
```

**Example Financial Data Flow:**

```python
# Input from Excel
excel_value = "$50,000"

# Step 1: Clean
cleaned = excel_value.replace('$', '').replace(',', '').strip()  # "50000"

# Step 2: Convert
exc_gst = Decimal(cleaned)  # Decimal('50000.00')

# Step 3: Validate
assert exc_gst > 0, "Amount must be positive"
assert exc_gst < 1000000, "Amount suspiciously high (>$1M)"

# Step 4: Calculate GST
year = 2024
if year >= 2000:
    inc_gst = exc_gst * Decimal('1.10')  # Decimal('55000.00')
else:
    inc_gst = exc_gst

# Step 5: Store with provenance
core_table_row = {
    'Amount funded (ex GST)': float(exc_gst),     # 50000.00
    'Amount funded (inc GST)': float(inc_gst),     # 55000.00
    'Data sources': 'data/raw/.../2024_grants.xlsx|Row 15',
    'Last updated': '2025-11-17T12:34:56'
}

# Step 6: Verification
assert abs((inc_gst / exc_gst) - Decimal('1.10')) < Decimal('0.0001'), "GST calculation error"
```

---

## SUMMARY

**Key Takeaways:**

1. **Data flows from RAW → CORE → ENRICHED → REPORTS** (one direction, no loops)

2. **Core Table is the single source of truth** - all enrichment merges back into it

3. **Provenance tracking is non-negotiable** - every value must trace to a source

4. **Financial data has the highest accuracy requirement** - never estimate, always verify

5. **Publication enrichment is probabilistic** - always includes confidence scores

6. **Entity resolution is continuous** - new duplicates may emerge as data grows

7. **Dependencies must be respected** - run pipeline steps in order

**For New Agents:**
- Always check this document before modifying data flows
- Document any new data sources or transformations
- Update diagrams if you add new pipeline steps
- Test on sample data before processing full dataset

---

**Last Updated:** November 17, 2025
**Maintained by:** CRF Data Pipeline Team
