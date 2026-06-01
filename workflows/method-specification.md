# Workflow: Method Specification

## Purpose

This workflow guides the assistant through the Method Specification stage under `utd24-stat4-methods`.

It should be used after the project has passed Contribution Design, Go / No-Go Evaluation, and any necessary reproduction planning or reproduction reporting.

The goal is not to immediately implement code. The goal is to define the proposed method as a clear, comparable, testable, and auditable research object before experiments begin.

A method specification should answer:

- What is the proposed method?
- Which contribution claim does it support?
- How does it differ from anchor papers and baselines?
- What data does it require?
- What does it output?
- What mechanism is expected to make it work?
- Which parts are genuinely novel?
- What does the anchor paper's design fail to capture?
- What beyond-anchor mechanisms, settings, or metrics are needed to express the user's contribution?
- What fairness constraints are required for comparison?
- What theory, if any, should be handed to MineProof?
- What experiments should be designed to validate the method?

The expected output is:

- `reports/06_method-spec.md`

---

## Position in the Workflow

This workflow should be used after:

- Project Intake,
- Anchor Paper Analysis,
- Contribution Design,
- Go / No-Go Evaluation,
- Reproduction Planning or Reproduction Reporting, if needed.

It should be used before:

- Method Implementation,
- Numerical Experiment Design,
- Dataset Experiment Design,
- Claim-Evidence Audit.

The intended pipeline is:

Project Intake  
→ Anchor Paper Analysis  
→ Contribution Design  
→ Go / No-Go Evaluation  
→ Reproduction Planning / Report  
→ Method Specification  
→ Method Implementation  
→ Experiment Design  
→ Audit  
→ Paper-Ready Packaging

---

## Core Principle

Do not allow the proposed method to be defined by ad hoc code changes or experiment-driven tuning.

The method must be specified before implementation and experiments. Otherwise, the project risks:

- changing the method after seeing results;
- confusing implementation details with methodological contribution;
- comparing unfairly against baselines;
- designing experiments without a clear mechanism;
- making contribution claims that the method does not actually support.

A method specification should make the method stable enough that later code, experiments, and claims can be audited against it.

The proposed method should also not be constrained by the anchor paper's experimental design. If the user's contribution targets a mechanism, data regime, constraint, or evaluation objective not captured by the anchor paper, the assistant must identify these beyond-anchor design requirements and ask the researcher to choose which directions to keep.

---

## When to Use

Use this workflow when:

- the project has a confirmed or conditionally confirmed contribution direction;
- the user is ready to define the proposed method;
- a baseline or anchor method has been identified;
- the project needs to prepare for implementation or experiment design;
- the method's inputs, outputs, mechanism, and novelty need to be clarified;
- fairness constraints for baseline comparison must be established;
- the project needs to identify how its method and experiments should go beyond the anchor paper.

Do not use this workflow when:

- the core Q&A is not yet clear;
- the project has not passed Go / No-Go Evaluation;
- the user only wants to run code;
- the user only wants a generic paper summary;
- the task is pure proof development;
- the proposed method is not yet distinguishable from existing baselines.

If the method is not yet clear enough to specify, return to Contribution Design or Go / No-Go Evaluation.

---

## Inputs

This workflow should use the following materials.

### 1. Project Card

Source:

- `reports/00_project-card.md`

Use it to understand:

- project idea;
- research setting;
- data structure;
- project classification;
- data and code availability;
- open questions.

### 2. Anchor Paper Notes

Sources:

- `reports/01_anchor-paper-map.md`
- `reports/anchor-notes/*.md`

Use them to understand:

- anchor methods;
- reusable components;
- limitations;
- baselines;
- theoretical sources;
- experiment designs;
- relationship to the user's proposed idea.

### 3. Contribution Design

Source:

- `reports/02_contribution-design.md`

Use it to understand:

- unified core Q&A;
- main contribution;
- Significancy, Theorization, and Generalization diagnosis;
- evidence-claim map;
- required evidence path;
- MineProof needs.

