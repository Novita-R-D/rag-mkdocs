# Data Flow Diagrams

Flow charts showing how data moves through the RAG Grant Extraction System.

## 1. Document Ingestion Pipeline

How markdown documents are processed and stored in ChromaDB:

```mermaid
flowchart TD
    A[Markdown Files<br/>~439 documents] --> B[DocumentIngester]

    B --> C{Read File}
    C --> D[Compute Content Hash]
    D --> E{Already Ingested?}

    E -->|Yes| F[Skip Document]
    E -->|No| G[DocumentClassifier]

    G --> H{Classify by Filename}
    H -->|Match| I[High Confidence<br/>0.90]
    H -->|No Match| J{Classify by Content}

    J -->|Match| K[Medium Confidence<br/>0.70-0.95]
    J -->|No Match| L{LLM Fallback?}

    L -->|Yes| M[LLM Classification]
    L -->|No| N[UNKNOWN Type]

    I --> O[Smart Chunking]
    K --> O
    M --> O
    N --> O

    O --> P{Find Natural Breaks}
    P -->|Headers| Q[Split at ## markers]
    P -->|Tables| R[Split at table starts]
    P -->|Paragraphs| S[Split at double newlines]
    P -->|None| T[Character-based chunking]

    Q --> U[DocumentChunks<br/>~1500 chars each]
    R --> U
    S --> U
    T --> U

    U --> V[Add Metadata]
    V --> W[ChromaDB.add]
    W --> X[(ChromaDB Vector Store<br/>~110K chunks)]

    style A fill:#e1f5fe
    style X fill:#c8e6c9
```

**ASCII Version:**
```
┌─────────────────┐
│  Markdown Docs  │
│  (439 files)    │
└────────┬────────┘
         │
         v
┌─────────────────┐     ┌──────────────┐
│  DocumentIngester│────>│ Compute Hash │
└────────┬────────┘     └──────┬───────┘
         │                     │
         v                     v
┌─────────────────┐     ┌──────────────┐
│  DocumentClassifier│<──│ Skip if Exists│
└────────┬────────┘     └──────────────┘
         │
    ┌────┴────┬────────────┐
    v         v            v
 Filename  Content       LLM
 Patterns  Patterns    Fallback
    │         │            │
    └────┬────┴────────────┘
         v
┌─────────────────┐
│  Smart Chunking │
│  ~1500 chars    │
└────────┬────────┘
         v
┌─────────────────┐
│  ChromaDB Add   │
│  with Metadata  │
└────────┬────────┘
         v
┌─────────────────────┐
│  ChromaDB Vectors   │
│  (110K chunks)      │
└─────────────────────┘
```

## 2. Field Extraction Flow

How fields are extracted from documents using RAG:

```mermaid
flowchart TD
    A[Document Content] --> B[FieldExtractor]

    B --> C[DocumentClassifier.classify]
    C --> D{Document Type}

    D -->|INDIVIDUAL_ACQUITTAL_FORM| E[Single Grant Extraction]
    D -->|GRANT_AWARD_LIST| F[Multi-Grant Split]
    D -->|ANNUAL_ACQUITTAL_SUMMARY| F
    D -->|APPLICATION_SUBMISSION| F
    D -->|FINAL_REPORT| E
    D -->|BOARD_SUMMARY| F
    D -->|UNKNOWN| E

    F --> G[Split into Sections]
    G --> H[For Each Section]
    H --> E

    E --> I[Build ExtractionContext]
    I --> J[Get Type-Specific Hints]

    J --> K[LLMBackend.extract_fields]
    K --> L{Parse JSON Response}

    L -->|Success| M[Create Grant Object]
    L -->|Fail| N[Empty Grant + Warning]

    M --> O[Validate Extraction]
    N --> O

    O --> P{Check key_pillar}
    P -->|Invalid| Q[Fix to Health/Education/Welfare]
    P -->|Valid| R[Continue]

    Q --> R
    R --> S{Check Year}
    S -->|Out of Range| T[Reduce Confidence]
    S -->|Valid| U[Calculate Final Confidence]

    T --> U
    U --> V{Confidence >= 0.85?}

    V -->|Yes| W[Auto Approve]
    V -->|No| X{Confidence >= 0.50?}

    X -->|Yes| Y[Queue for Review]
    X -->|No| Z[Reject]

    W --> AA[FieldExtractionResult]
    Y --> AA
    Z --> AA

    style A fill:#e1f5fe
    style AA fill:#c8e6c9
```

## 3. Entity Resolution Flow

How researchers and institutions are matched to canonical entities:

