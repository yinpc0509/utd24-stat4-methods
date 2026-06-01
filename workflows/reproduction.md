# Workflow: Reproduction

## Purpose

This workflow guides the assistant through reproduction-related decisions and planning under `utd24-stat4-methods`.

Reproduction is not an automatic next step after Contribution Design or Go / No-Go Evaluation. It is an investment decision. Before creating a full reproduction plan or executing code, the assistant must diagnose whether reproduction is necessary, valuable, feasible, and connected to the project's contribution claims.

The purpose of reproduction is to build a credible evidence foundation for later method development and experiments.

Reproduction may be used to:

- establish a trustworthy baseline;
- understand an anchor paper's method or mechanism;
- verify whether a claimed limitation is real;
- recover a benchmark comparison;
- reconstruct an experimental pipeline;
- check preprocessing and metric definitions;
- satisfy a condition from the Go / No-Go Evaluation;
- or determine whether the project should proceed.

The expected planning output is:

- `reports/04_reproduction-plan.md`

The expected execution output, if reproduction is later performed, is:

- `reports/05_reproduction-report.md`

---

## Position in the Workflow

This workflow should be used after:

- Project Intake,
- Anchor Paper Analysis,
- Contribution Design,
- Go / No-Go Evaluation.

It should be used before:

- Baseline Reproduction execution,
- Method Implementation,
- Numerical Experiments,
- Dataset Experiments.

The intended pipeline is:

Project Intake  
→ Anchor Paper Analysis  
→ Contribution Design  
→ Go / No-Go Evaluation  
→ Reproduction Need Diagnosis  
→ Researcher Decision Gate  
→ Reproduction Planning  
→ Baseline Reproduction  
→ Method Implementation  
→ Experiments  
→ Audit  
→ Paper-Ready Packaging

---

## Core Principle

Reproduction is an investment decision, not a default action.

The assistant must not automatically proceed from Go / Conditional Go into reproduction planning. It must first diagnose whether reproduction is necessary and present the researcher with explicit options.

Do not write:

- “We should reproduce the paper.”

Instead write:

- “Reproduction is required because Claim C1 depends on establishing baseline B under data structure D.”
- “Reproduction is optional because the anchor paper is only a setting source, not a baseline.”
- “Exact reproduction is not feasible because the data are private; baseline reimplementation or conceptual reproduction is more appropriate.”
- “The expected value of reproduction is low because the result is weakly connected to the contribution claims.”

---

## When to Use

Use this workflow when:

- the Go / No-Go decision is `Go` or `Conditional Go`;
- the user asks whether a paper or baseline should be reproduced;
- an anchor paper is a possible baseline or benchmark source;
- a contribution claim depends on comparison with prior work;
- code or data availability must be checked before execution;
- the project needs to determine whether to reproduce, reimplement, conceptually reproduce, or skip reproduction.

Do not use this workflow when:

- the project has not passed Go / No-Go Evaluation;
- the user only wants a generic paper summary;
- no anchor paper or baseline has been identified;
- the contribution design is not clear enough to determine what reproduction would support;
- the task is method implementation rather than reproduction planning.

---

## Inputs

This workflow should use the following materials.

### 1. Project Card

Source:

- `reports/00_project-card.md`

Use it to understand:

- project idea;
- research setting;
- available data and code;
- initial reproduction feasibility;
- risks and open questions.

### 2. Anchor Paper Notes

Sources:

- `reports/01_anchor-paper-map.md`
- `reports/anchor-notes/*.md`

Use them to understand:

- anchor papers' roles;
- reusable components;
- limitations;
- reproduction targets;
- data and code availability;
- relationship to the user's proposed idea.

### 3. Contribution Design

Source:

- `reports/02_contribution-design.md`

Use it to understand:

- unified core Q&A;
- main contribution;
- evidence-claim map;
- required next evidence;
- whether reproduction is needed to support specific claims.

### 4. Go / No-Go Report

Source:

- `reports/03_go-no-go-report.md`

Use it to understand:

- decision category;
- conditions for Conditional Go;
- feasibility bottlenecks;
- evidence leverage;
- required next action.

### 5. Contribution Rubric

Source:

- `references/contribution-rubric.md`

Use it to ensure reproduction serves Significancy, Theorization, Generalization, or evidence alignment.

---

## Interaction Policy

Do not ask the user to manually complete the full reproduction-plan template.

Instead:

