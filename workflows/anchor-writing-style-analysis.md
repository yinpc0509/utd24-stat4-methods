# Workflow: Anchor Writing Style Analysis

## Purpose

This workflow guides the assistant through analyzing the writing structure of anchor papers under `utd24-stat4-methods`.

The goal is not to summarize the paper's technical content. The goal is to decompose how the anchor paper is written: how each section, subsection, paragraph, and transition functions rhetorically, and how the paper turns a research idea into a publishable manuscript.

This workflow should identify:

- how the paper opens and motivates the problem;
- how it narrows from broad context to research gap;
- how it states the core Q&A;
- how it positions against prior literature;
- how it moves from reality to formal model;
- how it introduces methods, algorithms, theory, and experiments;
- how each paragraph contributes to the paper's narrative;
- how sections connect to one another;
- what writing patterns are reusable for the current project;
- what should not be copied because it is paper-specific.

The expected output is:

- `reports/11_anchor-writing-style-note.md`

If multiple anchor papers are analyzed, output may be organized as:

- `reports/anchor-writing-style-notes/[paper-short-name].md`

---

## Position in the Workflow

This workflow should be used after:

- Anchor Paper Analysis,
- Contribution Design,
- Paper-Ready Packaging.

It should be used before:

- LaTeX Manuscript Planning,
- Section-by-Section Drafting,
- Introduction drafting,
- Model / Method / Theory / Experiment section drafting.

The intended manuscript-writing layer is:

Paper-Ready Packaging  
→ Anchor Writing Style Analysis  
→ LaTeX Manuscript Planning  
→ Section-by-Section Drafting  
→ LaTeX Integration  
→ Manuscript Consistency Audit

---

## Core Principle

Writing style analysis is rhetorical decomposition, not content summary.

The assistant should analyze what each section, subsection, and paragraph does in the paper's argument.

Do not write:

- “This section introduces the model.”
- “This paragraph discusses related work.”
- “The paper presents experiments.”

Instead write:

- “This paragraph narrows the broad platform setting into a specific measurement problem by contrasting observable user actions with latent preference.”
- “This subsection translates the empirical phenomenon into formal primitives, preparing the reader for the estimator introduced in the next subsection.”
- “This paragraph creates a gap by showing that existing methods solve prediction but not valid inference under selective observation.”
- “This transition moves from method intuition to formal objective, reducing reader burden before notation becomes dense.”

The output should make the paper's writing logic reusable without copying its prose.

---

## When to Use

Use this workflow when:

- the user wants to imitate or learn from the writing structure of anchor papers;
- a paper-ready package exists and the project is preparing for manuscript writing;
- the user wants to write introduction, related work, model, method, theory, experiment, or conclusion sections;
- the project needs paragraph-level rhetorical templates;
- the assistant needs to understand how a target-journal-style paper organizes argumentation.

Do not use this workflow when:

- the user only wants a technical summary;
- the user only wants proof checking;
- the user only wants code implementation;
- no anchor paper is available;
- the target is to copy wording from the anchor paper.

---

## Inputs

This workflow should use the following materials.

### 1. Anchor Paper

Source may include:

- uploaded PDF;
- LaTeX source;
- text extraction;
- existing paper notes;
- citation and metadata.

Use it to analyze:

- section structure;
- subsection structure;
- paragraph-level writing logic;
- transitions;
- rhetorical moves;
- narrative sequence;
- use of examples, equations, figures, tables, and theorems.

### 2. Anchor Paper Analysis

Source:

- `reports/01_anchor-paper-map.md`
- `reports/anchor-notes/*.md`

Use it to understand:

- paper's core Q&A;
- contribution structure;
- limitations;
- reusable components;
- relation to the current project.

### 3. Paper-Ready Package

Source:

- `reports/10_paper-ready-package.md`

Use it to compare:

- anchor paper writing logic;
- current project's final Q&A;
- current project's contribution narrative;
- target paper structure.

### 4. Manuscript Section Rules

Source:

- `references/manuscript-section-rules.md`, if available.

Use it to align anchor-paper writing logic with the expected section rules of the current manuscript.

