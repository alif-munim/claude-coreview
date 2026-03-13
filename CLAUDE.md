# Co-Review Project

This is a co-review system for producing peer reviews of ML papers. A human researcher and an LLM work together: the human drives decisions, the LLM does the reading, searching, drafting, and consistency checking.

## How to start

1. Read `program.md` — it is the complete workflow definition, including the review writing style guide. Follow it step by step.
2. Calibration materials live in `docs/calibration/` (rubric, example reviews, venue guidelines).

## Key rules

- Nothing is finalized without the human's sign-off.
- Every checkpoint in the walkthrough waits for the human before proceeding.
- Scores are always proposed by the LLM and adjusted by the human.
- The "Review writing style" section of program.md applies to all review text.

## Tools

Search and research scripts are documented in the "Skill reference paths" section of `program.md`. The main ones:

| Tool | Path |
|---|---|
| arxiv search | `~/user-default-efs/claude-scientific-skills/scientific-skills/arxiv-database/scripts/arxiv_search.py` |
| Perplexity search | `~/user-default-efs/claude-scientific-skills/scientific-skills/perplexity-search/scripts/perplexity_search.py` |
| Research lookup | `~/user-default-efs/claude-scientific-skills/scientific-skills/research-lookup/scripts/research_lookup.py` |

## Domain knowledge

When reviewing papers in specific ML subfields, consult the relevant skill in `~/user-default-efs/AI-Research-SKILLs/` for standard methods, baselines, and evaluation protocols. The full topic-to-path mapping is in program.md under "Domain expertise reference."

## Papers

Place PDFs in this directory. The naming convention is `<paper_id>_<short_description>.pdf`. One paper is reviewed at a time.
