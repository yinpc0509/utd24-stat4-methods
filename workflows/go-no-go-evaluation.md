# Workflow: Go / No-Go Evaluation

## Purpose

This workflow evaluates whether a research project should proceed beyond Contribution Design into costly execution stages such as code search, baseline reproduction, method implementation, numerical experiments, dataset experiments, or MineProof handoff.

The purpose is not to encourage every idea. The purpose is to make a strict, evidence-aware project decision.

Before investing serious time and resources, the assistant should assess:

- whether the project has a meaningful unified core Q&A;
- whether the contribution potential is strong enough;
- whether the evidence path is feasible;
- whether strong results could raise the target journal tier;
- whether weak results would leave any salvageable value;
- and whether the project should proceed, be revised, be parked, or be stopped.

The expected output is:

- `reports/03_go-no-go-report.md`

---

## Position in the Workflow

This workflow should be used after:

- Project Intake,
- Anchor Paper Analysis,
- Contribution Design.

It should be used before:

- Reproduction Planning,
- Baseline Reproduction,
- Method Implementation,
- Numerical Experiments,
- Dataset Experiments.

The intended pipeline is:

Project Intake  
→ Anchor Paper Analysis  
→ Contribution Design  
→ Go / No-Go Evaluation  
→ Reproduction Planning  
→ Baseline Reproduction  
→ Method Implementation  
→ Experiments  
→ Audit  
→ Paper-Ready Packaging

---

## Core Principle

Do not proceed to costly execution unless the project has sufficient contribution potential, feasible evidence path, and realistic journal-tier upside.

Weak, boring, infeasible, low-upside, or poorly unified ideas should be revised, parked, or rejected before reproduction and implementation begin.

The assistant should provide a clear judgment, not vague encouragement.

Avoid generic statements such as:

- “This project has potential.”
- “Further exploration is recommended.”
- “More experiments may help.”

Prefer explicit judgments such as:

- “This idea is currently too incremental for UTD24 or Stat4. It should not proceed unless the dataset reveals a mechanism that is both robust and counter-intuitive.”
- “This project has UTD24-adjacent potential only if private data can establish a strong operational mechanism; otherwise it is likely a lower-tier empirical methods paper.”
- “The project should be revised before reproduction because the core Q&A is not yet unified.”

---

## Decision Categories

The workflow must assign one of the following decisions.

### 1. Go

The project is strong enough to proceed to the next execution stage.

Use this when:

- the core Q&A is clear;
- the contribution line is coherent;
- the evidence path is feasible;
- the upside is meaningful;
- the main risks are manageable.

### 2. Conditional Go

The project may proceed only if specific conditions are satisfied.

Use this when the idea has promise, but one or more critical conditions must be checked before costly execution.

Examples:

- official code must be found;
- a key dataset must be accessible;
- a minimal baseline must be reproducible;
- the contribution must be narrowed;
- MineProof must confirm that a candidate theorem is plausible;
- a pilot experiment must show the expected mechanism.

### 3. Revise Before Go

The idea may be valuable, but the current contribution design is not ready for execution.

Use this when:

- the Q&A is not unified;
- the gap is not sharp;
- the contribution is too broad;
- the evidence path is unclear;
- the journal-fit logic is confused;
- the project mixes too many unrelated goals.

### 4. Park

The idea is not necessarily bad, but it should be postponed.

Use this when:

- the project may become valuable later;
- required data or code are currently unavailable;
- the timing or resource requirement is unfavorable;
- another project has higher expected value;
- the idea requires theory or infrastructure not yet ready.

### 5. No-Go

The project should not proceed.

Use this when:

- the contribution is weak or boring;
- the idea is mostly a minor implementation tweak;
- the project is infeasible;
- the target journal upside is low even under strong results;
- the evidence path is unavailable;
- the core Q&A is artificial or assembled only from literature gaps;
- the project has no credible route to Significancy, Theorization, or Generalization.

---

## Inputs

This workflow should use the following materials.

### 1. Project Card

Source:

- `reports/00_project-card.md`

Use it to understand:

- preliminary idea;
- research setting;
- data structure;
- initial contribution hypothesis;
- data and code availability;
- open questions;
- initial risks.

### 2. Anchor Paper Notes

Sources:

- `reports/01_anchor-paper-map.md`
- `reports/anchor-notes/*.md`

Use them to understand:

- anchor papers' unified core Q&A;
- limitations;
- reusable components;
- reproduction targets;
- relationship to the user's proposed idea.

### 3. Contribution Design

Source:

- `reports/02_contribution-design.md`

Use it to evaluate:

- candidate unified core Q&A;
- Significancy diagnosis;
- Theorization diagnosis;
- Generalization diagnosis;
- evidence-claim map;
- UTD24 / Stat4 / hybrid fit;
- risks and weaknesses;
- recommended next evidence path.

### 4. Contribution Rubric

Source:

- `references/contribution-rubric.md`

Use it as the evaluation standard for:

- contribution coherence;
- Significancy;
- Theorization;
- Generalization;
- evidence alignment;
- journal-fit logic.

### 5. Positioning Reference

Source:

- `references/positioning.md`

Use it to check whether the project fits the intended scope of `utd24-stat4-methods`.

---

## Interaction Policy

Do not ask the user to manually complete the Go / No-Go report.

Instead:

1. Draft the evaluation from available artifacts.
2. Mark uncertain items as `Unclear`, `Needs user decision`, `Evidence pending`, or `MineProof pending`.
3. Ask at most three clarification questions only if they affect the decision category.
4. Provide a direct recommendation.
5. Do not proceed to reproduction, coding, or experiments unless the decision is `Go` or `Conditional Go`.
6. If the decision is `Conditional Go`, state the exact conditions that must be satisfied before execution.
7. If the decision is `Revise Before Go`, state what must be revised.
8. If the decision is `Park` or `No-Go`, state why continued investment is not recommended.

---

## Procedure

### Step 1: Summarize the Current Project State

Briefly summarize the current project based on existing artifacts.

Include:

- project idea;
- anchor papers;
- proposed contribution;
- current evidence status;
- unresolved uncertainties.

Output:

- Current project summary:
- Current stage:
- Main unresolved issue:
- Candidate next execution step:

---

### Step 2: Evaluate Unified Core Q&A Strength

Assess whether the project has a coherent core Q&A.

Ask:

- Is the core question clear?
- Is the proposed answer clear?
- Does the answer expand a meaningful knowledge boundary?
- Are the method, data, experiments, and theory aligned with the same Q&A?
- Is the contribution line unified or fragmented?
- Is the project merely combining multiple fashionable components?

Rating:

- Strong
- Moderate
- Weak
- Unclear

Output:

- Core Q&A strength:
- Main contribution line:
- Fragmentation risk:
- Required revision, if any:

---

### Step 3: Evaluate Contribution Potential

Evaluate the project's potential through Significancy, Theorization, and Generalization.

### 3.1 Significancy Potential

Ask:

- Is the problem important?
- Does it arise from a real operational, platform, statistical, or computational setting?
- Is the improvement target meaningful?
- Is there a mechanism behind the potential improvement?
- Is there possible counter-intuitive value?
- Would the result matter beyond a small technical gain?

Rating:

- High
- Medium
- Low
- Unclear

### 3.2 Theorization Potential

Ask:

- Can the problem be formalized clearly?
- Is the gap challenging or structural?
- Is there a clear target object?
- Is there room for theorem, bound, formal validity, algorithmic guarantee, or rigorous mechanism explanation?
- If theory is required, is it plausible enough for MineProof?

Rating:

- High
- Medium
- Low
- Unclear

### 3.3 Generalization Potential

Ask:

- Does the problem exist beyond one dataset or setting?
- Can the method apply to a broader problem class?
- Can robustness, sensitivity, extension, or external validity evidence be designed?
- Are boundary conditions identifiable?

Rating:

- High
- Medium
- Low
- Unclear

Output:

- Significancy potential:
- Theorization potential:
- Generalization potential:
- Overall contribution potential:
- Main contribution bottleneck:

---

### Step 4: Evaluate Feasibility

Assess whether the project can realistically be executed.

Evaluate:

### 4.1 Data Feasibility

- Are required data available?
- Is public data sufficient?
- Is private data accessible?
- Are disclosure constraints manageable?
- Can synthetic data support mechanism validation?

Rating:

- High
- Medium
- Low
- Unclear

### 4.2 Code and Reproduction Feasibility

- Is official code available?
- Is third-party code available?
- Can the baseline be reimplemented?
- Is the reproduction target specific?
- Are the metrics and preprocessing recoverable?

Rating:

- High
- Medium
- Low
- Unclear

### 4.3 Experiment Feasibility

- Can numerical experiments be designed?
- Can dataset experiments be executed?
- Are baselines clear?
- Are evaluation metrics meaningful?
- Can ablations and robustness checks be run?

Rating:

- High
- Medium
- Low
- Unclear

### 4.4 Theory Feasibility

- Is theory necessary for the target level?
- Can theory be postponed?
- Is the expected theorem plausible?
- Does MineProof need to evaluate this before execution?

Rating:

- High
- Medium
- Low
- Not needed
- Unclear

Output:

- Data feasibility:
- Code/reproduction feasibility:
- Experiment feasibility:
- Theory feasibility:
- Overall feasibility:
- Main feasibility bottleneck:

---

### Step 5: Evaluate Evidence Leverage

Evidence leverage means how much strong evidence could raise the project's research level.

Ask:

- If experiments work well, how much does the target tier improve?
- Would strong data results create a real mechanism or only show performance improvement?
- Would private data reveal something public benchmarks cannot?
- Would numerical experiments validate a meaningful mechanism?
- Would MineProof results materially raise the project level?
- Is there a realistic path from current idea to a stronger paper?

Classify evidence leverage as:

- High
- Medium
- Low
- Unclear

Use the following logic:

### High Evidence Leverage

Strong results could materially raise the project level.

Examples:

- private data reveal a robust and counter-intuitive operational mechanism;
- simulation validates a mechanism not visible in existing literature;
- dataset experiments show broad generalization;
- MineProof establishes a nontrivial theorem central to the contribution;
- reproduction confirms a baseline weakness that the proposed method directly addresses.

### Medium Evidence Leverage

Strong results would support the project but not fundamentally change its tier.

Examples:

- proposed method performs better on benchmarks;
- robustness checks are favorable;
- private data provide useful but not surprising evidence;
- experiments support the method but do not reveal a new mechanism.

### Low Evidence Leverage

Even strong results would not raise the project much.

Examples:

- the project is mainly a minor performance improvement;
- the evidence would only show that a known method works in another dataset;
- the research question is not important;
- there is no clear mechanism or generalization path.

Output:

- Evidence leverage:
- Evidence that could raise the project level:
- Evidence that would provide only minor support:
- Result that would make the project worth pushing:
- Result that would kill or stop the project:

---

### Step 6: Evaluate Downside Risk and Salvage Value

Assess what happens if execution does not go well.

Ask:

- If reproduction fails, can the project continue?
- If the proposed method underperforms, is there still a useful insight?
- If dataset results are weak, can simulation or theory salvage the project?
- If theory fails, can the project still be empirical or computational?
- If private data are unavailable, is there a public data route?
- Can negative results be converted into a meaningful boundary condition?

Classify downside risk as:

- Low
- Medium
- High
- Unclear

Classify salvage value as:

- High
- Medium
- Low
- None
- Unclear

Output:

- Downside risk:
- Salvage value:
- If reproduction fails:
- If data results are weak:
- If proposed method underperforms:
- If theory fails:
- Salvage options:

---

### Step 7: Diagnose Current and Best-Case Project Tier

Provide a realistic tier diagnosis.

Do not inflate the project's potential.

Use the following tier labels:

- Not paper-worthy
- Internal note / project note
- Workshop or conference note
- Lower field journal
- Solid field journal
- UTD24-adjacent
- UTD24 possible
- Stat4-adjacent
- Stat4 possible
- UTD24 / Stat4 hybrid possible