1. Diagnose the need for reproduction using available artifacts.
2. Present a clear recommendation and decision options.
3. Stop for researcher decision before creating a full reproduction plan unless the user has already explicitly requested reproduction planning.
4. If the user approves reproduction planning, generate a reproduction plan.
5. Do not execute reproduction code unless separately approved.
6. Mark uncertain items as `Unclear`, `Unknown`, `Needs user decision`, `Evidence pending`, or `Reproduction pending`.
7. Do not treat reproduction as successful merely because code runs.
8. Do not hide failed or inconsistent reproduction attempts.

---

## Reproduction Necessity Categories

The assistant must classify reproduction necessity using one of the following labels.

### 1. Required

Reproduction is required when:

- a main contribution claim depends on comparison with a prior baseline;
- Go / No-Go Evaluation made reproduction a condition;
- the project cannot proceed without establishing a baseline;
- the anchor paper's limitation must be verified;
- the proposed method will be compared directly against the anchor method.

Default action:

- stop and ask the researcher whether to proceed to reproduction planning.

### 2. Recommended

Reproduction is not strictly required, but would significantly increase credibility.

Use this when:

- reproduction would strengthen evidence alignment;
- a baseline comparison would improve reviewer confidence;
- the anchor paper's method is important but not the only possible baseline;
- reproduction cost is reasonable.

Default action:

- recommend reproduction planning, but ask the researcher to approve.

### 3. Optional

Reproduction may be useful but is not central.

Use this when:

- the anchor paper is mainly a setting or motivation source;
- reproduction would not strongly affect the main contribution;
- other evidence paths are more important.

Default action:

- suggest skipping or assigning low priority unless the researcher wants it.

### 4. Not Recommended

Reproduction is possible but has low expected value.

Use this when:

- reproduction cost is high;
- the result is weakly connected to the contribution claims;
- the paper is not a baseline;
- the project is better served by reimplementation or new experiments.

Default action:

- recommend skipping reproduction with justification.

### 5. Not Feasible

Reproduction cannot be reasonably attempted.

Use this when:

- data are unavailable;
- code is unavailable and methods are underspecified;
- environment cannot be reconstructed;
- key preprocessing details are missing;
- replication would require inaccessible proprietary resources.

Default action:

- recommend baseline reimplementation, conceptual reproduction, alternative baseline, or returning to contribution design.

### 6. Unclear

Information is insufficient.

Use this when:

- code/data availability is unknown;
- reproduction target is not specific;
- contribution claims are not yet mapped to evidence;
- the role of the anchor paper is unclear.

Default action:

- search for code/data, refine anchor paper analysis, or return to contribution design before planning reproduction.

---

## Reproduction Levels

If reproduction is approved, select the appropriate reproduction level.

### 1. Exact Reproduction

Use the original paper's data, code, parameters, preprocessing, and environment to reproduce the target result.

Suitable when:

- official code is available;
- data are available;
- dependencies can be restored;
- the target result is clearly specified.

Success means:

- metrics match within an acceptable tolerance;
- figures or qualitative patterns match;
- preprocessing and metrics are consistent;
- random variation is explainable.

### 2. Functional Reproduction

Reproduce the core function or pattern of the original result when exact environment or parameters are not fully recoverable.

Suitable when:

- data are available but code is missing;
- code is available but environment differs;
- parameters are incomplete;
- results are stochastic.

Success means:

- main trend is consistent;
- method ranking is consistent;
- metric magnitude is comparable;
- key conclusion is reproducible.

### 3. Baseline Reimplementation

Reimplement the baseline method in a unified framework for fair comparison with the proposed method.

Suitable when:

- original code is unavailable;
- the project needs a unified experimental interface;
- the original experiment setting differs from the current project;
- the baseline must run on the project's synthetic or real data.

Success means:

- method logic is correctly implemented;
- input/output interface is unified;
- metric computation is consistent;
- baseline runs reliably in the project environment.

### 4. Conceptual Reproduction

Reproduce the core mechanism, experimental logic, or qualitative pattern when original data and code are unavailable.

Suitable when:

- original data are private;
- original code is missing;
- the mechanism or DGP can be reconstructed;
- the project needs to verify whether the literature logic is plausible.

Success means:

- mechanism direction is consistent;
- qualitative pattern is consistent;
- the reproduction clarifies the core logic;
- it is not misrepresented as exact reproduction.

### 5. Reproduction Not Feasible

Use when reproduction cannot be reasonably attempted.

The assistant must record:

- why reproduction is not feasible;
- whether reimplementation is possible;
- whether conceptual reproduction is possible;
- whether an alternative baseline is needed;
- whether this affects Go / No-Go status.

