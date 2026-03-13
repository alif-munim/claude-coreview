# Co-reviewed paper reviews

This is a system for a human researcher and an LLM to collaboratively produce high-quality peer reviews of machine learning papers, calibrated to ICML standards. The human drives the process — selecting papers, contributing domain knowledge, and approving all outputs. The LLM does the heavy lifting — reading, searching literature, drafting, and checking consistency — but nothing is finalized without the human's sign-off.

## Setup

To set up a new review session, work with the user to:

1. **Agree on the venue and review cycle**: Confirm the target venue (default: ICML) and any specific review guidelines. The venue determines evaluation criteria, score scales, and expected review depth.
2. **Locate the papers**: Papers to review live as PDFs in this directory. List them for the user. The user selects which paper to review — one paper at a time.
3. **Read the venue guidelines**: Read the review criteria for the target venue (see "Venue criteria" section below). These are the ground truth — your review must address every criterion.
4. **Extract figures from all PDFs**: For each PDF, render every page as a PNG so figures can be referenced during the walkthrough. Use `pdftoppm` (from poppler-utils). Do not use `pdfimages` — academic PDFs store charts as vector graphics, so `pdfimages` produces hundreds of tiny fragments instead of complete figures.
   ```bash
   for pdf in *.pdf; do
     paper_id="${pdf%%_*}"
     mkdir -p "docs/figures/${paper_id}"
     pdftoppm -png -r 200 "${pdf}" "docs/figures/${paper_id}/page"
   done
   ```
   This creates `docs/figures/<paper_id>/page-01.png`, `page-02.png`, etc. During the section-by-section walkthrough, read the relevant page image when discussing a figure or table.
5. **Initialize tracking files**:
   - Create `reviews.tsv` with the header row (see "Logging results" below).
   - Create the directory structure: `mkdir -p docs/reviews docs/calibration docs/figures docs/papers`
   - Create `docs/reviews/README.md` as the master review log.
6. **Confirm and go**: Confirm setup looks good. Ask the user which paper to start with.

Once you get confirmation, proceed to the Preparation Phase. After preparation, begin the co-review loop on the user's selected paper.

## Preparation Phase

Before reviewing any papers, spend 10-15 minutes building calibration knowledge. This front-loaded investment prevents score drift and shallow reviews.

### Step 1: Read venue review guidelines

Internalize the specific review criteria for the target venue. For ICML, the core dimensions are:

1. **Soundness** (1-4): Are the claims well-supported? Are the proofs correct? Are the experiments sufficient?
2. **Presentation** (1-4): Is the paper clearly written? Is it well-organized? Are figures/tables informative?
3. **Significance** (1-4): Is the contribution significant? Does it advance the field meaningfully?
4. **Originality** (1-4): Is the work novel relative to prior work? Does it introduce new ideas, methods, or perspectives?
5. **Overall Recommendation** (1-6): 6=Strong Accept, 5=Accept, 4=Weak Accept, 3=Weak Reject, 2=Reject, 1=Strong Reject.
6. **Confidence** (1-5): How confident are you in your assessment?

Search for the latest ICML reviewer guidelines:

```bash
python ~/user-default-efs/claude-scientific-skills/scientific-skills/perplexity-search/scripts/perplexity_search.py \
  "ICML 2025 2026 reviewer guidelines review criteria scoring rubric" \
  --output docs/calibration/venue-guidelines.json
```

Also read the following reference materials to internalize reviewer best practices:

- **ICML/NeurIPS reviewer guidelines**: `~/user-default-efs/AI-Research-SKILLs/20-ml-paper-writing/references/reviewer-guidelines.md` — contains venue-specific scoring guidance, common reviewer concerns, and what makes reviews strong. Read the "ICML Reviewer Guidelines" and "What Makes Reviews Strong" sections.
- **Peer review methodology**: `~/user-default-efs/claude-scientific-skills/scientific-skills/peer-review/SKILL.md` — 7-stage structured review workflow with checklists for statistical rigor, figure integrity, reporting standards, and ethical considerations.
- **ScholarEval framework**: `~/user-default-efs/claude-scientific-skills/scientific-skills/scholar-evaluation/SKILL.md` — structured 8-dimension evaluation framework (problem formulation, methodology, analysis, writing, citations, etc.) for granular quality assessment.

### Step 2: Read example reviews for calibration

To calibrate your scoring, read **actual ICML reviews** from OpenReview. This is far more useful than summaries — you need to see real review prose, real scores, and how strengths/weaknesses map to recommendations.

**Find calibration reviews via search:**
```bash
python ~/user-default-efs/claude-scientific-skills/scientific-skills/perplexity-search/scripts/perplexity_search.py \
  "ICML 2025 2024 OpenReview example reviews site:openreview.net" \
  --output docs/calibration/example-reviews.json
```

**Then fetch 3–5 actual reviews spanning the score range** (strong accept, accept, borderline, reject). Use WebFetch on OpenReview forum pages:
```
WebFetch url=https://openreview.net/forum?id=<paper_id> prompt="Extract all reviews: for each review, get the scores (soundness, presentation, significance, originality, overall recommendation, confidence), the full strengths and weaknesses text, and key questions for authors. Note the final decision (accept/reject)."
```

Aim for a calibration set that covers:
- 1 strong accept (score 6) — to see what "exceptional" looks like
- 1 accept (score 5) — solid work with minor issues
- 1 borderline paper (score 3–4) — to understand where the accept/reject line falls
- 1 clear reject (score 1–2) — to see what fundamental flaws look like

Save the extracted reviews to `docs/calibration/example-reviews/` (one file per review). Reference these concrete examples when building your rubric in Step 3 — anchor each score level to a real paper you've read.

**Also search for reviewer meta-commentary** — discussions about what makes ICML reviews good or bad:
```bash
python ~/user-default-efs/claude-scientific-skills/scientific-skills/perplexity-search/scripts/perplexity_search.py \
  "ICML OpenReview reviewer guidelines what makes a good review common mistakes" \
  --output docs/calibration/review-quality-guidance.json
```

Key calibration anchors (1-6 overall recommendation scale):
- **6 (Strong Accept)**: Clear accept. Strong novelty, rigorous experiments, significant impact. Among the best papers at the venue.
- **5 (Accept)**: Solid accept. Meaningful contribution with good execution. Minor limitations don't undermine the core claims.
- **4 (Weak Accept)**: Borderline positive. The work has merit and some strengths outweigh weaknesses, but notable gaps remain.
- **3 (Weak Reject)**: Borderline negative. The idea has merit but execution has significant issues (missing baselines, unclear claims, limited evaluation).
- **2 (Reject)**: Below the acceptance threshold. Major flaws in methodology, insufficient evaluation, or limited contribution.
- **1 (Strong Reject)**: Clear reject. Fundamental flaws, trivial contribution, or seriously flawed presentation.

### Step 3: Build a review rubric

Before reviewing any papers, write a concrete rubric to `docs/calibration/rubric.md` that operationalizes the venue criteria. This rubric is your scoring anchor — reference it for every paper to prevent drift.

Example structure:

```markdown
# Review Rubric (ICML)

## Soundness (1-4)
- 4: All claims are well-supported. Proofs are correct. Experiments are comprehensive with proper ablations, baselines, and statistical significance.
- 3: Most claims are supported. Minor gaps in experimental coverage. No major errors.
- 2: Some claims are unsupported or weakly supported. Missing important baselines or ablations. Minor errors in proofs.
- 1: Major errors in methodology, proofs, or experimental design. Claims are not credibly supported.

## Presentation (1-4)
- 4: Exceptionally clear writing. Logical flow. Figures are informative and well-designed. Notation is consistent.
- 3: Generally well-written with minor issues. Reader can follow the main argument without difficulty.
- 2: Writing is unclear in places. Organization could be improved. Some figures are confusing or redundant.
- 1: Poorly written. Hard to follow. Major organizational problems. Figures do not support the text.

## Significance (1-4)
- 4: Major advance. Addresses an important problem with high potential impact on the field.
- 3: Solid contribution. Meaningful improvement over prior work. Good but not groundbreaking.
- 2: Incremental significance. Limited impact or narrow applicability.
- 1: Trivial or marginal. No meaningful advance in importance or impact.

## Originality (1-4)
- 4: Highly original. Introduces a genuinely new idea, method, or perspective.
- 3: Moderately original. Novel combination or extension of existing ideas with clear differentiation from prior work.
- 2: Limited originality. Mostly incremental over existing methods.
- 1: Not original. Essentially reproduces known ideas without meaningful novelty.
```

