# AGENTS.md — ISDR
_Shared context for all AI coding tools: Cursor, Claude Code, Copilot, etc._

## What this repo is
ISDR — Immune System Data Repository (or related immunology analysis).
PI: Joann Arce, computational immunologist, Boston Children's Hospital / Harvard.

## Current contents
- `all_immdata_with_response.rds` — R data object containing immune repertoire/response data

## Science context
- Immunology / immune response data analysis
- Likely involves immune repertoire sequencing (TCR/BCR) or immune response profiling
- Response data suggests longitudinal or treatment-response design

## Stack
- R (primary)
- immunarch or similar immune repertoire packages likely needed
- tidyverse for data manipulation

## Notes for AI tools
- This repo is in early stages — confirm current state with Joann before adding structure
- The .rds file contains the primary dataset — load with readRDS()
- Public repo — do not commit any PHI or raw patient data