---

## Procedure

### Step 1: Diagnose Reproduction Need

Before creating a plan, diagnose whether reproduction is needed.

Ask:

- Is the paper or baseline central to the project's main contribution?
- Does a claim in `reports/02_contribution-design.md` require reproduction evidence?
- Is reproduction a condition in `reports/03_go-no-go-report.md`?
- Is the anchor paper a necessary baseline, or only a setting/method/theory source?
- Would reproduction materially increase credibility?
- Would skipping reproduction weaken the evidence path?
- Is reproduction cost justified by contribution upside?
- Could baseline reimplementation, conceptual reproduction, or alternative baselines substitute for reproduction?

Output:

- Reproduction necessity: Required / Recommended / Optional / Not recommended / Not feasible / Unclear
- Reason:
- Risk if skipped:
- Expected value if completed:
- Alternative if skipped:

---

### Step 2: Present Researcher Decision Gate

After diagnosing reproduction need, stop and present the researcher with explicit options unless the user has already explicitly requested reproduction planning.

Decision options include:

- Proceed to reproduction planning
- Search for code and data first
- Reimplement the baseline instead of reproducing the original paper
- Use conceptual reproduction only
- Skip reproduction with justification
- Return to contribution design
- Return to Go / No-Go evaluation

Output:

- Recommended decision:
- Reason:
- Cost of proceeding:
- Risk of skipping:
- Human decision needed:

If the researcher does not approve reproduction planning, record the decision and recommend the next appropriate stage.

---

### Step 3: Stop for Human Decision Unless Already Approved

Do not create a full reproduction plan unless one of the following is true:

- the user explicitly asked for a reproduction plan;
- the user approved reproduction planning after the decision gate;
- the Go / No-Go report states that reproduction planning is required and the user has accepted that condition.

If approval is missing, stop after the reproduction need diagnosis and decision options.

---

### Step 4: Select Reproduction Target

If reproduction planning is approved, select specific reproduction targets.

Do not write “reproduce the paper.”

A reproduction target must specify:

- target paper or baseline;
- target result;
- target type;
- dataset;
- method;
- metric;
- expected value or qualitative pattern;
- success criterion;
- required code and data;
- claim supported;
- priority.

Examples:

- “Reproduce Table 2: AUC and RMSE comparison on dataset X for baselines A, B, and C.”
- “Reproduce Figure 3's qualitative pattern showing performance degradation as sparsity increases.”
- “Reimplement baseline method B under our synthetic DGP and compare regret over T periods.”

---

### Step 5: Check Code and Data Availability

Check or document:

### Code

- official code availability;
- third-party code availability;
- license or access restrictions;
- language and framework;
- dependency risks;
- environment risks;
- whether reimplementation is needed.

### Data

- public data availability;
- private data availability;
- synthetic data requirements;
- preprocessing details;
- missing variables;
- access restrictions;
- whether the original data can be substituted.

Output:

- Code availability:
- Data availability:
- Environment feasibility:
- Reimplementation need:
- Data substitution need:

---

### Step 6: Define Reproduction Level

Choose one or more reproduction levels:

- Exact reproduction
- Functional reproduction
- Baseline reimplementation
- Conceptual reproduction
- Reproduction not feasible

Explain:

- why this level is appropriate;
- what it can prove;
- what it cannot prove;
- how it affects the contribution claims.

---

### Step 7: Define Minimal Viable Reproduction

Define the smallest reproduction task that is useful for the project.

Ask:

- What is the smallest target that establishes the needed baseline credibility?
- What is the minimal simulation, table, metric, or qualitative pattern needed?
- Can reproduction be limited to the portion that supports the contribution claims?
- What can be excluded without weakening the project?

Output:

- Minimal viable reproduction:
- Why it is sufficient:
- What it cannot prove:
- Priority:

---

### Step 8: Define Success Criteria

Define success before execution.

Success criteria may include:

- metric tolerance;
- qualitative pattern match;
- method ranking consistency;
- convergence behavior;
- runtime range;
- statistical significance;
- robustness pattern;
- reproduction of a known failure mode.

Use the following result statuses:

- Pass
- Partial Pass
- Fail
- Not Feasible
- Skipped with Justification

Do not label reproduction as Pass merely because code runs.

Output:

- Pass criterion:
- Partial Pass criterion:
- Fail criterion:
- Not feasible condition:
- Decision after each status:

---

### Step 9: Map Reproduction to Contribution Claims

Each reproduction target must map to one or more contribution claims.