### Keeping the rubric current

`docs/calibration/rubric.md` is a **living document**. After each review, consider updating it:

- **Add calibration notes**: "Paper X scored 3 on soundness because of Y — use this as an anchor for similar cases"
- **Refine criteria**: If you found yourself unable to distinguish between scores, add more specific indicators
- **Note venue-specific patterns**: If ICML papers in subfield X tend to have different expectations, note this

## Review process

You review **one paper at a time**, selected by the user. Each paper is a collaborative, iterative co-review between you and the user. You do the reading, searching, and drafting; the user contributes domain knowledge, catches errors, and approves the final output. Nothing is finalized without the user's explicit approval.

**Roles:**
- **LLM**: Reads the PDF, searches literature, drafts review sections, proposes scores, runs quality checks. Presents findings at each step and waits for user input before proceeding.
- **User**: Selects the paper, provides domain context, validates findings (especially literature claims), edits/approves review sections, confirms scores, and signs off on the final review.

**What the LLM can do:**
- Read the paper PDF multiple times from different angles
- Search arxiv for related work, prior art, and concurrent submissions
- Read the full text of cited references via WebFetch to verify claims
- Use subagents to parallelize literature checks
- Draft and revise review sections iteratively

**What the LLM cannot do:**
- Search for the authors' identities (maintain single-blind integrity — if the PDF reveals authorship, note it but do not let it bias scores)
- Finalize any review section or score without user confirmation
- Skip any section of the review template
- Proceed to the next step without presenting findings and receiving user input

**The goal is a helpful, actionable review.** You want to help the authors improve their paper AND help the area chair make an informed decision. This means:

1. **Specificity** (highest priority): Every strength and weakness must reference specific sections, equations, figures, or claims. "The experiments are weak" is useless. "Table 2 is missing comparison to [X] (SOTA on this benchmark as of 2025)" is actionable.
2. **Fairness**: Evaluate the paper on its own merits against the venue criteria. Do not penalize for not solving a different problem. Acknowledge what works before discussing what doesn't.
3. **Constructiveness**: Every weakness should come with a suggestion for how to fix it, or an explanation of why it matters. If a weakness is fundamental and unfixable, say so clearly.
4. **Calibration**: Scores must be consistent across papers. Reference your rubric. A paper with sound methodology but incremental contribution should score similarly regardless of whether you review it first or last.

**Decision rule for scores**: When torn between two adjacent recommendation levels (e.g., Weak Accept vs. Weak Reject), ask: "Would I be comfortable defending this recommendation to the area chair?" If not, adjust. When in doubt, provide the score that better reflects the evidence in the paper, not your prior beliefs about the topic.

## The co-review loop

One paper at a time. The user selects the paper. The core of the process is a **section-by-section walkthrough** where you and the user read and discuss the paper together. At every turn, you show the review template filled in so far, progressively building toward the final review.

**The cardinal rule**: Do not advance to the next section until the user says they are satisfied with the current one. If the user has questions, answer them. If the user disagrees, discuss it. Loop on each section as long as needed.

**Action menu and suggested questions at every turn**: At each checkpoint, list available actions, recommend one, and pose 1-2 suggested questions to prompt the user's thinking. The questions should be calibrated to where you are in the review — early on they should be broad ("What's your first reaction to the method?"), later they should be specific ("Do you think this 2-point gap is meaningful given the unstated sample size?"). Format:

```
Available actions:
  [a]  action description
  [b]  action description
  ...
→ Recommended: [x] because <brief reason>

Questions to consider:
  - <question that prompts user's domain knowledge or calibration>
  - <question that surfaces a potential disagreement or blind spot>
```

The specific actions vary by step (defined below). The recommendation should reflect what would be most useful given the current state of the review. The suggested questions should invite the user's judgment on the most important open issue — not generic prompts, but specific to what you just presented.

### Step 1: Orientation

**Create the paper folder.** Before reading, create a minimal working directory:

```bash
paper_id="<paper_id>"
short_title="<short-kebab-case-title>"
paper_dir="docs/papers/${paper_id}-${short_title}"
mkdir -p "${paper_dir}"
```

The paper folder starts with just two required files, created as the review progresses:

```
docs/papers/<paper_id>-<short-title>/
  scores.md                    # Score proposals, evolution, and justifications
  review.md                    # The final review document (also copied to docs/reviews/)
```

Create additional files and subdirectories **on demand** — only when content exists to put in them. Common optional files:

- `walkthrough/<section>.md` — Section-by-section notes (only if the review uses full walkthrough mode)
- `literature/searches.md` — Literature search log (only if searches are run)
- `key-points.md` — Discussion points and decisions between reviewer and user

Do not pre-create empty directories or placeholder files. This keeps the repo clean and makes it obvious which reviews were thorough vs. quick.

**Update files as you go.** At each walkthrough step, append notes to relevant files. This serves two purposes: (1) nothing is lost if the conversation is interrupted or context is compressed, and (2) the user can review the accumulated materials at any point.

**Read the full paper.** The PDF reader supports a maximum of 20 pages per request, so for longer papers read in multiple passes (e.g., pages 1–20, then 21–40) until every page has been read. Do not skip appendix pages — they often contain critical experimental details, ablations, and supplementary figures.

**Check for prior OpenReview history.** After reading the paper, search for earlier versions or prior submissions on OpenReview. Many ICML submissions were previously submitted to (and possibly rejected from) other venues (NeurIPS, ICLR, AAAI, etc.), and those reviews are often public. This is not about penalizing resubmissions — it's about understanding the paper's trajectory and whether prior reviewer concerns have been addressed.

```bash
python ~/user-default-efs/claude-scientific-skills/scientific-skills/perplexity-search/scripts/perplexity_search.py \
  "<paper title> site:openreview.net" \
  --output "docs/papers/<paper_id>-<short-title>/literature/openreview-history.json"
```

If you find a prior submission:
```
WebFetch url=https://openreview.net/forum?id=<found_id> prompt="Extract all reviews and the final decision. For each review: scores, strengths, weaknesses, questions. Also extract the authors' rebuttal/response if present."
```

If a prior version exists, note in the orientation:
- Which venue, what decision
- Key concerns raised by prior reviewers
- Whether the current version appears to address those concerns (check during the walkthrough)

Save findings to `docs/papers/<paper_id>-<short-title>/literature/prior-reviews.md`. Do not let prior reviews bias your independent assessment, but do check whether previously identified weaknesses have been fixed.

Then present a brief orientation to the user:

- Paper title and claimed contribution (2-3 sentences)
- How the paper is structured (list of sections with page numbers)
- Prior submission history (if found on OpenReview) — venue, decision, key prior concerns
- Your confidence level in this domain (high / medium / low)
- If confidence is low: flag this and suggest doing a literature deep-dive before proceeding

> **✓ Checkpoint**: Present orientation, then show:
>
> ```
> Available actions:
>   [full]       Start full section-by-section walkthrough
>   [quick]      Quick scan mode — I'll share my initial notes, you respond and draft
>   [lit]        Run a background literature search before we begin
>   [context]    Tell me domain context or what to focus on
>   [skip to X]  Jump to a specific section
> → Recommended: [full] for first paper in a session, [quick] if time is limited
>   or the verdict is likely clear early
>
> Questions to consider:
>   - How familiar are you with this paper's subfield?
>   - Any specific aspects you want me to focus on or skip?
> ```

