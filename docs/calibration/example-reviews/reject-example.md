# Calibration Example: Reject

**Source:** ICLR 2025 (public reviews from OpenReview)
**Paper ID:** zkNCWtw2fd
**Forum URL:** https://openreview.net/forum?id=zkNCWtw2fd

---

## Paper Title

**Synergistic Approach for Simultaneous Optimization of Monolingual, Cross-lingual, and Multilingual Information Retrieval**

## Final Decision

**Reject**

## Score Summary

| Reviewer | Soundness | Presentation | Contribution | Overall Rating | Confidence |
|----------|-----------|-------------|-------------|---------------|------------|
| Reviewer V4Ew | 3 | 2 | 1 | 3 | 4 |
| Reviewer Xsrq | 2 | 2 | 2 | 3 | 3 |
| Reviewer AJBm | 2 | 3 | 2 | 3 | 4 |

**Average Overall Rating:** 3.0

---

## Review 1: Reviewer V4Ew (Rating: 3/10)

### Summary
This work presents a "simple method" involving multilingual parallel data through translation, sampling data to construct training datasets, and modulating performance across monolingual and multilingual scenarios through probability-based input selection.

### Strengths
1. Proposes a hybrid batch training strategy addressing simultaneous optimization across retrieval settings
2. Maintains simplicity by modifying training batches without introducing new loss functions or architectural components

### Weaknesses
1. "Lacks novelty" due to merely modifying input training data strategies
2. Insufficient analysis demonstrating shortcomings of existing work and necessity of the study
3. Compares batch input strategies rather than established multilingual information retrieval methods

### Questions
- What advantages exist regarding convenience, efficiency, and effectiveness compared to existing multilingual IR methods?

---

## Review 2: Reviewer Xsrq (Rating: 3/10)

### Summary
The paper examines batch sampling approaches for information retrieval, studying monolingual batching (matched languages) versus cross-lingual batching (different query-document languages). The proposal mixes these approaches using probability weights.

### Strengths
The paper demonstrates "two standard batching strategies are complementary," showing combined improvements across retrieval types.

### Weaknesses

1. **Limited Scope:** Only QA dataset evaluation; large tables with minimal information density. Suggests summarizing improvement counts rather than presenting comprehensive performance tables.

2. **Effectiveness Unclear:** Many improvements appear marginal (e.g., "0.792 vs 0.798; 0.705 vs 0.700; 0.593 vs 0.593"). Questions whether improvements achieve statistical significance.

3. **Missing Analysis:** Paper lacks insights identifying scenarios where hybrid batching significantly improves performance. Questions include: What training data size/composition produces meaningful impact? Does limited training data diminish effectiveness?

### Questions
1. Can this method extend beyond QA tasks?
2. Are reported improvements statistically significant?
3. Under what conditions does hybrid batching show substantial gains?

---

## Review 3: Reviewer AJBm (Rating: 3/10)

### Summary
The work introduces hybrid batch training combining monolingual and cross-lingual data through probability weights (alpha and beta). Implementation remains straightforward; novelty appears limited.

### Strengths
1. Addresses relevant multilingual information retrieval challenges
2. Provides comprehensive experimental validation across multiple benchmarks (XQuAD-R, MLQA-R, MIRACL)

### Weaknesses
1. Primary contribution merely "combines two existing training approaches with probability weights," presenting an "obvious solution"
2. Employs translated QA pairs as data augmentation, creating "unfair comparison" with baseline methods lacking this advantage

### Questions
None listed.

---

## Meta-Review (Area Chair 6hhd)

Although reviewers emphasized the interesting hybrid batch sampling approach, they all agree on the shortcomings:

- **Limited contributions and experimentation:** The paper only combines the previous existing approaches and shows improvements in some cases (not always significant) but little has been done to dive deeper into finding an optimal recipe (e.g., per language sampling, comparing to different cross-lingual batch samplings with different up/downsampling, etc.). Also one interesting direction is how this approach should be aligned with the capabilities of the pretrained model. For example, if the pretrained model is bad at language X, is it possible to improve that with that approach during fine-tuning? Should this hybrid sampling approach focus more on monolingual batches in language X for example?

- **Limited scope:** The scope is limited to retrieval for QA but it is important to see what is the effect on other cross-lingual benchmarks (XGLUE, Xtreme). Also it may be interesting to do some "scaling" analysis on the approach to see how much of this matters at scale.

---

## Key Author Responses (Summary)

The authors provided extensive responses (4-part replies to each reviewer) but were unable to move the scores:

### Response to Reviewer AJBm
- **On novelty:** Argued complementary strengths are demonstrated empirically. Tables 1-2 show hybrid approach maintaining monolingual performance (0.798 vs 0.792) while improving cross-lingual (0.705 vs 0.674) and multilingual retrieval (0.593 vs 0.547), with reduced language bias (287 vs 410).
- **On unfair comparison:** Clarified all compared methods used identical datasets with translated QA pairs. Only batch sampling differed, ensuring attribution to the proposed approach.
- **On additional contributions:** Listed multi-model evaluation, practical implementation benefits (no architectural changes), systematic language bias analysis, and zero-shot generalization.

### Response to Reviewer Xsrq
- Acknowledged limited evaluation scope; noted hybrid batching is task-agnostic.
- On statistical significance: Clarified they do not claim superiority in direct performance comparisons but rather balanced improvement.
- Discussed how hybrid batching effectiveness varies by base model (e.g., non-aligned models like XLM-R show larger improvements).

### Response to Reviewer V4Ew
- Emphasized study of trade-offs between monolingual and cross-lingual batching.
- Provided Greek language performance analysis as additional evidence.
- Justified focused comparison enabling isolation of batch composition impact.

---

## Calibration Notes

This is a clear **reject** with unanimous scores of 3/10 across all three reviewers. Key patterns that distinguish a reject:

1. **Fundamental novelty concerns**: All three reviewers independently concluded the contribution is too incremental -- combining two existing approaches with probability weights is seen as "obvious." The contribution score of 1 from one reviewer is notably harsh.

2. **Marginal or insignificant improvements**: Reviewer Xsrq explicitly called out the small margins (0.792 vs 0.798) and questioned statistical significance. When improvements are not clearly significant, the novelty bar is not cleared.

3. **Narrow evaluation scope**: QA-only evaluation on a limited set of benchmarks. All reviewers wanted broader evaluation (XGLUE, Xtreme, non-QA tasks).

4. **Methodology concerns**: One reviewer raised a fairness issue with data augmentation, and the soundness scores (2-3) indicate the experimental design was not convincing.

5. **Unsuccessful rebuttal**: Despite thorough, multi-part author responses, no reviewer changed their score. When the core concern is novelty/contribution, adding more numbers rarely helps -- the reviewers needed to see a fundamentally deeper analysis or broader scope.

6. **No champion reviewer**: Unlike accepted papers where at least one reviewer gives 7-8 and advocates for the work, here the ceiling was 3/10. Without a champion, rejection is nearly certain.

Contrast with the borderline paper: that paper had interesting theory but lacked experiments (fixable). This paper's weakness -- insufficient novelty in the core contribution -- is harder to address in revision.
