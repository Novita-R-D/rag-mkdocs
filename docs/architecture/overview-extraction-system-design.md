# CRF Grant Data Extraction System - Technical Design Document

## Table of Contents
1. [System Overview](#1-system-overview)
2. [Document Types Analysis](#2-document-types-analysis)
3. [System Architecture](#3-system-architecture)
4. [Data Flow Diagrams](#4-data-flow-diagrams)
5. [Database Schema (UML)](#5-database-schema-uml)
6. [Pipeline Stages](#6-pipeline-stages)
7. [Entity Resolution Logic](#7-entity-resolution-logic)
8. [Cross-Document Matching](#8-cross-document-matching)

---

## 1. System Overview

### 1.1 Goal
Backfill missing historical data into the Core Table (31 columns) from ~439 OCR-processed markdown documents.

### 1.2 Input Sources
```
/notebooks/data/markdown/     -- 439 OCR-processed markdown files
./data/airtable/              -- Ground truth data (6 CSV files)
```

### 1.3 Output
```
Core Table CRF (31 columns) -- Schema-compliant grant records
```

---

## 2. Document Types Analysis

### 2.1 Document Classification Matrix

```
+---------------------------+-------------+------------------+-------------------+
| Document Type             | Era         | Amount Source    | Primary Fields    |
+---------------------------+-------------+------------------+-------------------+
| Grant Award Lists         | 1977-2000s  | AMOUNT           | CI, Institution,  |
| (1985.md, 1999.md)        |             | RECOMMENDED      | Project, Amount   |
+---------------------------+-------------+------------------+-------------------+
| Annual Acquittal          | 2001-2005   | Grant Allocated  | CI, Institute,    |
| Summaries                 |             | Amount Expended  | Project, Comments |
+---------------------------+-------------+------------------+-------------------+
| Individual Acquittal      | Various     | TOTAL GRANT      | Reference #, CI,  |
| Forms                     |             |                  | AIs, Outcomes     |
+---------------------------+-------------+------------------+-------------------+
| Final Reports             | Various     | None             | Reference #, CI,  |
|                           |             |                  | Title, Outcomes   |
+---------------------------+-------------+------------------+-------------------+
| Application Submissions   | 2021-2023   | None (requested  | 95 columns,       |
|                           |             | only)            | Full app data     |
+---------------------------+-------------+------------------+-------------------+
```

### 2.2 Field Availability by Document Type

```
                          Grant   Acquittal  Individual  Final    Application
Field                     Lists   Summaries  Acquittals  Reports  Submissions
---------------------------------------------------------------------------
Year                      [X]     [X]        [X]         [X]      [X]
Reference ID              [ ]     [ ]        [X]         [X]      [ ]
CI Name                   [X]     [X]        [X]         [X]      [X]
Institution               [X]     [X]        [X]         [ ]      [X]
Project Title             [X]     [X]        [X]         [X]      [X]
Amount Funded             [X]     [X]        [X]         [ ]      [ ]
Associate Investigators   [ ]     [ ]        [X]         [ ]      [X]
Research Category         [ ]     [ ]        [ ]         [ ]      [X]
Discipline                [ ]     [ ]        [ ]         [ ]      [X]
Significance              [ ]     [ ]        [ ]         [ ]      [X]
Outcomes/Impact           [ ]     [X]        [X]         [X]      [ ]
Publications              [ ]     [ ]        [X]         [X]      [ ]
---------------------------------------------------------------------------
Legend: [X] = Available, [ ] = Not Available
```

---

## 3. System Architecture

### 3.1 High-Level Architecture (ASCII)

```
+===========================================================================+
|                        CRF GRANT EXTRACTION SYSTEM                         |
+===========================================================================+

  INPUT LAYER                    PROCESSING LAYER                OUTPUT LAYER
+---------------+           +-------------------------+        +---------------+
|               |           |                         |        |               |
| Markdown Docs |           |   Document Classifier   |        |  31-Column    |
| (439 files)   |---------->|          |              |------->|  Grant Table  |
|               |           |          v              |        |               |
+---------------+           |   Type-Specific         |        +---------------+
                            |   Extractors            |               |
+---------------+           |          |              |               v
|               |           |          v              |        +---------------+
| Airtable CSVs |---------->|   Entity Resolver       |        |  Review       |
| (Ground Truth)|           |   (Neo4j Graph)         |------->|  Queue        |
|               |           |          |              |        |               |
+---------------+           |          v              |        +---------------+
                            |   Cross-Doc Matcher     |
                            |          |              |
                            |          v              |
                            |   Deduplicator          |
                            |                         |
                            +-------------------------+

  STORAGE LAYER
+---------------+    +---------------+    +---------------+
|   ChromaDB    |    |    SQLite     |    |    Neo4j      |
|   (Vectors)   |    |   (Grants)    |    |   (Graph)     |
+---------------+    +---------------+    +---------------+
```

### 3.2 Component Interaction (Mermaid)

```mermaid
flowchart TB
    subgraph Input["Input Sources"]
        MD[Markdown Files<br/>439 documents]
        AT[Airtable CSVs<br/>Ground Truth]
    end

    subgraph Classification["Document Classification"]
        DC[Document Classifier]
        DC --> GL[Grant Lists]
        DC --> AS[Acquittal Summaries]
        DC --> IA[Individual Acquittals]
        DC --> FR[Final Reports]
        DC --> AP[Applications]
    end

    subgraph Extraction["Type-Specific Extraction"]
        GL --> E1[Table Parser]
        AS --> E2[Structured Parser]
        IA --> E3[Form Extractor]
        FR --> E4[Narrative Extractor]
        AP --> E5[Column Mapper]
    end

    subgraph Resolution["Entity Resolution"]
        ER[Entity Resolver]
        NG[(Neo4j Graph)]
        ER <--> NG
    end

    subgraph Matching["Cross-Document Matching"]
        CM[Cross-Doc Matcher]
        CM --> |Reference ID| PM[Primary Match]
        CM --> |Name+Year+Title| SM[Secondary Match]
    end

    subgraph Output["Output"]
        CT[(Core Table<br/>31 Columns)]
        RQ[(Review Queue)]
    end

    MD --> DC
    AT --> ER
    E1 & E2 & E3 & E4 & E5 --> ER
    ER --> CM
    CM --> DD[Deduplicator]
    DD --> CT
    DD --> RQ
```

### 3.3 Technology Stack

```
+------------------+------------------+----------------------------------+
| Layer            | Technology       | Purpose                          |
+------------------+------------------+----------------------------------+
| Vector Store     | ChromaDB         | Semantic search, doc retrieval   |
| Relational Store | SQLite           | Grants, review queue, feedback   |
| Knowledge Graph  | Neo4j            | Entity relationships, matching   |
| LLM Backend      | Gemini/Claude    | Field extraction, classification |
| Review UI        | Streamlit        | Human-in-the-loop validation     |
+------------------+------------------+----------------------------------+
```

---

## 4. Data Flow Diagrams

### 4.1 Main Pipeline Flow (ASCII)

```
                                    START
                                      |
                                      v
+============================================================================+
|                          STAGE 1: INITIALIZATION                            |
+============================================================================+
|  - Create SQLite schema                                                     |
|  - Initialize ChromaDB collection "crf_grants"                              |
|  - Connect to Neo4j graph                                                   |
|  - Load Airtable reference data                                             |
+============================================================================+
                                      |
                                      v
+============================================================================+
|                    STAGE 2: DOCUMENT CLASSIFICATION                         |
+============================================================================+
|                                                                             |
|   +------------------+                                                      |
|   | For each .md file|                                                      |
|   +--------+---------+                                                      |
|            |                                                                |
|            v                                                                |
|   +------------------+     +------------------------------------------+     |
|   | Classify by      |---->| Grant List | Acquittal | Final Report   |     |
|   | filename/content |     | Summary    | Form      | Application    |     |
|   +------------------+     +------------------------------------------+     |
|            |                                                                |
|            v                                                                |
|   +------------------+                                                      |
|   | Store in ChromaDB|                                                      |
|   | with doc_type    |                                                      |
|   +------------------+                                                      |
+============================================================================+
                                      |
                                      v
+============================================================================+
|                      STAGE 3: TYPE-SPECIFIC EXTRACTION                      |
+============================================================================+
|                                                                             |
|   Document Type          Extraction Method         Output Fields            |
|   -------------          -----------------         -------------            |
|                                                                             |
|   Grant Lists     -----> Table Parsing      -----> Year, CI, Inst, Amount  |
|                          (regex + LLM)                                      |
|                                                                             |
|   Acquittal       -----> Structured Parse   -----> All above + Expended    |
|   Summaries              (pandas-like)                                      |
|                                                                             |
|   Individual      -----> Form Field         -----> Ref#, CI, AIs, Budget   |
|   Acquittals             Extraction                Outcomes, Publications   |
|                                                                             |
|   Final Reports   -----> Narrative          -----> Ref#, CI, Outcomes      |
|                          Extraction (LLM)                                   |
|                                                                             |
|   Applications    -----> Column Mapping     -----> 95 cols mapped to 31    |
|                          (direct)                                           |
+============================================================================+
                                      |
                                      v
+============================================================================+
|                    STAGE 4: CROSS-DOCUMENT MATCHING                         |
+============================================================================+
|                                                                             |
|   +-------------------------------------------------------------------+    |
|   |                     MATCHING ALGORITHM                             |    |
|   +-------------------------------------------------------------------+    |
|   |                                                                    |    |
|   |   IF reference_id EXISTS:                                          |    |
|   |       Match by reference_id (100% confidence)                      |    |
|   |   ELSE:                                                            |    |
|   |       Match by:                                                    |    |
|   |         - Researcher name (fuzzy, >85% similarity)                 |    |
|   |         - Year (exact)                                             |    |
|   |         - Institution (fuzzy, >80% similarity)                     |    |
|   |         - Project title (fuzzy, >75% similarity)                   |    |
|   |                                                                    |    |
|   |   Aggregate matched records into unified grant                     |    |
|   |   Flag conflicts for human review                                  |    |
|   +-------------------------------------------------------------------+    |
+============================================================================+
                                      |
                                      v
+============================================================================+
|                        STAGE 5: ENTITY RESOLUTION                           |
+============================================================================+
|                                                                             |
|   For each extracted grant:                                                 |
|                                                                             |
|   +----------------+     +------------------+     +------------------+      |
|   | Raw Name       |---->| Neo4j Lookup     |---->| Canonical Name   |      |
|   | "Dr. J Smith"  |     | fuzzy match      |     | "John Smith"     |      |
|   +----------------+     +------------------+     +------------------+      |
|                                |                                            |
|                                v                                            |
|                     +------------------+                                    |
|                     | If ambiguous:    |                                    |
|                     | Add to review    |                                    |
|                     | queue            |                                    |
|                     +------------------+                                    |
+============================================================================+
                                      |
                                      v
+============================================================================+
|                         STAGE 6: DEDUPLICATION                              |
+============================================================================+
|                                                                             |
|   Signal                              Confidence                            |
|   ------                              ----------                            |
|   Same Reference ID                   100%                                  |
|   Same Researcher + Year + Inst       95%                                   |
|   Same Researcher + Year + Amount     90%                                   |
|   Same Researcher + Year              85%                                   |
|   Similar Title (>80%)                75%                                   |
|                                                                             |
|   Action:                                                                   |
|   - >90% confidence: Auto-merge                                             |
|   - 75-90% confidence: Flag for review                                      |
|   - <75% confidence: Keep separate                                          |
+============================================================================+
                                      |
                                      v
+============================================================================+
|                      STAGE 7: HUMAN REVIEW QUEUE                            |
+============================================================================+
|                                                                             |
|   Queue Items:                                                              |
|   - Low confidence extractions (<70%)                                       |
|   - Ambiguous entity matches                                                |
|   - Potential duplicates (75-90% confidence)                                |
|   - Field conflicts from multi-doc aggregation                              |
|                                                                             |
|   Actions:                                                                  |
|   - Approve / Reject / Edit                                                 |
|   - Feedback recorded for active learning                                   |
+============================================================================+
                                      |
                                      v
+============================================================================+
|                        STAGE 8: EXPORT                                      |
+============================================================================+
|                                                                             |
|   - Validate all 31 columns present                                         |
|   - Check schema compliance                                                 |
|   - Generate CSV in Core Table format                                       |
|   - Generate quality metrics report                                         |
+============================================================================+
                                      |
                                      v
                                     END
```

### 4.2 Document Processing Flow (Mermaid)

```mermaid
flowchart LR
    subgraph Stage1["Stage 1: Read"]
        A[Read .md file] --> B[Extract metadata]
    end

    subgraph Stage2["Stage 2: Classify"]
        B --> C{Filename Pattern?}
        C -->|Year pattern| D[Grant List]
        C -->|Acquittal pattern| E[Acquittal]
        C -->|Report pattern| F[Final Report]
        C -->|Other| G[LLM Classify]
    end

    subgraph Stage3["Stage 3: Extract"]
        D --> H[Parse Tables]
        E --> I[Parse Forms]
        F --> J[Extract Narrative]
        G --> K[Generic Extract]
    end

    subgraph Stage4["Stage 4: Store"]
        H & I & J & K --> L[(ChromaDB)]
        H & I & J & K --> M[(SQLite)]
    end
```

---

## 5. Database Schema (UML)

### 5.1 Entity Relationship Diagram (ASCII)

```
+==================================================================================+
|                              DATABASE SCHEMA (UML)                                |
+==================================================================================+

+------------------+          +----------------------+          +------------------+
|   researchers    |          | researcher_variants  |          |   institutions   |
+------------------+          +----------------------+          +------------------+
| PK id: TEXT      |<---------| FK researcher_id     |          | PK id: TEXT      |
|    canonical_name|   1    * |    variant: TEXT     |          |    canonical_name|
|    orcid: TEXT   |          |    created_at: TEXT  |          |    type: TEXT    |
|    email: TEXT   |          +----------------------+          |    city: TEXT    |
|    created_at    |                                            |    state: TEXT   |
+------------------+                                            +------------------+
        |                                                               |
        | 1                                                             | 1
        |                                                               |
        |     +========================================================+|
        |     |                                                        ||
        v  *  v                                                        v| *
+------------------+                                            +------------------+
|     grants       |                                            | inst_variants    |
+------------------+                                            +------------------+
| PK id: TEXT      |                                            | FK institution_id|
|    year: INTEGER |                                            |    variant: TEXT |
|    reference_id  |--------------------------------------------+------------------+
|    application_  |
|      name: TEXT  |
|    applicant_    |
|      title: TEXT |
|    applicant_    |
|      first_name  |
|    applicant_    |
|      last_name   |
|    career_status |
|    phone: TEXT   |
|    email: TEXT   |
|    administering_|
|      institution |
|    associate_    |
|      investigators|
|    duration: TEXT|
|    research_     |
|      category    |
|    amount_funded_|
|      exc_gst:REAL|
|    discipline    |
|    key_pillar    |
|    key_area: TEXT|
|    summary_of_   |
|      purpose     |
|    acquittal_    |
|      status      |
|    research_     |
|      impact      |
|    publications  |
|    impact_factor_|
|      rating      |
|    additional_   |
|      breakthroughs|
|    additional_   |
|      revenue_yn  |
|    additional_   |
|      revenue_amt |
|    future_career_|
|      achievements|
|    feature_project|
|    significance  |
|    confidence_   |
|      score: REAL |
|    source_docs   |
|    validation_   |
|      status      |
|    created_at    |
|    updated_at    |
+------------------+
        |
        | 1
        |
        v *
+------------------+          +----------------------+
|   review_queue   |          | extraction_feedback  |
+------------------+          +----------------------+
| PK id: TEXT      |          | PK id: TEXT          |
| FK grant_id: TEXT|          |    original_extract  |
|    grant_data    |          |    corrected_extract |
|    confidence    |          |    field_corrected   |
|    review_reason |          |    document_type     |
|    source_doc    |          |    created_at: TEXT  |
|    status: TEXT  |          +----------------------+
|    reviewer_notes|
|    created_at    |
|    reviewed_at   |
+------------------+
```

### 5.2 Class Diagram (Mermaid)

```mermaid
classDiagram
    class Grant {
        +String id
        +Integer year
        +String reference_id
        +String application_name
        +String applicant_title
        +String applicant_first_name
        +String applicant_last_name
        +String career_status_early_career
        +String phone
        +String email
        +String administering_institution
        +String associate_investigators
        +String duration
        +String research_category
        +Float amount_funded_exc_gst
        +String discipline
        +String key_pillar
        +String key_area
        +String summary_of_purpose
        +String acquittal_status
        +String research_impact
        +String publications
        +String significance
        +Float confidence_score
        +String source_documents
        +String validation_status
        +to_dict()
        +from_dict()
    }

    class Researcher {
        +String id
        +String canonical_name
        +String orcid
        +String email
        +List~String~ name_variants
        +add_variant()
        +match_name()
    }

    class Institution {
        +String id
        +String canonical_name
        +String institution_type
        +String city
        +String state
        +List~String~ name_variants
        +add_variant()
        +match_name()
    }

    class ReviewQueueItem {
        +String id
        +String grant_id
        +Dict grant_data
        +Float confidence_score
        +String review_reason
        +String status
        +String reviewer_notes
        +approve()
        +reject()
        +edit()
    }

    class ExtractionFeedback {
        +String id
        +Dict original_extraction
        +Dict corrected_extraction
        +String field_corrected
        +String document_type
    }

    Grant "1" --> "*" ReviewQueueItem : queued_for
    Grant "*" --> "1" Researcher : applicant
    Grant "*" --> "1" Institution : administered_by
    ReviewQueueItem --> ExtractionFeedback : generates
```

### 5.3 Neo4j Graph Schema (ASCII)

```
+============================================================================+
|                         NEO4J KNOWLEDGE GRAPH SCHEMA                        |
+============================================================================+

                              NODE TYPES
                              ----------

    +-------------------+     +-------------------+     +-------------------+
    |    :Researcher    |     |   :Institution    |     |      :Grant       |
    +-------------------+     +-------------------+     +-------------------+
    | id: STRING        |     | id: STRING        |     | id: STRING        |
    | canonical_name    |     | canonical_name    |     | reference_id      |
    | orcid: STRING     |     | type: STRING      |     | year: INTEGER     |
    | email: STRING     |     | city: STRING      |     | title: STRING     |
    +-------------------+     | state: STRING     |     | amount: FLOAT     |
                              +-------------------+     +-------------------+

    +-------------------+
    |   :NameVariant    |
    +-------------------+
    | variant: STRING   |
    | lowercase: STRING |
    +-------------------+


                            RELATIONSHIPS
                            -------------

    (:Researcher)-[:HAS_VARIANT]->(:NameVariant)
         |
         |---[:RECEIVED {role: 'CI'|'AI', year: INT}]--->(:Grant)
         |
         |---[:AFFILIATED_WITH {year: INT}]--->(:Institution)


    (:Institution)-[:HAS_VARIANT]->(:NameVariant)


    (:Grant)-[:ADMINISTERED_BY]->(:Institution)
         |
         |---[:FOLLOW_UP_TO]--->(:Grant)
         |
         |---[:MULTI_YEAR_WITH]--->(:Grant)


                          EXAMPLE SUBGRAPH
                          ----------------

                    +-------------+
                    | :Researcher |
                    | "John Smith"|
                    +------+------+
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
    +----------+    +------------+    +------------+
    |:NameVar  |    |   :Grant   |    |:Institution|
    |"J Smith" |    | 2023-Cancer|    |"Uni Adelaide"|
    +----------+    +------------+    +------------+
                           |
                           v
                    +------------+
                    |   :Grant   |
                    | 2024-Cancer|
                    | (follow-up)|
                    +------------+
```

### 5.4 Neo4j Graph Schema (Mermaid)

```mermaid
erDiagram
    Researcher ||--o{ NameVariant : HAS_VARIANT
    Researcher ||--o{ Grant : RECEIVED
    Researcher }o--o{ Institution : AFFILIATED_WITH
    Institution ||--o{ NameVariant : HAS_VARIANT
    Grant }o--|| Institution : ADMINISTERED_BY
    Grant ||--o| Grant : FOLLOW_UP_TO
    Grant ||--o| Grant : MULTI_YEAR_WITH

    Researcher {
        string id PK
        string canonical_name
        string orcid
        string email
    }

    Institution {
        string id PK
        string canonical_name
        string type
        string city
        string state
    }

    Grant {
        string id PK
        string reference_id
        int year
        string title
        float amount
    }

    NameVariant {
        string variant
        string lowercase
    }
```

---

## 6. Pipeline Stages

### 6.1 Stage Detail: Document Classification

```
INPUT: Raw markdown file path
OUTPUT: DocumentType enum + confidence score

CLASSIFICATION RULES (in order of priority):
+-------+----------------------------------+------------------------+
| Order | Pattern                          | Document Type          |
+-------+----------------------------------+------------------------+
|   1   | filename matches /^\d{4}\.md$/   | GRANT_LIST             |
|   2   | filename contains "Acquittal"    | ACQUITTAL (then check  |
|       | AND "Research_Projects"          |   for SUMMARY vs FORM) |
|   3   | filename contains "Acquittal"    | ACQUITTAL_FORM         |
|   4   | filename contains "Final Report" | FINAL_REPORT           |
|   5   | filename contains "submissions"  | APPLICATION            |
|       | AND "grant-application"          |                        |
|   6   | Content contains "GRANT          | ACQUITTAL_FORM         |
|       | ACQUITTAL FORM"                  |                        |
|   7   | Content contains table with      | GRANT_LIST             |
|       | "AMOUNT" column                  |                        |
|   8   | Default / LLM fallback           | UNKNOWN                |
+-------+----------------------------------+------------------------+
```

### 6.2 Stage Detail: Extraction Strategies

```
+-------------------+--------------------------------------------------+
| Document Type     | Extraction Strategy                              |
+-------------------+--------------------------------------------------+
| GRANT_LIST        |                                                  |
|                   | 1. Detect table format (HTML/Markdown/ASCII)     |
|                   | 2. Parse table rows                              |
|                   | 3. Map columns:                                  |
|                   |    - "CHIEF INVESTIGATOR" -> applicant_name      |
|                   |    - "INSTITUTION" -> administering_institution  |
|                   |    - "PROJECT" -> application_name               |
|                   |    - "AMOUNT"/"$" -> amount_funded_exc_gst       |
|                   | 4. Extract year from filename or header          |
+-------------------+--------------------------------------------------+
| ACQUITTAL_SUMMARY |                                                  |
|                   | 1. Parse as structured table (Excel-converted)   |
|                   | 2. Map columns directly:                         |
|                   |    - "Chief Investigator" -> applicant_name      |
|                   |    - "Institute" -> administering_institution    |
|                   |    - "Project Title" -> application_name         |
|                   |    - "Grant Allocated" -> amount_funded_exc_gst  |
|                   |    - "Comments" -> research_impact (if present)  |
+-------------------+--------------------------------------------------+
| ACQUITTAL_FORM    |                                                  |
|                   | 1. Use regex to extract form fields:             |
|                   |    - PROJECT REFERENCE #: (\S+)                  |
|                   |    - RECIPIENT.*: (.+)                           |
|                   |    - CHIEF INVESTIGATOR: (.+)                    |
|                   |    - ASSOCIATE INVESTIGATORS: (.+)               |
|                   |    - TOTAL GRANT: \$?([\d,]+\.?\d*)              |
|                   | 2. Extract outcomes from "Summary" section       |
|                   | 3. Extract publications from "Publications" list |
+-------------------+--------------------------------------------------+
| FINAL_REPORT      |                                                  |
|                   | 1. Extract structured header (table at top)      |
|                   | 2. Use LLM for narrative extraction:             |
|                   |    - Key outcomes                                |
|                   |    - Publications mentioned                      |
|                   |    - Future implications                         |
+-------------------+--------------------------------------------------+
| APPLICATION       |                                                  |
|                   | 1. Parse as structured data (95 columns)         |
|                   | 2. Direct column mapping to 31-column schema     |
|                   | 3. No LLM needed - pure data transformation      |
+-------------------+--------------------------------------------------+
```

---

## 7. Entity Resolution Logic

### 7.1 Researcher Matching Algorithm

```
FUNCTION resolve_researcher(raw_name: STRING) -> Researcher:

    INPUT:  "Dr. J. Smith", "John Smith", "J Smith PhD"
    OUTPUT: Canonical Researcher record or NEW researcher

    STEP 1: Normalize input
    -----------------------
    normalized = raw_name
        .lower()
        .strip()
        .remove_titles(["dr", "dr.", "prof", "professor", "mr", "mrs", "ms"])
        .remove_suffixes(["phd", "md", "mbbs"])
        .collapse_whitespace()

    STEP 2: Exact match in Neo4j
    ----------------------------
    MATCH (r:Researcher)-[:HAS_VARIANT]->(v:NameVariant)
    WHERE v.lowercase = $normalized
    RETURN r

    IF found: RETURN r (100% confidence)

    STEP 3: Fuzzy match in Neo4j
    ----------------------------
    MATCH (r:Researcher)-[:HAS_VARIANT]->(v:NameVariant)
    WHERE apoc.text.sorensenDiceSimilarity(v.lowercase, $normalized) > 0.85
    RETURN r, v.variant, similarity
    ORDER BY similarity DESC

    IF found with similarity > 0.90: RETURN r (high confidence)
    IF found with similarity > 0.85: FLAG for review, RETURN r (medium confidence)

    STEP 4: Create new researcher
    -----------------------------
    IF no match found:
        CREATE new Researcher node
        CREATE NameVariant for normalized name
        RETURN new researcher (needs validation)
```

### 7.2 Institution Matching Algorithm

```
FUNCTION resolve_institution(raw_name: STRING) -> Institution:

    KNOWN MAPPINGS (historical name changes):
    +----------------------------------------+--------------------------------+
    | Variant                                | Canonical Name                 |
    +----------------------------------------+--------------------------------+
    | Adelaide Children's Hospital           | Women's and Children's Hospital|
    | Women's & Children's Hospital          | Women's and Children's Hospital|
    | Uni Adelaide                           | University of Adelaide         |
    | The University of Adelaide             | University of Adelaide         |
    | Flinders Uni                           | Flinders University            |
    | Flinders University of SA              | Flinders University            |
    | UniSA                                  | University of South Australia  |
    | Uni SA                                 | University of South Australia  |
    | IMVS                                   | SA Pathology                   |
    | Child Health Research Institute        | SAHMRI                         |
    +----------------------------------------+--------------------------------+

    STEP 1: Check known mappings
    STEP 2: Fuzzy match against canonical names (>80% threshold)
    STEP 3: Create new institution if no match
```

---

## 8. Cross-Document Matching

### 8.1 Matching Strategy Flow

```
+============================================================================+
|                      CROSS-DOCUMENT MATCHING FLOW                           |
+============================================================================+

    Extraction A                              Extraction B
    (from Grant List)                         (from Acquittal Form)
    +------------------+                      +------------------+
    | Year: 2023       |                      | Ref: 23-12345678 |
    | CI: J Smith      |                      | CI: John Smith   |
    | Inst: Uni Adel   |                      | Inst: U of Adel  |
    | Amount: $50,000  |                      | Amount: $50,000  |
    | Project: Cancer  |                      | Project: Cancer  |
    |   Research       |                      |   Research Study |
    +--------+---------+                      +---------+--------+
             |                                          |
             +------------------+  +--------------------+
                                |  |
                                v  v
                      +------------------+
                      | MATCHING ENGINE  |
                      +------------------+
                                |
                      +---------+---------+
                      |                   |
                      v                   v
             +---------------+    +---------------+
             | Has Ref ID?   |    | Fuzzy Match   |
             | Match by ID   |    | Score         |
             +-------+-------+    +-------+-------+
                     |                    |
                     v                    v
             +---------------+    +---------------+
             | 100% match    |    | Calculate:    |
             |               |    | - Name: 92%   |
             |               |    | - Inst: 88%   |
             |               |    | - Title: 85%  |
             |               |    | - Year: 100%  |
             |               |    | = Avg: 91%    |
             +-------+-------+    +-------+-------+
                     |                    |
                     +--------------------+
                                |
                                v
                      +------------------+
                      | MERGE RECORDS    |
                      +------------------+
                      | Year: 2023       |
                      | Ref: 23-12345678 |  <- From Acquittal
                      | CI: John Smith   |  <- Canonical
                      | Inst: Uni Adel   |  <- Canonical
                      | Amount: $50,000  |
                      | Project: Cancer  |
                      |   Research Study |
                      | Outcomes: ...    |  <- From Acquittal
                      +------------------+
```

### 8.2 Conflict Resolution Rules

```
When merging records from multiple documents, use these priority rules:

FIELD PRIORITY (highest to lowest):
+----------------------+------------------------------------------------+
| Field                | Priority Order                                 |
+----------------------+------------------------------------------------+
| reference_id         | Acquittal Form > Final Report > Other          |
| amount_funded_exc_gst| Grant List > Acquittal Form > Application      |
| applicant_name       | Acquittal Form > Application > Grant List      |
| research_impact      | Acquittal Form > Final Report                  |
| publications         | Acquittal Form > Final Report                  |
| significance         | Application > Other                            |
+----------------------+------------------------------------------------+

CONFLICT HANDLING:
- If values differ by >10% (numeric) or >20% similarity (text): FLAG for review
- If values are similar: Use highest-priority source
- Always record source_documents as JSON array of all contributing files
```

---

## Appendix A: 31-Column Schema

```
+----+-------------------------------+-------------+---------------------------+
| #  | Column Name                   | Type        | Notes                     |
+----+-------------------------------+-------------+---------------------------+
| 1  | year                          | INTEGER     | Grant year                |
| 2  | reference_id                  | TEXT        | e.g., "24-36115164"       |
| 3  | applicant_title               | TEXT        | Dr, Prof, Mr, Ms          |
| 4  | applicant_first_name          | TEXT        |                           |
| 5  | applicant_last_name           | TEXT        |                           |
| 6  | career_status_early_career    | TEXT        | Yes/No                    |
| 7  | phone                         | TEXT        |                           |
| 8  | email                         | TEXT        |                           |
| 9  | administering_institution     | TEXT        | Canonical name            |
| 10 | application_name              | TEXT        | Project title             |
| 11 | associate_investigators       | TEXT        | Comma-separated           |
| 12 | duration                      | TEXT        | "1 Year" or "2 Year"      |
| 13 | research_category             | TEXT        | Basic/Clinical/Community  |
| 14 | amount_funded_exc_gst         | REAL        | Dollar amount             |
| 15 | discipline                    | TEXT        | e.g., "BS / Immunology"   |
| 16 | key_pillar                    | TEXT        | Health/Education/Welfare  |
| 17 | key_area                      | TEXT        | e.g., "Cancer"            |
| 18 | summary_of_purpose            | TEXT        | 2024+ only                |
| 19 | acquittal_status              | TEXT        | Complete/In Progress      |
| 20 | research_impact               | TEXT        | From acquittal            |
| 21 | publications                  | TEXT        | List of publications      |
| 22 | publications_dois             | TEXT        | DOI links                 |
| 23 | presentations                 | TEXT        | Conference presentations  |
| 24 | impact_factor_rating          | TEXT        |                           |
| 25 | additional_breakthroughs      | TEXT        |                           |
| 26 | additional_revenue_yn         | TEXT        | Yes/No                    |
| 27 | additional_revenue_amount     | REAL        |                           |
| 28 | future_career_achievements    | TEXT        |                           |
| 29 | feature_project               | TEXT        | Yes/No                    |
| 30 | significance                  | TEXT        | From application          |
| 31 | orcid                         | TEXT        | Researcher ORCID          |
+----+-------------------------------+-------------+---------------------------+
```

---

## Appendix B: File Structure

```
crf_v0.45.5_clone/
|
+-- src/
|   +-- rag_extraction/
|       +-- __init__.py
|       +-- database.py              # SQLite schema and ORM
|       +-- llm_backends.py          # Gemini/Claude/Ollama backends
|       +-- document_classifier.py   # Document type classification
|       +-- field_extractor.py       # Type-specific field extraction
|       +-- neo4j_graph.py           # Neo4j knowledge graph
|       +-- entity_resolver.py       # Entity resolution logic
|       +-- deduplicator.py          # Multi-signal deduplication
|       +-- cross_doc_matcher.py     # Cross-document matching
|       +-- export.py                # 31-column CSV export
|       +-- pipeline.py              # Pipeline orchestration
|       +-- streamlit_app.py         # Review UI
|
+-- notebooks/
|   +-- data/
|   |   +-- markdown/                # 439 source documents
|   +-- output/
|       +-- grants.db                # SQLite database
|       +-- chroma/                  # ChromaDB vectors
|
+-- config/
|   +-- llm_config.yaml
|   +-- schema.yaml
|   +-- neo4j_config.yaml
|
+-- docs/
|   +-- EXTRACTION_SYSTEM_DESIGN.md  # This document
|
+-- docker-compose.rag.yml           # Neo4j container
```

---

*Document Version: 1.0*
*Last Updated: December 2024*
