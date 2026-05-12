---
name: peer-review
description: "Combined rubric for peer review covering Methods, Statistics, and Narrative."
version: 1.0.0
author: HEM Pharma Research Pipeline
license: MIT
metadata:
  hermes:
    tags: [peer-review, methods, statistics, narrative]
    related_skills: [review-consolidation]
---

# Peer Review (Methods, Stats, Narrative)

## Goal
Evaluate the manuscript draft across three key axes:
1.  **Methods**: Research design, hypothesis pre-registration, appropriateness of KNHANES data, causal inference limits.
2.  **Statistics**: Statistical assumptions, multiple testing corrections, survey weights (MANDATORY for KNHANES), heterogeneity, publication bias.
3.  **Narrative**: Clarity, contribution articulation, acknowledgment of limitations, citation relevance.

## Requirements
- Provide specific scores (0-100) and actionable suggestions for each axis.

## Gotchas
- **Methods - Causal Inference**: Beware of making causal claims from observational, cross-sectional KNHANES data.
- **Stats - Survey Weights**: Failure to use KNHANES survey weights is an immediate rejection criterion. Beware of p-hacking and the "garden of forking paths".
- **Narrative - Overstatement**: Avoid exaggerating the contribution. Ensure limitations are fully explored.

## Output Schema (`kanban_complete` metadata)
```python
kanban_complete(
    summary="<axis> review completed. Score: N/100",
    metadata={
        "axis": "methods",  # or "stats", "narrative", or "combined"
        "overall_score": 72,
        "rubric_scores": {"design": 80, "causality": 60},
        "findings": [
            {"severity": "critical", "section": "Methods", "issue": "No weights used", "suggestion": "Apply svydesign"}
        ]
    }
)
```