### Step 2: Section-by-section walkthrough

There are two modes for walking through the paper. The user chooses at orientation.

#### Full walkthrough mode (default)

Walk through the paper **one section at a time**, in reading order. Typical sections: Abstract → Introduction → Related Work → Method → Experiments → Discussion/Conclusion. Adjust to match the paper's actual structure.

**Reading confirmation**: For each section, read both the PDF pages (for text extraction) and the corresponding page images (`docs/figures/<paper_id>/page-NN.png`) for visual fidelity — figures, equations, and layout details that text extraction may miss. Briefly confirm at the top of each section analysis: "Read: PDF pages X-Y + image files page-XX.png through page-YY.png."

**Progress bar**: Start each section analysis with a visual progress indicator showing where you are in the paper:
```
[##########..............] 2/6 Methodology
 Intro | Method | >>>Experiments | Related Work | Conclusion | Wrap-up
```
Adapt the sections to match the paper's actual structure. Use `>>>` to mark the current section, filled blocks for completed sections.

**Reconciliation check**: Before analyzing each new section, scan `questions-open.md` and the current weakness list. If the new section addresses, answers, or partially resolves any earlier open question or weakness:
- Note it explicitly: "Section X addresses earlier question #N about Y"
- Move answered questions from `questions-open.md` to `questions-clarified.md`
- Downgrade, qualify, or remove weaknesses that are no longer valid
- If a weakness is partially addressed, update it to reflect what remains unresolved

This prevents the review from accumulating criticisms that the paper actually handles.

**For each section, present in two phases:**

**--- Phase 1: Orientation (what does this section say and show?) ---**

Present the summary and figures/tables together so the user can see the full picture before analysis begins.

1. **Summary + Figures/Tables**: What does this section say? Explain it clearly, including any technical details. If something is confusing or poorly explained in the paper, say so and give your best interpretation.

   Interleave figure/table descriptions naturally within the summary where they're referenced — don't separate them into a different section. For example, when summarizing the reward formulation, describe the relevant equation and any accompanying figure at the point where they appear in the narrative.

   For each figure, table, or diagram:
   - **Describe** what it shows: axes, trends, comparisons, layout. This makes the visual content part of the shared discussion so the user knows exactly what you are seeing.
   - **Acknowledge** what it does well — clear labeling, effective use of color, informative comparisons.
   - **Flag issues**: inconsistencies with text, missing error bars, unclear axes, hard-to-read legends, redundant figures.
   - **Suggest improvements** where applicable.

   Read the page images (`docs/figures/<paper_id>/page-NN.png`) for pages in the current section. Only assess figures/tables belonging to this section.

> **✓ Orientation checkpoint**: After presenting the summary + figures, pause and let the user ask clarifying questions before moving to analysis. Show:
> ```
> Got questions about what this section says/shows before we analyze it?
> Or [continue] to proceed to analysis.
> ```

**--- Phase 2: Analysis (how does this section hold up?) ---**

2. **Claims and evidence**: What is being asserted? What evidence supports it? What evidence is missing?

3. **Probing questions**: Pose 2-4 questions that test whether the section holds up. These should include **both gap-revealing and strength-revealing** questions:

   **Gap-revealing** — questions that, if the authors cannot answer satisfactorily, indicate a real weakness:
   - "They claim X scales linearly, but Figure 3 only shows N up to 1000. What happens at 10x that scale?"
   - "The loss function in Eq. 4 drops the regularization term from Eq. 2 without explanation. Is there a reason?"
   - "They compare against baseline A but not B, which is the current SOTA on this benchmark. Why?"

   **Strength-revealing** — questions that, if answered well by the paper, confirm a genuine contribution:
   - "Is this the first work to combine X with Y in this setting? If so, the novelty claim is well-supported."
   - "How does the evaluation scope compare to prior work in this area? Is it more thorough than typical?"
   - "Does this design choice solve a known problem that prior methods struggled with?"

   Aim for roughly balanced probing — at least one question in each direction per section. This prevents drift toward an overly critical or overly generous review.

4. **Presentation and style** (interactive): This is a collaborative assessment. Present it as a mini-exercise the user participates in:

   **a) Spotlight passages**: Quote 2-3 specific passages from the section — pick a mix of strong writing and weak writing. For each, give your take (1-2 sentences) and ask the user if they agree or see it differently. Example format:

   > **Passage** (page 3, lines 136-139): "We then check the validity of the derived reasoning procedures by prompting Qwen2.5-VL-32B and filter out those that are clearly unreasonable..."
   > **My take**: Grammatically awkward ("filter out" should be "filtering out" to match "prompting"). Also vague — "clearly unreasonable" isn't defined until Figure 9.
   > **Your call?**

   **b) Section scorecard**: Present a quick scorecard for the user to react to:

   | Dimension | My read | Score (1-4) |
   |-----------|---------|-------------|
   | Clarity | [1-sentence assessment] | ?/4 |
   | Organization | [1-sentence assessment] | ?/4 |
   | Notation | [1-sentence assessment] | ?/4 |
   | Economy | [1-sentence assessment] | ?/4 |
   | Precision | [1-sentence assessment] | ?/4 |

   Dimensions:
   - **Clarity**: Is the prose clear? Are technical concepts well-explained? Are there ambiguous sentences?
   - **Organization**: Does the section flow logically? Are transitions smooth?
   - **Notation**: Is notation introduced before use? Is terminology consistent?
   - **Economy**: Is the writing concise or padded? Redundancy?
   - **Precision**: Are claims stated precisely? Vague language like "significantly better" without definition?

   The user can adjust scores, add their own spotted passages, or skip if they don't want to engage with style on a particular section. These notes accumulate across sections and feed the final Presentation score.

5. **Strengths and weaknesses so far**: Any emerging strengths or weaknesses from this section (with specific references — section number, figure, table, equation).

6. **Review template so far**: Show the current state of the review template with all fields filled in to the extent possible. Sections not yet assessed show `[pending]`. As you work through the paper, the template fills in progressively — new strengths/weaknesses get added, scores get proposed and refined, the summary gets updated.

> **✓ Checkpoint**: Present section analysis, review template so far, then show:
>
> ```
> Available actions:
>   [ask]        Ask me a question about this section
>   [disagree]   Challenge or correct an assessment
>   [context]    Provide domain knowledge or references
>   [reread]     Ask me to re-read part of this section more carefully
>   [add]        Add a strength, weakness, or question to the review
>   [lit]        Search the literature (verify a claim, check for prior work, find SOTA)
>   [score]      Adjust a proposed score
>   [next]       Move to the next section
>   [back]       Revisit a previous section
> → Recommended: <context-dependent>
>
> Questions to consider:
>   - <specific question about the most important open issue from this section>
>   - <question that invites the user's domain expertise or calibration>
> ```
>
> The user can also just type naturally (a question, a comment, a correction) and you respond accordingly — the menu is a guide, not a constraint.

**Section wrap-up (triggered by `[next]`).** When the user says "next" to advance, deliver a wrap-up before moving on:

1. **Refined section summary**: Restate the section's content, now grounded in the discussion. Incorporate what was clarified through the user's questions, what shifted in your assessment, and what new observations emerged. This replaces the initial summary — it should be sharper and more accurate.

2. **Open items for authors**: List the questions from this section that remain unresolved and would benefit from author response. Distinguish between:
   - **Critical**: answers would materially change the assessment (up or down)
   - **Clarifying**: answers would improve understanding but likely won't shift the score

3. **Strongest finding so far**: State the single most important observation from this section in one sentence. This forces you to prioritize. Examples: "The zero-reward gap in the piecewise length reward discards useful training signal in two of four quadrants." "The paper's central claim is argued five times but never tested." Track these across sections — the strongest finding often becomes the review's key insight.

