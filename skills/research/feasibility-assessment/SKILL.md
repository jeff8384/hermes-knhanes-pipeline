---
name: feasibility-assessment
description: "Evaluate the feasibility of a meta-analysis based on PubMed search results and existing literature gaps."
version: 1.0.0
author: HEM Pharma Research Pipeline
license: MIT
metadata:
  hermes:
    tags: [feasibility, literature-review, gap-analysis, meta-analysis]
    related_skills: [pubmed-search, knhanes-data-handling]
---

# Feasibility Assessment

## Goal
Analyze PubMed search results to determine if a new meta-analysis is viable. The assessment should evaluate the number of existing meta-analyses, primary studies, recent activity (last 5 years), clarity of the research gap, and whether the gap can be addressed using KNHANES data.

## Requirements
- Input: PubMed search results (abstracts, metadata).
- Output: A feasibility report containing a score (0-100), a gap summary, and suggested refined keywords if necessary.

## Gotchas
- **Saturated Topics**: If there are already many recent meta-analyses on the exact topic, the contribution of a new one is weak. The feasibility score should reflect this.
- **Novelty vs. Data Availability**: A highly novel keyword might have too few primary studies to pool for a meta-analysis.
- **KNHANES Applicability**: Ensure the identified gap can actually be addressed by variables available in the KNHANES dataset.

## Output Schema (`kanban_complete` metadata)
```python
kanban_complete(
    summary="Feasibility assessment completed. Score: X/100",
    metadata={
        "feasibility_score": X,
        "existing_meta_analyses": N,
        "latest_year": YYYY,
        "gap_summary": "...",
        "refined_keywords": ["..."],
        "approve_proceed": True/False
    }
)
```
