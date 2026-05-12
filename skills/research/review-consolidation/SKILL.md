---
name: review-consolidation
description: "Consolidate peer reviews, resolve conflicts based on evidence, and generate a prioritized action list."
version: 1.0.0
author: HEM Pharma Research Pipeline
license: MIT
metadata:
  hermes:
    tags: [meta-review, consolidation, peer-review]
    related_skills: [peer-review]
---

# Review Consolidation

## Goal
Integrate feedback from the Methods, Statistics, and Narrative reviewers. Resolve conflicting opinions using evidence-based policies and output a unified score and prioritized list of revision actions.

## Requirements
- **Conflict Resolution Policy**:
  - Statistical facts vs. others → Stats prevails.
  - Methodological soundness vs. narrative → Methods prevails.
  - Narrative clarity vs. minor technicalities → Narrative prevails.
  - Equal priority conflicts → Meta-reviewer discretion based on evidence.

## Gotchas
- **Averaging Trap**: Do not simply average scores if critical flaws exist. A critical method/stat error should bring the overall score down significantly, not be masked by good narrative scores.
- **Actionable Feedback**: Ensure the prioritized list is actionable for the `revision-applier` agent.

## Output Schema (`kanban_complete` metadata)
```python
kanban_complete(
    summary="3 reviews consolidated. Integrated score: X/100",
    metadata={
        "integrated_score": X,
        "preregistered_violations": [],
        "actions_prioritized": [
            {"rank": 1, "severity": "critical", "source_reviewer": "stats", "action": "..."}
        ],
        "auto_pass_eligible": True/False
    }
)
```
