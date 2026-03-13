# Calibration Example: Accept (Spotlight)

**Source:** ICLR 2025 (public reviews from OpenReview)
**Paper ID:** A6Y7AqlzLW
**Forum URL:** https://openreview.net/forum?id=A6Y7AqlzLW

---

## Paper Title

**Rewarding Progress: Scaling Automated Process Verifiers for LLM Reasoning**

(Introduces Process Advantage Verifiers -- PAVs -- that provide advantage-based process rewards to improve LLM reasoning via test-time search and online RL)

## Final Decision

**Accept (Spotlight)**

## Score Summary

| Reviewer | Soundness | Presentation | Contribution | Overall Rating | Confidence |
|----------|-----------|-------------|-------------|---------------|------------|
| Reviewer pfy5 | 3 | 3 | 3 | 6 | 3 |
| Reviewer CgRb | 3 | 3 | 3 | 6 | 3 |
| Reviewer 11y4 | 3 | 3 | 3 | 8 | 1 |
| Reviewer Ys2B | 4 | 4 | 4 | 8 | 3 |
| Reviewer jZuo | 3 | 3 | 3 | 6 | 3 |
| Reviewer 7XQD | 3 | 4 | 3 | 8 | 1 |
| Reviewer UVHt | 3 | 4 | 3 | 8 | 1 |

**Average Overall Rating:** ~7.1

---

## Review 1: Reviewer pfy5 (Rating: 6/10)

### Summary
This paper introduces Process Advantage Verifiers -- a novel approach to training and using process reward models for improving LLM reasoning. The key contribution is showing that process rewards should measure progress, defined as advantages under a prover policy rather than just step correctness. The authors demonstrate that PAV can lead to significant improvements in both test-time search efficiency and online RL sample efficiency.

### Strengths
1. Novel insight about measuring progress through advantages rather than Q-values
2. Theoretical analysis characterizing good prover policies as those "complementary" to base policy
3. Clear empirical validation showing significant improvements over baselines

### Weaknesses
1. Evaluation only on mathematical reasoning tasks
2. Could benefit from testing on other structured reasoning domains
3. All experiments on a single model family (Gemma)

### Questions
1. Have you explored applying PAVs to other structured reasoning domains beyond mathematics?
2. Could you clarify the computational overhead of training and using PAVs compared to traditional ORMs?

---

## Review 2: Reviewer CgRb (Rating: 6/10)

### Summary
The paper proposes a method for improving reasoning abilities of large language models on math problems. Given a math problem, the model generates an answer autoregressively. The reasoning steps can be considered actions in a search space. The method is based on the advantage function as a (shaped) reward, and then uses RL to further train the base policy. The results are demonstrated on the MATH dataset where the final answer is a numerical one, which makes the validation of the outcome relatively straightforward.

### Strengths
The idea is clear, it has appropriate theoretical foundations, and the authors empirically demonstrate the advantage of the proposed approach.

### Weaknesses
- It is not clear whether they propose this as training or test time improvement. More precisely, I assume that both, but at certain places it is not evident which one the paper is talking about.
- I am not convinced by the argument that the proposed effective reward scheme improves exploration. I do not think this is properly motivated either intuitively, theoretically or empirically. Also, the suggestion of the improved exploration is not related to checking correctness and relevance.
- In the second paragraph of Section 3, around lines 157-159, the authors reference the potential functions from Ng et al. (1999), but the description is vague, and it does not seem to match the original definition.
- The language should be reviewed, including repeated words.

### Questions
- In Equation (5), the effective reward is added to the return in the formula for the gradient. What is the reason of this apparent contradiction?
- The authors argue that a strong model cannot be used as a prover because a strong policy can reach the answer from any state. I think this is only true if the value function does not take the answer length into account, i.e., it is not discounted and there is no per-step cost. An interesting follow-up would be to re-evaluate, for example, Figure 3b with value functions including a per-step cost.
- Which example does line 197 ("based on the example") refer to?
- Line 267 states that RL with effective reward achieves a tenfold improvement in sample efficiency, but I cannot see this in Figure 3a. What is this improvement based on?
- In some of the figures, there is a shaded area. It should be specified what they mean (std deviation? confidence intervals?) and what sample size they are based on.

---

## Review 3: Reviewer 11y4 (Rating: 8/10)

