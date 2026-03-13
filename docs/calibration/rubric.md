# Review Rubric (ICML 2026)

Built from ICML 2026 reviewer guidelines, ICML/NeurIPS scoring guidance, and calibration against published review norms. Reference this rubric before assigning any score to prevent drift.

## Soundness (1-4)

Evaluates technical correctness: are claims well-supported by theory or experiments? Are proofs correct? Are methods appropriate for the problem?

- **4 — Excellent**: All claims are well-supported. Proofs (if any) are correct and complete. Experiments are comprehensive: proper baselines (including current SOTA), ablations isolating each contribution, statistical significance testing (error bars, confidence intervals, or significance tests), multiple seeds/runs. Evaluation metrics are appropriate for the problem. No logical gaps between claims and evidence.
- **3 — Good**: Most claims are supported. Minor gaps in experimental coverage (e.g., one missing ablation, a relevant but non-critical baseline omitted). No major errors in proofs or methodology. Results are convincing overall, though some claims could use stronger backing.
- **2 — Fair**: Some claims are unsupported or weakly supported. Missing important baselines (especially current SOTA) or ablations. Minor errors in proofs or flawed experimental design (e.g., no error bars, single-run results on stochastic benchmarks, train/test leakage concerns). The core idea may be sound but the evidence is insufficient to be confident.
- **1 — Poor**: Major errors in methodology, proofs, or experimental design. Claims are not credibly supported. Fundamental flaws that would require a complete redesign of the evaluation or theory (e.g., incorrect proof, wrong evaluation metric, comparison against deprecated baselines only, results that don't support the stated conclusions).

### Statistical rigor checklist (inform soundness score)

- Error bars or confidence intervals reported?
- Number of runs/seeds stated?
- Statistical significance tests where methods are compared?
- Effect sizes reported alongside p-values?
- Hyperparameter selection process documented?
- Train/validation/test splits clearly specified?
- Compute resources stated?

## Presentation (1-4)

Evaluates clarity, organization, and quality of writing and figures.

- **4 — Excellent**: Clear writing throughout. Logical flow from motivation to method to experiments to conclusions. Figures are informative, well-labeled, and support the text. Notation is consistent and defined at first use. The paper is self-contained: a reader with general ML background can follow the argument without reading all cited work. Reproducibility details are sufficient.
- **3 — Good**: Generally well-written with minor issues. Reader can follow the main argument without difficulty. A few unclear passages, minor notation inconsistencies, or figures that could be improved. Organization is logical but could be tighter in places.
- **2 — Fair**: Writing is unclear in places. Organization could be improved (e.g., important details buried in appendix that belong in main text, or method described before the problem is motivated). Some figures are confusing, redundant, or missing key information (legends, axis labels, units). Notation inconsistencies make parts hard to follow.
- **1 — Poor**: Hard to follow. Major organizational problems. Figures do not support the text or are misleading. Notation is inconsistent or undefined. A reader would struggle to understand the core contribution even after careful reading.

### Figure/table checklist (inform presentation score)

- Axes labeled with units?
- Error bars defined (SD, SEM, CI)?
- Legends readable and complete?
- Color scheme accessible (colorblind-friendly)?
- Captions self-contained?
- Tables not redundant with figures?

## Significance (1-4)

Evaluates importance of the problem and potential impact of the contribution. Per ICML 2026 guidelines: "addresses important ML problems, advances understanding/capabilities/practice, potential to influence future work."

- **4 — Major advance**: Addresses an important, well-motivated problem. Results represent a clear step forward with high potential impact on the field or practice. Others will likely build on this work. Impact can be broad (many subfields) or deep (transforms one area).
- **3 — Solid contribution**: Meaningful improvement over prior work on a relevant problem. Good but not field-changing. The contribution advances the state of the art in a useful way. Practitioners or researchers in the area would benefit from this work.
- **2 — Incremental**: Limited impact or narrow applicability. The improvement over prior work is marginal, or the problem setting is too restrictive for the results to matter much. May be of interest to a small subcommunity but unlikely to influence broader research directions.
- **1 — Marginal**: Trivial contribution. No meaningful advance in importance or impact. Solves a problem nobody has, or improves on a baseline nobody uses, or the improvement is within noise of existing methods.

## Originality (1-4)

Evaluates novelty relative to prior work. Per NeurIPS guidelines: "Originality does not necessarily require introducing an entirely new method. Papers that provide novel insights from evaluating existing approaches can also be highly original."

- **4 — Highly original**: Introduces a genuinely new idea, method, or perspective. The core contribution cannot be described as a straightforward combination or extension of known techniques. Opens up a new research direction or provides a fundamentally new way to think about an existing problem.
- **3 — Moderately original**: Novel combination or extension of existing ideas with clear differentiation from prior work. The paper does something that has not been done before, even if the individual components are known. The novelty is non-trivial and required insight.
- **2 — Limited originality**: Mostly incremental over existing methods. The contribution is a minor variation on known approaches (e.g., applying method X to domain Y, adding a standard regularizer, scaling up existing experiments). Differences from closest prior work are small.
- **1 — Not original**: Reproduces known ideas without meaningful novelty. The approach has been published before in substantially similar form, or the contribution is obvious given existing work.

## Overall Recommendation (1-6)

The recommendation must be consistent with the dimension scores. Use this decision matrix as a guide:

- **6 — Strong Accept**: Clear accept. Among the best papers at the venue. Requires soundness >= 3, and at least two of {significance, originality} >= 3. No major weaknesses. Per ICML 2026: "Flawless, exceptional AI impact, strong evaluation/reproducibility/resources, no ethical issues."
- **5 — Accept**: Solid paper with meaningful contribution and good execution. Minor limitations do not undermine core claims. Typically soundness >= 3, and the strength-to-weakness ratio clearly favors acceptance. Per ICML 2026: "Solid, high impact on >= 1 AI sub-area, good-excellent evaluation/resources/reproducibility, no ethical issues."
- **4 — Weak Accept**: Borderline positive. The work has merit and strengths outweigh weaknesses, but notable gaps remain (missing baselines, limited evaluation scope, presentation issues). Would benefit from revision but contribution is real.
- **3 — Weak Reject**: Borderline negative. The idea has promise but execution has significant issues (missing critical baselines, unclear or unsupported claims, limited evaluation). The weaknesses are addressable but currently undermine confidence in the contribution.
- **2 — Reject**: Below the acceptance threshold. Major flaws in methodology, insufficient evaluation, or limited contribution. Multiple serious weaknesses that would require substantial revision.
- **1 — Strong Reject**: Clear reject. Fundamental flaws (incorrect proofs, wrong evaluation, trivially known results), seriously flawed presentation, or ethical concerns.

### Score consistency checks

Before finalizing a recommendation:

1. Does the recommendation match the dimension scores? A paper with soundness=2 should rarely get recommendation >= 5. A paper with all dimensions >= 3 should rarely get recommendation <= 2.
2. Does the strength-to-weakness ratio match? Count the major strengths and weaknesses. If weaknesses outnumber strengths 2:1, a score of 5 needs strong justification.
3. Would you defend this recommendation to the area chair? If not, adjust.
4. Compare against calibration anchors below.

## Confidence (1-5)

- **5**: Absolutely certain. You have deep expertise in the paper's exact subfield, understand every technical detail, and have verified the key claims.
- **4**: Confident but not absolutely certain. You have good expertise in the area and understand the core contribution, but may not have verified every detail (e.g., every proof step, every experimental configuration).
- **3**: Fairly confident. You understand the main ideas and have assessed the key claims, but the paper touches on areas outside your core expertise. Your assessment of some aspects may be less reliable.
- **2**: Willing to defend the assessment, but uncertain about central parts. The paper's core technique or domain is outside your main expertise. You may have missed issues that a domain expert would catch.
- **1**: Educated guess. The paper is largely outside your expertise. Your assessment is based on general principles rather than domain-specific knowledge.

## Calibration anchors

These are reference points for calibrating scores. Update after each review.

### What a 6 (Strong Accept) looks like
- All four dimension scores >= 3, with at least one at 4
- Strengths are compelling and clearly outweigh weaknesses
- Contribution is significant enough that you'd seek out this paper at the conference
- Experimental evaluation is thorough and convincing
- Examples: papers introducing influential new methods (FlashAttention, DPO, LoRA-scale impact)

### What a 5 (Accept) looks like
- Soundness >= 3, most dimensions >= 3
- Clear contribution with good execution
- Minor weaknesses (missing one non-critical ablation, slightly limited evaluation scope)
- You'd recommend this paper to a colleague working in the area

### What a 4 (Weak Accept) looks like
- Soundness >= 2, mixed dimension scores (some 3, some 2)
- Real contribution but execution gaps
- 1-2 notable weaknesses that don't invalidate the core contribution
- You'd accept if the weaknesses were addressed in a revision

### What a 3 (Weak Reject) looks like
- Soundness = 2-3, some dimensions at 2 or below
- Good idea but significant execution problems
- Missing critical baselines, unclear methodology, or limited evaluation
- You'd encourage resubmission after addressing the weaknesses

### What a 2 (Reject) looks like
- Soundness <= 2, multiple dimensions at 2 or below
- Contribution is unclear or insufficiently demonstrated
- Major methodological or evaluation flaws
- Paper needs fundamental revision, not just additional experiments

### What a 1 (Strong Reject) looks like
- Soundness = 1, fundamental flaws
- Incorrect proofs, wrong evaluation setup, or trivially known results
- Would be rejected at any venue in current form

## Notes

- These anchors will be updated with paper-specific examples as reviews accumulate
- The mean recommendation across a typical ICML submission pool should be approximately 3.0-3.5
- If all your scores cluster around one value, you may not be discriminating enough
