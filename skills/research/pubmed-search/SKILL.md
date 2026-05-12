---
name: pubmed-search
description: "Search PubMed via E-utilities API to find relevant meta-analyses and primary studies. Combines MeSH terms and boolean operators."
version: 1.0.0
author: HEM Pharma Research Pipeline
license: MIT
metadata:
  hermes:
    tags: [pubmed, literature-search, e-utilities, meta-analysis]
    related_skills: [feasibility-assessment]
---

# PubMed Search

## Goal
Query the PubMed E-utilities API using constructed search strings (combining MeSH terms and boolean logic) to retrieve publication metadata (PMIDs, abstracts, key fields) for downstream feasibility assessment.

## Requirements
- Use PubMed E-utilities API (eSearch, eSummary/eFetch).
- Construct targeted queries using boolean operators (AND, OR, NOT) and MeSH terms where appropriate.
- Retrieve a structured list of results.

## Gotchas
- **Rate Limit**: Max 3 requests per second without an API key (10 req/sec with key). Implement sleep/retry logic.
- **API Key**: If executing large batches, an NCBI API key is highly recommended.
- **Synonyms & Abbreviations**: Medical terms have many variations. Ensure search strings account for synonyms (or rely on MeSH auto-mapping).
- **Date Filters**: Pay attention to the date range of the search to ensure relevance and timeliness.

## Output Schema (`kanban_complete` metadata)
```python
kanban_complete(
    summary="PubMed search completed for <keyword>",
    metadata={
        "search_query": "...",
        "total_results": N,
        "results_fetched": M,
        "results_file": "path/to/results.json"
    }
)
```
