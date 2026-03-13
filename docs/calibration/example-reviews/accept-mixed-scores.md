# Calibration Example: Accept with Mixed Scores

## Paper: "Let's Verify Step by Step" (ICLR 2024 poster)
Forum: https://openreview.net/forum?id=v8L0pN6EOi

### Decision: Accept (poster)

### Score Summary
| Reviewer | Soundness | Presentation | Contribution | Overall | Confidence |
|----------|-----------|--------------|--------------|---------|------------|
| 5YZq     | 4         | 3            | 4            | 8       | 3          |
| 4gd2     | 3         | 3            | 2            | 3       | 3          |
| HKpB     | 3         | 3            | 3            | 5       | 4          |
| DxcT     | 3         | 3            | 3            | 6       | 3          |

Average overall: 5.5 (wide spread: 3-8)

### Key Calibration Takeaways

**Why Reviewer 4gd2 scored 3 (reject):**
- "Dense rewards concept well-established in RL; lacks novelty in LLM context"
- "Limited to math domain; generalizability unclear"
- "Insufficient experimental insights across multiple dimensions"
- Contribution scored 2 (fair) — saw the work as applying known RL ideas to LLMs

**Why Reviewer 5YZq scored 8 (accept):**
- "Independent and thorough investigation into superiority of outcome vs process supervision"
- Released extensive human-labeled dataset
- Active learning methodology enhances data efficiency by 2.6x
- Soundness and contribution both scored 4 (excellent)

**Lesson:** A paper can be accepted even with one low score if the other reviewers provide strong justification. The spread here (3 to 8) shows how domain perspective matters — the RL expert saw less novelty than the LLM expert. Contribution is the most subjective dimension.

## Paper: "LoftQ: LoRA-Fine-Tuning-aware Quantization" (ICLR 2024 oral)
Forum: https://openreview.net/forum?id=LzPWWPAdY4

### Decision: Accept (oral)

### Score Summary
| Reviewer | Soundness | Presentation | Contribution | Overall | Confidence |
|----------|-----------|--------------|--------------|---------|------------|
| BzhB     | 3         | 3            | 3            | 8       | 4          |
| 5E8o     | 4         | 4            | 4            | 8       | 4          |
| tN6u     | 4         | 4            | 3            | 6       | 4          |

Average overall: 7.3 (tight spread: 6-8)

### Key Calibration Takeaways

**Why this was an oral (strong accept):**
- Simple, well-motivated solution to a real problem (QLoRA initialization)
- Extensive experiments across architectures, benchmarks, quantization schemes
- All reviewers noted "well written" — presentation quality matters
- Even the lowest score (6) said "no weaknesses, just clarifying questions"

**Lesson:** An oral-level paper doesn't need all 4s. Soundness 3-4, clear writing, and a practical contribution that works across settings is enough. The "simple but working solution" framing was praised, not penalized.

## Paper: "ReLU Strikes Back" (ICLR 2024 oral)
Forum: https://openreview.net/forum?id=osoWxY8q2E

### Decision: Accept (oral)

### Score Summary
| Reviewer | Soundness | Presentation | Contribution | Overall | Confidence |
|----------|-----------|--------------|--------------|---------|------------|
| iJ3a     | 3         | 2            | 2            | 6       | 4          |
| nzdz     | 3         | 3            | 4            | 8       | 3          |
| EzRV     | 3         | 3            | 4            | 8       | 4          |

Average overall: 7.3 (spread: 6-8)

### Key Calibration Takeaways

**Even an oral can have a presentation score of 2:**
- Reviewer iJ3a scored presentation 2 (fair) and contribution 2 (fair) — yet overall was 6
- Two other reviewers saw the contribution as excellent (4) because the practical impact on inference efficiency was large
- "Addresses important inference efficiency problem" scored high on significance even with limited novelty

**Lesson:** Practical significance can compensate for limited novelty. A paper that solves an important engineering problem well can be accepted even if the technical contribution is viewed as straightforward by some reviewers.
