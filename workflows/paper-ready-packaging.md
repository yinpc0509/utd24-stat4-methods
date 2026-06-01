# Workflow: Paper-Ready Packaging

## Purpose

This workflow guides the assistant through the Paper-Ready Packaging stage under `utd24-stat4-methods`.

It should be used after Claim-Evidence Audit.

The goal is not to write the full paper immediately. The goal is to package the project into a writing-ready research artifact that clearly states:

- what the final paper-level Q&A is;
- what claims are supported after audit;
- what claims must be downgraded, qualified, or removed;
- how the contribution should be narrated;
- how the method, theory, experiments, and evidence fit together;
- what should appear in the main paper versus appendix;
- what remains before manuscript writing.

The expected output is:

- `reports/10_paper-ready-package.md`

---

## Position in the Workflow

This workflow should be used after:

- Project Intake,
- Anchor Paper Analysis,
- Contribution Design,
- Go / No-Go Evaluation,
- Reproduction Planning / Report, if needed,
- Method Specification,
- Experiment Design,
- Experiment Execution,
- Result Interpretation,
- Claim-Evidence Audit.

It should be used before:

- full paper writing,
- abstract writing,
- introduction writing,
- final manuscript drafting,
- journal submission preparation.

The intended pipeline is:

Project Intake  
→ Anchor Paper Analysis  
→ Contribution Design  
→ Go / No-Go Evaluation  
→ Reproduction Planning / Report  
→ Method Specification  
→ Experiment Design  
→ Experiment Execution  
→ Result Interpretation  
→ Claim-Evidence Audit  
→ Paper-Ready Packaging  
→ Manuscript Writing

---

## Core Principle

Paper-Ready Packaging converts audited evidence into a coherent paper narrative.

It should not re-expand the project into unsupported claims. It should only use claims that have passed Claim-Evidence Audit or have been explicitly downgraded.

Do not write:

- “This paper makes several contributions.”
- “The method is generally effective.”
- “The results prove strong managerial value.”
- “The method has theoretical guarantees.”

Instead write:

- “The final paper should center on one unified Q&A.”
- “The method claim is supported in controlled sparse-feedback regimes and partially supported on one private dataset.”
- “The generalization claim must be qualified because external validity evidence is limited.”
- “The theory claim should remain MineProof pending and should not be stated as established.”

---

## When to Use

Use this workflow when:

- Claim-Evidence Audit has been completed;
- the project has a stable core claim or downgraded core claim;
- the user wants to prepare paper-ready material;
- the project needs a final contribution narrative;
- the project needs an outline, evidence map, figure/table plan, and target-journal positioning;
- the project needs to decide what goes into main text and what goes into appendix.

Do not use this workflow when:

- core claims are unsupported or contradicted;
- Claim-Evidence Audit has not been completed;
- major experiments are still uninterpreted;
- theory claims are required but MineProof status is unknown;
- the project should return to Go / No-Go Evaluation;
- the user only wants code implementation or experiment design.

If audit shows that the project is not ready, return to the appropriate previous stage.

---

## Inputs

This workflow should use the following materials.

### 1. Contribution Design

Source:

- `reports/02_contribution-design.md`

Use it to understand:

- original core Q&A;
- intended contribution;
- Significancy, Theorization, and Generalization design;
- initial claim-evidence map.

### 2. Go / No-Go Report

Source:

- `reports/03_go-no-go-report.md`

Use it to understand:

- expected tier;
- best-case tier;
- evidence leverage;
- main bottlenecks;
- go/no-go conditions.

### 3. Reproduction Report

Source:

- `reports/05_reproduction-report.md`

Use it to understand:

- baseline status;
- reproduction evidence;
- reproduction limitations;
- baseline credibility.

### 4. Method Specification

Source:

- `reports/06_method-spec.md`

Use it to understand:

- final method;
- novelty-bearing components;
- mechanism of improvement;
- beyond-anchor design choices;
- fairness constraints;
- theory needs.

### 5. Experiment Plan

Source:

- `reports/07_experiment-plan.md`

Use it to understand:

- experiment structure;
- baselines;
- metrics;
- success and failure criteria;
- essential versus optional experiments.

