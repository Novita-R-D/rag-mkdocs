# UML Class Diagrams

All class diagrams for the RAG Grant Extraction System, rendered with Mermaid.

## 1. Core Data Model

The foundation data classes in `database.py`:

```mermaid
classDiagram
    class Grant {
        +str id
        +int year
        +str reference_id
        +str application_name
        +str applicant_title
        +str applicant_first_name
        +str applicant_last_name
        +str career_status_early_career
        +str phone
        +str mobile
        +str email
        +str administering_institution
        +str associate_investigators
        +str duration
        +str research_category
        +float amount_funded_exc_gst
        +str discipline
        +str key_pillar
        +str key_area
        +str summary_of_purpose
        +str acquittal_status
        +str research_impact
        +str publications
        +float confidence_score
        +str validation_status
        +to_dict() Dict
        +from_dict(data) Grant
    }

    class Researcher {
        +str id
        +str canonical_name
        +str orcid
        +str email
        +str created_at
    }

    class Institution {
        +str id
        +str canonical_name
        +str institution_type
        +str created_at
    }

    class ReviewQueueItem {
        +str id
        +str grant_id
        +float extraction_confidence
        +List~str~ needs_fields
        +str review_reason
        +str source_file
        +str status
        +str reviewer_notes
        +str created_at
    }

    class ExtractionFeedback {
        +str id
        +str grant_id
        +str source_file
        +Dict original_values
        +Dict corrected_values
        +str feedback_type
        +str document_type
    }

    class Database {
        +Path db_path
        +Connection _connection
        +connect() Connection
        +init_schema()
        +insert_grant(grant) str
        +get_grant(id) Grant
        +get_all_grants() List~Grant~
        +add_to_review_queue(item) str
        +get_pending_reviews() List~ReviewQueueItem~
        +add_feedback(feedback) str
        +get_stats() Dict
    }

    Database --> Grant : manages
    Database --> Researcher : manages
    Database --> Institution : manages
    Database --> ReviewQueueItem : manages
    Database --> ExtractionFeedback : manages
    Grant --> Researcher : applicant
    Grant --> Institution : administering
```

## 2. Pipeline Components

The orchestration layer in `pipeline.py`:

```mermaid
classDiagram
    class PipelineStage {
        <<enumeration>>
        INGESTION
        CLASSIFICATION
        EXTRACTION
        ENTITY_RESOLUTION
        DEDUPLICATION
        REVIEW
        EXPORT
    }

    class PipelineConfig {
        +str documents_dir
        +str output_dir
        +str database_path
        +str chroma_persist_dir
        +str llm_backend
        +str llm_model
        +int batch_size
        +float min_extraction_confidence
        +float min_entity_confidence
        +bool enable_entity_resolution
        +bool enable_deduplication
        +bool enable_neo4j
    }

    class StageResult {
        +PipelineStage stage
        +bool success
        +int items_processed
        +int items_failed
        +float duration_seconds
        +List~str~ errors
        +List~str~ warnings
        +Dict metadata
    }

    class PipelineResult {
        +bool success
        +datetime start_time
        +datetime end_time
        +Dict~PipelineStage,StageResult~ stage_results
        +int total_documents
        +int total_grants_extracted
        +int grants_pending_review
        +int grants_exported
        +str export_path
    }

    class ExtractionPipeline {
        +PipelineConfig config
        -Database _db
        -DocumentIngester _ingester
        -DocumentClassifier _classifier
        -FieldExtractor _extractor
        -EntityResolver _resolver
        -GrantDeduplicator _deduplicator
        -GrantExporter _exporter
        -LLMBackend _llm
        +run_ingestion() StageResult
        +run_extraction() StageResult
        +run_entity_resolution() StageResult
        +run_deduplication() StageResult
        +run_export() StageResult
        +run_full_pipeline() PipelineResult
        +get_pipeline_status() Dict
    }

    ExtractionPipeline --> PipelineConfig
    ExtractionPipeline --> StageResult : produces
    ExtractionPipeline --> PipelineResult : produces
    StageResult --> PipelineStage
```

## 3. LLM Backend Abstraction

The multi-LLM support in `llm_backends.py`:

```mermaid
classDiagram
    class ExtractionResult {
        +Dict fields
        +float confidence
        +str raw_response
        +str model_used
        +int tokens_used
    }

    class ClassificationResult {
        +str document_type
        +float confidence
        +str raw_response
    }

    class LLMBackend {
        <<abstract>>
        +extract_fields(context, schema, doc_type)* ExtractionResult
        +classify_document(content)* ClassificationResult
        +calculate_confidence(extraction)* float
        #_build_extraction_prompt(context, schema) str
        #_build_classification_prompt(content) str
        #_parse_json_response(response) Dict
    }

    class GeminiBackend {
        +str api_key
        +str model_name
        -Model _model
        +bool is_available
        +extract_fields() ExtractionResult
        +classify_document() ClassificationResult
        +calculate_confidence() float
    }

    class ClaudeBackend {
        +str api_key
        +str model_name
        -Client client
        +bool is_available
        +extract_fields() ExtractionResult
        +classify_document() ClassificationResult
        +calculate_confidence() float
    }

    class OllamaBackend {
        +str model_name
        +str base_url
        -bool _available
        +bool is_available
        +extract_fields() ExtractionResult
        +classify_document() ClassificationResult
        +calculate_confidence() float
    }

    LLMBackend <|-- GeminiBackend
    LLMBackend <|-- ClaudeBackend
    LLMBackend <|-- OllamaBackend
    LLMBackend --> ExtractionResult : produces
    LLMBackend --> ClassificationResult : produces
```

## 4. Document Processing

Document ingestion and extraction classes:

```mermaid
classDiagram
    class DocumentType {
        <<enumeration>>
        GRANT_AWARD_LIST
        ANNUAL_ACQUITTAL_SUMMARY
        INDIVIDUAL_ACQUITTAL_FORM
        FINAL_REPORT
        APPLICATION_SUBMISSION
        BOARD_SUMMARY
        UNKNOWN
    }

    class DocumentChunk {
        +str content
        +int chunk_index
        +int start_char
        +int end_char
        +Dict metadata
    }

    class IngestedDocument {
        +str doc_id
        +str filename
        +str filepath
        +DocumentType document_type
        +float classification_confidence
        +int num_chunks
        +int total_chars
        +datetime ingested_at
        +str content_hash
    }

    class DocumentIngester {
        +int chunk_size
        +int chunk_overlap
        +str collection_name
        -Client client
        -Collection collection
        -DocumentClassifier classifier
        +ingest_document(filepath) IngestedDocument
        +ingest_directory(dir) List~IngestedDocument~
        +search(query, n_results) List~Dict~
        +get_collection_stats() Dict
        +reset_collection()
    }

    class ExtractionContext {
        +str document_id
        +DocumentType document_type
        +str source_file
        +List~str~ chunks
        +List~str~ chunk_ids
        +List~float~ relevance_scores
    }

    class FieldExtractionResult {
        +Grant grant
        +float confidence
        +ExtractionContext extraction_context
        +str raw_llm_response
        +List~str~ warnings
        +bool needs_review
        +str review_reason
    }

    class FieldExtractor {
        +LLMBackend llm_backend
        -Client chroma_client
        +str collection_name
        +float min_confidence_auto
        +float min_confidence_review
        +retrieve_context(query) ExtractionContext
        +extract_from_context(ctx) FieldExtractionResult
        +extract_from_document(content) List~FieldExtractionResult~
    }

    class DocumentClassifier {
        +LLMBackend llm_backend
        +bool use_llm_fallback
        +classify(content, filename) ClassificationResult
        +get_extraction_hints(doc_type) Dict
    }

    DocumentIngester --> DocumentChunk : creates
    DocumentIngester --> IngestedDocument : produces
    DocumentIngester --> DocumentClassifier : uses
    FieldExtractor --> ExtractionContext : creates
    FieldExtractor --> FieldExtractionResult : produces
    FieldExtractor --> LLMBackend : uses
    FieldExtractor --> DocumentClassifier : uses
    DocumentClassifier --> DocumentType
```

## 5. Entity Resolution

Entity matching and resolution:

```mermaid
classDiagram
    class MatchConfidence {
        <<enumeration>>
        HIGH
        MEDIUM
        LOW
        UNCERTAIN
    }

    class ResearcherMatch {
        +str query_name
        +str matched_name
        +str researcher_id
        +float confidence
        +MatchConfidence confidence_level
        +List~str~ matching_signals
        +List~Tuple~ alternatives
    }

    class InstitutionMatch {
        +str query_name
        +str canonical_name
        +str institution_id
        +float confidence
        +MatchConfidence confidence_level
    }

    class EntityResolutionResult {
        +ResearcherMatch researcher_match
        +InstitutionMatch institution_match
        +List~ResearcherMatch~ associate_matches
        +bool needs_review
        +List~str~ review_reasons
    }

    class EntityResolver {
        -Neo4jKnowledgeGraph graph
        +float researcher_threshold
        +float institution_threshold
        -Dict _researcher_cache
        -Dict _institution_cache
        -Dict _known_researchers
        -Dict _known_institutions
        +load_ground_truth(dir) Dict
        +resolve_researcher(name, year, inst) ResearcherMatch
        +resolve_institution(name) InstitutionMatch
        +resolve_associates(str) List~ResearcherMatch~
        +resolve_grant_entities(...) EntityResolutionResult
        +register_researcher(name) str
        +register_institution(name) str
        +get_stats() Dict
    }

    class ResearcherNode {
        +str id
        +str canonical_name
        +str email
        +str orcid
    }

    class InstitutionNode {
        +str id
        +str canonical_name
        +str institution_type
    }

    class Neo4jKnowledgeGraph {
        +str uri
        +str user
        -Driver driver
        +create_researcher(name) ResearcherNode
        +create_institution(name) InstitutionNode
        +get_all_researchers() List~ResearcherNode~
        +get_all_institutions() List~InstitutionNode~
        +find_grant_by_reference(ref_id) Grant
    }

    EntityResolver --> ResearcherMatch : produces
    EntityResolver --> InstitutionMatch : produces
    EntityResolver --> EntityResolutionResult : produces
    EntityResolver --> Neo4jKnowledgeGraph : uses
    Neo4jKnowledgeGraph --> ResearcherNode : manages
    Neo4jKnowledgeGraph --> InstitutionNode : manages
    ResearcherMatch --> MatchConfidence
    InstitutionMatch --> MatchConfidence
```

## 6. Deduplication

Duplicate detection and merging:

```mermaid
classDiagram
    class DuplicateConfidence {
        <<enumeration>>
        EXACT
        HIGH
        MEDIUM
        LOW
        UNLIKELY
    }

    class DuplicateCandidate {
        +str grant_a_id
        +str grant_b_id
        +float confidence
        +DuplicateConfidence confidence_level
        +List~str~ matching_signals
        +str recommended_action
        +grant_ids Tuple
    }

    class DeduplicationResult {
        +int total_grants
        +List~DuplicateCandidate~ duplicate_pairs
        +int exact_duplicates
        +int probable_duplicates
        +int needs_review
        +int unique_grants
    }

    class GrantDeduplicator {
        +Database db
        +float name_threshold
        +float title_threshold
        -Dict _year_blocks
        -Dict _name_blocks
        +compare_grants(a, b) DuplicateCandidate
        +find_duplicates(grants) DeduplicationResult
        +find_duplicates_for_grant(grant) List~DuplicateCandidate~
        +merge_grants(primary, secondary) Grant
        -_normalize_name(name) str
        -_names_match(n1, n2) Tuple
        -_amounts_match(a1, a2) bool
        -_titles_match(t1, t2) Tuple
        -_build_blocks(grants)
    }

    class MatchResult {
        +str grant_a_id
        +str grant_b_id
        +float overall_score
        +Dict signal_scores
        +bool is_match
    }

    class UnifiedGrant {
        +str primary_grant_id
        +List~str~ merged_grant_ids
        +Grant merged_data
        +float confidence
    }

    class CrossDocumentMatcher {
        +float name_similarity_threshold
        +float institution_similarity_threshold
        +match_grants(grant, candidates) List~MatchResult~
        +unify_grants(matches) UnifiedGrant
    }

    GrantDeduplicator --> DuplicateCandidate : produces
    GrantDeduplicator --> DeduplicationResult : produces
    DuplicateCandidate --> DuplicateConfidence
    CrossDocumentMatcher --> MatchResult : produces
    CrossDocumentMatcher --> UnifiedGrant : produces
```

## Class Summary

| Module | Classes | Dataclasses | Enums |
|--------|---------|-------------|-------|
| `database.py` | 1 (Database) | 5 | 0 |
| `pipeline.py` | 1 (ExtractionPipeline) | 3 | 1 |
| `llm_backends.py` | 4 (LLMBackend + 3 implementations) | 2 | 0 |
| `ingestion.py` | 1 (DocumentIngester) | 2 | 0 |
| `document_classifier.py` | 1 (DocumentClassifier) | 1 | 1 |
| `field_extractor.py` | 1 (FieldExtractor) | 2 | 0 |
| `entity_resolver.py` | 1 (EntityResolver) | 4 | 1 |
| `deduplicator.py` | 2 (Deduplicator + Matcher) | 4 | 1 |
| **Total** | **~12 classes** | **~23 dataclasses** | **4 enums** |