---

## Interaction Policy

Do not ask the user to manually summarize the anchor paper.

Instead:

1. Read the anchor paper or available notes.
2. Identify the paper's overall rhetorical architecture.
3. Decompose each section and subsection.
4. Decompose paragraphs or paragraph groups.
5. Explain the function of each paragraph and how it connects to surrounding paragraphs.
6. Extract reusable writing patterns.
7. Identify which patterns are suitable for the current project.
8. Identify which patterns should not be copied.
9. Ask at most three clarification questions if the target manuscript positioning affects the writing analysis.

If the anchor paper is long, analyze the most relevant sections first, usually:

- Introduction;
- Related Work;
- Model / Problem Setting;
- Method / Algorithm;
- Theory;
- Numerical Experiments;
- Empirical Experiments;
- Conclusion.

---

## Analysis Granularity

The analysis must be detailed enough to support manuscript drafting.

### 1. Section-Level Analysis

For each major section, identify:

- section purpose;
- section entry point;
- section exit point;
- internal subsection sequence;
- role in the overall paper narrative;
- connection to previous and next sections.

### 2. Subsection-Level Analysis

For each subsection, identify:

- subsection purpose;
- problem it solves for the reader;
- key writing move;
- relationship to the section's goal;
- transition from previous subsection;
- preparation for next subsection.

### 3. Paragraph-Level Analysis

For each paragraph or paragraph group, identify:

- paragraph function;
- main message;
- rhetorical move;
- input from previous paragraph;
- output to next paragraph;
- evidence, citation, equation, figure, theorem, or example used;
- reusable writing pattern;
- non-reusable paper-specific content.

### 4. Sentence-Level Optional Analysis

Use sentence-level analysis only when needed, especially for:

- abstract;
- introduction opening;
- contribution paragraph;
- theorem interpretation;
- experiment result interpretation;
- conclusion.

Do not overuse sentence-level analysis unless writing imitation is the explicit goal.

---

## Rhetorical Function Labels

Use concise labels to describe paragraph or subsection functions.

Possible labels include:

- Broad motivation;
- Context narrowing;
- Practical pain point;
- Strategic importance;
- Research gap creation;
- Literature limitation;
- Challenge statement;
- Counter-intuitive tension;
- Core Q&A statement;
- Method preview;
- Contribution preview;
- Evidence preview;
- Roadmap;
- Literature stream positioning;
- Reality-to-model transition;
- Primitive definition;
- Assumption justification;
- Target object definition;
- Baseline limitation;
- Method intuition;
- Formal objective introduction;
- Algorithmic procedure;
- Complexity discussion;
- Theorem setup;
- Assumption interpretation;
- Theorem statement;
- Theorem intuition;
- Managerial or statistical interpretation;
- Proof roadmap;
- Experiment purpose;
- DGP explanation;
- Dataset introduction;
- Metric justification;
- Baseline justification;
- Main result presentation;
- Mechanism interpretation;
- Ablation interpretation;
- Robustness interpretation;
- Boundary condition;
- Limitation;
- Future work;
- Conclusion synthesis.

---

## Procedure

### Step 1: Identify the Anchor Paper's Writing Role

Clarify why this anchor paper is being analyzed.

Ask:

- Is the paper an anchor for introduction style?
- Is it an anchor for model writing?
- Is it an anchor for method or algorithm exposition?
- Is it an anchor for theory presentation?
- Is it an anchor for numerical or empirical experiment writing?
- Is it a target-journal style reference?
- Is it a structural reference rather than a content reference?

Output:

- Anchor paper:
- Writing role:
- Most relevant sections:
- Current project section(s) this analysis will inform:

---

### Step 2: Extract the Paper's Overall Rhetorical Architecture

Create a high-level map of the entire paper.

For each major section, record:

- section title;
- section purpose;
- entry point;
- exit point;
- relation to previous section;
- relation to next section;
- role in the paper-level Q&A.

Use a table:

| Section | Purpose | Entry Point | Exit Point | Link to Previous / Next | Role in Paper Q&A |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

Output:

- Overall narrative arc:
- Dominant writing strategy:
- How the paper moves from motivation to evidence:
- How the paper closes the loop back to contribution:

---

### Step 3: Analyze the Abstract, If Needed

Analyze the abstract as a compressed version of the paper logic.

Break it into moves:

- background;
- gap;
- challenge;
- method;
- theory or empirical evidence;
- main findings;
- contribution;
- implication.

Use a table:

| Sentence / Segment | Function | What It Does | Reusable Pattern |
|---|---|---|---|
|  |  |  |  |

Output:

- Abstract logic:
- Claim strength:
- Evidence language:
- Reusable abstract skeleton:
- Cautions for the current project:

---

### Step 4: Analyze the Introduction Section

Analyze introduction paragraph by paragraph.

For each paragraph, record:

- paragraph number;
- rhetorical function;
- main message;
- how it connects to previous paragraph;
- how it prepares the next paragraph;
- citations or examples used;
- writing pattern;
- reusable implication for current project.

Use a table:

| Paragraph | Function | Main Message | Link to Previous | Link to Next | Evidence / Citation Use | Reusable Pattern |
|---|---|---|---|---|---|---|
| P1 |  |  |  |  |  |  |

The introduction analysis should identify:

- how the paper opens;
- how it establishes importance;
- how it narrows the problem;
- how it constructs the gap;
- how it explains challenge;
- where the core Q&A appears;
- how it previews the method;
- how it previews evidence;
- how it states contribution;
- how it avoids or uses a contribution list;
- how it transitions to the rest of the paper.

Output:

- Introduction paragraph logic:
- Core Q&A placement:
- Gap construction strategy:
- Challenge construction strategy:
- Contribution statement strategy:
- Reusable introduction skeleton:
- What not to copy:

---

### Step 5: Analyze the Related Work or Literature Review

Analyze how the paper positions itself relative to literature.

For each literature stream, record:

- stream name;
- what the stream answers;
- what the stream cannot answer;
- how the paper differs;
- how the stream supports the gap;
- transition logic.

Use a table:

| Literature Stream | What It Answers | Limitation | Our Paper's Difference | Role in Gap Construction |
|---|---|---|---|---|
|  |  |  |  |  |

For paragraph-level analysis, use:

| Paragraph | Function | Literature Move | Link to Gap | Reusable Pattern |
|---|---|---|---|---|
|  |  |  |  |  |

Output:

- Literature organization logic:
- Citation grouping strategy:
- Gap-building strategy:
- Difference between positioning and summarizing:
- Reusable related-work skeleton:
- Cautions for current project:

---

### Step 6: Analyze the Model or Problem Setting Section

Analyze how the paper translates reality into a formal problem.

For each subsection and paragraph, identify:

- real-world object introduced;
- formal primitive defined;
- notation introduced;
- assumption introduced;
- target object defined;
- transition from application to model;
- transition from model to method or theory.

Use a table:

| Subsection / Paragraph | Function | Formal Object Introduced | Real-World Meaning | Link to Previous / Next |
|---|---|---|---|---|
|  |  |  |  |  |

Specifically check:

- how notation is introduced;
- whether assumptions are justified before or after formal statement;
- how examples are used;
- how the paper prevents notation overload;
- how it maps model components back to the real setting;
- how it prepares for method, algorithm, or theorem.

Output:

- Model-section logic:
- Reality-to-formalization path:
- Notation introduction strategy:
- Assumption justification style:
- Target-object framing:
- Reusable model-section skeleton:
- Risks if copied blindly:

---

### Step 7: Analyze the Method or Algorithm Section

Analyze how the paper introduces its method.

For each subsection and paragraph, identify:

- baseline limitation;
- method intuition;
- component sequence;
- formal objective;
- estimator, algorithm, or policy rule;
- pseudocode placement;
- complexity or computation discussion;
- transition to theory or experiments.

Use a table:

| Subsection / Paragraph | Function | Method Move | Why It Appears Here | Link to Previous / Next |
|---|---|---|---|---|
|  |  |  |  |  |

Also identify:

- how the paper explains intuition before formalism;
- how it introduces algorithmic steps;
- how it distinguishes conceptual method from implementation;
- how it states novelty-bearing components;
- how it prepares baselines and experiments.

Output:

- Method-section logic:
- Intuition-to-formalization path:
- Component ordering:
- Algorithm explanation style:
- Reusable method-section skeleton:
- What to avoid:

---

### Step 8: Analyze the Theory Section

Analyze how the paper presents formal results.

For each theorem, proposition, lemma, or corollary, record:

- what question the result answers;
- why the result appears at this point;
- assumptions used;
- informal intuition;
- formal statement;
- interpretation after the statement;
- managerial or statistical implication;
- proof placement;
- transition to next result.

Use a table:

| Result | Purpose | Assumptions | Intuition Before | Interpretation After | Proof Placement | Role in Paper Q&A |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |

For paragraph-level analysis, use:

| Paragraph | Function | Theory Move | Link to Previous / Next | Reusable Pattern |
|---|---|---|---|---|
|  |  |  |  |  |

Output:

- Theory-section logic:
- Assumption explanation style:
- Theorem ordering:
- Interpretation style:
- Proof-roadmap style:
- How theory connects back to reality:
- Reusable theory-section skeleton:
- Cautions for MineProof-pending claims:

---

### Step 9: Analyze Numerical Experiment Section

Analyze how numerical or simulation experiments are written.

For each experiment subsection, identify:

- purpose;
- mechanism tested;
- DGP introduced;
- parameters varied;
- baselines;
- metrics;
- expected pattern;
- result presentation;
- mechanism interpretation;
- robustness or sensitivity role;
- transition to next experiment.

Use a table:

| Experiment / Paragraph | Function | Design Element | Result Message | Interpretation | Link to Claim |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

Specifically check:

- whether experiments validate mechanism or just performance;
- how DGP is justified;
- how figures and tables are introduced;
- how result paragraphs are structured;
- how boundary conditions are discussed;
- how robustness is placed.

Output:

- Numerical experiment writing logic:
- DGP explanation strategy:
- Baseline and metric justification:
- Result interpretation style:
- Reusable experiment skeleton:
- Warnings for current project:

---

### Step 10: Analyze Empirical or Dataset Experiment Section

Analyze how real-data evidence is presented.

For each subsection and paragraph, identify:

- data source introduction;
- sample construction;
- variable definition;
- identification or evaluation protocol;
- baseline and metric explanation;
- main result;
- heterogeneity;
- robustness;
- operational or managerial interpretation;
- limitation.

Use a table:

| Subsection / Paragraph | Function | Data / Evidence Move | Result Message | Interpretation | Link to Contribution |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

Specifically check:

- how the paper explains why the dataset is suitable;
- how it avoids overclaiming from one dataset;
- how it links results to real-world value;
- how it handles robustness;
- how it discusses external validity.

Output:

- Empirical section logic:
- Data introduction strategy:
- Sample construction strategy:
- Result interpretation style:
- Robustness and heterogeneity placement:
- Reusable empirical skeleton:
- Cautions for private-data claims:

---

### Step 11: Analyze Conclusion and Discussion

Analyze how the paper closes.

Identify:

- how the core Q&A is restated;
- how the answer is summarized;
- how implications are stated;
- how limitations are framed;
- how future work is introduced;
- whether new claims are avoided.

Use a table:

| Paragraph | Function | Main Message | Link to Paper Narrative | Reusable Pattern |
|---|---|---|---|---|
|  |  |  |  |  |

Output:

- Conclusion logic:
- Limitation framing:
- Future-work framing:
- Reusable conclusion skeleton:
- What not to introduce in conclusion:

---

### Step 12: Analyze Cross-Section Transitions

Identify how the paper moves between sections.

For each transition, record:

- from section;
- to section;
- transition function;
- problem left unresolved;
- next section's promise;
- rhetorical device used.

Use a table:

| From Section | To Section | Transition Function | What Is Carried Forward | What the Next Section Promises |
|---|---|---|---|---|
|  |  |  |  |  |

Output:

- Main transition logic:
- How the paper maintains continuity:
- How to reuse this transition style:

---

### Step 13: Extract Reusable Writing Patterns

Convert the analysis into reusable patterns for the current project.

Use:

| Pattern | Where It Appears | Function | How to Adapt | Risk |
|---|---|---|---|---|
|  |  |  |  |  |

Patterns may include:

- broad-to-specific introduction;
- gap-by-failure-of-existing-methods;
- reality-to-formal-model transition;
- intuition-before-objective;
- theorem-then-interpretation;
- DGP-then-mechanism;
- result-then-insight;
- robustness-as-boundary-condition;
- limitation-as-scope-control.

Output:

- Top reusable patterns:
- Patterns especially suitable for current project:
- Patterns unsuitable for current project:
- Adaptation notes:

---

### Step 14: Map Anchor Writing Logic to the Current Project

Use the Paper-Ready Package to map anchor-paper writing logic to the current project.

For each target manuscript section, record:

- anchor pattern to use;
- current project content;
- necessary modification;
- claim-evidence constraint;
- risk of over-imitation.

Use:

| Current Manuscript Section | Anchor Pattern | Current Project Content | Required Adaptation | Evidence Constraint |
|---|---|---|---|---|
| Introduction |  |  |  |  |
| Related Work |  |  |  |  |
| Model / Problem Setting |  |  |  |  |
| Method / Algorithm |  |  |  |  |
| Theory |  |  |  |  |
| Numerical Experiments |  |  |  |  |
| Empirical Experiments |  |  |  |  |
| Conclusion |  |  |  |  |

Output:

- Recommended manuscript writing strategy:
- Sections most influenced by anchor style:
- Sections requiring different structure:
- Human writing decisions needed:

---

### Step 15: Generate Anchor Writing Style Note

Use:

- `templates/anchor-writing-style-note.md`

Generate:

- `reports/11_anchor-writing-style-note.md`

If multiple papers are analyzed, create one note per paper and optionally a synthesis note.

---

### Step 16: Stop at Checkpoint

After generating the writing style note, stop.

Do not proceed automatically to LaTeX drafting.

Ask whether the researcher wants to:

- analyze another anchor paper;
- synthesize multiple anchor writing styles;
- build a LaTeX manuscript plan;
- draft a section plan;
- draft introduction;
- draft model, method, theory, or experiment sections.

---

## Output Requirements

The Anchor Writing Style Note must include:

- paper metadata;
- writing role of the anchor paper;
- overall rhetorical architecture;
- section-level analysis;
- subsection-level analysis;
- paragraph-level analysis;
- cross-section transition analysis;
- reusable writing patterns;
- current-project adaptation map;
- cautions and non-reusable patterns;
- checkpoint decision.

The output must distinguish:

- content summary;
- rhetorical function;
- reusable structure;
- paper-specific material;
- current-project adaptation;
- claims that cannot be transferred.

---

## Common Failure Modes

Avoid the following:

1. Summarizing technical content instead of writing logic.
2. Ignoring paragraph-level rhetorical function.
3. Copying anchor paper wording.
4. Treating the anchor paper's structure as universally correct.
5. Ignoring differences between anchor paper and current project.
6. Ignoring claim-evidence constraints from the current project.
7. Overfitting the current manuscript to one anchor paper.
8. Analyzing only section titles without paragraph logic.
9. Failing to explain transitions between paragraphs or sections.
10. Failing to distinguish reusable writing pattern from paper-specific content.
11. Using anchor style to reintroduce overclaimed contributions.
12. Proceeding to LaTeX drafting before the researcher approves the writing strategy.

---

## Checkpoint

Before moving forward, confirm:

- Is the anchor paper's writing role clear?
- Is the overall rhetorical architecture mapped?
- Are major sections analyzed?
- Are key subsections analyzed?
- Are paragraphs or paragraph groups analyzed?
- Are paragraph-to-paragraph transitions explained?
- Are section-to-section transitions explained?
- Are reusable patterns extracted?
- Are non-reusable patterns identified?
- Is the anchor style mapped to the current project?
- Are human writing decisions identified?
- Has the researcher approved moving to manuscript planning or section drafting?