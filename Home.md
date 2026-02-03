Welcome to the Directed-Evolution-Portal wiki!

# Home

## Overview
The Directed Evolution Portal is a web application for staging, parsing, and analyzing directed evolution experiments in a closed-loop Design-Build-Test-Learn (DBTL) workflow. It supports UniProt integration, plasmid validation, experimental data ingestion, analysis of protein variants, and visualization of evolutionary progress.

The portal is designed to be modular and generalizable: each stage is implemented as a standalone component that can be tested and extended independently. This structure ensures reliability, supports team development, and aligns with professional software standards expected in bioinformatics pipelines.

## DBTL Pipeline Summary
- Design: select target protein (UniProt) and experimental parameters
- Build: generate variant library (plasmid constructs)
- Test: measure activity (DNA and protein yields)
- Learn: analyze results and identify top variants

## Quick Links
- Installation / Setup
- Web Portal Skeleton (Auth + Routing + DB)
- Data Ingestion + QC
- Plasmid Validation + Sequence Pipeline (Part C)
- Mutation Calling + Activity Score
- Visualizations + Reporting
- Testing
- Limitations & Future Work

# Installation / Setup

## Prerequisites
- Python 3.11+ (recommended)
- pip and venv
- macOS/Linux terminal (Windows works with PowerShell)

## Setup
    python -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt

## Run Flask
    flask --app app:create_app run

Open in browser:
    http://127.0.0.1:5000/

## Notes
- If you see a ModuleNotFoundError, ensure the virtual environment is activated.
- For the staging page: http://127.0.0.1:5000/staging/

# Part A — Web Portal Skeleton (Auth + Routing + DB)

## Overview
This module provides the core Flask application structure, authentication, routing, and database integration needed for a usable portal.

## Key Components
- Framework: Flask + SQLAlchemy
- Auth: registration/login with secure password hashing
- Routes: home, auth, staging, data upload, analysis
- DB: relational schema for users, experiments, variants

## Why This Matters
A clean, consistent portal structure supports usability and maintainability, which directly impacts functionality and coding style marks.

# Part B — Data Ingestion + QC (TSV/JSON)

## Supported Formats
- TSV and JSON
- Dynamic schema support for extra metadata columns

## QC Rules
- Essential fields (e.g., Variant ID, Parent Variant, Sequence) required
- Missing essential fields are flagged/rejected
- Extra columns stored as metadata

## Storage Approach
- Parsed rows inserted into SQL tables
- Additional metadata stored in JSON or key/value table

# Part C — Plasmid Validation + Sequence Pipeline

## Purpose
Stages an experiment by linking a UniProt WT protein to a plasmid FASTA and validating that the plasmid encodes the selected protein.

## UniProt Integration
- Retrieves WT protein FASTA from UniProt REST API
- Retrieves UniProt feature table (domains, motifs) for context
- Handles invalid accessions and network errors gracefully

## Circular Plasmid Handling
Plasmids are circular, so the gene may wrap around the end/start of the FASTA. We handle this by doubling the plasmid sequence and translating in all six frames.

## Matching Strategy
1. Exact match (fast, precise, supports X-wildcard)
2. Fuzzy identity (tolerates substitutions/ambiguity)
3. Smith-Waterman local alignment (handles indels)

## Outputs
- is_valid, match_type, identity, coverage
- frame, strand, start_nt, end_nt_exclusive
- Diagnostics when validation fails

## Demo Example
- Accession: O34996
- Plasmid: data/pET-28a_BSU_DNA_Pol_I_WT.fa

# Part D — Mutation Calling + Activity Score

## Mutation Calling
- Translate DNA variant to protein
- Compare to WT
- Classify synonymous vs missense changes

## Activity Score
- Normalize DNA yield by protein yield
- Apply baseline correction using WT control per generation
- Rank variants based on final activity score

# Part E — Visualizations + Reporting

## Required Visuals
- Top-10 performer table
- Activity per generation distribution plot

## Bonus Visuals
- Mutation fingerprint plot (colored by generation)
- 3D activity landscape (PCA/t-SNE + activity score)

## Reporting
- Visuals embedded in UI or PDF report
- Clear explanations of metric and QC in documentation

# Testing

## How to run tests
    pytest

## Part-C specific tests
    pytest tests/unit/test_uniprot_client.py \
           tests/unit/test_sequence_tools.py \
           tests/unit/test_plasmid_validation.py \
           tests/unit/test_plasmid_indels.py \
           tests/unit/test_plasmid_wraparound.py \
           tests/unit/test_plasmid_wraparound_edge.py \
           tests/unit/test_staging_api.py \
           tests/unit/test_staging_edge_cases.py \
           tests/unit/test_staging_uniprot_errors.py

## Notes
- UniProt calls are monkeypatched in tests for reproducibility.
- Edge-case tests cover wraparound, indels, invalid FASTA, and API errors.

# Limitations & Future Work

## Limitations
- Smith-Waterman alignment is O(nm), so alignment is skipped for very large plasmids to avoid long runtimes.
- Only staging is fully implemented in this branch; downstream parsing/analysis/visualization are handled by other team members.
- UniProt features are stored as-is without downstream filtering or normalization.

## Future Work
- Cache UniProt responses and validation results for faster repeat runs.
- Add richer UI visualization of UniProt domains and mutations.
- Integrate staging output with downstream analysis pipeline.
- Support more advanced alignment strategies or BLAST-based matching for huge inputs.
