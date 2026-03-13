# Calibration Example: Borderline (Rejected with mixed scores)

**Source:** ICLR 2025 (public reviews from OpenReview)
**Paper ID:** vdUYa7N8Mt
**Forum URL:** https://openreview.net/forum?id=vdUYa7N8Mt

---

## Paper Title

**The Rate-Distortion-Perception Trade-Off with Algorithmic Realism**

## Final Decision

**Reject**

## Score Summary

| Reviewer | Soundness | Presentation | Contribution | Overall Rating | Confidence |
|----------|-----------|-------------|-------------|---------------|------------|
| Reviewer Axnd | 3 | 3 | 4 | 6 | 4 |
| Reviewer EaDh | 3 | 3 | 3 | 6 | 4 |
| Reviewer hK1x | 3 | 2 | 2 | 5 | 2 |
| Reviewer omKD | 3 | 2 | 2 | 5 | 4 |

**Average Overall Rating:** 5.5

---

## Review 1: Reviewer Axnd (Rating: 6/10)

### Summary
The paper proposes a new rate-perception-distortion formulation using "universal critics" to explain why practical compression algorithms avoid randomness despite theoretical predictions requiring it.

### Strengths
- "Incredibly interesting" theoretical contribution explaining practical discrepancies
- Results demonstrate solutions without randomness incorporation
- Well-motivated approach addressing information theory gaps

### Weaknesses
- Complete absence of experiments, demonstrations, or simulations
- Questions venue fit for ICLR (primarily theoretical)
- No discussion or limitations section

### Questions
- Can results be demonstrated on simple examples like Bernoulli sources?
- Can prior works demonstrate less randomness yields better critic scores?

---

## Review 2: Reviewer EaDh (Rating: 6/10)

### Summary
Proposes new rate-perception-distortion function achievable without common randomness in both zero-shot and asymptotic settings.

### Strengths
- Alignment with human perception through per-image analysis
- Comprehensive treatment including achievability and converse proofs
- Distinguishes zero-shot versus asymptotic functions

### Weaknesses
- "Authors have not shown how the proposed RDP can guide perceptual compression / super-resolution, not even a toy example"
- Lacks numerical examples or application guidance
- Unusual structure: 8-page main paper with 20-page appendix

### Questions
- How can proposed RDP guide compression applications?
- Can numerical examples demonstrate the theoretical concepts?

---

## Review 3: Reviewer hK1x (Rating: 5/10)

### Summary
Addresses perceptual quality in lossy compression through algorithmic realism, reducing common randomness dependency.

### Strengths
- Fresh perspective on realism through algorithmic lens
- Reduced common randomness dependency addresses theory-practice gaps
- Rigorous theoretical foundation in information theory

### Weaknesses
- "Lack of practical illustrations or implementations" hindering real-world appreciation
- "Paper appears incomplete and consequently less persuasive without empirical validation"
- No concrete implementations demonstrating framework integration

### Questions
- Can authors validate approach on actual compression systems?
- Empirical verification that reducing randomness maintains visual quality?
- Experiments demonstrating theory-practice balance?
- Visual case studies with compressed/decompressed images?

---

## Review 4: Reviewer omKD (Rating: 5/10)

### Summary
Paper reformulates rate-distortion-perception framework using universal critics that generalize no-reference metrics, proving near-perfect realism achievable without common randomness.

### Strengths
- Novel perspective adopting universal critics concept
- Rigorous theoretical analysis and proofs
- Significant practical implications for lossy compression

### Weaknesses
- Dense presentation style hindering clarity and accessibility
- Heavy technical notation without illustrative examples
- Lacks concise comparisons to original RDP framework

### Questions
- Does common randomness offer stability/robustness benefits?
- How does achievable trade-off change with batch size?

---

## Meta-Review (Area Chair)

"Reviewers find the theoretical work interesting, but they agree that the paper lacks significant experimental demonstration of their results and also missing motivation for the utility of the presented work."

"Reviewers had a consensus about the lack of utility and validation. Authors response did not convince them."

**Recommendation:** Rejection with encouragement to perform experiments and resubmit.

---

## Calibration Notes

This is a classic **borderline reject** with scores 5, 5, 6, 6 (average 5.5). Key patterns that distinguish borderline papers:

1. **Interesting core idea acknowledged by all reviewers** -- even the lower-scoring reviewers called the theory "novel" and "rigorous." The paper was not rejected for being wrong or uninteresting.

2. **Single dominant weakness repeated across all reviews**: complete lack of experiments, even toy examples. When all four reviewers independently flag the same issue, it becomes a consensus weakness that is very hard to overcome.

3. **Venue fit concerns**: Reviewer Axnd questioned whether a purely theoretical information theory paper belongs at ICLR. Venue mismatch is a soft but real factor in borderline decisions.

4. **Presentation issues** (scores of 2 from two reviewers): dense notation, unusual paper structure (8 pages main + 20 pages appendix), and lack of illustrative examples made the paper inaccessible.

5. **Author rebuttal failed to move scores**: The meta-review explicitly notes "Authors response did not convince them." For borderline papers, the rebuttal is often decisive -- failure to address the core concern (add experiments) sealed the rejection.

6. **The gap between "interesting theory" and "complete paper"**: All reviewers saw potential but felt the submission was incomplete without empirical validation. This is a common borderline pattern -- the contribution exists but the paper is not yet ready.

Contrast with the accepted papers: those had at least some reviewers giving 8/10 who could champion the paper. Here, the ceiling was 6/10 -- no one was willing to strongly advocate for acceptance.