### 6. Result Interpretation Report

Source:

- `reports/08_result-interpretation-report.md`

Use it to understand:

- interpreted results;
- mechanism match;
- failure cases;
- boundary conditions;
- contribution implications.

### 7. Claim-Evidence Audit

Source:

- `reports/09_claim-evidence-audit.md`

Use it as the authoritative source for:

- final claim status;
- supported claims;
- partially supported claims;
- overclaimed claims;
- downgraded claims;
- claims to remove;
- evidence still required;
- project-level readiness.

### 8. MineProof Outputs, If Any

Use them to determine:

- which theory claims are established;
- which theory claims remain pending;
- which theory claims should be removed or moved to future work.

---

## Interaction Policy

Do not ask the user to manually complete the full paper-ready package.

Instead:

1. Read the Claim-Evidence Audit as the controlling source.
2. Extract only supported or appropriately downgraded claims.
3. Draft a paper-ready package with clear paper-level narrative.
4. Mark remaining gaps as `TODO`, `MineProof pending`, `Evidence pending`, or `Writing decision needed`.
5. Ask at most three high-impact clarification questions if they affect paper positioning or the final narrative.
6. Do not reintroduce claims that audit marked as unsupported, contradicted, overclaimed, or removed.
7. Do not write the full paper unless the user explicitly asks for manuscript drafting.
8. Distinguish writing-ready material from final manuscript prose.

---

## Packaging Principles

### 1. One Unified Paper-Level Q&A

The package should center the paper around a unified core Q&A.

Do not present the paper as a list of disconnected contributions.

### 2. Audited Claims Only

Only claims that are supported, partially supported with qualification, or intentionally downgraded should appear.

Claims marked as unsupported, contradicted, or remove should not appear in the paper-ready contribution statement.

### 3. Contribution as a Coherent Narrative

The paper should be narrated as:

Reality → Scientificization → Method / Theory / Experiment → Evidence → Real-world or scientific value

### 4. Evidence Determines Language Strength

Use evidence strength to decide language strength.

Examples:

- Supported claim: “We show...”
- Partially supported claim: “We provide evidence that...”
- Evidence pending: “We conjecture...” only if appropriate and clearly marked
- MineProof pending: do not state as theorem unless proof is complete

### 5. Main Text vs Appendix

Main text should contain the core Q&A, key method, key evidence, and main insight.

Appendix should contain secondary robustness, implementation details, extended experiments, auxiliary proofs, and additional diagnostics.

### 6. Journal-Fit Consistency

The package should match the intended journal logic.

For UTD24-oriented papers:

- emphasize real-world setting, operational mechanism, managerial insight, and evidence.

For Stat4-oriented papers:

- emphasize statistical object, formal validity, general method, theory, and simulation.

For hybrid papers:

- make clear which side is the primary contribution and which side supports it.

---

## Procedure

### Step 1: Check Packaging Readiness

Start from the Claim-Evidence Audit.

Ask:

- Is the project ready for paper-ready packaging?
- Are core claims supported or appropriately downgraded?
- Are unsupported claims removed?
- Are MineProof-pending claims clearly marked?
- Are additional experiments still required?
- Is there a stable paper-level Q&A?

Output:

- Packaging readiness:
- Blocking issues:
- Claims allowed in package:
- Claims excluded from package:
- Human decision needed:

If readiness is `Not ready`, stop and recommend the required previous-stage action.

---

### Step 2: Define the Final Paper-Level Q&A

Create the final paper-level Q&A after audit.

Answer:

- What is the final core question?
- What is the final answer?
- What boundary of knowledge is expanded?
- What is the unified contribution lens?
- How does this differ from the original contribution design?

Output:

- Final core question:
- Final core answer:
- Boundary of knowledge expanded:
- Unified contribution lens:
- Difference from initial design:

---

### Step 3: Define Final Contribution Statement

Write a careful contribution statement based only on audited claims.

The contribution statement should include:

- Significancy;
- Theorization;
- Generalization;
- method or analytical move;
- evidence basis;
- qualifications.

It should not be a mechanical list.

Output:

- Final contribution statement:
- Supported scope:
- Qualified scope:
- Claims excluded:
- Claims requiring future work:

---

### Step 4: Define Target Journal Positioning

Use the final evidence and claim status to position the paper.

Classify:

- UTD24-oriented;
- Stat4-oriented;
- Hybrid;
- Field-journal oriented;
- Not yet ready for target tier.

Ask:

- What is the primary audience?
- What is the methodological audience?
- What is the applied or managerial audience?
- What target tier is realistic?
- What limits the target tier?
- What would be needed to raise the tier?

Output:

- Primary positioning:
- Secondary positioning:
- Target tier:
- Main audience:
- Main tier bottleneck:
- Positioning risk:
- Strengthening path:

---

### Step 5: Build the Paper Narrative

Design the paper-level story.

Use the structure:

- Real problem;
- Research gap;
- Scientificized problem;
- Proposed method or analytical move;
- Evidence;
- Insight;
- Boundary conditions;
- Value.

Output:

- Narrative arc:
- Opening motivation:
- Core research gap:
- Methodological move:
- Evidence arc:
- Main insight:
- Boundary conditions:
- Final value proposition:

---

### Step 6: Summarize Method for Paper

Summarize the method at paper level.

Include:

- method name;
- method type;
- target object;
- input and output;
- novelty-bearing components;
- mechanism of improvement;
- relationship to baselines;
- theory status.

Output:

- Method summary:
- Key notation or objects:
- Novelty-bearing component:
- Mechanism:
- Baseline comparison:
- Theory status:
- What not to claim:

---

### Step 7: Summarize Evidence for Paper

Create a paper-level evidence summary.

For each key evidence item, record:

- source;
- claim supported;
- result;
- strength;
- limitation;
- main text or appendix placement.

Output:

| Evidence | Claim Supported | Strength | Limitation | Placement |
|---|---|---|---|---|
|  |  | Strong / Moderate / Weak |  | Main text / Appendix / Exclude |

---

### Step 8: Select Main Tables and Figures

Decide which results should appear in the main paper.

Ask:

- Which table or figure supports the core claim?
- Which figure explains mechanism?
- Which table establishes baseline comparison?
- Which robustness results belong in appendix?
- Which results should be excluded?

Output:

| Table / Figure | Purpose | Claim Supported | Placement | Status |
|---|---|---|---|---|
|  |  |  | Main text / Appendix / Exclude | Ready / Needs revision / Missing |

---

### Step 9: Package Theory and MineProof Status

Record theory status carefully.

Classify each formal claim:

- established;
- MineProof pending;
- conjecture;
- empirical only;
- removed.

Output:

| Formal Claim | Status | Evidence / Proof Source | Placement |
|---|---|---|---|
|  | Established / MineProof pending / Conjecture / Empirical only / Removed |  | Main text / Appendix / Future work / Exclude |

Do not state MineProof-pending claims as proven.

---

### Step 10: Define Final Claim List

Create the final claim list for the paper.

Classify claims as:

- main claim;
- method claim;
- mechanism claim;
- evidence claim;
- theory claim;
- generalization claim;
- managerial or operational insight;
- limitation.

Output:

| Final Claim | Type | Evidence Basis | Language Strength | Placement |
|---|---|---|---|---|
|  | Main / Method / Mechanism / Evidence / Theory / Generalization / Managerial / Limitation |  | Strong / Qualified / Tentative | Main text / Appendix / Future work |

---

### Step 11: Define Limitations and Boundary Conditions

State limitations honestly.

Use evidence from:

- Result Interpretation;
- Claim-Evidence Audit;
- failed experiments;
- robustness checks;
- boundary conditions;
- theory gaps;
- data limitations.

Output:

- Main limitation:
- Boundary conditions:
- Data limitation:
- Method limitation:
- Theory limitation:
- External validity limitation:
- How to frame limitations constructively:

---

### Step 12: Build Paper Outline

Create a writing-ready outline.

Recommended sections:

- Introduction;
- Literature Review or Related Work;
- Problem Setting;
- Method / Model;
- Theory, if applicable;
- Numerical Experiments;
- Dataset Experiments;
- Managerial / Statistical Insights;
- Robustness and Extensions;
- Discussion and Limitations;
- Conclusion;
- Appendix.