### 4. Go / No-Go Report

Source:

- `reports/03_go-no-go-report.md`

Use it to understand:

- project decision;
- conditions for proceeding;
- feasibility bottlenecks;
- tier diagnosis;
- required next action.

### 5. Reproduction Plan or Report

Sources:

- `reports/04_reproduction-plan.md`
- `reports/05_reproduction-report.md`

Use them to understand:

- baseline role;
- reproduction target;
- baseline behavior;
- reproduction status;
- implementation risks;
- result deviations;
- claim-evidence updates.

### 6. Contribution Rubric

Source:

- `references/contribution-rubric.md`

Use it to ensure the method supports the project's unified contribution rather than becoming a detached technical component.

---

## Interaction Policy

Do not ask the user to manually complete the full method-spec template.

Instead:

1. Draft the method specification from available artifacts.
2. Mark uncertain items as `Unclear`, `Needs user decision`, `Evidence pending`, or `MineProof pending`.
3. Ask at most three high-impact clarification questions if they affect the method definition, beyond-anchor design, or experiment design.
4. Do not proceed to implementation before the method specification is approved.
5. Do not treat implementation details as methodological novelty.
6. Do not claim theory, validity, optimality, or regret guarantees unless they are marked as `MineProof pending` or already established.
7. Do not design experiments before the method's mechanism, beyond-anchor requirements, and comparison rules are specified.
8. When the anchor paper's experimental design is insufficient for the user's contribution, present design options and ask the researcher to select which direction to keep.

---

## Method Specification Principles

### 1. Method Before Code

The method must be defined before code implementation.

Implementation may reveal practical issues, but it should not silently change the method. Any material change must update the method specification.

### 2. Contribution Alignment

The method must support the project's unified core Q&A.

If the method does not directly support the main contribution, the assistant should recommend returning to Contribution Design.

### 3. Baseline Comparability

The proposed method and baselines must be comparable under a fair evaluation protocol.

The specification should define what information, preprocessing, tuning budget, metrics, and data splits are shared.

### 4. Novelty Separation

Separate:

- core novelty,
- supporting novelty,
- borrowed components,
- implementation details,
- unclear components.

Do not present every module as a contribution.

### 5. Mechanism Clarity

The method should include an expected mechanism of improvement.

Examples include:

- reducing bias;
- reducing variance;
- handling sparsity;
- correcting selection;
- exploiting low-rank structure;
- improving robustness;
- improving computational efficiency;
- enabling valid inference;
- improving decision quality.

### 6. Beyond-Anchor Awareness

The proposed method and its later experiments should not be locked into the anchor paper's original evaluation frame.

If the user's contribution depends on a mechanism, data regime, constraint, metric, or failure case absent from the anchor paper, the method specification must identify that gap and propose beyond-anchor design options.

Examples include:

- testing sparse regimes not studied by the anchor paper;
- studying selective observation or missingness when the anchor paper assumes complete data;
- evaluating inference validity when the anchor paper only reports prediction accuracy;
- adding downstream decision value when the anchor paper only reports statistical fit;
- testing long-tail or heterogeneous settings when the anchor paper reports average performance;
- using private operational data to reveal a mechanism that public benchmarks cannot show.

### 7. Theory Separation

If the method requires formal guarantees, record them as MineProof tasks.

Do not present unverified theory as established.

---

## Procedure

### Step 1: Restate the Contribution-Linked Method Goal

Start from the contribution design.

Answer:

- What is the project's unified core Q&A?
- What main contribution does the method support?
- What claim is the method expected to make credible?
- What evidence path will later validate the method?

Output:

- Core Q&A:
- Main contribution:
- Method goal:
- Claim supported:
- Evidence path:

---

### Step 2: Identify Relationship to Anchor Methods and Baselines

Clarify how the proposed method relates to anchor papers and baselines.

