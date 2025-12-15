# Document Types Reference

Detailed reference for the 7 document types in the CRF grant corpus.

## Type Overview

| Type | Count | Era | Key Identifier |
|------|-------|-----|----------------|
| Grant Award Lists | ~20 | 1977-2000s | Year.md filename |
| Annual Acquittal Summary | ~15 | 2001-2005 | "Acquittal of Research Projects" |
| Individual Acquittal Form | ~300 | Various | "PROJECT REFERENCE #" |
| Final Report | ~50 | Various | "Final Report" in filename |
| Application Submission | ~30 | 2021-2023 | "submissions-report" |
| Board Summary | ~20 | Various | "CRF-BRD-" prefix |
| Unknown | ~10 | Various | Unclassified |

---

## 1. Grant Award Lists

Historical grant lists from 1977-2000s with funding recommendations.

### Identification

**Filename patterns:**
- `1985.md`, `1999.md` (year only)
- `1992_3.md` (year with suffix)
- `YYYY_grants.md`

**Content patterns:**
- `AMOUNT RECOMMENDED`
- `C.I. |` (table column)
- `INSTITUTION |`

### Structure

```markdown
# 1985

| C.I. | INSTITUTION | PROJECT | AMOUNT RECOMMENDED |
|------|-------------|---------|-------------------|
| Smith, John | University of Adelaide | Cancer Research | $30,000 |
| Doe, Jane | Flinders University | Diabetes Study | $25,000 |
```

### Extraction Strategy

- **Method**: Table parsing
- **Multi-grant**: Yes (one per row)
- **Amount column**: "AMOUNT RECOMMENDED"
- **Year source**: Filename or header

### Fields Available

| Field | Availability |
|-------|--------------|
| year | From filename/header |
| applicant_first_name | From CI column |
| applicant_last_name | From CI column |
| administering_institution | From table |
| application_name | PROJECT column |
| amount_funded_exc_gst | AMOUNT RECOMMENDED |

---

## 2. Annual Acquittal Summary

Excel-converted summaries from 2001-2005 with grant allocation data.

### Identification

**Filename patterns:**
- `2001-02_Acquittal_of_Research_Projects_2001-02.md`
- `YYYY_fully_acquitted.md`
- `*Acquittal*Summary*.md`

**Content patterns:**
- `Grant Allocated`
- `Amount Expended`
- `Chief Investigator | Institute`

### Structure

```markdown
# Acquittal of Research Projects 2001-02

| Chief Investigator | Institute | Project | Grant Allocated | Amount Expended | Comments |
|-------------------|-----------|---------|-----------------|-----------------|----------|
| Smith, John | Adelaide | Cancer Study | $50,000 | $48,500 | Complete |
```

### Extraction Strategy

- **Method**: Structured table parsing
- **Multi-grant**: Yes
- **Amount column**: "Grant Allocated"
- **Year source**: Filename (YYYY-YY format)

### Fields Available

| Field | Availability |
|-------|--------------|
| year | From filename |
| applicant_first_name | From CI column |
| applicant_last_name | From CI column |
| administering_institution | Institute column |
| application_name | Project column |
| amount_funded_exc_gst | Grant Allocated |
| research_impact | Comments column (partial) |

---

## 3. Individual Acquittal Form

Single grant completion reports with detailed outcomes.

### Identification

**Filename patterns:**
- `0006011697_Chin_Acquittal*.md`
- `CRF-BRD-*Acquittal*.md`
- `*Acquittal*report*.md`

**Content patterns:**
- `PROJECT REFERENCE #:`
- `TOTAL GRANT:`
- `CHIEF INVESTIGATOR:`
- `ASSOCIATE INVESTIGATORS:`

### Structure

```markdown
# Grant Acquittal Form

PROJECT REFERENCE #: 22-20669673

CHIEF INVESTIGATOR: Dr John Smith

ASSOCIATE INVESTIGATORS: Jane Doe, Bob Johnson

ADMINISTERING INSTITUTION: The University of Adelaide

PROJECT TITLE: Novel Cancer Immunotherapy Research

TOTAL GRANT: $50,000

ACQUITTAL STATUS: Complete

## Summary of Project Outcomes

The research achieved significant breakthroughs...

## Publications

1. Smith J et al. (2023) Journal of Cancer Research...
```

### Extraction Strategy

- **Method**: Form field extraction (regex + LLM)
- **Multi-grant**: No (single grant per document)
- **Amount column**: "TOTAL GRANT"

### Fields Available