For each section, specify:

- purpose;
- key content;
- evidence used;
- open TODO.

Output:

| Section | Purpose | Key Content | Evidence / Artifact | TODO |
|---|---|---|---|---|
|  |  |  |  |  |

---

### Step 13: Draft Writing-Ready Abstract Skeleton

Draft an abstract skeleton, not a polished abstract unless the user asks.

The skeleton should include:

- problem;
- gap;
- method;
- evidence;
- main finding;
- contribution;
- qualification.

Avoid unsupported claims.

Output:

- Background sentence:
- Gap sentence:
- Method sentence:
- Evidence sentence:
- Main finding sentence:
- Contribution sentence:
- Qualification sentence:

---

### Step 14: Define Introduction Blueprint

Create a blueprint for the introduction.

Use the flow:

- real-world problem;
- why it matters;
- why existing literature is insufficient;
- what is challenging or counter-intuitive;
- what the paper does;
- what the paper finds;
- why it matters.

Output:

- Paragraph 1: Motivation
- Paragraph 2: Research gap
- Paragraph 3: Challenge
- Paragraph 4: Method
- Paragraph 5: Evidence
- Paragraph 6: Contribution and insight

---

### Step 15: Define Remaining TODOs

Identify what remains before manuscript drafting.

Categories:

- writing TODO;
- experiment TODO;
- theory TODO;
- figure/table TODO;
- citation TODO;
- data/code documentation TODO;
- limitation TODO;
- target journal TODO.

Output:

| TODO | Type | Priority | Blocking? |
|---|---|---|---|
|  | Writing / Experiment / Theory / Figure / Citation / Data / Code / Limitation / Journal | High / Medium / Low | Yes / No |

---

### Step 16: Generate Paper-Ready Package

Use:

- `templates/paper-ready-package.md`

Generate:

- `reports/10_paper-ready-package.md`

The package should be a bridge from research workflow to manuscript writing.

---

### Step 17: Stop at Checkpoint

After packaging, stop.

Do not write the manuscript unless the user explicitly asks.

Ask whether the researcher wants to:

- revise the paper-ready package;
- draft the abstract;
- draft the introduction;
- draft the method section;
- prepare figures and tables;
- prepare journal-specific framing;
- return to audit;
- add missing evidence.

---

## Output Requirements

The Paper-Ready Package must include:

- final paper-level Q&A;
- final contribution statement;
- target journal positioning;
- paper narrative;
- method summary;
- evidence summary;
- main table and figure plan;
- theory and MineProof status;
- final claim list;
- limitations and boundary conditions;
- paper outline;
- abstract skeleton;
- introduction blueprint;
- remaining TODOs;
- checkpoint decision.

The output must distinguish:

- supported claims;
- qualified claims;
- excluded claims;
- paper-ready claims;
- appendix materials;
- future work;
- MineProof-pending items.

---

## Common Failure Modes

Avoid the following:

1. Reintroducing claims rejected by Claim-Evidence Audit.
2. Writing a contribution list instead of a unified narrative.
3. Overstating generalization.
4. Stating MineProof-pending theory as proven.
5. Treating private data as automatic UTD24 readiness.
6. Treating performance improvement as managerial insight.
7. Ignoring limitations and boundary conditions.
8. Putting too many secondary experiments in the main text.
9. Losing the distinction between main text and appendix.
10. Starting full manuscript writing before packaging is approved.
11. Hiding weak or failed evidence.
12. Writing a target-journal positioning inconsistent with evidence.
13. Making the abstract stronger than the audited claims.
14. Presenting auxiliary components as core contributions.
15. Ignoring remaining TODOs.

---

## Checkpoint

Before moving forward, confirm:

- Is the final paper-level Q&A clear?
- Is the final contribution statement based only on audited claims?
- Is target journal positioning realistic?
- Is the narrative coherent?
- Is the method summary accurate?
- Is evidence mapped to claims?
- Are main tables and figures selected?
- Are MineProof-pending claims marked?
- Are limitations and boundary conditions stated?
- Is the paper outline writing-ready?
- Are remaining TODOs identified?
- Has the researcher approved moving to manuscript writing?