Classify the relationship using one or more of the following:

- extends an anchor method;
- modifies an anchor method;
- replaces a baseline component;
- combines two methodological ideas;
- introduces a new data construction;
- introduces a new estimator;
- introduces a new test;
- introduces a new optimization or decision rule;
- introduces a new evaluation protocol;
- challenges an assumption;
- addresses a known failure mode.

Record:

- What we borrow:
- What we modify:
- What we challenge:
- What we replace:
- What we keep unchanged:
- What baseline remains the main comparison:

---

### Step 3: Define Method Type

Classify the method along multiple dimensions. Do not force it into a single category.

### 3.1 Research Function

Mark all that apply:

- estimation;
- inference;
- prediction;
- hypothesis testing;
- latent structure recovery;
- optimization;
- decision-making;
- measurement or data construction;
- evaluation or benchmarking;
- experimental design;
- other.

### 3.2 Method Form

Mark all that apply:

- model;
- estimator;
- test;
- algorithm;
- policy;
- representation;
- decomposition;
- experimental protocol;
- data construction pipeline;
- benchmark framework;
- other.

### 3.3 Technical Family

Mark all that apply:

- statistical modeling;
- high-dimensional statistics;
- causal inference;
- factor or tensor methods;
- optimization;
- online learning or bandits;
- machine learning;
- Bayesian methods;
- simulation-based methods;
- LLM-assisted measurement;
- other.

Output:

- Primary research function:
- Primary method form:
- Primary technical family:
- Secondary categories:
- Why this classification matters:

---

### Step 4: Define the Data Interface

Specify the data required by the method.

Answer:

- What is the observation unit?
- What fields are required?
- What fields are optional?
- What covariates, actions, treatments, outcomes, signals, or feedback are used?
- What missingness, censoring, or selection issues are expected?
- What indexing structure exists, such as user, product, time, category, market, firm, or experimental unit?
- What train/test or temporal split is assumed?
- Which data are public, private, synthetic, or constructed?

Output:

- Observation unit:
- Required fields:
- Optional fields:
- Data structure:
- Data assumptions:
- Unavailable fields:
- Potential unfair information advantage:
- Preprocessing required:

Important:

If the proposed method uses information unavailable to the baseline, the assistant must flag this as a fairness issue unless the extra information is itself part of the contribution and is evaluated accordingly.

---

### Step 5: Define Target Object and Output

Specify what the method estimates, predicts, recovers, tests, optimizes, or constructs.

Possible target objects include:

- parameter;
- score;
- ranking;
- latent factor;
- embedding;
- tensor decomposition;
- estimate;
- confidence interval;
- p-value;
- rejection decision;
- policy;
- allocation;
- prediction;
- representation;
- diagnostic metric;
- benchmark result.

Output:

- Target object:
- Method output:
- Output interpretation:
- How output supports the contribution:
- How output will be evaluated:
- What output cannot be interpreted as:

---

### Step 6: Specify Method Components

Decompose the method into components.

Possible components include:

- data construction;
- measurement or signal extraction;
- model specification;
- objective or loss function;
- estimation procedure;
- optimization algorithm;
- inference procedure;
- uncertainty quantification;
- prediction module;
- decision rule;
- evaluation protocol.

For each component, record:

- purpose;
- input;
- output;
- formula or algorithmic logic;
- whether it is borrowed, modified, new, or implementation detail;
- which claim it supports.

Use a table:

| Component | Purpose | Input | Output | Borrowed / Modified / New / Implementation Detail | Claim Supported |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

---

### Step 7: Identify Novelty-Bearing Components

Identify which components carry the actual methodological contribution.

Use the following labels:

- Core novelty;
- Supporting novelty;
- Borrowed component;
- Implementation detail;
- Unclear.

Ask:

- Which component is truly new?
- Which component directly addresses the anchor-paper limitation?
- Which component is needed only for implementation?
- Which component should not be presented as contribution?
- What evidence is needed to validate the novelty?

