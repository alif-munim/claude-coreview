# Calibration Example: Accept (Poster)

**Source:** ICLR 2025 (public reviews from OpenReview)
**Paper ID:** Sd4wYYOhmY
**Forum URL:** https://openreview.net/forum?id=Sd4wYYOhmY

---

## Paper Title

**TabM: Advancing Tabular Deep Learning with Parameter-Efficient Ensembling**

## Final Decision

**Accept (Poster)**

## Score Summary

| Reviewer | Soundness | Presentation | Contribution | Overall Rating | Confidence |
|----------|-----------|-------------|-------------|---------------|------------|
| Reviewer aGcY | 3 | 3 | 3 | 8 | 4 |
| Reviewer For5 | 2 | 3 | 2 | 6 | 3 |
| Reviewer 4UNA | 3 | 3 | 2 | 6 | 3 |
| Reviewer CrVx | - | 3 | - | 6 | 5 |

**Average Overall Rating:** 6.5

---

## Review 1: Reviewer aGcY (Rating: 8/10) -- Champion Review

### Summary
Authors apply BatchEnsemble to MLPs for tabular data with custom modifications, showing improvements over baselines on 50 datasets.

### Strengths
- Describes adoption of BatchNorm architecture for tabular setting with interesting ablations
- Broad, in-depth empirical evaluation well presented
- Strong results against diverse baselines
- Well written

### Weaknesses
- Limited technical novelty (offset by analysis and performance)
- Missing discussion of relationship to dropout despite its ensemble interpretation
- TabM-mini contains dropout layer; complementary effects unclear
- Missing TabPFN comparison (strong baseline per McElfresh)
- Initial adapter-final layer coupling unclear; need co-adaptation analysis
- Figure 2 suspicious clipping at 8%

### Questions
- Are layer counts tuned as hyperparameters? Typical values?
- Why exclude k from hyperparameter search?
- Diversity mechanisms for ensemble MLPs?
- Final layer initialization for diversity?
- Could TabM-mini outperform due to initialization diversity?
- Adding adapters to full ensemble -- equivalent result?

---

## Review 2: Reviewer For5 (Rating: 6/10)

### Summary
Proposes TabM (MLP enhanced with BatchEnsemble) as efficient alternative to complex architectures, claiming superior performance.

### Strengths
- Well-structured, clearly written presentation
- Competitive performance as efficient alternative
- Adapted previously underutilized BatchEnsemble techniques for tabular domain
- Thorough component analysis contributing valuable insights

### Weaknesses
- Need detailed comparison with related methods (e.g., Trompt)
- Insufficient standard ensemble comparisons (model soup)
- Limited dataset scope, especially for classification
- Should incorporate Tabzilla datasets

### Questions
- Table 2 MLP (Maps): unit confirmation for duration?
- How is "detrimental" defined for normalization exceptions?
- Detailed diversity metrics for 32 base model predictions?
- Would undertrained independent MLPs yield similar performance?
- Is ranking method novel? Provide traditional average rank?
- How does TabM generate embeddings for downstream tasks?

---

## Review 3: Reviewer 4UNA (Rating: 6/10)

### Summary
Simple yet effective parameter-efficient ensembling method for tabular MLPs showing benchmark improvements.

### Strengths
- Method is simple yet effective
- Paper is easy to read

### Weaknesses
- Limited novelty (not main rejection reason; could be overcome by deeper analysis)
- Insufficient explanation of why TabM reduces overfitting beyond general ensemble benefits
- Missing naive ensemble method comparisons and speedup metrics
- Limited dataset diversity (Table 2: two datasets, three baselines, only TabM-mini evaluated)
- Recommends Tabzilla hard benchmark

---

## Review 4: Reviewer CrVx (Rating: 6/10)

### Summary
Authors propose TabM, sharing main weight matrices between ensemble members with member-specific adapters.

### Strengths
- Method achieves better performance than other methods
- Extensive considered baselines
- Extensive results on classification/regression datasets
- Results on well-known domain benchmarks
- Extensive ablations and time comparisons

### Weaknesses
- Difficult reading; long Figure 2 and Figure 3 captions blend with manuscript flow

### Questions
- Table 2 MLP (Maps Routing): missing time unit (presumed 10 minutes)?

---

## Meta-Review (Area Chair jFXc)

Authors proposed TabM -- efficient ensembling architecture using MLPs where main weight matrices share between ensemble members with member-specific adapters. Experimental protocol compares extensive baselines/datasets with strong overall performance. Limited novelty acknowledged, but thorough rebuttal resolved reviewer concerns regarding efficiency and dataset complexity. Reviewers reached consensus favoring acceptance based on strong performance, extensive experimental protocol, and valuable community insights. Recommends acceptance.

---

## Key Author Rebuttal Highlights

### Global Reply
- Parameter-efficient ensembles were missing for tabular DL despite being known for years -- paper closes this gap
- Technical elements include efficient ensembling concepts, "minimal" ensembling with single adapter, "safe" initialization
- Extended analysis sections added post-review (Section A.2 sources of TabM's power; Section A.3 gradient diversity)

### Specific Responses
- **Dropout comparison:** New experiments show TabM-mini (1.75% improvement) substantially outperforms MLP with dropout (0.3% improvement)
- **TabZilla evaluation:** Results on 15 Tabzilla datasets align with main paper findings
- **Diversity metrics:** TabM-mini predictions show x1.88 higher diversity than standard ensemble
- **Undertrained MLPs:** Naive undertraining performs worse; TabM-mini remains superior
- **Ranking methods:** Three approaches provided -- traditional average ranks, relative improvements, critical difference diagram

---

## Calibration Notes

This paper was accepted as a **Poster** with scores of 8, 6, 6, 6 (average 6.5). Key patterns that distinguish a poster accept:

1. **One champion reviewer (aGcY, rating 8)** whose enthusiasm helped pull the paper over the acceptance threshold. This reviewer acknowledged limited novelty but was won over by the thorough empirical evaluation.

2. **Strong empirical contribution compensating for limited novelty**: All reviewers noted limited technical novelty (it applies BatchEnsemble to tabular MLPs). However, the extensive evaluation on 50 datasets, multiple baselines, and thorough ablations provided enough value to justify acceptance.

3. **Effective rebuttal that added substance**: The authors added new experiments (dropout comparison, TabZilla evaluation, diversity metrics) that directly addressed reviewer concerns. This moved the meta-review toward acceptance.

4. **Practical utility**: The method is simple, efficient, and achieves strong results -- reviewers recognized this as valuable for practitioners even if the conceptual contribution is modest.

5. **Contrast with the reject**: Both this paper and the rejected paper (zkNCWtw2fd) were criticized for limited novelty. The difference: TabM backed its simple method with massive empirical evidence (50 datasets, extensive ablations), while the reject had narrow evaluation and marginal improvements.

6. **Contrast with spotlight/oral**: Higher-tier acceptances tend to have stronger conceptual contributions or broader impact. TabM's contribution is primarily empirical/practical, which is appropriate for poster-level.

This exemplifies the "minimum bar" for acceptance -- the paper barely cleared the threshold through empirical thoroughness, a successful rebuttal, and one champion reviewer.