```mermaid
flowchart TD
    A[Grant with Raw Names] --> B[EntityResolver]

    B --> C[Clean Name<br/>Remove titles/qualifications]

    C --> D{Check Cache}
    D -->|Hit| E[Return Cached Match]
    D -->|Miss| F[Resolution Strategies]

    F --> G{Has Reference ID?}
    G -->|Yes| H[Neo4j Lookup by Ref]
    G -->|No| I[Strategy 2]

    H --> J{Found in Graph?}
    J -->|Yes| K[Verify Name Similarity]
    J -->|No| I

    K -->|>70%| L[95% Confidence Match]
    K -->|<70%| I

    I --> M{Name + Year + Institution}
    M --> N[Fuzzy Match Known Researchers]

    N --> O{Match > 85%?}
    O -->|Yes| P[85% Confidence Match]
    O -->|No| Q{Name + Year Only}

    Q --> R{Match > 85%?}
    R -->|Yes| S[75% Confidence Match]
    R -->|No| T[Pure Fuzzy Match]

    T --> U[rapidfuzz WRatio]
    U --> V{Score >= Threshold?}

    V -->|Yes| W[Variable Confidence Match]
    V -->|No| X[New Researcher<br/>100% Confidence]

    L --> Y[ResearcherMatch]
    P --> Y
    S --> Y
    W --> Y
    X --> Y

    Y --> Z{Multiple Alternatives?}
    Z -->|Yes| AA[Flag for Review]
    Z -->|No| BB[Final Result]

    AA --> BB
    E --> BB

    style A fill:#e1f5fe
    style BB fill:#c8e6c9
```

**ASCII Version:**
```
┌─────────────────┐
│  Raw Grant Data │
│  CI: "Dr. John Smith PhD"
│  Inst: "adelaide uni"
└────────┬────────┘
         │
         v
┌─────────────────┐
│  Clean Names    │
│  -> "John Smith"│
│  -> "University of Adelaide"
└────────┬────────┘
         │
    ┌────┴────┬────────┬────────┐
    v         v        v        v
 Reference  Name+Year  Name   Fuzzy
 ID Match   +Inst      +Year  Only
   (95%)    (85%)     (75%)  (var)
    │         │        │        │
    └────┬────┴────────┴────────┘
         v
┌─────────────────┐
│  ResearcherMatch │
│  confidence: 0.XX│
│  alternatives: []│
└────────┬────────┘
         │
         v
┌─────────────────┐
│  Needs Review?  │
│  if uncertain   │
└─────────────────┘
```

## 4. Full Pipeline Orchestration

Complete end-to-end pipeline flow:

```mermaid
flowchart TD
    subgraph Init["Initialization"]
        A[PipelineConfig] --> B[ExtractionPipeline.__init__]
        B --> C[Create Output Dirs]
        C --> D[Init Database]
        D --> E[Init LLMBackend]
        E --> F[Init DocumentIngester]
        F --> G[Init All Components]
    end

    subgraph Stage1["Stage 1: INGESTION"]
        H[Scan Documents Dir] --> I[ingest_directory]
        I --> J[Process Each File]
        J --> K[Store in ChromaDB]
    end

    subgraph Stage2["Stage 2: EXTRACTION"]
        L[Query ChromaDB by Type] --> M[Group by Source File]
        M --> N[Reconstruct Content]
        N --> O[extract_from_document]
        O --> P[Save to SQLite]
    end

    subgraph Stage3["Stage 3: ENTITY_RESOLUTION"]
        Q[Load All Grants] --> R[resolve_grant_entities]
        R --> S[Update Institutions]
        S --> T[Flag Ambiguous]
    end

    subgraph Stage4["Stage 4: DEDUPLICATION"]
        U[find_duplicates] --> V[Build Year Blocks]
        V --> W[Compare Pairs]
        W --> X[Mark Duplicates]
    end

    subgraph Stage5["Stage 5: EXPORT"]
        Y[Get Approved Grants] --> Z[export_to_csv]
        Z --> AA[31-Column CSV]
    end

    Init --> Stage1
    Stage1 --> Stage2
    Stage2 --> Stage3
    Stage3 --> Stage4
    Stage4 --> Stage5

    Stage2 -.->|Low Confidence| RQ[(Review Queue)]
    Stage3 -.->|Ambiguous| RQ
    Stage4 -.->|Uncertain| RQ

    style A fill:#e1f5fe
    style AA fill:#c8e6c9
    style RQ fill:#fff3e0
```

## Signal Weights for Deduplication

| Signal | Confidence | Description |
|--------|------------|-------------|
| `reference_id_exact` | 1.00 | Exact reference ID match |
| `researcher_year_institution_amount` | 0.95 | All 4 signals match |
| `researcher_year_amount` | 0.85 | Name + Year + Amount match |
| `researcher_year_title` | 0.75 | Name + Year + Similar title |
| `researcher_year_only` | 0.65 | Name + Year match only |
| `similar_names_year` | 0.50 | Fuzzy name + Year |

## Confidence Thresholds

```mermaid
graph LR
    A[0.0] --> B[0.50]
    B --> C[0.70]
    C --> D[0.85]
    D --> E[0.95]
    E --> F[1.0]

    B -.- G[Reject]
    C -.- H[Low - Review]
    D -.- I[Medium - Review]
    E -.- J[High - Auto Approve]

    style G fill:#ffcdd2
    style H fill:#fff3e0
    style I fill:#fff9c4
    style J fill:#c8e6c9
```

| Range | Level | Action |
|-------|-------|--------|
| `< 0.50` | Too Low | Reject |
| `0.50 - 0.70` | Uncertain | Requires Review |
| `0.70 - 0.85` | Low | Requires Review |
| `0.85 - 0.95` | Medium | May Review |
| `>= 0.95` | High | Auto Approve |