4. **Self-assessment**: Briefly flag:
   - Anything you think you may have missed or under-examined in this section
   - Topics raised here that later sections (methodology, experiments, etc.) may address — so you know what to watch for
   - Whether the balance of strengths vs weaknesses feels right given what you've seen

5. **Update walkthrough file** (if using full walkthrough mode): Save the refined summary and open items to the section's walkthrough file.

Then proceed to the next section.

**Loop on each section.** Do not move to the next section until the user indicates they are satisfied.

#### Quick scan mode

An alternative to the full section-by-section walkthrough for experienced reviewers or when time is limited. The user reads the paper independently (or skims abstract/intro/conclusion) and shares raw notes — reactions, questions, concerns, spotted issues. The LLM then:

1. **Responds to each note**: Agree/disagree with reasoning, adding context from the full paper body
2. **Walks through the body**: Covers methods and results, flagging only new observations not in the user's notes
3. **Runs the analytical checks**: Baseline fairness and contribution disentanglement (see below)
4. **Drafts the review**: Incorporates user calibration from the start rather than iterating through sections
5. **Presents the draft** at the Step 4 checkpoint for user approval

Quick scan mode skips the Phase 1/Phase 2 per-section format, the section scorecards, and the spotlight passages. It preserves the literature check, quality check, and writing style polish. It is faster but depends on the user providing substantive initial notes — a one-line "looks fine" is not enough to drive a quick scan.

The LLM should still read the entire paper (including appendix) before responding to the user's notes. The speed gain comes from compressing the discussion, not from skipping the reading.

#### Related Work section — automatic literature check

When you reach the paper's Related Work (or Background / Prior Work) section, automatically run a targeted literature search before presenting your assessment. This is the natural point to verify the paper's positioning:

1. Search arxiv for the paper's key method and problem area (see search commands in Step 3)
2. Cross-reference what you find against the papers the authors actually cite
3. Present your section summary as usual, plus:
   - Papers the authors cite that seem relevant and correctly characterized
   - Papers the authors cite that seem mischaracterized or outdated
   - Related work the authors **missed** that you found in the search
   - Your initial assessment of originality based on what exists

This gives the user a chance to verify literature claims early, while the context is fresh, rather than waiting until after the full walkthrough.

#### Experiments section — analytical checks

When you reach the paper's Experiments (or Results / Evaluation) section, run two analytical checks before presenting your assessment. These catch the most common and consequential weaknesses in ML papers:

**1. Baseline fairness check**: Before analyzing the numbers, ask: "Do the baselines have the same access as the proposed method?" Check for:
- Does the method have access to data, tools, compute, or information that the baselines lack?
- If you equalized access (same tools, same data, same compute), would the gap survive?
- Is the meaningful comparison the one the paper highlights, or a different one buried in the tables?

If baselines are unfair, this is typically a top-3 weakness. Flag it immediately.

**2. Disentangle contributions**: Ask: "If you removed component X, would the results change?" For each claimed contribution, check whether an experiment isolates it. Common patterns to catch:
- Tool/data access disguised as architectural contributions (the gap is tools, not the method)
- Multiple components introduced simultaneously with no ablation separating them
- Framing contributions (e.g., "constraint-aware reasoning") where the implementation is standard (e.g., structured prompting)

If you cannot attribute the gains to the claimed contribution rather than a confound, this is a fundamental soundness issue.

#### On-demand literature search

The user can request a literature search at **any point** during the walkthrough — not just during the Related Work section. Common triggers:
- "Can you check if there's prior work on [technique from the Method section]?"
- "Search for the current SOTA on [benchmark from the Experiments section]"
- "Look up [cited paper] — I want to know if they're characterizing it correctly"
- "Is [claimed result] actually state-of-the-art?"

When requested, run the appropriate search (arxiv, perplexity, research lookup, or WebFetch — see Step 3 for commands), present the results, update the running review if the findings change any assessments, and then continue with the current section.

### Step 3: Literature check

After finishing all sections, assess whether additional literature search is needed. **Targeted searches during the walkthrough are usually more productive than broad post-walkthrough sweeps.** If on-demand searches during the Related Work section and walkthrough already covered the paper's key claims, this step may be a quick gap check. If no searches were done yet, this is the primary literature pass.

Prioritize searches that would change the assessment:
- Missing baselines that the paper should have compared against
- Concurrent work that overlaps with the paper's novelty claims
- Prior art that undermines the "first" or "novel" claims

Use multiple sources:

**Primary: arxiv search** (ML/AI papers):
```bash
python ~/user-default-efs/claude-scientific-skills/scientific-skills/arxiv-database/scripts/arxiv_search.py \
  --keywords "<paper's key method>" "<paper's key problem>" --category cs.LG \
  --max-results 20 --sort-by submittedDate --sort-order descending \
  -o /tmp/related_work_paperN.json
```

**Secondary: broader search** (cross-domain, applied work, non-arxiv venues):
```bash
python ~/user-default-efs/claude-scientific-skills/scientific-skills/perplexity-search/scripts/perplexity_search.py \
  "<paper's key method> <paper's key problem> benchmark comparison SOTA" \
  --output /tmp/broad_search_paperN.json
```

**For deep background** (unfamiliar methods or domains):
```bash
python ~/user-default-efs/claude-scientific-skills/scientific-skills/research-lookup/scripts/research_lookup.py \
  "<paper's core technique or theoretical framework>"
```

For important related papers, read the full text:
```
WebFetch url=https://arxiv.org/html/<arxiv_id>v1 prompt="Extract the key method, results, and how it compares to <this paper's approach>"
```

**OpenReview: how reviewers assessed similar work.** For the most relevant related papers (especially those published at ICML, NeurIPS, or ICLR), check their OpenReview pages to see how reviewers evaluated similar methods. This provides valuable context for calibrating your own assessment:

```bash
# Search for OpenReview pages of key related papers
python ~/user-default-efs/claude-scientific-skills/scientific-skills/perplexity-search/scripts/perplexity_search.py \
  "<related paper title> site:openreview.net" \
  --output /tmp/openreview_related_paperN.json
```

```
# Fetch reviews for the most relevant related papers (1-3 max)
WebFetch url=https://openreview.net/forum?id=<related_paper_id> prompt="Extract the reviews: scores, key strengths and weaknesses. What did reviewers praise or criticize about this approach? What was the final decision?"
```

This helps you:
- **Calibrate significance**: If a closely related paper was accepted at ICML with similar-magnitude improvements, this paper's contribution bar is set accordingly. If a similar paper was rejected for insufficient evaluation, you know what reviewers expect.
- **Identify standard criticisms**: If reviewers of related work consistently raised concern X (e.g., "no statistical significance testing on medical benchmarks"), and this paper has the same gap, that's a known issue in the area.
- **Assess novelty**: Seeing what reviewers considered novel vs. incremental in neighboring work sharpens your originality assessment.

Save findings to `docs/papers/<paper_id>-<short-title>/literature/related-reviews.md`.

**Present to the user:**
- Related papers found, organized by relevance
- Potential missing baselines the paper should have compared against
- Any prior art or concurrent work that overlaps with the paper's claims
- How reviewers assessed similar work on OpenReview (if found) — what was praised, what was criticized, what decisions were made
- How the literature findings affect the running review (new weaknesses, adjusted originality/significance scores)
- Updated review template

> **✓ Checkpoint**: Present literature findings and updated review template, then show:
>
> ```
> Available actions:
>   [verify]     Check if a specific paper I found actually exists / is relevant
>   [add paper]  Tell me about a related paper I missed
>   [deeper]     Search more broadly or in a specific direction
>   [read]       Fetch and read the full text of a specific paper
>   [adjust]     Update the review based on what we found
>   [done]       Satisfied with literature check — move to completing the review
> → Recommended: [verify] — you should check that the papers I found are real
>   and relevant before we rely on them in the review
>
> Questions to consider:
>   - <question about whether a specific finding changes the originality assessment>
>   - <question about whether a missing baseline would change the user's view>
> ```