### Summary
This work addresses the design of process reward models (PRMs) in the context of online reinforcement learning with an LLM base policy. The key problem the authors present is that existing PRM approaches reward only Q-score -- the expected accuracy given a current state and a next action. They identify that absolute Q-score in beam search favors actions that might have high Q-score but might have little or negative improvement from the current state. Instead, they propose to use Process Advantage Verifiers (PAV) using the difference or process advantages between Q-values of a next action and the previous action, using a separate prover policy to compute these process advantages rather than a base policy. They provide intuition and theory that PAV performs well with a prover policy that is not too misaligned with the base policy but can discriminate well between different actions. Their experimental results show significant accuracy and efficiency gains over both Outcome Reward Models (ORM) and other PRM baselines.

### Strengths
- Methodology is mostly clear and well-elaborated on motivations by walking through didactic example in section 3.3 and intuition behind prover policy selection in 3.4.
- Results in experiments are well-outlined in sections 4 and 5, and shows significant improvement over ORM and PRM baselines.
- Idea of using a separate "prover" policy to compute advantage is interesting and novel, including the discussion on the choice of complementary policy.

### Weaknesses
- This work has some issues in communicating and emphasizing important aspects of using a separate prover policy, which is a key part to distinguish from Shao et al. 2024.
- I'm concerned by the lack of comparison with other PRM baselines. The work notes there are several competing PRM approaches (Appendix A), but section 4 seems to only compare with only one.

### Questions
- As the use of a separate prover is a key part of the work's novelty, it does not seem appropriate that a key result Proposition F.1 is relegated to the Appendix, along with the explicit characterizations of what is a "complementary" policy.
- Authors show many negative qualitative examples of inappropriate prover policies in Figure 2 and Appendix G, but do not seem to provide any positive examples of good prover policy results.
- Why was (Snell et al. 2024) chosen for a representative PRM baseline in Figure 5a?

---

## Review 4: Reviewer Ys2B (Rating: 8/10) -- Champion Review

### Summary
The paper looks at the problem of training LLMs for reasoning -- which in this context means, given a problem, going through multiple steps to arrive at an answer. Authors argue that training and inference in reasoning models can be improved through extending simple outcome-based reward models with a dense, advantage-based reward models. The key insight is that the advantage should be computed under a separate ("verifier") policy, which is neither too strong (since any action under the weak base policy would be just ignored and verifier would succeed anyway) nor too weak (the verifier policy would fail anyway).

### Strengths
- The paper is very clearly written. It is full of intuition, it guides the reader through conceptual, toy-experimental, theoretical and empirical results, every step seems motivated, there are very helpful "Takeaway" summaries at the end of each section, the figures are clear and aid the understanding. There is a clean, coherent narrative. I enjoyed reading it a lot.
- Formal results are not extremely complex, but they correspond to the empirical treatment well, and provide additional tools for the empirical part (such as motivating the use of best-of-k policies). The proofs (in the appendix) are formal and clearly written, and do not take shortcuts. Theoretical development includes the policy improvement framework and beam-search analysis for the best-of-k case.
- Prior work, although in large part delegated to the attachment, is referenced extensively.
- Experiments are convincing and done on a relatively large scale.
- Overall, the method described in the paper seems clearly useful and promising.

### Weaknesses
- The (final) experimental section seems a bit too narrow. Although authors reference the "conventional belief" of using mathematical correctness or relevance of steps in the introduction, they only compare to the baseline of ORM reward. It is difficult to judge how much of an improvement we should expect in other domains, as other SOTA MATH models are only briefly referenced (and not compared to) in the appendix.
- There are multiple places where the paper claims that the major benefit of using a correlated, high-variance verifier is to encourage exploration. But there are many ways to encourage exploration: epsilon-greedy policies, UCB, max-ent regularisation etc. It seems that the paper advocates for using the verifier only because it takes unnecessarily strong position on only using greedy beam search.
- The insight of "it's bad to use extremely good expert policy to judge moves" seems to apply less in a context where we use a discount factor != 1.
- I had trouble understanding when (or whether) introducing the sub-optimal verifier can result in worse behavior, or when does E[V^{t+1} - V^t] < 0.

### Questions
- How do the results change if we introduce non-unit discount factor?
- How to situate using PAV to encourage exploration among the alternative approaches already studied in the RL literature?
- Theorem 3.1 seems to have a typo, the second term should appear with a negative sign. In general, adding an advantage function is a form of potential shaping, which means that the set of optimal policies should be preserved under any verifier. But the bound in Theorem 3.1 can be negative for very misaligned mu and pi, can it?
- You grid-search for a good alpha. Do you think that the value you found (3.0-5.0) will generalise across tasks? What is the cost of the search?
- You want mu primarily to be able to distinguish between actions of pi. Would it help if you ran multiple verifiers at the same time?

---