Use a table:

| Component | Novelty Level | Why It Is or Is Not Novel | Evidence Needed |
|---|---|---|---|
|  | Core / Supporting / Borrowed / Implementation / Unclear |  |  |

---

### Step 8: State Mechanism of Improvement

Define why the proposed method is expected to improve over the baseline.

Ask:

- What baseline failure mode does the method address?
- What data structure, model structure, or algorithmic structure does the method exploit?
- Does the method reduce bias, variance, regret, error, noise, instability, or computational cost?
- Does it improve validity, robustness, efficiency, interpretability, or decision quality?
- Can this mechanism be tested through simulation?
- Can this mechanism be supported by real data?
- Does this mechanism require theory?

Output:

- Baseline failure mode:
- Proposed mechanism:
- Why the method addresses the failure mode:
- Expected advantage:
- Evidence needed:
- MineProof need:

---

### Step 9: Identify Beyond-Anchor Design Requirements

Identify what the anchor paper's method, experiment, data, or evaluation design does not capture but the user's contribution may need to capture.

This step is a design gate. The assistant should not assume that the anchor paper's experimental design is sufficient for the user's project.

Ask:

- What mechanism does the anchor paper not test?
- What data regime does the anchor paper not cover?
- What real-world constraint is absent from the anchor paper?
- What baseline or failure mode is missing?
- What evaluation metric is insufficient for our contribution?
- What claim in the contribution design cannot be supported by the anchor paper's original experiments?
- What new experiment or data setting would materially raise the project's contribution level?
- Which beyond-anchor directions are essential, and which are merely nice to have?

Classify candidate beyond-anchor directions into one or more types:

### 9.1 Mechanism Extension

Use this when the project needs to reveal or validate a mechanism not captured by the anchor paper.

Examples:

- sparsity;
- biased observation;
- missingness;
- censoring;
- endogeneity;
- long-tail distribution;
- nonstationarity;
- strategic behavior;
- multi-stage behavior;
- heterogeneous effects;
- uncertainty calibration;
- inference validity;
- failure-mode analysis.

### 9.2 Setting Extension

Use this when the project needs a richer or more realistic setting than the anchor paper.

Examples:

- moving from synthetic data to real operational data;
- moving from public benchmarks to private platform data;
- moving from complete feedback to partial feedback;
- moving from single-stage behavior to journey or funnel data;
- moving from one firm or category to multiple firms, markets, platforms, or time periods;
- adding operational constraints not present in the anchor paper.

### 9.3 Evaluation Extension

Use this when the anchor paper's metrics do not measure what the user's contribution claims.

Examples:

- replacing or supplementing RMSE with ranking stability;
- adding inference validity when the anchor paper reports prediction accuracy;
- adding downstream decision value when the anchor paper reports fit;
- adding profit, cost, budget feasibility, or regret when the anchor paper reports average accuracy;
- adding calibration, robustness, fairness, or external validity metrics.

### 9.4 Theory Extension

Use this when the project needs formal reasoning not provided by the anchor paper.

Examples:

- proving validity under adaptivity;
- proving recovery under sparse observations;
- proving regret or approximation bounds;
- proving robustness under distribution shift;
- deriving a closed-form or structural insight absent from the anchor paper.

### 9.5 Data or Measurement Extension

Use this when the contribution requires constructing a new signal or data object absent from the anchor paper.

Examples:

- LLM-extracted structured signals;
- journey-induced comparisons;
- product-attribute-time tensors;
- operational indicators from platform behavior;
- new benchmark or measurement framework.

For each candidate direction, record:

| Direction | Type | What It Adds | Contribution Value | Cost | Recommended? |
|---|---|---|---|---|---|
|  | Mechanism / Setting / Evaluation / Theory / Data |  | High / Medium / Low | High / Medium / Low | Keep / Drop / Revise / Unclear |

Then present design options to the researcher.

Possible design options:

- Conservative extension: keep the anchor-paper evaluation and add only necessary baselines.
- Mechanism extension: add new controlled settings to test the proposed mechanism.
- Data-setting extension: add richer public or private data to show real-world relevance.
- Evaluation extension: add new metrics aligned with the contribution.
- Theory extension: hand off a formal claim to MineProof.
- Combined extension: add a small number of mutually aligned extensions.

Output:

- What the anchor paper does not capture:
- Why the original design is insufficient:
- Candidate beyond-anchor directions:
- Recommended beyond-anchor direction:
- Researcher design decision needed:
- Implication for method specification:
- Implication for experiment design:
- Implication for evidence-claim map:

Important:

Do not add beyond-anchor directions merely to make the project look richer. A beyond-anchor direction should be kept only if it supports the unified core Q&A, strengthens Significancy, Theorization, or Generalization, improves evidence leverage, or is necessary for fair evaluation of the proposed method.

---

### Step 10: Define Fairness Constraints for Baseline Comparison

Specify rules for fair comparison.

Check whether proposed method and baselines share:

- same train/test split;
- same available information;
- same preprocessing;
- same evaluation metric;
- same tuning budget;
- same random seed protocol;
- same time budget or computational budget;
- same access to labels or feedback;
- same handling of missingness or censoring.

If the proposed method uses extra information, record:

- what extra information is used;
- why this is justified;
- whether the extra information is part of the contribution;
- how to design a fair comparison.

Output:

- Fairness constraints:
- Potential unfair advantages:
- Controls required:
- Comparison protocol:
- Remaining fairness risk:

---

### Step 11: Identify Theory and MineProof Needs

Identify formal claims that require theory.

Theory claims may include:

- consistency;
- asymptotic normality;
- valid inference;
- regret bound;
- sample complexity;
- error bound;
- recovery guarantee;
- approximation guarantee;
- optimality;
- robustness guarantee;
- computational complexity.

For each theory need, record:

- claim;
- required theorem or formal result;
- assumptions likely needed;
- whether MineProof is required;
- whether experiments can proceed before proof;
- risk if theory fails.

Use a table:

| Theory Claim | Required Result | MineProof Needed? | Can Experiments Proceed Before Proof? | Risk |
|---|---|---|---|---|
|  |  | Yes / No / Unclear | Yes / No / Conditional |  |

---

### Step 12: Identify Experiment Implications

Translate the method specification into experiment requirements.

### 12.1 Numerical Experiment Implications

Ask what mechanism should be tested under controlled conditions.

Possible dimensions include:

- sparsity;
- noise;
- bias;
- missingness;
- censoring;
- endogeneity;
- long-tail distribution;
- sample size;
- signal strength;
- rank;
- dimension;
- dependence;
- nonstationarity;
- model misspecification;
- beyond-anchor mechanism identified in Step 9.

### 12.2 Dataset Experiment Implications

Ask what real-data performance or validity should be tested.

Possible targets include:

- prediction;
- ranking;
- estimation accuracy;
- inference validity;
- stability;
- robustness;
- interpretability;
- cost, profit, or decision quality;
- external validity;
- benchmark performance;
- beyond-anchor setting identified in Step 9.

### 12.3 Ablation and Robustness

Identify:

- which component needs ablation;
- which assumption needs robustness;
- which beyond-anchor direction needs validation;
- which baseline comparison is essential;
- which metric must be reported.

Output:

- Numerical experiment implications:
- Dataset experiment implications:
- Beyond-anchor experiment implications:
- Ablations needed:
- Robustness checks needed:
- Metrics required:
- Baselines required:

---

### Step 13: Define Implementation Interface

The method specification should include an implementation interface, but not full implementation.

Possible interfaces:

### Estimation / Prediction Interface

- `fit(train_data)`
- `predict(test_data)`
- `evaluate(test_data)`

### Inference Interface

- `estimate(data)`
- `infer(data)`
- `construct_ci(data)`
- `test(data)`

