# Co-Review: Human-LLM Peer Review Framework

A structured process for a human researcher and an LLM to collaboratively produce peer reviews of machine learning papers, calibrated to top-venue standards (ICML, NeurIPS, ICLR).

The human drives the process — selecting papers, contributing domain knowledge, and approving all outputs. The LLM handles the heavy lifting — reading papers, searching literature, drafting review text, and checking consistency — but nothing is finalized without the human's sign-off.

## What's in this repo

```
program.md              # The complete co-review workflow, including writing style guide
CLAUDE.md               # Entry point for Claude Code sessions
docs/
  calibration/
    rubric.md            # Scoring rubric with calibration anchors
    example-reviews/     # Real ICLR reviews at every score level
    venue-guidelines.json
    review-quality-guidance.json
```

## How it works

1. **Setup** — Agree on the venue, locate papers, extract figures, read venue guidelines
2. **Preparation** — Read calibration reviews, build scoring intuition, search for background literature
3. **Walkthrough** — Section-by-section read of the paper with checkpoints for human input. Two modes: full walkthrough (LLM leads, section by section) or quick scan (human provides initial notes, LLM responds and drafts)
4. **Literature check** — Targeted search for missing baselines, concurrent work, and prior art
5. **Draft** — LLM produces a complete review draft calibrated against the rubric and example reviews
6. **Calibration** — Cross-paper score comparison, self-critique, and human review of all scores
7. **Polish** — Final pass for writing quality per the style guide

Each step has explicit checkpoints where the human reviews and adjusts before proceeding.

## Dependencies

- **Claude Code** with access to the tools listed in `program.md`
- **pdftoppm** (from poppler-utils) for figure extraction
- **Python** with litellm for search scripts
- Search/research scripts from [claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) (arxiv search, Perplexity search, research lookup)
- Domain knowledge from [AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-research-SKILLs) (optional, for subfield-specific context)

## What's not in this repo

Papers (PDFs), figures, completed reviews, and scores are confidential and excluded. The repo contains only the reusable process definition and calibration materials built from public sources (OpenReview).

## Usage

1. Clone this repo
2. Place paper PDFs in the root directory
3. Start a Claude Code session — it will read `CLAUDE.md` automatically
4. Say "let's review `<paper_id>`" and follow the workflow in `program.md`
