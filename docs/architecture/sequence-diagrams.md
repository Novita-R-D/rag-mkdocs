# Sequence Diagrams

Interaction sequences showing how components communicate during key operations.

## 1. Single Document Extraction

Complete flow for extracting grants from one document:

```mermaid
sequenceDiagram
    participant U as User/Pipeline
    participant FE as FieldExtractor
    participant DC as DocumentClassifier
    participant CH as ChromaDB
    participant LLM as LLMBackend
    participant DB as Database

    U->>FE: extract_from_document(content, filename)

    FE->>DC: classify(content, filename)
    DC->>DC: _classify_by_filename()

    alt Filename Pattern Match
        DC-->>FE: ClassificationResult(type, 0.90)
    else Content Pattern Match
        DC->>DC: _classify_by_content()
        DC-->>FE: ClassificationResult(type, 0.70-0.95)
    else LLM Fallback
        DC->>LLM: classify_document(content)
        LLM-->>DC: {document_type, confidence}
        DC-->>FE: ClassificationResult(type, confidence)
    end

    FE->>FE: get_extraction_hints(doc_type)

    alt Single Grant Document
        FE->>FE: Create ExtractionContext
    else Multi-Grant Document
        FE->>FE: _split_into_grant_sections()
        loop Each Section
            FE->>FE: Create ExtractionContext
        end
    end

    FE->>LLM: extract_fields(context, schema, doc_type)
    LLM->>LLM: _build_extraction_prompt()
    LLM->>LLM: Generate Response
    LLM->>LLM: _parse_json_response()
    LLM-->>FE: ExtractionResult(fields, confidence)

    FE->>FE: _parse_to_grant(fields)
    FE->>FE: _validate_extraction(grant)

    alt Confidence >= 0.85
        FE->>FE: grant.validation_status = "auto_approved"
    else Confidence < 0.85
        FE->>FE: grant.validation_status = "pending"
        FE->>FE: needs_review = True
    end

    FE-->>U: List[FieldExtractionResult]

    U->>DB: upsert_grant(grant)

    alt needs_review
        U->>DB: add_to_review_queue(item)
    end
```

## 2. Entity Resolution Process

How a researcher name is resolved to a canonical entity:

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant ER as EntityResolver
    participant Cache as _researcher_cache
    participant KR as _known_researchers
    participant Graph as Neo4jKnowledgeGraph

    P->>ER: resolve_researcher(name, year, institution, ref_id)

    ER->>ER: _clean_name(name)
    Note over ER: Remove "Dr.", "PhD", etc.

    ER->>Cache: Check cache_key

    alt Cache Hit
        Cache-->>ER: Cached ResearcherMatch
        ER-->>P: ResearcherMatch
    else Cache Miss

        alt Has Reference ID & Graph Available
            ER->>Graph: find_grant_by_reference(ref_id)
            Graph-->>ER: Grant or None

            alt Grant Found
                ER->>Graph: get_grant_researcher(grant.id)
                Graph-->>ER: ResearcherNode
                ER->>ER: Verify name similarity (fuzz.ratio)
                alt Similarity > 70%
                    ER->>ER: confidence = 0.95
                    Note over ER: Signal: reference_id_match
                end
            end
        end

        alt No Match Yet & Has Year+Institution
            ER->>KR: Iterate known researchers
            loop Each Known Researcher
                ER->>ER: fuzz.ratio(query, known)
                alt Similarity > 85%
                    ER->>Graph: get_researcher_affiliations(id)
                    Graph-->>ER: List[affiliations]
                    alt Affiliation matches year+institution
                        ER->>ER: confidence = 0.85 * name_sim
                        Note over ER: Signal: name_year_institution
                    end
                end
            end
        end

        alt No Match Yet & Has Year
            ER->>KR: Iterate known researchers
            loop Each Known Researcher
                ER->>ER: fuzz.ratio(query, known)
                alt Similarity > 85%
                    ER->>ER: confidence = 0.75 * name_sim
                    Note over ER: Signal: name_year
                end
            end
        end

        alt Still No Match
            ER->>ER: rapidfuzz.process.extract(query, known_names)

            alt Best score >= threshold
                ER->>ER: confidence = score / 100
                Note over ER: Signal: fuzzy_name_match
            else Below threshold
                ER->>ER: confidence = 1.0
                Note over ER: Signal: new_researcher
            end
        end

        ER->>ER: Create ResearcherMatch
        ER->>Cache: Store result
        ER-->>P: ResearcherMatch
    end

    P->>P: Check if needs_review

    alt alternatives.length > 0 OR confidence_level == UNCERTAIN
        P->>P: Add to review queue
    end