| Field | Availability |
|-------|--------------|
| reference_id | PROJECT REFERENCE # |
| applicant_first_name | CHIEF INVESTIGATOR |
| applicant_last_name | CHIEF INVESTIGATOR |
| associate_investigators | ASSOCIATE INVESTIGATORS |
| administering_institution | RECIPIENT ORG |
| application_name | PROJECT TITLE |
| amount_funded_exc_gst | TOTAL GRANT |
| acquittal_status | ACQUITTAL STATUS |
| research_impact | Outcomes section |
| publications | Publications section |

---

## 4. Final Report

Narrative research reports with outcomes and publications.

### Identification

**Filename patterns:**
- `CH7 CRF-grant 19713932 Dibbens Final Report LD.md`
- `Grant 123456 Final Report.md`
- `*Final Report*.md`

**Content patterns:**
- `Final Report`
- `Key Project Outcomes`
- `Channel 7 Children's Research Foundation`

### Structure

```markdown
# Final Report

| Field | Value |
|-------|-------|
| Reference | 19713932 |
| Chief Investigator | Prof Jane Doe |
| Title | Childhood Epilepsy Research |

## Key Project Outcomes

This research project achieved the following...

## Publications

Smith J et al. (2023)...
```

### Extraction Strategy

- **Method**: Narrative extraction (LLM-heavy)
- **Multi-grant**: No
- **Amount column**: None (not typically present)

### Fields Available

| Field | Availability |
|-------|--------------|
| reference_id | From header table |
| applicant_first_name | CI field |
| applicant_last_name | CI field |
| application_name | Title field |
| research_impact | Outcomes section |
| publications | Publications section |

---

## 5. Application Submission

95-column grant applications with full applicant data.

### Identification

**Filename patterns:**
- `2023_GRANTS_submissions-report-grant-application-2023*.md`
- `*EOI_Submissions*.md`
- `*Application*Submission*.md`

**Content patterns:**
- `Application ID`
- `Submission Date`
- `Proposed Budget`

### Structure

These are converted from multi-column Excel exports with ~95 columns per application.

### Extraction Strategy

- **Method**: Column mapping (direct field extraction)
- **Multi-grant**: Yes (one per row/section)
- **Amount column**: None (requested amount, not funded)

### Fields Available

Nearly all fields are available:
- All applicant details (title, name, contact)
- Career status
- Institution
- Project details
- Research category, discipline
- Key pillar and area
- Full significance description

---

## 6. Board Summary

Board meeting summaries with grant status updates.

### Identification

**Filename patterns:**
- `CRF-BRD-123456.md` (without "Acquittal")
- `Board Summary*.md`
- `Board Report*.md`

**Content patterns:**
- `Board Meeting`
- `Agenda Item`
- `Board resolved`

### Structure

```markdown
# Board Meeting Summary

## Agenda Item 3: Grant Updates

### PROJECT REFERENCE #: 24-12345678

Status: Approved for extension
Researcher: Dr John Smith
...
```

### Extraction Strategy

- **Method**: LLM extraction (varied structure)
- **Multi-grant**: Yes (multiple projects per meeting)
- **Amount column**: Varies

### Fields Available

| Field | Availability |
|-------|--------------|
| reference_id | From project sections |
| applicant_last_name | Variable |
| acquittal_status | Status updates |
| key_pillar | Sometimes mentioned |

---

## 7. Unknown

Documents that don't match any known patterns.

### Handling

1. Falls through filename and content pattern matching
2. If LLM fallback enabled, attempts LLM classification
3. If still unknown, flagged for manual review

### Extraction Strategy

- **Method**: Generic LLM extraction
- **Multi-grant**: Assumed single
- **Confidence**: Lower (typically < 0.7)

---

## Classification Priority

Documents are classified in this order:

```
1. Filename patterns (0.90 confidence)
   ↓ (if no match)
2. Content patterns (0.70-0.95 confidence)
   ↓ (if confidence < threshold)
3. LLM fallback (variable confidence)
   ↓ (if still unknown)
4. Mark as UNKNOWN
```

## Multi-Grant Detection

| Type | Multi-Grant | Detection |
|------|-------------|-----------|
| Grant Award Lists | Yes | Table rows |
| Annual Acquittal Summary | Yes | Table rows |
| Individual Acquittal Form | No | Single form |
| Final Report | No | Single report |
| Application Submission | Yes | Application ID sections |
| Board Summary | Yes | PROJECT REFERENCE sections |
| Unknown | No (default) | - |

## Extraction Hints by Type

```python
classifier.get_extraction_hints(DocumentType.INDIVIDUAL_ACQUITTAL_FORM)
# Returns:
# {
#   "priority_fields": [...],
#   "field_patterns": {...},
#   "extraction_method": "form_field_extraction",
#   "multi_grant": False,
#   "amount_column": "TOTAL GRANT"
# }
```

Use these hints to customize extraction per document type.
