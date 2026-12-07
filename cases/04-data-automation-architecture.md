# Case 4: Data Automation Architecture

**Type:** architecture proposal.

## Context and objective

A recurring process combined sources in unstable formats (Excel, CSV, APIs, PDF and images). The proposal aimed to reduce manual effort per cycle, standardize the sources, validate completeness and consistency before consolidation, and make each run traceable.

## Proposed architecture

![Proposed architecture](../assets/automation/architecture-proposal.png)

*Architecture proposal: a conceptual flow with no real client data.*

Six stages: sources, acquisition, standardization, transformation, validation and consolidation. Orchest orchestrates them with recurring runs, idempotency (repeating a run without duplicating its effect), retries, per-run logs and alerts, and on-demand reprocessing.

## My contribution

I took part in the discovery, designed the architecture and wrote the proposal.

## Technologies

Orchest, Python, source-specific acquisition, schema and consistency validation.

## Deliverable

Discovery, architecture design and a written proposal.