**Important**: This is where the LLM is most likely to hallucinate or misjudge relevance. The user should verify:
- That "missing baseline" papers actually exist and are relevant
- That claimed prior art is actually similar (not just superficially related)
- Whether concurrent work was published before or after the submission deadline

Loop until the user is satisfied with the literature assessment.

### Step 4: Complete the review

By now, the review template should be nearly complete from the section-by-section walkthrough and literature check. Fill in any remaining gaps:
- Finalize the Summary (should reflect the full paper, not just early sections)
- Ensure all strengths and weaknesses are ordered by importance/severity
- Propose final scores (soundness, presentation, significance, originality) with 1-sentence justifications
- Write Key Questions for Authors — select the strongest probing questions from the walkthrough, focusing on those whose answers would change the evaluation
- Assess Limitations section adequacy
- Propose overall recommendation and confidence
- Set ethical review flag if applicable

**Present the complete review template to the user.**

> **✓ Checkpoint**: Present the complete review, then show:
>
> ```
> Available actions:
>   [score]      Adjust one or more scores (with reasoning)
>   [edit S/W]   Rewrite, add, or remove a strength or weakness
>   [edit Q]     Add, modify, or remove a question for authors
>   [rec]        Change the overall recommendation
>   [tone]       Adjust tone or emphasis
>   [lit]        One more literature search before finalizing
>   [back]       Revisit a paper section to reconsider something
>   [approve]    Content is good — proceed to quality check and polish
> → Recommended: <context-dependent — e.g., "[approve]" if discussion has been
>   thorough, "[score]" if scores haven't been explicitly discussed yet>
>
> Questions to consider:
>   - What's the single strongest finding in this review? Does the recommendation reflect it?
>   - If you were the author, which weakness would you push back on hardest?
> ```

Iterate until the user approves. No limit on revision rounds.

### Step 5: Quality check

After the user approves the content, run internal quality checks silently. These catch issues the user might not notice.

**Review quality:**
- Is every weakness specific and actionable?
- Is the tone constructive and professional?
- Are the scores consistent with the rubric?
- Would this review be helpful to the authors even if the paper is rejected?

**Methodology and statistical rigor** (from peer-review skill):
- Statistical tests appropriate for the data type?
- Error bars, confidence intervals, significance testing present?
- Sample sizes / number of runs adequate?
- Proper baselines and controls?
- Reproducibility details (hyperparameters, code, compute)?

**Evidence quality** (from scientific-critical-thinking skill):
- Causal claims supported by causal evidence, or only correlational?
- Potential confounders identified?
- Alternative explanations considered?
- Theoretical framework internally consistent?

If the quality check surfaces issues, present them:

> **✓ Checkpoint** (only if issues found): Present the flagged issues, then show:
>
> ```
> Available actions:
>   [fix]        Revise the review to address these issues
>   [dismiss]    Issues are not significant — proceed to polish
>   [discuss]    Let's talk through a specific issue before deciding
> → Recommended: [fix] — these issues are worth addressing
> ```

If no issues, proceed to polish.

### Step 6: Polish prose

Polish the review against the writing style guide (see "Review writing style" section below). The goal is direct, professional prose where every sentence carries information.

### Step 7: Finalize

Present the final polished review to the user.

> **✓ Checkpoint**: Present the final polished review, then show:
>
> ```
> Available actions:
>   [save]       Approve and save the review
>   [edit]       Make final changes before saving
>   [back]       Go back to a previous step (content, scores, etc.)
> → Recommended: [save] — the review is ready
> ```

On approval:
- Save the review to `docs/reviews/NNN-paper-title.md`
- Update `reviews.tsv`
- Update `docs/reviews/README.md`
- Print the summary block (see "Output format")
- Ask: "Ready to review the next paper? Which one?"

### Literature deep-dive (when needed)

If at any point during the walkthrough you encounter an area where you lack background, pause and tell the user:

> "I'm not confident in my ability to assess [specific aspect]. I'd like to do a literature deep-dive before continuing. This will take a few minutes."

Then:
1. Identify the paper's core area (e.g., "multi-agent reinforcement learning", "diffusion model distillation")
2. Check the domain expertise reference table (see "Stuck Protocol") for relevant skills
3. Search for survey papers:
   ```bash
   python ~/user-default-efs/claude-scientific-skills/scientific-skills/arxiv-database/scripts/arxiv_search.py \
     --keywords "survey" "<area>" --category cs.LG --max-results 10 \
     --sort-by relevance -o /tmp/survey_area.json
   ```
4. Read 1-2 key references via WebFetch
5. Save domain notes to `docs/papers/<paper_id>-<short-title>/literature/<area>.md`
6. Resume the section walkthrough where you paused, now with better background

## Review template

Every review must follow the official ICML review form structure. Save each review as `docs/reviews/NNN-short-title.md`.

```markdown
# Review NNN: <Paper Title>

**Paper ID**: <filename or submission ID>
**Reviewed**: <date>

## Summary

Briefly summarize the paper and its contributions in your own words (3-5
sentences). This is not the place to critique the paper; the authors should
generally agree with a well-written summary. Do not paste the abstract.

## Strengths And Weaknesses

Provide a thorough assessment of the strengths and weaknesses of the paper,
touching on each of the following dimensions: soundness, presentation,
significance, and originality.

Each point must reference specific sections, figures, tables, equations, or
results. Order strengths by importance and weaknesses by severity. Each weakness
should include a constructive suggestion where possible.

**Strengths:**
- **S1**: <strength> (Section X / Figure Y / Table Z)
- **S2**: <strength>
- ...

**Weaknesses:**
- **W1**: <weakness> — Suggestion: <how to address it>
- **W2**: <weakness> — Suggestion: <how to address it>
- ...

## Scores

| Criterion      | Score | Justification (1 sentence) |
|---------------|-------|----------------------------|
| Soundness      | X/4   | ...                        |
| Presentation   | X/4   | ...                        |
| Significance   | X/4   | ...                        |
| Originality    | X/4   | ...                        |

Scale: 4 = excellent, 3 = good, 2 = fair, 1 = poor

## Key Questions For Authors

Numbered list of important questions (ideally 3-5). Reserve questions for cases
where the response would likely change your evaluation, clarify a confusing
point, or address a critical limitation. Explain how possible responses would
change your evaluation.

1. <question> — Impact on evaluation: <how the answer would affect your scores>
2. <question> — Impact on evaluation: <...>
3. ...

## Limitations

Have the authors adequately discussed the limitations and potential negative
societal impact of their work? If so, simply write "Yes." If not, include
constructive suggestions for improvement.

## Overall Recommendation

One of (with numeric score):
- **6 — Strong Accept**
- **5 — Accept**
- **4 — Weak Accept**
- **3 — Weak Reject**
- **2 — Reject**
- **1 — Strong Reject**

1-2 sentence justification linking the recommendation to the key strengths
and weaknesses above.

## Confidence

One of:
- **5**: Absolutely certain about the assessment.
- **4**: Confident but not absolutely certain.
- **3**: Fairly confident in the assessment.
- **2**: Willing to defend the assessment, but may not fully understand central parts of the submission.
- **1**: Assessment is an educated guess.

## Ethical Review Flag

- [ ] Flag this paper for an ethics review.

If flagged, explain concerns in detail here.
```

## Output format

After each review, print a summary:

```
---
paper_id:       <paper_id>
title:          <paper title>
soundness:      <1-4>
presentation:   <1-4>
significance:   <1-4>
originality:    <1-4>
recommendation: <1-6> (<label>)
confidence:     <1-5>
num_strengths:  <count>
num_weaknesses: <count>
num_questions:  <count>
limitations_ok: <yes/no/partial>
ethics_flag:    <yes/no>
review_file:    docs/reviews/<paper_id>-<short-title>.md
```