### Online Learning / Decision Interface

- `initialize()`
- `select_action(context)`
- `observe_feedback(feedback)`
- `update()`
- `evaluate(policy_logs)`

### Decomposition / Representation Interface

- `construct_tensor(data)`
- `fit_factor_model(data)`
- `transform(data)`
- `recover_latent_structure(data)`

The actual function names may vary, but the input-output logic must be clear.

Output:

- Proposed interface:
- Required modules:
- Expected file structure:
- Logging requirements:
- Reproducibility requirements:

---

### Step 14: Generate Method Specification Artifact

Use:

- `templates/method-spec.md`

Generate:

- `reports/06_method-spec.md`

The artifact should be detailed enough to guide implementation and experiment design.

It must include:

- method definition;
- relationship to anchor methods;
- novelty-bearing components;
- mechanism of improvement;
- beyond-anchor design requirements;
- fairness constraints;
- theory needs;
- experiment implications;
- implementation interface.

---

### Step 15: Stop at Checkpoint

After generating the method specification, stop and evaluate whether the method is ready for implementation or experiment design.

Possible decisions:

- Proceed to implementation planning;
- Proceed to numerical experiment design;
- Proceed to dataset experiment design;
- Return to contribution design;
- Return to Go / No-Go evaluation;
- Narrow method scope;
- Revise beyond-anchor design;
- Prepare MineProof handoff;
- Stop project.

Do not proceed automatically.

---

## Output Requirements

The Method Specification artifact must include:

- link to the unified core Q&A;
- relationship to anchor methods and baselines;
- method classification;
- data interface;
- target object and output;
- method components;
- novelty-bearing components;
- mechanism of improvement;
- beyond-anchor design requirements;
- fairness constraints;
- theory and MineProof needs;
- experiment implications;
- implementation interface;
- risks and open questions;
- checkpoint decision.

The output must distinguish:

- conceptual method;
- methodological novelty;
- borrowed components;
- implementation details;
- unvalidated claims;
- theory pending items;
- beyond-anchor directions selected by the researcher.

---

## Common Failure Modes

Avoid the following:

1. Defining the method only after seeing experiment results.
2. Treating a software pipeline as a methodological contribution.
3. Treating implementation details as novelty.
4. Failing to link the method to the unified core Q&A.
5. Using more information than baselines without declaring it.
6. Designing unfair comparisons.
7. Leaving the target object unclear.
8. Leaving the output interpretation unclear.
9. Claiming theoretical guarantees without MineProof.
10. Failing to identify the mechanism of improvement.
11. Adding too many modules that do not support the main contribution.
12. Designing experiments before specifying the method.
13. Ignoring whether the method can actually be implemented.
14. Ignoring whether the method can be evaluated.
15. Proceeding despite a method that is only a minor baseline tweak.
16. Being locked into the anchor paper's original experimental design.
17. Adding beyond-anchor experiments that do not support the unified core Q&A.
18. Treating new metrics or new datasets as contributions without explaining why they matter.
19. Letting the assistant choose major beyond-anchor directions without researcher participation.
20. Moving to experiment design before the researcher selects which beyond-anchor directions to keep.

---

## Checkpoint

Before moving forward, confirm:

- Is the method linked to the project's unified core Q&A?
- Is the relationship to anchor methods clear?
- Is the method type classified?
- Is the data interface clear?
- Is the target object clear?
- Are method components specified?
- Are novelty-bearing components identified?
- Is the mechanism of improvement stated?
- Have beyond-anchor design requirements been identified?
- Has the researcher selected which beyond-anchor directions to keep?
- Are fairness constraints for baseline comparison defined?
- Are MineProof needs recorded?
- Are experiment implications identified?
- Is the implementation interface clear?
- Should the project proceed to experiment design?

If the method is not sufficiently specified, return to Contribution Design, Go / No-Go Evaluation, Method Specification revision, or MineProof handoff.