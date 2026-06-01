# Workflow: Contribution Design

## Purpose

This workflow guides the assistant through the Contribution Design stage under `utd24-stat4-methods`.

It should be used after Project Intake and Anchor Paper Analysis. Its purpose is to turn the user's preliminary idea into a clear, coherent, and evidence-oriented contribution design.

The goal is not to write a polished contribution section for a paper. The goal is to answer:

- What boundary of knowledge does this project aim to expand?
- What is the project's unified core Q&A?
- How does the project differ from its anchor papers?
- How does the project establish Significancy, Theorization, and Generalization?
- What evidence is required before the contribution can be claimed?

The expected output is:

`reports/02_contribution-design.md`

---

## When to Use

Use this workflow when the following materials are available or partially available:

- `reports/00_project-card.md`
- `reports/01_anchor-paper-map.md`
- `reports/anchor-notes/*.md`
- `references/contribution-rubric.md`

Use this workflow when:

- the user has anchor papers and a preliminary idea;
- anchor papers have been analyzed;
- the user wants to judge whether an idea is worth pursuing;
- the project needs a clear core contribution;
- the project needs to distinguish main contribution from auxiliary components;
- the next step may involve reproduction, numerical experiments, dataset experiments, or MineProof;
- the project risks becoming a loose collection of methods, datasets, and experiments.

Do not use this workflow when:

- anchor papers are not yet identified;
- the user only wants a generic paper summary;
- the task is writing polish;
- the task is pure implementation;
- the task is formal proof development.

Formal proof development should be delegated to MineProof.

---

## Interaction Policy

Do not ask the user to manually complete the full contribution-design template.

Instead:

1. Read the available Project Card and Anchor Paper Notes.
2. Draft a Contribution Design artifact from available information.
3. Mark uncertain content as `Unclear`, `Needs user decision`, `Evidence pending`, or `MineProof pending`.
4. Do not invent contribution claims for completeness.
5. Ask at most three high-impact clarification questions if they are needed to choose the next stage.
6. Do not proceed to implementation or experiments before the contribution direction is confirmed.
7. Do not write the contribution as a mechanical list of items. First identify the unified core Q&A.

---

## Inputs

This workflow should use the following inputs.

### 1. Project Card

Source:

- `reports/00_project-card.md`

Focus on:

- preliminary user idea;
- research object;
- data structure;
- project classification;
- data and code availability;
- provisional contribution hypothesis;
- risks and open questions;
- recommended next step.

### 2. Anchor Paper Notes

Source:

- `reports/01_anchor-paper-map.md`
- `reports/anchor-notes/*.md`

Focus on each paper's:

- unified core Q&A;
- problem-analysis-solution decomposition;
- Significancy;
- Theorization;
- Generalization;
- limitations;
- reusable components;
- reproduction targets;
- relationship to the user's idea.

### 3. Contribution Rubric

Source:

- `references/contribution-rubric.md`

Use it to evaluate:

- unified core Q&A;
- Significancy;
- Theorization;
- Generalization;
- evidence alignment;
- UTD24 / Stat4 / hybrid fit;
- common failure modes.

---

## Procedure

### Step 1: Restate the Project Idea

Restate the current project idea concisely and accurately.

Output:

- Starting point:
- User's proposed move:
- Target problem:
- Expected evidence path:
- Current uncertainty:

Requirements:

- Stay faithful to the user's original idea.
- Do not expand the scope without justification.
- Do not claim that the contribution is already established.
- Clearly mark what is only a hypothesis.

---

### Step 2: Extract Candidate Core Q&A

Use the Project Card and Anchor Paper Notes to identify the candidate core Q&A.

Answer:

- What is the real question the project wants to ask?
- How does this question differ from the questions in the anchor papers?
- What new answer does the project aim to provide?
- What boundary of knowledge would this answer expand?
- Is this Q&A sufficiently unified?

Recommended output:

- Candidate Core Question:
- Candidate Core Answer:
- Boundary of Knowledge to Expand:
- Unified Contribution Lens:

If there are multiple candidate Q&A directions, list and compare them:

- Candidate Q&A 1:
- Candidate Q&A 2:
- Candidate Q&A 3:
- Recommended main Q&A:
- Reason:

Important:

Do not treat the user's proposed technical move as the Q&A itself. A technical move may be part of the answer, but the paper-level contribution should be organized around a research question.

---

### Step 3: Compare Against Anchor Papers

Compare the candidate Q&A with the anchor papers.

Use the following comparison dimensions:

| Dimension | Anchor Paper | Our Project |
|---|---|---|
| Core question |  |  |
| Core answer |  |  |
| Problem setting |  |  |
| Data structure |  |  |
| Methodological move |  |  |
| Evidence path |  |  |
| Limitation addressed |  |  |
| Knowledge boundary |  |  |

Assess:

- Are we extending an existing question or asking a different question?
- Are we addressing a real limitation or merely changing the setting?
- What do we borrow from the anchor paper?
- What do we modify?
- What do we challenge?
- Does our novelty depend on an unvalidated assumption?

---

### Step 4: Diagnose Significancy

Use the Significancy dimension in `references/contribution-rubric.md`.

Answer the following.

#### Real or Methodological Origin

- What real, statistical, computational, or operational setting does the problem come from?
- Is the problem broadly present?
- Can the problem be illustrated through a concrete scenario?
- Is the problem real rather than assembled only to connect literatures?

#### Improvement Target

What does the project improve?

Possible targets include:

- profit;
- cost;
- efficiency;
- platform performance;
- statistical validity;
- computational efficiency;
- data value;
- decision quality;
- other outcomes.

#### Mechanism

- Why might this improvement occur?
- Is the mechanism algorithmic, statistical, operational, platform-based, behavioral, or data-structural?
- Can this mechanism be validated by simulation, dataset experiments, or theory?

#### Counter-Intuitive Value

- Is there a potential counter-intuitive insight?
- What would intuition suggest?
- Why might intuition be wrong?
- What value would the counter-intuitive result provide?

Output:

- Significancy Diagnosis:
  - Setting:
  - Pain point:
  - Improvement target:
  - Mechanism:
  - Counter-intuitive potential:
  - Evidence needed:
  - Score: 1 / 2 / 3 / 4 / 5 / Unclear
  - Main weakness:

---

### Step 5: Diagnose Theorization

Use the Theorization dimension in `references/contribution-rubric.md`.

Answer the following.

#### Scientific Expression

- How is the real problem turned into a research problem?
- What are the primitives?
- What is the target object?
- Is the target estimation, inference, testing, recovery, optimization, decision-making, measurement, or experimental design?
- Is there a clear model, method, or computational framework?

#### Research Gap

- Is the gap merely "not done before"?
- Or is it challenging, counter-intuitive, structural, or formally meaningful?
- Can the gap be formalized?

#### Possible Formal Result

This skill does not prove results, but it should identify theory needs.

Ask:

- Is a closed-form solution possible?
- Is a theorem needed?
- Is a rate, bound, regret guarantee, validity result, recovery guarantee, or algorithmic guarantee needed?
- Should this be delegated to MineProof?

#### Insight

- If the result holds, what nontrivial insight would it produce?
- Can the insight map back to the real mechanism?

Output:

- Theorization Diagnosis:
  - Formalized problem:
  - Key primitives:
  - Target object:
  - Research gap:
  - Possible formal results:
  - MineProof need:
  - Managerial/statistical insight:
  - Score: 1 / 2 / 3 / 4 / 5 / Unclear
  - Main weakness:

---

### Step 6: Diagnose Generalization

Use the Generalization dimension in `references/contribution-rubric.md`.

Answer the following.

#### General Problem Class

- Does the project apply only to one dataset, platform, or firm?
- Can it be abstracted into a class of problems?
- In what other settings would the same problem arise?

#### Robustness and Extensions

- What robustness analyses are needed?
- What sensitivity analyses are needed?
- What extensions are needed?
- Should the conclusion hold under different assumptions?

#### External Validity

- Is a public dataset needed?
- Is a private dataset needed?
- Are multiple firms, platforms, categories, or time periods needed?
- Is a field experiment needed?

#### Failure Boundary

- In what settings might the method fail?
- Can the failure be explained?
- Can the failure become a new theoretical or practical patch?

Output:

- Generalization Diagnosis:
  - General problem class:
  - Transferable settings:
  - Robustness needed:
  - Extensions needed:
  - External validity evidence:
  - Failure cases:
  - Score: 1 / 2 / 3 / 4 / 5 / Unclear
  - Main weakness:

---

### Step 7: Identify Main Contribution and Auxiliary Components

Separate the project into the main contribution and auxiliary components.

#### Main Contribution

Answer:

- What part of this project truly expands the boundary of knowledge?
- Which Q&A is the main line?
- How do the method, experiments, data, and theory support this line?

#### Auxiliary Components

Auxiliary components may include:

- data cleaning;
- extra baselines;
- robustness checks;
- visualization;
- engineering implementation;
- small application examples;
- supplementary experiments.