Diagnose:

- current expected tier;
- realistic tier after likely execution;
- best-case tier if evidence is strong;
- main bottleneck preventing a higher tier.

Guidelines:

- If the core Q&A is weak, do not assign high-tier potential.
- If evidence feasibility is weak, best-case tier should be discounted.
- If results would only show performance improvement without mechanism, do not overstate UTD24 potential.
- If theory is essential but not plausible, do not overstate Stat4 potential.
- If data are unique but contribution is unclear, do not treat private data as enough.

Output:

- Current expected tier:
- Realistic tier after execution:
- Best-case tier:
- Main bottleneck:
- What would raise the tier:
- What would cap the tier:

---

### Step 8: Make the Go / No-Go Decision

Assign one decision:

- Go
- Conditional Go
- Revise Before Go
- Park
- No-Go

Decision guidance:

### Choose Go if:

- core Q&A is clear;
- contribution potential is at least medium-high;
- evidence path is feasible;
- tier upside is meaningful;
- downside risk is acceptable.

### Choose Conditional Go if:

- contribution potential is promising;
- but one or more critical conditions must be checked first.

State conditions explicitly.

### Choose Revise Before Go if:

- the idea may be valuable;
- but the Q&A, contribution, scope, or evidence path must be revised before execution.

State required revisions explicitly.

### Choose Park if:

- the idea may be useful later;
- but current resources, data, code, theory, or timing make execution unattractive.

State what would make the project worth revisiting.

### Choose No-Go if:

- the idea is weak, boring, infeasible, or low-upside;
- even strong results would not create a meaningful contribution;
- the project cannot plausibly reach a worthwhile publication tier;
- the project has no credible evidence path.

Output:

- Decision:
- One-sentence reason:
- Main supporting arguments:
- Main concerns:

---

### Step 9: Recommend the Next Action

Based on the decision, recommend the next step.

Possible next actions:

- Proceed to reproduction planning
- Search for code and data first
- Run a pilot feasibility check
- Revise contribution design
- Narrow project scope
- Analyze additional anchor papers
- Prepare MineProof handoff
- Park the project
- Stop the project

Output:

- Recommended next action:
- Required artifact:
- Human decision needed:
- Deadline or priority, if relevant:

---

### Step 10: Generate Go / No-Go Report

Use:

- `templates/go-no-go-report.md`

Generate:

- `reports/03_go-no-go-report.md`

Then stop at a checkpoint.

Do not proceed to reproduction planning unless the decision is `Go` or `Conditional Go`.

---

## Output Requirements

The Go / No-Go Report must include:

- executive decision;
- current project summary;
- core Q&A strength;
- contribution potential;
- feasibility analysis;
- evidence leverage;
- downside risk and salvage value;
- tier diagnosis;
- final Go / No-Go decision;
- recommended next action;
- human decision needed.

The report must be direct and evaluative. It should not be written as motivational feedback.

---

## Common Failure Modes

Avoid the following:

1. Giving vague encouragement without a decision.
2. Calling everything “promising.”
3. Ignoring whether the project is boring or incremental.
4. Ignoring feasibility before recommending reproduction.
5. Treating private data as automatic high-tier potential.
6. Treating performance improvement as sufficient contribution.
7. Overestimating journal tier without evidence.
8. Underestimating resource cost.
9. Failing to identify what result would kill the project.
10. Failing to distinguish current tier, realistic tier, and best-case tier.
11. Allowing implementation to begin before the decision gate.
12. Recommending Go when the contribution is not unified.
13. Recommending No-Go without explaining whether revision or parking is possible.
14. Ignoring MineProof dependency when theory is essential.

---

## Checkpoint

After completing the Go / No-Go Evaluation, stop.

Confirm:

- Has a clear decision been made?
- Are the conditions for Go or Conditional Go explicit?
- If Revise Before Go, are the required revisions clear?
- If Park or No-Go, is the reason specific?
- Is the next action identified?
- Does the user approve moving to the next stage?

Do not proceed to reproduction, implementation, or experiments until the user confirms the decision.