## Review 5: Reviewer jZuo (Rating: 6/10)

### Summary
The paper proposes process advantage verifiers (PAVs) that provide process rewards to improve the efficiency of test-time search leading to better accuracy. The key intuition is that reinforcing promising steps that make progress towards the goal improves exploration of possible answers and is crucial when employing search-based strategies such as beam-search.

### Strengths
- S1: The paper tackles an interesting concept and the notion of using advantages is quite intuitive. The use of advantages is well known in the AI community and its application to neural verifiers is a novel contribution.
- S2: The analysis of showing that weak provers may amplify stronger base policies is convincing.

### Weaknesses
- W1: The paper is generally well-written but a bit confusing to follow at times. There seems to be a lot of vspace manipulation conflicting with ICLR guidelines. The related work is very light and the conclusion is non-existent with no future work or limitations discussed.
- W2: The paper focuses its empirical evaluation on ORMs and states major advantages w.r.t. them but a fair comparison would use PRMs since they are the closest possible baseline. The authors do preempt this by stating that PRMs have only demonstrated 1-2% improvement w.r.t. ORMs but that is in the context of best-of-N search.
- W3: Recent results of utilizing beam search or tree-based search with PRMs would likely be more compute efficient. Why was this not considered?
- W4: The paper claims significant improvements but lacks comprehensive comparison of PRMs w.r.t. standard benchmarks. Missing evaluations on GSM8k and other standard datasets.

### Questions
Please address my concerns in the weaknesses. Also, could you elaborate on what you mean by lines 369-374? If I interpret correctly, does it mean that PAVs cannot be used directly in beam-search without having access to PRMs and ORMs?

---

## Review 6: Reviewer 7XQD (Rating: 8/10)

### Summary
This paper discusses how to design process rewards when using PRMs to improve reasoning in LLMs. The authors believe that per-step process rewards should measure progress, or advantage, instead of absolute Q-values for a better explore-exploit tradeoff during beam search and online RL.

### Strengths
1. Well-organized and well-written. Concepts and ideas are clear and easily understood.
2. Promising results: PAVs are >8% more accurate and 1.5-5x more compute-efficient than ORMs.
3. The insight to define process rewards as progress (or advantage) is inspiring. The method (PAV) is novel.
4. Comprehensive analysis and guidance on choosing prover policies and data collection, very beneficial to the community.

### Weaknesses
1. Only ORM is presented as a baseline, without any inclusion of previous PRM methods.
2. Although theoretical analysis is solid, could use a small concrete example to illustrate why advantages are more effective than value functions as process rewards.

---

## Review 7: Reviewer UVHt (Rating: 8/10)

### Summary
The paper proposes a method for designing rewards for Process Reward Models, used to improve reasoning in LLMs with step-by-step feedback rather than only outcome-based feedback.

### Strengths
- Clearly written paper with helpful "takeaways" at end of each section for intelligibility
- Includes both theory and empirical results
- Discusses potential alternative solutions and why they were not pursued

### Weaknesses
- Where is the formal characterization of what it means for the prover policy to be "too" misaligned?
- Does the work improve speed of reasoning by decreasing steps required, or just chances of finding the right answer?
- Does the paper formally quantify the exploration-exploitation trade-off that feeds into Result 3?

---

## Meta-Review (Area Chair qFhR)

"The reviewers unanimously appreciate the reward-densifying transformation proposed here for test time LLM evaluation, both in theory and practice. I concur with this assessment and therefore recommend this paper be accepted."

---

## Calibration Notes

This paper was accepted as a **Spotlight** with a distribution of scores: 6, 6, 8, 8, 6, 8, 8 (average ~7.1). Key features of a solid accept / spotlight at ICLR:

1. **Clear novel insight** (advantages instead of Q-values for process rewards) that is both theoretically motivated and empirically validated
2. **Strong theoretical grounding** with formal results that connect well to the empirical findings
3. **Excellent writing quality** praised by multiple reviewers ("I enjoyed reading it a lot", "well-organized and well-written")
4. **Significant empirical gains** (>8% accuracy, 1.5-5x compute efficiency over ORMs)
5. **Unanimous positive meta-review** despite some reviewers giving only 6/10

The main recurring weakness across reviews was **limited experimental scope** (only MATH benchmark, only Gemma models, limited PRM baselines). This is a common pattern: spotlight papers can have scope limitations if the core contribution is strong enough.

Note the wide reviewer pool (7 reviewers) and the split between 6s and 8s -- the championing reviews (Ys2B particularly) were very detailed and strongly positive, which carried weight in the discussion.