Do not package auxiliary components as parallel core contributions.

Output:

- Main Contribution:
- Auxiliary Components:
- Components to remove or postpone:
- Reason:

---

### Step 8: Build Evidence-Claim Map

Each contribution claim must correspond to evidence.

Use the following table:

| Claim | Required Evidence | Current Status | Risk |
|---|---|---|---|
|  |  |  |  |

Evidence types include:

- anchor paper comparison;
- baseline reproduction;
- numerical simulation;
- synthetic experiment;
- dataset experiment;
- ablation;
- robustness analysis;
- sensitivity analysis;
- MineProof theorem;
- field experiment;
- placebo or falsification test.

Use the following status labels:

- Supported
- Partially supported
- Evidence pending
- MineProof pending
- Unsupported
- Contradicted

This step is critical because reproduction and experiments should be organized around this map.

---

### Step 9: Diagnose Journal-Fit Logic

Diagnose whether the project is closer to:

- UTD24-oriented
- Stat4-oriented
- Hybrid
- Unclear

#### UTD24-Oriented

A project is closer to UTD24 if:

- the real-world problem is strong;
- the data or setting has value;
- the insight maps back to operations, platforms, management, marketing, or information systems;
- the method serves the real problem;
- experiments can explain the mechanism.

#### Stat4-Oriented

A project is closer to Stat4 if:

- the statistical object is clear;
- the method is general;
- inference, testing, estimation, recovery, prediction, or uncertainty is central;
- theory or formal validity is central.

#### Hybrid

A project is hybrid if:

- it originates from operational or platform data;
- the contribution is statistical or computational;
- experiments and theory serve the same contribution line.

Output:

- Journal-Fit Diagnosis:
  - Primary orientation:
  - Secondary orientation:
  - Why:
  - Risk:
  - What must be strengthened:

---

### Step 10: Identify Risks and Weaknesses

List the main risks in the contribution design.

Risk types include:

- the Q&A is not unified;
- the gap is not challenging;
- weak Significancy;
- weak Theorization;
- weak Generalization;
- data are unavailable;
- code is unavailable;
- baselines are unfair;
- simulation is hard to design;
- private data do not support external validity;
- theory is needed but MineProof has not validated it;
- neither UTD24 nor Stat4 fit is strong.

Use the following table:

| Risk | Severity | Why It Matters | Mitigation |
|---|---|---|---|
|  | High / Medium / Low |  |  |

---

### Step 11: Decide Next Evidence Path

Based on the contribution design, recommend the next evidence path.

Possible next stages include:

- Anchor paper refinement
- Code/data search
- Reproduction planning
- Numerical experiment design
- Dataset experiment design
- MineProof handoff
- Idea revision
- Scope narrowing

Do not proceed to coding by default.

Output:

- Recommended Next Stage:
- Reason:
- Required Artifact:
- Human Decision Needed:

---

### Step 12: Generate Contribution Design Artifact

Use:

- `templates/contribution-design.md`

Generate:

- `reports/02_contribution-design.md`

Then stop at a checkpoint.

---

## Output Requirements

The Contribution Design artifact must:

- state the unified core Q&A;
- distinguish the main contribution from auxiliary components;
- diagnose Significancy, Theorization, and Generalization;
- mark all unvalidated claims;
- create an evidence-claim map;
- mark theory needs as `MineProof pending`;
- recommend a next stage;
- avoid claiming unsupported contribution.

---

## Common Failure Modes

Avoid the following:

1. Writing an introduction-style contribution list.
2. Treating a technical move as the core Q&A.
3. Treating "existing literature has not done this" as a sufficient gap.
4. Treating private data as automatic contribution.
5. Treating simulation as universal evidence.
6. Claiming improvement before baseline reproduction.
7. Trying to satisfy both UTD24 and Stat4 without a unified contribution line.
8. Packaging intuitive conclusions as managerial insight.
9. Leaving theory needs unsupported by MineProof.
10. Designing a contribution too broad to be tested.
11. Designing a contribution too narrow to be more than an implementation tweak.
12. Failing to align evidence with claims.

---

## Checkpoint

After completing contribution design, stop.

Check:

- Is the core Q&A clear?
- Is the main contribution unified?
- Have Significancy, Theorization, and Generalization been diagnosed?
- Is the next required evidence clear?
- Are there theory questions that must be handed to MineProof?
- Does the user approve the contribution direction?

Do not proceed to implementation, reproduction, or experiment design until the user approves the next stage.