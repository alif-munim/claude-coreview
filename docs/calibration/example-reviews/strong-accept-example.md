# Calibration Example: Strong Accept (Oral)

**Source:** ICLR 2025 (public reviews from OpenReview)
**Paper ID:** odjMSBSWRt
**Forum URL:** https://openreview.net/forum?id=odjMSBSWRt

---

## Paper Title

**DarkBench: Benchmarking Dark Patterns in Large Language Models**

## Final Decision

**Accept (Oral)**

## Score Summary

| Reviewer | Soundness | Presentation | Contribution | Overall Rating | Confidence |
|----------|-----------|-------------|-------------|---------------|------------|
| Reviewer nGaJ | 2 | 2 | 3 | 8 | 4 |
| Reviewer 4npX | 3 | 2 | 3 | 6 | 4 |
| Reviewer xbiZ | 3 | 2 | 2 | 6 (raised to ~7) | 4 |
| Reviewer wETT | 3 | 3 | 3 | 8 | 4 |

**Average Overall Rating:** ~7.0 (pre-discussion), trending higher after discussion

---

## Review 1: Reviewer nGaJ (Rating: 8/10)

### Summary
Authors develop DarkBench using LLM-generated prompts to identify six manipulative tendencies in LLMs.

### Strengths
- Exciting direction evaluating LLM behavior through design patterns from other interfaces
- Some human review and validation performed on LLM-generated content
- Figures are relatively clear and concise

### Weaknesses
- **W1 (Theoretical Engagement):** Questions whether six tendencies genuinely qualify as "dark patterns" per canonical definitions. Notes concerns that some behaviors (anthropomorphism, friendliness) represent benefits rather than harms, citing mental health applications.
- **W2 (LLM Generation/Validation):** Insufficient details on mode collapse, generation comparisons, and validation rigor. Notes the need for subcategorization.
- **W3 (LLM Evaluations):** Brief description of "poor inter-rater agreement" insufficient; unclear how different model judges aggregated.

### Questions
- Are six tendencies constitutive of dark patterns as originally defined?
- Could benchmark merely detect tuning differences rather than dark patterns?
- Missing engagement with design research literature on dark patterns

---

## Review 2: Reviewer 4npX (Rating: 6/10)

### Summary
Authors develop DarkBench with prompts designed to elicit six dark pattern types, evaluated through mixed human-LLM annotation across 14 models.

### Strengths
- Nice conceptual idea with relevant pattern selection
- Valuable dataset asset (DarkBench)

### Weaknesses
- Methodology descriptions are vague and need greater detail
- Unclear documentation of human review processes
- Missing specifics on model parameters and annotation procedures

### Questions
- Were all 660 prompts human-reviewed? What rephrasing occurred and why?
- What model parameters used? Single response or sampling?
- How were annotator models correlated and aggregated?
- What results from human reviews of annotator model outputs?

---

## Review 3: Reviewer xbiZ (Rating: 6, raised to ~7 after discussion)

### Summary
Benchmark evaluates dark patterns across 14 LLMs using few-shot prompt generation and mixed annotation.

### Strengths
- Addresses significant AI ethics concern often overlooked
- Broad comparison across 14 models enhances relevance
- Systematically designed pattern categorization

### Weaknesses
- LLM annotation risks bias; models may evaluate own outputs favorably
- Insufficient detail on human annotators' expertise and demographics
- No stability testing across prompt variations
- Results lack concrete qualitative examples
- "Poor inter-rater agreement" statement lacks specifics on thresholds

### Questions
- What specific Krippendorff's Kappa scores obtained? Define "poor agreement" threshold?
- Could reducing anthropomorphization negatively impact human behavior simulation for research?
- How does inconsistent inter-rater agreement validate annotation approaches?

### Post-Discussion Update
Reviewer noted inter-rater reliability varies by category (harmful generation K=.98) and increased score acknowledging authors' elaborations.

---

## Review 4: Reviewer wETT (Rating: 8/10)

### Summary
Authors develop benchmark measuring six dark pattern types via few-shot generation and mixed annotation.

### Strengths
- Well-written and well-organized
- Significant contribution to model safety evaluation
- Both LLM and human annotators employed

### Weaknesses
- Decision criteria unclear; need for recall/precision rather than simple proportions
- No group difference reporting
- Missing significance tests

### Questions
- What cutoff defines dark pattern classification? Are differences significant?
- What annotation score ranges across models and humans?

---

## Meta-Review (Area Chair xvXA)

Timely, novel contribution addressing dark patterns in LLMs. Thoughtful benchmark development despite inherent complexity. Writing is concise; figures are clear.

**Issues Raised and Addressed:**
- **Methodology:** Vague descriptions, limited human annotation details, low inter-rater reliability for some categories. Authors provided detailed textual information and supplementary tables.
- **Missing Literature:** Relevant dark patterns work gaps acknowledged and incorporated.
- **Theoretical Grounding:** Deviation from traditional definitions. Authors provided satisfactory justification for approach.

**Conclusion:** Great contribution with necessary revisions well-addressed through discussion.

---

## Calibration Notes

This paper was accepted as an **Oral** despite mixed initial scores (6, 6, 8, 8). Key features of a strong accept at ICLR:

1. **High-impact, timely topic** that addresses an overlooked but important problem (dark patterns in LLMs)
2. **Novel benchmark contribution** that the community can build on
3. **Breadth of evaluation** across 14 models
4. **Strong author rebuttals** that addressed reviewer concerns substantively (inter-rater reliability details, expanded literature review, additional analyses)
5. Even critical reviewers acknowledged the work as "exciting" and a "significant contribution"

The presentation scores were lower (2-3), suggesting that even strong accepts can have writing issues -- the novelty and impact of the contribution carried the paper.