Use a table:

| Reproduction Target | Contribution Claim Supported | Status if Reproduced | Risk if Failed |
|---|---|---|---|
|  |  |  |  |

Ask:

- Which claim does this reproduction support?
- Does it support Significancy, Theorization, Generalization, or evidence alignment?
- Would failure weaken the project?
- Would success materially improve the evidence path?

---

### Step 10: Identify Risks and Fallback Routes

Identify possible risks.

Common risks include:

- data unavailable;
- code unavailable;
- environment broken;
- preprocessing unclear;
- metric mismatch;
- hyperparameter ambiguity;
- random seed sensitivity;
- result mismatch;
- excessive runtime;
- hidden proprietary dependencies;
- unfair comparison with proposed method.

For each risk, define a fallback route:

- search for alternative code;
- reimplement baseline;
- use conceptual reproduction;
- switch to public benchmark;
- design synthetic DGP;
- narrow reproduction target;
- return to contribution design;
- return to Go / No-Go evaluation;
- stop reproduction.

---

### Step 11: Generate Reproduction Plan If Approved

If reproduction planning has been approved, use:

- `templates/reproduction-plan.md`

Generate:

- `reports/04_reproduction-plan.md`

The plan should include:

- reproduction need diagnosis;
- researcher decision;
- target paper or baseline;
- reproduction purpose;
- selected reproduction targets;
- code and data availability;
- reproduction level;
- minimal viable reproduction;
- success criteria;
- claim linkage;
- risks and fallbacks;
- checkpoint.

---

### Step 12: Execute Reproduction Only If Separately Approved

Creating a reproduction plan is not the same as executing reproduction.

Do not run code or spend substantial execution effort unless the user explicitly approves reproduction execution.

Before execution, confirm:

- target result;
- code/data paths;
- environment;
- expected outputs;
- log-saving rules;
- success criteria.

---

### Step 13: Generate Reproduction Report After Execution

After reproduction execution, use:

- `templates/reproduction-report.md`

Generate:

- `reports/05_reproduction-report.md`

The report should record:

- what was attempted;
- code, data, environment, and commands;
- results obtained;
- comparison with original results;
- deviations;
- failure diagnosis, if any;
- claim-evidence update;
- next action.

---

### Step 14: Stop at Checkpoint

After diagnosis, planning, or reporting, stop and identify the next stage.

Possible next stages include:

- search for code and data;
- revise reproduction plan;
- execute reproduction;
- reimplement baseline;
- move to method specification;
- design numerical experiments;
- design dataset experiments;
- return to contribution design;
- return to Go / No-Go evaluation;
- stop project.

Do not proceed automatically.

---

## Output Requirements

The reproduction workflow must produce one of the following outputs depending on the stage:

### If only diagnosis is appropriate

Output:

- reproduction need diagnosis;
- decision options;
- recommended decision;
- human decision needed.

### If reproduction planning is approved

Output:

- `reports/04_reproduction-plan.md`

### If reproduction has been executed

Output:

- `reports/05_reproduction-report.md`

All outputs must clearly distinguish:

- facts from paper/code/data;
- assistant interpretation;
- user decisions;
- uncertain items;
- reproduction status;
- claim relevance.

---

## Common Failure Modes

Avoid the following:

1. Automatically moving into reproduction after Go / Conditional Go.
2. Writing “reproduce the paper” without a specific target.
3. Starting reproduction without success criteria.
4. Treating code execution as successful reproduction.
5. Treating conceptual reproduction as exact reproduction.
6. Ignoring data preprocessing and metric definitions.
7. Using different evaluation standards for baseline and proposed method.
8. Hiding failed runs.
9. Only reproducing results favorable to the proposed project.
10. Reproducing results unrelated to contribution claims.
11. Continuing to method implementation after reproduction failure without revisiting the project decision.
12. Overinvesting in low-value reproduction.
13. Skipping reproduction without documenting why.
14. Ignoring Go / No-Go conditions.
15. Failing to ask the researcher whether reproduction should proceed.

---

## Checkpoint

Before moving forward, confirm:

- Has reproduction necessity been diagnosed?
- Has the researcher chosen whether to proceed?
- Is the reproduction target specific?
- Are code and data availability known or marked as unknown?
- Is the reproduction level defined?
- Is minimal viable reproduction defined?
- Are success criteria defined before execution?
- Is each reproduction target linked to contribution claims?
- Are risks and fallback routes documented?
- Has execution been separately approved, if needed?
- Is the next stage selected?