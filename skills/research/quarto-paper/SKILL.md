---
name: quarto-paper
description: "Draft an IMRaD structured manuscript using Quarto, integrating analysis results, references, and AI authorship disclaimers."
version: 1.0.0
author: HEM Pharma Research Pipeline
license: MIT
metadata:
  hermes:
    tags: [quarto, manuscript-writing, imrad, academic-publishing]
    related_skills: [meta-analysis-r, knhanes-data-handling]
---

# Quarto Paper Drafting

## Goal
Write an English manuscript in Quarto following the standard IMRaD (Introduction, Methods, Results, and Discussion) structure. Integrate the references (`references.bib`) and automatically include AI utilization statements.

## Requirements
- Output must be a valid Quarto (`.qmd`) document.
- Follow standard IMRaD structure.
- Auto-generate figure and table numbers.

## Gotchas
- **AI Authorship/Utilization**: MUST include an AI utilization statement in the Acknowledgments section. Failure to do so violates the pre-registered `AI_AUTHORSHIP_MISSING` rule.
- **Citation Formatting**: Ensure consistent citation styling (specify a Citation Style Language (CSL) if necessary).
- **Limitations Section**: Never omit the Limitations section in the Discussion.

## Output Schema (`kanban_complete` metadata)
```python
kanban_complete(
    summary="Draft vX completed in Quarto.",
    metadata={
        "draft_version": "v1",
        "word_count": N,
        "citations_count": M,
        "file_path": "paper/paper.qmd",
        "ai_disclaimer_included": True
    }
)
```
