# Workflow: Anchor Paper Analysis

## Purpose

This workflow analyzes anchor papers for a research project developed under `utd24-stat4-methods`.

The goal is not to summarize a paper generically. The goal is to decompose an anchor paper into research-relevant components that can help the user develop a new methodological project.

An anchor paper should be analyzed in terms of:

- its unified core Q&A,
- how it proposes, analyzes, and solves a research problem,
- how it expands the boundary of knowledge,
- its contribution through Significancy, Theorization, and Generalization,
- its reusable components for the user's project,
- its limitations and possible opportunities,
- and its reproduction targets.

The analysis should support later stages:

- contribution design,
- baseline reproduction,
- numerical experiment design,
- dataset experiment design,
- claim-evidence audit,
- and MineProof handoff.

---

## Core Principle

Do not treat the paper's contribution section as the final contribution analysis.

Many papers list contributions as separate items, such as:

- model contribution,
- theoretical contribution,
- algorithmic contribution,
- empirical contribution,
- managerial contribution.

The assistant must go beyond this list and infer the paper's unified core Q&A:

> What question does the paper ask, what answer does it provide, and how does this answer expand the boundary of knowledge?

The listed contributions should be interpreted as components that serve this unified Q&A, not as isolated claims.

A strong paper usually has one or two high-level contribution lenses. The assistant should identify that higher-level view rather than mechanically restating the author's contribution list.

---

## When to Use

Use this workflow when:

- the user provides one or more anchor papers;
- a paper is used as the main starting point for a new project;
- a paper provides a method, model, dataset, baseline, theory, or experimental design for the user's project;
- the user wants to identify limitations or opportunities from existing papers;
- the user wants to understand how a paper's contribution could be transformed, challenged, extended, reproduced, or adapted.

Do not use this workflow when:

- the user only wants a generic summary of a paper;
- the paper is not connected to a research idea;
- the task is purely citation formatting or writing polish;
- the user asks only for detailed proof checking, which should be handled by MineProof.

---

## Interaction Policy

Do not ask the user to manually complete the full anchor-paper-map template.

Instead:

1. Draft the anchor paper note from the paper, user message, and available project files.
2. Mark missing or uncertain information as `Unclear`, `Unknown`, or `Needs user decision`.
3. Ask at most three high-impact clarification questions if they are necessary for the next stage.
4. Do not invent contributions, data, code, theory, or experimental details that are not supported by the paper.
5. Do not proceed to reproduction or method implementation until the paper's role in the project is clear.

---

## Inputs

Collect or infer the following information.

### 1. Paper Information

- Title
- Authors
- Venue and year
- PDF, link, citation, or local file path
- Whether code is available
- Whether data are available
- Whether this is the main anchor paper or a supporting anchor paper

### 2. User's Intended Use

Identify how the user wants to use this paper.

Possible roles include:

- main anchor paper,
- method source,
- setting source,
- benchmark source,
- dataset source,
- theory source,
- proof source,
- simulation design source,
- empirical design source,
- limitation source,
- contrast paper,
- reproduction target.

### 3. Project Context

Read or infer the current project context, including:

- `reports/00_project-card.md`, if available;
- the user's preliminary idea;
- known anchor papers;
- intended UTD24, Stat4, or hybrid positioning;
- available data or code;
- unresolved decisions from the project intake stage.

---

## Procedure

### Step 1: Identify the Paper's Role in the Project

Determine how the paper functions in the current project.

Classify its role using one or more of the following:

- Main anchor paper
- Method source
- Setting source
- Benchmark source
- Dataset source
- Theory source
- Proof source
- Experiment design source
- Limitation source
- Contrast paper
- Reproduction target

Then explain why this role matters.

Do not assume that every important paper is a reproduction target.  
Do not assume that every anchor paper should be challenged.  
Do not assume that every stated limitation creates a valuable research opportunity.

---

### Step 2: Extract the Unified Core Q&A

Identify the paper's unified core Q&A.

Answer the following questions:

- What is the core research question?
- Why was this question not already answered by prior literature?
- What is the paper's core answer?
- What knowledge boundary does the paper expand?
- Do the model, theory, algorithm, experiment, and managerial/statistical insight serve the same core Q&A?
- If the paper has multiple listed contributions, which are central and which are auxiliary?

The output should not be a mechanical list of the paper's stated contributions.

Use the following structure:

- Core question:
- Core answer:
- Boundary of knowledge expanded:
- Unified contribution lens:
- Central contributions:
- Auxiliary contributions:
- Is the contribution unified or fragmented?

---