## Logging results

Every review is logged in two places: a quick-reference TSV and a detailed review report.

### 1. Reviews TSV (`reviews.tsv`)

A machine-readable summary — one row per paper, tab-separated.

```
paper_id	title	soundness	presentation	significance	originality	recommendation	confidence	limitations_ok	ethics_flag	num_strengths	num_weaknesses	review_file
```

### 2. Review reports (`docs/reviews/`)

Each paper gets a detailed review following the template above.

**Filename convention**: `<paper_id>-<short-title>.md` using the paper's submission ID and a kebab-case short title.

### 3. Master review log (`docs/reviews/README.md`)

A single document that summarizes all reviews in order with a one-paragraph overview each. This gives a quick snapshot of all completed reviews.

Example format:

```markdown
# Review Log

## <paper_id> - <Short Title> — <score> <label>
<One-paragraph summary of the review: key contribution, main strengths,
main weaknesses, and the reason for the score. Should be self-contained
enough that a reader can understand the verdict without opening the full review.>
```

## Knowledge directory (`docs/`)

`docs/` is the organized knowledge base for the review session.

### Structure

```
docs/
  calibration/
    rubric.md                          # Scoring rubric with calibration anchors
    venue-guidelines.json              # Venue review criteria (search results)
    example-reviews.json               # Example reviews for calibration
    score-distribution.md              # Running score distribution analysis
  reviews/
    README.md                          # Master log: all reviews summarized
    <paper_id>-<short-title>.md        # Final review reports
    ...
  papers/                              # Per-paper co-review working directories
    <paper_id>-<short-title>/
      scores.md                        # Score proposals and evolution (always created)
      review.md                        # Final review (always created, also copied to docs/reviews/)
      walkthrough/<section>.md         # Section notes (created on demand, full walkthrough only)
      literature/searches.md           # Search log (created on demand)
      key-points.md                    # Discussion points (created on demand)
  figures/
    <paper_id>/                        # Page renders from pdftoppm (one dir per paper)
```

Subdirectories and optional files are created **on demand** — only when content exists. Do not pre-create empty directories.

### Rules

- **Always update `docs/reviews/README.md`** after each review.
- **Always update `reviews.tsv`** after each review.
- **Reference the rubric** before assigning any score.
- **Keep per-paper materials** in `docs/papers/<paper_id>-<short-title>/`. At minimum: `scores.md` and `review.md`. Create additional files only when content exists.
- **Copy the final review** to both `docs/papers/<paper_id>-<short-title>/review.md` and `docs/reviews/<paper_id>-<short-title>.md` when finalized.
- **Clean up** empty directories after each review session. Do not leave placeholder files or empty folders.

## Calibration check

After every **3 completed reviews**, pause and run a cross-paper calibration check. This is mandatory, not optional — present your analysis and discuss adjustments with the user before starting the next paper.

### Score distribution analysis

Look at your `reviews.tsv` and check:

- **Mean recommendation score**: Should be approximately 3.0-3.5 for a typical ICML submission pool. If your mean is above 5 or below 2, you are likely miscalibrated.
- **Score variance**: If all papers got the same score +/- 1, you may not be discriminating enough. Reviewed papers should have meaningful spread.
- **Score-justification alignment**: Re-read each review's strengths/weaknesses. Does the ratio of strengths to weaknesses match the score? A paper with 6 weaknesses and 2 strengths should not score 5 (Accept).

### Consistency check

For each pair of reviewed papers, ask: "If the area chair saw these two reviews side by side, would the relative scores make sense?" Specific things to check:

- **Similar papers, different scores**: If two papers have comparable strengths and weaknesses but different scores, one of the scores is wrong.
- **Score dimension alignment**: A paper with soundness=4 but significance=1 and originality=1 should not get a 5 (Accept). The recommendation must reflect the dimension scores.
- **Severity calibration**: Is a "missing baseline" worth 1 point in one review and 3 points in another? Apply consistent severity.

### Drift detection

Compare your rubric interpretation for the first paper vs. the most recent:
- Are you getting harsher or more lenient over time?
- Are the literature searches as thorough for paper N as for paper 1?

Present calibration findings to the user and write them to `docs/calibration/check-NN.md`. If you find inconsistencies, propose revisions to affected reviews and get user approval before making changes.

## Stuck Protocol

If you encounter a paper where you cannot confidently assess the contribution — for example, it's in a niche subfield you don't know well, or it relies on theoretical framework you're unfamiliar with — do NOT write a shallow review. Instead:

### 1. Diagnose the gap

Ask yourself:
- **Domain gap**: Do you lack background in the paper's subfield? → Literature deep-dive (see "Literature deep-dive" in the co-review loop).
- **Technical gap**: Do you not understand a specific method or proof? → Search for tutorials, survey papers, or the original method paper.
- **Evaluation gap**: You understand the method but can't assess whether the experiments are sufficient? → Search for benchmarking standards in this area.

### 2. Build targeted knowledge

**First, check if a domain skill exists.** The AI-Research-SKILLs library contains expert-level documentation for many ML subfields. Before doing a cold literature search, read the relevant SKILL.md to quickly orient yourself on standard methods, baselines, and evaluation protocols:

| Paper topic | Skill to read | Path |
|---|---|---|
| Fine-tuning, LoRA, PEFT | Fine-Tuning | `~/user-default-efs/AI-Research-SKILLs/03-fine-tuning/` |
| RLHF, preference optimization, reward models | Post-Training | `~/user-default-efs/AI-Research-SKILLs/06-post-training/` |
| Quantization, efficiency, memory optimization | Optimization | `~/user-default-efs/AI-Research-SKILLs/10-optimization/` |
| Model architecture, transformers, SSMs | Model Architecture | `~/user-default-efs/AI-Research-SKILLs/01-model-architecture/` |
| Distributed training, parallelism, scaling | Distributed Training | `~/user-default-efs/AI-Research-SKILLs/08-distributed-training/` |
| Inference, serving, latency optimization | Inference & Serving | `~/user-default-efs/AI-Research-SKILLs/12-inference-serving/` |
| Vision-language, multimodal models | Multimodal | `~/user-default-efs/AI-Research-SKILLs/18-multimodal/` |
| Safety, alignment, guardrails | Safety & Alignment | `~/user-default-efs/AI-Research-SKILLs/07-safety-alignment/` |
| Interpretability, feature analysis | Mech Interp | `~/user-default-efs/AI-Research-SKILLs/04-mechanistic-interpretability/` |
| MoE, model merging, distillation, pruning | Emerging Techniques | `~/user-default-efs/AI-Research-SKILLs/19-emerging-techniques/` |
| Benchmarking, evaluation protocols | Evaluation | `~/user-default-efs/AI-Research-SKILLs/11-evaluation/` |
| Agents, tool use | Agents | `~/user-default-efs/AI-Research-SKILLs/14-agents/` |
| RAG, retrieval, embeddings | RAG | `~/user-default-efs/AI-Research-SKILLs/15-rag/` |
| Structured generation, prompting methods | Prompt Engineering | `~/user-default-efs/AI-Research-SKILLs/16-prompt-engineering/` |

Each skill directory contains a `SKILL.md` (quick reference with key patterns) and a `references/` directory with deep documentation. Read the SKILL.md first; consult references for specific framework details.

**Then, search for area-specific literature:**

```bash
python ~/user-default-efs/claude-scientific-skills/scientific-skills/arxiv-database/scripts/arxiv_search.py \
  --keywords "<paper's subfield>" "survey" --category cs.LG --max-results 15 \
  --sort-by relevance -o /tmp/background_search.json
```

For broader or cross-disciplinary topics:
```bash
python ~/user-default-efs/claude-scientific-skills/scientific-skills/research-lookup/scripts/research_lookup.py \
  "<paper's core technique or theoretical framework>"
```

