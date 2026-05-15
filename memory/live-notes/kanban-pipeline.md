# Kanban Orchestration Pipeline

## Overview
This repository contains a full multi-agent Kanban pipeline for Hermes, specifically designed for Pattern B Meta-analysis (KNHANES data + PubMed literature).

## Architecture
The pipeline uses the "Decompose, Route, Summarize" philosophy. 
- **Orchestrator**: `paper-pipeline-orchestrator` (Routes tasks, never executes work directly).
- **Workers**: 9 specialized workers (researchers, analysts, reviewers, drafters) that process specific sub-tasks.

## Repository Details
- **GitHub**: https://github.com/jeff8384/hermes-knhanes-pipeline
- **Local Path**: `/Users/sy/workspace/hermes-knhanes-pipeline/`

## Built-in Skill Dependencies
Any agent operating this pipeline must rely on two core built-in skills (do not re-invent):
- `kanban-orchestrator` (for the orchestrator profile)
- `kanban-worker` (auto-loaded for all worker profiles)

## Operation Guide
To start the pipeline, the orchestrator needs to be invoked via the CLI:
```bash
hermes start paper-pipeline-orchestrator \
  --goal "Conduct a meta-analysis on '<KEYWORD>' using KNHANES data" \
  --data-path "/absolute/path/to/knhanes/data/" \
  --keyword "<KEYWORD>"
```

### Key Concepts
- **Workspace Isolation**: Workers execute in isolated directories (`scratch` or `worktree`).
- **Dependencies**: Tasks are chained using `parents=[task_id]` in `kanban_create`.
- **Handoff**: Output metadata must be structured in `kanban_complete` so downstream workers can parse it.
- **Human-in-the-loop**: Use `kanban_block` to stop execution and wait for human review/input when rules are violated or checkpoints are reached.

## Reference
- See the Obsidian guide for conceptual details: `~/Documents/Obsidian Vault/Claude/Knowledge/Hermes-Kanban-Orchestration-Guide.md`
- KNHANES Survey Rules (Weighting, Pooling, Conversion, Domain, Mapping) are enforced strictly.
