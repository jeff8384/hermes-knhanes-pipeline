---
name: meta-analysis-r
description: "Perform meta-analysis in R using meta and metafor packages to pool effect sizes, assess heterogeneity, and evaluate publication bias."
version: 1.0.0
author: HEM Pharma Research Pipeline
license: MIT
metadata:
  hermes:
    tags: [r, meta-analysis, metafor, statistics]
    related_skills: [knhanes-data-handling]
---

# Meta-Analysis in R

## Goal
Pool effect sizes extracted from the literature and KNHANES data using R packages (`meta`, `metafor`). Generate forest plots, calculate heterogeneity (I²), and assess publication bias.

## Requirements
- Use `meta` or `metafor` packages in R.
- Key functions: `metagen()`, `metabin()`, `metacont()`, `forest()`, `funnel()`, `bias_egger()`.
- Explicitly state whether fixed or random effects models are used and justify the choice.

## Gotchas
- **Model Selection**: Clearly justify fixed vs. random effects. Random effects are usually preferred for synthesizing KNHANES + diverse literature.
- **Heterogeneity (I²)**: High I² indicates substantial variance between studies. Interpret carefully; a random-effects model does not fix high heterogeneity, it only models it.
- **Small Study Effects**: Be cautious when combining small literature studies with the large KNHANES sample.
- **Publication Bias**: Funnel plots and Egger's test require a sufficient number of studies (typically >10) to be reliable.

## Output Schema (`kanban_complete` metadata)
```python
kanban_complete(
    summary="Meta-analysis pooling completed.",
    metadata={
        "pooled_estimate": X.XX,
        "heterogeneity_i2": X.X,
        "model_used": "random-effects",
        "forest_plot_path": "analysis/forest_plot.png",
        "funnel_plot_path": "analysis/funnel_plot.png"
    }
)
```