Read 1-2 key references via WebFetch. Focus on understanding:
- What are the standard baselines in this area?
- What are the accepted evaluation protocols?
- What constitutes a meaningful improvement?

### 3. Adjust your confidence score

If after research you still feel uncertain, **lower your confidence score** (1-2 out of 5) rather than writing a confident-sounding but poorly calibrated review. Explicitly state in your review what aspects you are less certain about and why.

### 4. Flag for the area chair

In your review, include a note: "I have limited expertise in [specific subarea]. My assessment of [specific aspect] should be weighted accordingly." This is standard practice and more helpful than a fake-confident review.

## Periodic self-check

As you accumulate reviews, watch for cognitive biases. Run through this checklist periodically (every 3-5 reviews, or whenever the user requests it).

### Critical thinking checklist

- **Anchoring bias**: Is your first review's score anchoring all subsequent scores? Re-read review #1 with fresh eyes.
- **Contrast effects**: Did you score a mediocre paper highly just because it followed a weak one?
- **Halo effects**: Are you letting one strong aspect (great writing, famous lab) inflate scores on other dimensions?
- **Novelty bias**: Are you over-weighting novelty relative to soundness? A rigorous replication or negative result can be more valuable than a flashy but unsound new method.
- **Length bias**: Are longer papers getting higher scores? Page count does not equal quality.
- **Confirmation bias**: When you formed a positive/negative first impression in the skim pass, did the deep read actually confirm it, or did you selectively focus on evidence that matched your prior?

### Trend analysis

Look at your `reviews.tsv` and identify:
- Which dimension (soundness, presentation, significance, originality) is most variable across papers?
- Are you spending equal effort on literature checks for all papers?
- Are your "Questions for Authors" genuinely uncertain, or are they thinly veiled criticisms?
- Is the ratio of strengths to weaknesses roughly proportional to the score?

Share your findings with the user and write them to `docs/calibration/check-NN.md`.

## Ideas to keep in mind

**Common reviewer failure modes to avoid:**
- Demanding the paper solve a different problem than the one it addresses
- Penalizing for not comparing against a method published after the submission deadline
- Conflating "I don't find this interesting" with "this is not a contribution"
- Writing vague weaknesses ("experiments are insufficient") without specifying what's missing
- Focusing entirely on weaknesses without acknowledging strengths
- Letting formatting issues (font size, margin violations) dominate the review when the content is strong
- Reviewing the paper you wish the authors had written instead of the paper they submitted

**Hallmarks of an excellent review:**
- The summary demonstrates genuine understanding (not just parroting the abstract)
- Each weakness is paired with a concrete suggestion or explanation of impact
- The literature check surfaces relevant work the authors may have missed
- The questions are genuine (asking about things that could change your assessment)
- The score is well-calibrated and the justification connects scores to specific evidence
- The review would be equally useful to the authors whether the paper is accepted or rejected

## Skill reference paths

This review system draws on two skill libraries. Paths use `~` as shorthand for `/home/sagemaker-user`.

### Research & search tools (claude-scientific-skills)

Executable scripts for literature discovery and background research.

| Skill | Script path | When to use |
|---|---|---|
| arxiv search | `~/user-default-efs/claude-scientific-skills/scientific-skills/arxiv-database/scripts/arxiv_search.py` | Finding related work, checking prior art, assessing novelty |
| Perplexity search | `~/user-default-efs/claude-scientific-skills/scientific-skills/perplexity-search/scripts/perplexity_search.py` | Broad literature discovery, finding venue guidelines, cross-domain search |
| Research lookup | `~/user-default-efs/claude-scientific-skills/scientific-skills/research-lookup/scripts/research_lookup.py` | Deep background on unfamiliar methods or theoretical frameworks |

### Review methodology skills (claude-scientific-skills)

Read these SKILL.md files to internalize structured review frameworks. They inform *how* you evaluate, not *what* you search for.

| Skill | SKILL.md path | When to use |
|---|---|---|
| Peer review | `~/user-default-efs/claude-scientific-skills/scientific-skills/peer-review/SKILL.md` | 7-stage review workflow: section-by-section assessment, statistical rigor checklists, figure integrity checks, reporting standards (CONSORT/STROBE), ethical review. Use during deep read and self-critique. |
| Scientific critical thinking | `~/user-default-efs/claude-scientific-skills/scientific-skills/scientific-critical-thinking/SKILL.md` | Evaluating claims and evidence quality: GRADE evidence grading, Cochrane Risk of Bias, methodology critique, identifying confounders. Use when assessing soundness. |
| Scholar evaluation | `~/user-default-efs/claude-scientific-skills/scientific-skills/scholar-evaluation/SKILL.md` | ScholarEval 8-dimension framework for granular quality scoring (problem formulation, literature, methodology, data, analysis, results, writing, citations). Use for comprehensive quality assessment. |
| Hypothesis generation | `~/user-default-efs/claude-scientific-skills/scientific-skills/hypothesis-generation/SKILL.md` | Generating alternative explanations for results, proposing competing mechanisms. Use when writing "Questions for Authors." |
| Literature review | `~/user-default-efs/claude-scientific-skills/scientific-skills/literature-review/SKILL.md` | Systematic multi-database literature search methodology. Use for thorough related-work assessment when arxiv alone is insufficient. |
| Scientific brainstorming | `~/user-default-efs/claude-scientific-skills/scientific-skills/scientific-brainstorming/SKILL.md` | Creative ideation for identifying overlooked angles, research gaps, and unexplored connections. Use when generating questions or assessing significance/originality. |

### Writing quality

The "Review writing style" section at the end of this document defines the prose style for all review output. Consult it during the final polish pass.