```

## 3. Deduplication Process

How duplicate grants are identified:

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant DD as GrantDeduplicator
    participant DB as Database

    P->>DD: find_duplicates(grants)

    DD->>DD: _build_blocks(grants)
    Note over DD: Group by year and name prefix

    loop Each Year Block
        loop Each Grant Pair in Block
            DD->>DD: compare_grants(grant_a, grant_b)

            alt Reference IDs Match
                DD->>DD: confidence = 1.0
                Note over DD: Signal: reference_id_exact
            else Same Year
                DD->>DD: _names_match(a.name, b.name)

                alt Names Match (>85%)
                    DD->>DD: Check institution similarity
                    DD->>DD: _amounts_match(a.amount, b.amount)
                    DD->>DD: _titles_match(a.title, b.title)

                    alt All signals match
                        DD->>DD: confidence = 0.95
                    else Name + Amount match
                        DD->>DD: confidence = 0.85
                    else Name + Title match
                        DD->>DD: confidence = 0.75
                    else Name only
                        DD->>DD: confidence = 0.65
                    end
                end
            end

            alt confidence >= 0.60
                DD->>DD: _determine_action(a, b, confidence)

                alt EXACT confidence
                    DD->>DD: Compare completeness
                    DD->>DD: action = keep_more_complete
                else HIGH/MEDIUM
                    DD->>DD: action = merge
                else LOW
                    DD->>DD: action = review
                end

                DD->>DD: Add DuplicateCandidate to results
            end
        end
    end

    DD->>DD: Count by confidence level
    DD->>DD: Calculate unique_grants estimate
    DD-->>P: DeduplicationResult

    P->>P: Handle exact duplicates

    loop Each EXACT duplicate
        P->>DB: mark_grant_duplicate(dup_id, primary_id)
    end
```

## 4. Full Pipeline Execution

High-level pipeline orchestration:

```mermaid
sequenceDiagram
    participant U as User
    participant EP as ExtractionPipeline
    participant ING as DocumentIngester
    participant EXT as FieldExtractor
    participant RES as EntityResolver
    participant DED as GrantDeduplicator
    participant EXP as GrantExporter
    participant DB as Database

    U->>EP: run_full_pipeline()
    EP->>EP: _ensure_initialized()

    rect rgb(200, 230, 255)
        Note over EP,ING: Stage 1: INGESTION
        EP->>ING: ingest_directory(documents_dir)
        ING->>ING: Find *.md files
        loop Each File
            ING->>ING: ingest_document(filepath)
        end
        ING-->>EP: List[IngestedDocument]
        EP->>EP: StageResult(INGESTION)
    end

    rect rgb(255, 230, 200)
        Note over EP,EXT: Stage 2: EXTRACTION
        EP->>ING: search(query, n_results=1000)
        ING-->>EP: Document chunks by type
        loop Each Source File
            EP->>EXT: extract_from_document(content, filename)
            EXT-->>EP: List[FieldExtractionResult]
        end
        loop Each Grant
            EP->>DB: upsert_grant(grant)
            alt Low Confidence
                EP->>DB: add_to_review_queue(item)
            end
        end
        EP->>EP: StageResult(EXTRACTION)
    end

    rect rgb(230, 255, 200)
        Note over EP,RES: Stage 3: ENTITY_RESOLUTION
        EP->>DB: get_all_grants()
        loop Each Grant
            EP->>RES: resolve_grant_entities(...)
            RES-->>EP: EntityResolutionResult
            EP->>DB: upsert_grant(updated_grant)
            alt Needs Review
                EP->>DB: add_to_review_queue(item)
            end
        end
        EP->>EP: StageResult(ENTITY_RESOLUTION)
    end

    rect rgb(255, 255, 200)
        Note over EP,DED: Stage 4: DEDUPLICATION
        EP->>DB: get_all_grants()
        EP->>DED: find_duplicates(grants)
        DED-->>EP: DeduplicationResult
        loop Each Exact Duplicate
            EP->>DB: mark_grant_duplicate(dup_id, primary_id)
        end
        EP->>EP: StageResult(DEDUPLICATION)
    end

    rect rgb(200, 255, 230)
        Note over EP,EXP: Stage 5: EXPORT
        EP->>DB: get_approved_grants()
        EP->>EXP: export_to_csv(grants, filepath)
        EXP-->>EP: ExportResult
        EP->>EP: StageResult(EXPORT)
    end

    EP-->>U: PipelineResult
```

## Key Interactions Summary

| Operation | Components Involved | Data Flow |
|-----------|---------------------|-----------|
| **Ingestion** | DocumentIngester → DocumentClassifier → ChromaDB | Markdown → Chunks → Vectors |
| **Extraction** | FieldExtractor → LLMBackend → Database | Vectors → Grant Objects → SQLite |
| **Resolution** | EntityResolver → Neo4j/Cache → Database | Raw Names → Canonical Names |
| **Deduplication** | GrantDeduplicator → Database | Grants → Unique Grants |
| **Export** | GrantExporter → Database | SQLite → CSV (31 columns) |