### Step 3: Decompose the Paper by Problem-Analysis-Solution

Analyze the paper through the structure:

> problem → analysis → solution

This reflects the idea that research expands knowledge by proposing, analyzing, and solving problems.

#### 3.1 Problem

Identify the problem the paper proposes.

Ask:

- What real-world or scientific problem motivates the paper?
- What is the practical or methodological pain point?
- What gap does the paper claim to address?
- Is the gap real, challenging, or counter-intuitive?
- Does the problem come from reality, or is it artificially assembled?
- What would remain unknown or unresolved without this paper?

#### 3.2 Analysis

Identify how the paper scientificizes or theorizes the problem.

Ask:

- What are the primitives?
- What is the model, statistical object, decision variable, objective, constraint, or estimand?
- How is the real problem abstracted into a scientific or mathematical form?
- What assumptions are introduced?
- Are the assumptions used to clarify the mechanism, or do they make the problem artificially easy?
- How does the paper convert the research gap into an analyzable problem?

#### 3.3 Solution

Identify how the paper solves the problem.

Possible solution forms include:

- closed-form solution,
- theorem,
- estimator,
- hypothesis test,
- algorithm,
- approximation bound,
- regret bound,
- error bound,
- simulation evidence,
- public dataset experiment,
- private dataset experiment,
- field experiment,
- empirical validation,
- managerial or statistical insight.

Ask:

- What is the solution?
- Why does this solution answer the core question?
- Does the solution connect back to the real problem?
- What evidence supports the solution?
- What part of the solution is reusable for the user's project?

---

### Step 4: Evaluate Significancy

Evaluate the paper's significancy.

Significancy concerns whether the research problem and contribution are important.

Ask:

- What is the real-world setting?
- What strategic, practical, social, economic, environmental, or scientific value does the problem have?
- Does the paper improve profit, cost, efficiency, green economy, social benefit, platform performance, statistical validity, or another important outcome?
- What mechanism explains the improvement?
- Does the paper identify a scientific algorithmic innovation or managerial innovation behind the improvement?
- Is there a counter-intuitive conclusion?
- Why is the counter-intuition valuable?
- What loss or misunderstanding would occur if one followed the intuitive or conventional approach?
- Is the paper's significance supported by theory, data, experiments, examples, or only narrative motivation?

Record:

- Real-world setting:
- Practical or methodological pain point:
- Improvement target:
- Mechanism behind improvement:
- Counter-intuitive element:
- Value of counter-intuition:
- Evidence supporting significance:
- Weakness of significancy argument:

---

### Step 5: Evaluate Theorization

Evaluate how the paper theorizes the problem.

Theorization concerns whether the paper moves beyond a specific real-world setting and expresses the problem scientifically.

Ask:

- How does the paper formalize the problem?
- Are the primitives clear?
- Is the research gap expressed in a formal, scientific, or mathematical way?
- Is the gap challenging or counter-intuitive?
- Does the paper provide a closed-form solution?
- Does it provide theorem-based conclusions?
- Does it provide formal guarantees?
- Can the theoretical results be mapped back to the real setting?
- Do the results generate non-obvious managerial or statistical insights?
- Is the theory central to the contribution, or merely decorative?

For algorithmic work, classify the algorithmic contribution level:

1. Polynomial-time optimal solution
2. Exact optimal algorithm
3. Approximation algorithm with explicit bound or optimality gap
4. Quality-efficiency tradeoff improvement
5. Empirical comparison with existing algorithms only

For large-scale integer programming or computational optimization, identify whether the paper improves:

- solution efficiency under comparable solution quality;
- solution quality under comparable time budget;
- scalability under realistic computational constraints;
- or interpretability and implementability.

Record:

- Formalized problem:
- Key primitives:
- Main theoretical result:
- Closed-form or theorem-based insight:
- Algorithmic contribution level:
- Managerial/statistical insight from theory:
- Mapping back to reality:
- Weakness of theorization:

---

### Step 6: Evaluate Generalization

Evaluate the generality of the paper's contribution.

Generalization concerns whether the conclusion extends beyond one narrow case.

Ask:

- What general problem class does the paper address?
- Does the result depend heavily on one dataset, firm, platform, or scenario?
- Does the paper provide robustness analysis?
- Does it provide sensitivity analysis?
- Does it study extensions of assumptions or scenarios?
- Does it provide field experiments or multi-firm/multi-context evidence?
- Does it state boundary conditions?
- Does it identify when the conclusion fails?
- If the conclusion fails, does it offer a theoretical or practical patch?
- Can the patch itself be theorized and valued?

Record:

- General problem class:
- Robustness evidence:
- Sensitivity evidence:
- Extensions:
- External validity evidence:
- Boundary conditions:
- Failure cases:
- Theoretical or practical patch:
- Weakness of generalization:

---

### Step 7: Extract Reusable Components

Identify what can be reused in the user's project.

Possible reusable components include:

- problem framing,
- model primitives,
- statistical object,
- decision variable,
- objective function,
- constraints,
- data structure,
- estimator,
- hypothesis test,
- algorithm,
- proof idea,
- simulation design,
- data-generating process,
- baseline,
- metric,
- dataset,
- evaluation protocol,
- robustness design,
- visualization style,
- managerial insight framing.

For each reusable component, specify:

- what it is,
- why it matters,
- whether it should be borrowed directly, modified, or challenged,
- and what risk is involved in using it.

---

### Step 8: Identify Limitations and Opportunities

Identify the limitations of the paper, but do not treat all limitations as research opportunities.

Classify each limitation as one of the following:

- Real limitation that can support a new project
- Author-stated limitation
- Minor reviewer-style limitation
- Limitation requiring new theory
- Limitation requiring new data
- Limitation requiring new experiments
- Limitation that is not worth pursuing
- Limitation that is outside the user's project scope

For each potential opportunity, ask:

- Why is this limitation important?
- Does it relate to the user's proposed idea?
- Can it support Significancy, Theorization, or Generalization?
- Can it be tested computationally?
- Does it require MineProof?
- Does it require unavailable data or code?

---

### Step 9: Identify Reproduction Targets

If the paper may be reproduced or used as a baseline, identify reproduction targets.

Possible targets include:

- main figure,
- main table,
- core metric,
- baseline comparison,
- simulation result,
- synthetic experiment,
- dataset experiment,
- ablation result,
- robustness result,
- theoretical numerical illustration.

Record:

- target figure/table/result:
- required data:
- required code:
- expected metric:
- tolerance or success criterion:
- known implementation risks:
- whether reproduction is necessary for the user's project:

Do not claim reproduction feasibility without checking whether data and code are available.

---

### Step 10: Link the Paper to the User's Proposed Idea

Return to the user's project.

Answer:

- What should the user borrow from this paper?
- What should the user modify?
- What should the user challenge?
- What should the user avoid copying?
- Which part supports the user's Significancy?
- Which part supports the user's Theorization?
- Which part supports the user's Generalization?
- Is this paper a necessary baseline?
- Is this paper a theory source for MineProof?
- Is this paper mainly a contrast paper?
- What should be done next?

The output should make the paper actionable for the next stage.

---

## Output Requirements

Generate an anchor paper map using `templates/anchor-paper-map.md`.

If multiple anchor papers are analyzed, generate either:

- one note per paper, or
- a combined anchor paper map with separate sections for each paper.

Recommended file paths:

- `reports/anchor-notes/<short-paper-name>.md`
- or `reports/01_anchor-paper-map.md`

Each map or per-paper note should clearly distinguish:

- facts from the paper,
- assistant interpretation,
- user-project relevance,
- unresolved questions,
- reproduction needs,
- MineProof needs.

Use labels such as:

- `Confirmed`
- `Inferred`
- `Unclear`
- `Needs user decision`
- `Reproduction pending`
- `MineProof pending`

---

## Common Failure Modes

Avoid the following:

1. Summarizing the paper generically without linking it to the user's project.
2. Copying the paper's stated contribution list without identifying the unified core Q&A.
3. Treating every contribution as equally central.
4. Treating every limitation as a valuable research opportunity.
5. Ignoring whether code and data are available.
6. Ignoring experiment design and reproduction targets.
7. Overstating the paper's novelty.
8. Overstating how easily the user's project can improve on the paper.
9. Forcing the paper into a decision-making frame when it is mainly about inference, measurement, structure recovery, or evaluation.
10. Treating simulations as evidence without identifying which claim they support.
11. Treating private data as automatically valuable.
12. Writing unsupported theoretical claims instead of creating a MineProof TODO.
13. Ignoring boundary conditions or failure cases.
14. Losing the distinction between the paper's contribution and the user's proposed contribution.

---

## Checkpoint

After completing anchor paper analysis, stop and identify the recommended next stage.

Possible next stages:

- revise the project card,
- analyze another anchor paper,
- create an anchor-paper map,
- proceed to contribution design,
- search for code and data,
- plan reproduction,
- plan numerical experiments,
- plan dataset experiments,
- prepare MineProof handoff.

Do not proceed to implementation before the user approves the next stage.