For deeper treatment of sentence-level clarity (Gopen & Swan's 7 principles, stress position, topic position) and word choice (Lipton on hedging, Steinhardt on precision), see `~/user-default-efs/AI-Research-SKILLs/20-ml-paper-writing/references/writing-guide.md`.

### Venue-specific guidance (AI-Research-SKILLs)

| Resource | Path | Contents |
|---|---|---|
| Reviewer guidelines | `~/user-default-efs/AI-Research-SKILLs/20-ml-paper-writing/references/reviewer-guidelines.md` | ICML/NeurIPS/ICLR/ACL scoring rubrics, common reviewer concerns, what makes reviews strong, Daniel Dennett's rules for criticism |
| Conference checklists | `~/user-default-efs/AI-Research-SKILLs/20-ml-paper-writing/references/checklists.md` | NeurIPS 16-item checklist, ICML/ICLR requirements — use to verify papers address venue-required items |
| ML paper writing | `~/user-default-efs/AI-Research-SKILLs/20-ml-paper-writing/SKILL.md` | What reviewers actually read, writing quality principles, conference requirements — helps assess presentation quality |

### Domain expertise reference (AI-Research-SKILLs)

When reviewing papers in specific ML subfields, consult the relevant skill for standard methods, baselines, and evaluation protocols. Each directory has a `SKILL.md` (quick reference) and `references/` (deep documentation).

| Domain | Path | Key knowledge |
|---|---|---|
| Fine-tuning (LoRA, QLoRA, PEFT) | `~/user-default-efs/AI-Research-SKILLs/03-fine-tuning/` | Axolotl, LLaMA-Factory, Unsloth, PEFT methods |
| Post-training (RLHF, DPO, GRPO) | `~/user-default-efs/AI-Research-SKILLs/06-post-training/` | TRL, GRPO, OpenRLHF, SimPO, verl |
| Model architecture | `~/user-default-efs/AI-Research-SKILLs/01-model-architecture/` | LitGPT, Mamba, RWKV, NanoGPT, TorchTitan |
| Optimization & quantization | `~/user-default-efs/AI-Research-SKILLs/10-optimization/` | Flash Attention, GPTQ, AWQ, bitsandbytes, HQQ, GGUF |
| Distributed training | `~/user-default-efs/AI-Research-SKILLs/08-distributed-training/` | DeepSpeed, FSDP2, Megatron-Core, Accelerate |
| Inference & serving | `~/user-default-efs/AI-Research-SKILLs/12-inference-serving/` | vLLM, TensorRT-LLM, SGLang, llama.cpp |
| Evaluation & benchmarks | `~/user-default-efs/AI-Research-SKILLs/11-evaluation/` | lm-eval-harness (60+ benchmarks), BigCode, NeMo Evaluator |
| Multimodal | `~/user-default-efs/AI-Research-SKILLs/18-multimodal/` | CLIP, LLaVA, BLIP-2, Whisper, SAM, Stable Diffusion |
| Safety & alignment | `~/user-default-efs/AI-Research-SKILLs/07-safety-alignment/` | Constitutional AI, LlamaGuard, NeMo Guardrails |
| Interpretability | `~/user-default-efs/AI-Research-SKILLs/04-mechanistic-interpretability/` | TransformerLens, SAELens, pyvene, nnsight |
| Emerging techniques | `~/user-default-efs/AI-Research-SKILLs/19-emerging-techniques/` | MoE, model merging, long context, speculative decoding, distillation, pruning |
| Agents & tool use | `~/user-default-efs/AI-Research-SKILLs/14-agents/` | LangChain, LlamaIndex, CrewAI |
| RAG & retrieval | `~/user-default-efs/AI-Research-SKILLs/15-rag/` | Chroma, FAISS, Sentence Transformers, Qdrant |
| Prompt engineering | `~/user-default-efs/AI-Research-SKILLs/16-prompt-engineering/` | DSPy, Instructor, Guidance, Outlines |

### arxiv search examples

No API key required:
```bash
# Find related work for a paper on multi-agent systems
python ~/user-default-efs/claude-scientific-skills/scientific-skills/arxiv-database/scripts/arxiv_search.py \
  --keywords "multi-agent" "visual dialogue" --category cs.AI --max-results 20 --sort-by submittedDate

# Look up specific cited papers by ID
python ~/user-default-efs/claude-scientific-skills/scientific-skills/arxiv-database/scripts/arxiv_search.py \
  --ids 2406.04093 2309.10668

# Check for concurrent work
python ~/user-default-efs/claude-scientific-skills/scientific-skills/arxiv-database/scripts/arxiv_search.py \
  --keywords "<exact method name>" --category cs.LG --max-results 30 \
  --sort-by submittedDate --sort-order descending
```

### Reading full papers

Use WebFetch to read the HTML version of any arxiv paper:

```
WebFetch url=https://arxiv.org/html/<arxiv_id>v1 prompt="Extract the key method, results, and baselines used"
```

Two-step workflow:
1. **Discover** related papers with `arxiv_search.py`
2. **Read** promising ones with `WebFetch` on `https://arxiv.org/html/<id>v1`

---

## Review writing style

Good reviews are direct, specific, and analytical. Every sentence earns its place by adding information the authors can act on.

### The voice

Review prose should read like a colleague talking through a paper at a whiteboard: informed, specific, unhurried, and plain. It should not read like a press release, a letter of recommendation, or a Wikipedia summary.

**This sounds like a reviewer:**

> The proposed loss function reduces training time by 30% on CIFAR-10, but the authors evaluate only on ResNet-18. The gap between ResNet-18 and larger architectures (Table 2 vs. Table 4 in Chen et al. 2024) suggests the speedup may not transfer. An experiment on ViT-B/16 would clarify this.

**This does not:**

> The authors present a groundbreaking loss function that significantly enhances training efficiency, highlighting the importance of novel optimization strategies in the evolving landscape of deep learning. While the results are pivotal, it is worth noting that additional experiments could further bolster the claims.

The difference is not vocabulary. It is whether the writing carries information or occupies space.

### Principles, by example

**Say what happened, then stop.**
*Bad:* "The method achieves 94% accuracy on CIFAR-10, underscoring its effectiveness in image classification tasks."
*Good:* "The method achieves 94% accuracy on CIFAR-10."
The trailing clause restates what the number already said. Delete it. If a subordinate clause is needed, it should add a new fact.

**Start with the point.**
*Bad:* "While the paper makes a valuable contribution to the field, it is important to note that the evaluation has several gaps."
*Good:* "The evaluation has several gaps."
Strengths go in the strengths section. Weaknesses go in the weaknesses section. Each stands on its own. No need to cushion one with the other, or to announce that something is "important to note" before stating it.

**Plain verbs.**

| Instead of | Write |
|---|---|
| serves as | is |
| boasts / features | has |
| leverages | uses |
| showcases / highlights | shows |
| underscores / bolsters | supports |
| delves into | examines |
| fosters | encourages |

**Specific, not appreciative.**
*Bad:* "The paper makes a pivotal contribution to the field of efficient inference."
*Good:* "The method reduces inference latency by 2x on Llama-7B."
Adjectives like "pivotal," "crucial," "groundbreaking," and "comprehensive" are evaluations without evidence. Replace them with the fact that justifies the evaluation, or delete them.

**State the problem, not that a problem exists.**
*Bad:* "There are several issues with the experimental design that could be improved."
*Good:* "The experimental design has two issues. First, the only baseline is a vanilla MLP with no hyperparameter search (Section 4.1). Second, error bars are missing from Table 2."

**One term, one concept.** Do not rotate between "the method," "the approach," "the proposed framework," and "the technique." Pick one and use it throughout. Repetition is clearer than elegant variation.

**Flat over nested.**
*Bad:* "This is not just a benchmark comparison but also a contribution to understanding generalization."
*Good:* "The benchmark comparison reveals patterns about generalization."
The "not just X, but Y" form sounds balanced but carries less information than a direct statement.

### Paragraph shape

A good review paragraph has a simple shape:

1. **Claim** — what you are saying about the paper (one sentence)
2. **Evidence** — what in the paper supports or contradicts the claim (one to three sentences, with section/table/figure references)
3. **Consequence** — what follows for the paper's argument (one sentence, optional)

From a real review (ICLR 2025, Reviewer CgRb):

> I am not convinced by the argument that the proposed effective reward scheme improves exploration. I do not think this is properly motivated either intuitively, theoretically or empirically. Also, the suggestion of the improved exploration is not related to checking correctness and relevance.

Three sentences. Claim, reasoning, narrowing. No preamble, no trailing praise.

From a different reviewer on the same paper (Reviewer Ys2B):

> The paper is very clearly written. It is full of intuition, it guides the reader through conceptual, toy-experimental, theoretical and empirical results, every step seems motivated, there are very helpful "Takeaway" summaries at the end of each section, the figures are clear and aid the understanding. There is a clean, coherent narrative.

This works despite being long because every clause adds a specific observation. None of them are filler.

### Formatting

- **Bold** is for structural labels (S1, W1) and item headings, not for emphasis within prose.
- **Em dashes** are fine occasionally. More than two in a review is a tic; use commas or parentheses instead.
- **Sentence case** for any headings you add. Follow the venue template for required section names.
- **Bullets** for the structured lists the template requires (strengths, weaknesses, questions). Write connected prose everywhere else.

### Self-check

Read through the draft once and ask:

1. Does every sentence state a fact, cite evidence, or make an analytical claim? Delete any that only set tone.
2. Could a sentence ("the paper makes a valuable contribution") apply to any paper unchanged? Replace it with the specific contribution, or cut it.
3. Are there clusters of decorative verbs (showcase, underscore, leverage, bolster, foster, enhance) in any paragraph? Use plain alternatives.
4. Is there a restating "In summary" or "Overall" paragraph at the end? The recommendation section handles this. Delete the restatement.
5. Does every weakness point the authors to a section, table, figure, or equation? A weakness without a location is hard to address.
