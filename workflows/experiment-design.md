# Workflow: Experiment Design

## Purpose

This workflow guides the assistant through the Experiment Design stage under `utd24-stat4-methods`.

It should be used after Method Specification and before experiment execution.

The goal is not to run experiments immediately. The goal is to design numerical experiments, synthetic experiments, dataset experiments, ablations, robustness checks, and beyond-anchor experiments that are explicitly linked to the project's contribution claims.

Experiment Design should answer:

- What claims need experimental evidence?
- Which experiments are needed to support Significancy, Theorization, and Generalization?
- What mechanism should numerical experiments validate?
- What real-world relevance should dataset experiments validate?
- Which beyond-anchor directions selected in Method Specification need experimental support?
- Which baselines, metrics, datasets, DGPs, and evaluation protocols are required?
- What would count as success, partial success, failure, or contradiction?
- What results would upgrade, downgrade, or stop the project?

The expected output is:

- `reports/07_experiment-plan.md`

---

## Position in the Workflow

This workflow should be used after:

- Project Intake,
- Anchor Paper Analysis,
- Contribution Design,
- Go / No-Go Evaluation,
- Reproduction Planning / Report, if needed,
- Method Specification.

It should be used before:

- Experiment Execution,
- Result Interpretation,
- Claim-Evidence Audit,
- Paper-Ready Packaging.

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

---

## Core Principle

Experiments are evidence, not decoration.

The assistant must not design experiments merely to produce more tables or figures. Every experiment should map to a contribution claim, a mechanism, a baseline failure mode, a beyond-anchor direction, or a generalization question.

Do not write:

- “Run experiments on several datasets.”
- “Compare with baselines.”
- “Do robustness checks.”

Instead write:

- “Run a controlled sparsity experiment to test whether the proposed weighting component improves recovery when feedback becomes sparse.”
- “Run an ablation removing the new uncertainty module to test whether it is the source of the improvement.”
- “Use a private operational dataset to test whether the mechanism observed in simulation appears in real platform data.”
- “Run sensitivity analysis over rank and signal strength to identify boundary conditions.”

---

## When to Use

Use this workflow when:

- the method has been specified;
- the contribution claims need experimental evidence;
- the project needs numerical, synthetic, dataset, benchmark, ablation, or robustness experiments;
- the project needs to translate beyond-anchor design requirements into executable experiments;
- the user wants to decide what experiments are worth running;
- the project needs a fair evaluation protocol before implementation or execution.

Do not use this workflow when:

- the method is not specified;
- the core Q&A is unclear;
- the project has not passed Go / No-Go Evaluation;
- the user only wants to debug code;
- the task is result interpretation rather than experiment design;
- the task is pure theoretical proof.

If the method or contribution claim is unclear, return to Method Specification or Contribution Design.

---

## Inputs

This workflow should use the following materials.

### 1. Contribution Design

Source:

- `reports/02_contribution-design.md`

Use it to understand:

- unified core Q&A;
- main contribution;
- Significancy, Theorization, and Generalization diagnosis;
- evidence-claim map;
- required next evidence;
- MineProof needs.

### 2. Go / No-Go Report

Source:

- `reports/03_go-no-go-report.md`

Use it to understand:

- current expected tier;
- realistic and best-case tier;
- evidence leverage;
- result that would make the project worth pushing;
- result that would stop the project;
- feasibility bottlenecks.

### 3. Reproduction Plan or Report

Sources:

- `reports/04_reproduction-plan.md`
- `reports/05_reproduction-report.md`

Use them to understand:

- baseline role;
- reproduction status;
- baseline behavior;
- reproduction limitations;
- claim-evidence updates;
- whether baseline reimplementation is needed.

### 4. Method Specification

Source:

- `reports/06_method-spec.md`

Use it to understand:

- proposed method;
- target object and output;
- novelty-bearing components;
- expected mechanism of improvement;
- baseline failure mode;
- fairness constraints;
- beyond-anchor design requirements;
- MineProof needs;
- experiment implications.

### 5. Available Data and Code

Use available project files, datasets, scripts, notebooks, and code repositories to check:

- data availability;
- baseline availability;
- metric availability;
- computational constraints;
- feasibility of experiment execution.

---

## Interaction Policy

Do not ask the user to manually complete the full experiment-plan template.

Instead:

1. Draft the experiment plan from available artifacts.
2. Mark uncertain items as `Unclear`, `Needs user decision`, `Evidence pending`, or `Execution pending`.
3. Ask at most three high-impact clarification questions if they affect experiment feasibility, claim support, or project direction.
4. Do not run experiments unless separately approved.
5. Do not design experiments that are unrelated to contribution claims.
6. Do not add many low-value experiments merely to make the project look complete.
7. Present experiment design options when cost, contribution value, or evidence leverage differs.
8. If an experiment is expensive but low-leverage, recommend skipping or postponing it.

---

## Experiment Design Principles

### 1. Claim-Driven Design

Each experiment must support, weaken, or test a specific claim.

Use the structure:

Claim → Experiment → Expected Pattern → Success Criterion → Risk

### 2. Mechanism Before Performance

At least one experiment should test the mechanism of improvement, not only report aggregate performance.

Performance improvement without mechanism is weak evidence.

### 3. Fair Baseline Comparison

Baseline and proposed method must be compared under fair conditions.

Check:

- same data split;
- same available information;
- same preprocessing;
- same evaluation metric;
- same tuning budget;
- same runtime or computational budget when relevant;
- same access to labels, feedback, or private information.

### 4. Beyond-Anchor Alignment

Experiments should reflect the beyond-anchor directions selected in Method Specification.

If the contribution depends on a new mechanism, setting, metric, or data object not present in the anchor paper, the experiment plan must explicitly include it or explain why it is postponed.

### 5. Numerical and Dataset Experiments Have Different Roles

Numerical experiments usually test mechanism, assumptions, and controlled regimes.

Dataset experiments usually test real-world relevance, external validity, and practical usefulness.

Do not substitute one for the other without justification.

### 6. Negative Results Matter

The plan should state what would count as failure, contradiction, or boundary condition before execution.

### 7. No Cherry-Picking

The plan should define result reporting rules before execution.

Do not report only favorable datasets, seeds, metrics, or regimes.

---

## Experiment Types

The assistant may design several experiment types, but each must have a specific purpose.

### 1. Numerical Experiment

Use numerical experiments to test mechanism under controlled conditions.

Typical purposes:

- validate the expected mechanism;
- test bias, variance, regret, error, or recovery;
- control sparsity, noise, signal strength, rank, dependence, nonstationarity, or misspecification;
- identify boundary conditions;
- compare against baselines under known DGP.

### 2. Synthetic Experiment

Use synthetic data when the true data-generating process must be controlled.

Typical purposes:

- verify identification or recovery;
- test known ground truth;
- test sensitivity to assumptions;
- test failure regimes;
- validate theory or MineProof conjectures.

### 3. Dataset Experiment

Use real datasets to test practical relevance.

Typical purposes:

- validate real-world applicability;
- compare methods under realistic noise and missingness;
- evaluate prediction, ranking, inference, stability, interpretability, or decision value;
- support Significancy and external validity.

### 4. Benchmark Experiment

Use public benchmarks to compare against standard methods.

Typical purposes:

- establish comparability;
- show method performance on recognizable tasks;
- support reproducibility;
- reduce dependence on private data.

### 5. Ablation Study

Use ablation to identify whether novelty-bearing components actually matter.

Typical purposes:

- test whether the core module drives improvement;
- separate main contribution from auxiliary engineering;
- detect whether a borrowed component explains the result.

### 6. Robustness Check

Use robustness checks to test whether results survive alternative settings.

Typical purposes:

- alternative parameters;
- alternative metrics;
- alternative splits;
- alternative baselines;
- alternative preprocessing;
- alternative model assumptions.

### 7. Sensitivity Analysis

Use sensitivity analysis to understand how results change with key parameters.

Typical purposes:

- sample size;
- sparsity level;
- noise level;
- signal strength;
- rank;
- dimension;
- treatment effect heterogeneity;
- feedback delay;
- budget level.

### 8. Placebo or Falsification Test

Use placebo or falsification tests to detect spurious evidence.

Typical purposes:

- rule out data leakage;
- test whether effects appear where they should not;
- check whether the method exploits invalid signals.

### 9. Field or Quasi-Field Experiment

Use this only if available and relevant.

Typical purposes:

- validate real operational impact;
- test external validity;
- support UTD24-oriented claims.

---

## Procedure

### Step 1: Restate the Experimental Goal

Start from the contribution design and method specification.

Answer:

- What core Q&A does the experiment support?
- Which contribution claim is being tested?
- What mechanism or real-world value must be validated?
- What beyond-anchor direction, if any, is being tested?
- What result would make the project worth pushing?
- What result would stop or downgrade the project?

Output:

- Core Q&A:
- Claim tested:
- Method tested:
- Mechanism tested:
- Beyond-anchor direction tested:
- Result that would support the project:
- Result that would weaken the project:

---

### Step 2: Build the Claim-Experiment Map

Map each claim to required experiments.

Use a table:

| Claim | Required Experiment | Evidence Type | Priority | Current Status |
|---|---|---|---|---|
|  |  | Numerical / Synthetic / Dataset / Benchmark / Ablation / Robustness / Sensitivity / MineProof | High / Medium / Low | Planned / Pending / Not needed / Unclear |

Ask:

- Which claims require numerical evidence?
- Which claims require dataset evidence?
- Which claims require ablation?
- Which claims require robustness or sensitivity?
- Which claims require MineProof instead of experiments?
- Which claims currently have no feasible evidence path?

---

### Step 3: Select Experiment Set

Select a minimal but sufficient experiment set.

Avoid designing too many experiments.

Classify each experiment as:

- Essential;
- Recommended;
- Optional;
- Not worth running;
- Unclear.

Use the following logic:

### Essential

The experiment is necessary to support the main contribution claim.

### Recommended

The experiment would significantly strengthen the paper but is not strictly necessary.

### Optional

The experiment is useful but low priority.

### Not Worth Running

The experiment has low evidence value relative to cost.

### Unclear

The experiment requires more information before planning.

Output:

- Essential experiments:
- Recommended experiments:
- Optional experiments:
- Experiments to skip:
- Reason:

---

### Step 4: Design Numerical or Synthetic Experiments

If numerical or synthetic experiments are needed, specify the controlled design.

Answer:

- What DGP or simulated environment is used?
- What ground truth is known?
- Which parameters are varied?
- Which regimes are critical?
- Which baseline failure mode is tested?
- Which method mechanism is tested?
- What metrics are reported?
- What success pattern is expected?
- What result would contradict the mechanism?

Typical controlled dimensions include:

- sample size;
- dimension;
- sparsity;
- rank;
- signal strength;
- noise level;
- missingness;
- censoring;
- selection bias;
- endogeneity;
- nonstationarity;
- dependence;
- treatment heterogeneity;
- feedback delay;
- budget level;
- model misspecification.

Output:

- Numerical experiment name:
- Purpose:
- DGP:
- Ground truth:
- Parameters varied:
- Regimes:
- Baselines:
- Metrics:
- Expected pattern:
- Failure pattern:
- Claim supported:

---

### Step 5: Design Dataset Experiments

If dataset experiments are needed, specify the real-data evaluation design.

Answer:

- What dataset is used?
- Is it public, private, proprietary, or constructed?
- What is the unit of observation?
- What is the train/test split?
- What time window is used?
- What variables are required?
- What preprocessing is needed?
- Which baselines are compared?
- Which metrics are reported?
- What claim does the dataset experiment support?
- What external validity does it provide?
- What cannot be concluded from this dataset?

Output:

- Dataset experiment name:
- Dataset:
- Data source:
- Unit of observation:
- Split design:
- Baselines:
- Metrics:
- Expected pattern:
- External validity:
- Limitations:
- Claim supported:

---

### Step 6: Design Beyond-Anchor Experiments

Use Section 10 of `reports/06_method-spec.md`.

For each selected beyond-anchor direction, design a corresponding experiment.

Ask:

- What does the anchor paper fail to capture?
- What new mechanism, setting, metric, theory, or data object is being tested?
- Why is this beyond-anchor experiment necessary?
- Does it strengthen Significancy, Theorization, or Generalization?
- Does it raise journal-tier upside?
- What cost does it add?
- What would count as success?
- What would count as failure?

Output:

| Beyond-Anchor Direction | Experiment | Value Added | Cost | Success Criterion | Keep / Revise / Drop |
|---|---|---|---|---|---|
|  |  | Significancy / Theorization / Generalization / Tier upside | High / Medium / Low |  |  |

---

### Step 7: Design Ablation Studies

For each novelty-bearing component, decide whether ablation is needed.

Ask:

- Which component is claimed as novel?
- What happens if the component is removed?
- What happens if it is replaced with a standard alternative?
- Does ablation isolate the mechanism?
- Does ablation test whether improvement comes from the claimed contribution?

Output:

| Component | Ablation Design | Expected Result | Claim Tested | Priority |
|---|---|---|---|---|
|  |  |  |  | High / Medium / Low |

---

### Step 8: Design Robustness and Sensitivity Checks

Design checks for generalization and boundary conditions.

Ask:

- Which assumptions need robustness checks?
- Which parameters need sensitivity analysis?
- Which metrics should be varied?
- Which baselines should be varied?
- Which data splits should be varied?
- What failure regimes should be tested?

Output:

| Check | Type | Purpose | Expected Result | Claim Supported |
|---|---|---|---|---|
|  | Robustness / Sensitivity |  |  |  |

---

### Step 9: Define Baselines and Fairness Protocol

Specify all baselines and fairness rules.

For each baseline, record:

- why it is included;
- whether it is reproduced, reimplemented, or newly implemented;
- whether it uses the same information as the proposed method;
- whether tuning budget is comparable;
- whether metric computation is identical.

Output:

| Baseline | Role | Source | Implementation Status | Fairness Risk |
|---|---|---|---|---|
|  |  | Reproduced / Reimplemented / Existing package / New implementation |  |  |

Also output:

- Shared preprocessing:
- Shared train/test split:
- Shared metric definition:
- Shared tuning budget:
- Shared random seed protocol:
- Remaining fairness concerns:

---

### Step 10: Define Metrics

Define metrics before execution.

Metrics may include:

- prediction accuracy;
- RMSE, MAE, log-loss, AUC;
- ranking metrics;
- regret;
- profit, cost, revenue, budget feasibility;
- statistical coverage;
- type I error;
- power;
- confidence interval length;
- recovery error;
- calibration;
- stability;
- runtime;
- memory use;
- interpretability score;
- external validity measure.

For each metric, record:

- definition;
- why it matters;
- which claim it supports;
- whether higher or lower is better;
- implementation risk.

Output:

| Metric | Definition | Direction | Claim Supported | Implementation Risk |
|---|---|---|---|---|
|  |  | Higher better / Lower better / Target range |  |  |

---

### Step 11: Define Success, Failure, and Stop Criteria

Define interpretation rules before execution.

For each experiment, specify:

- success criterion;
- partial success criterion;
- failure criterion;
- contradiction criterion;
- stop condition;
- rerun condition.

Output:

| Experiment | Success | Partial Success | Failure | Contradiction | Stop / Rerun Rule |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

Important:

Do not wait until after results are observed to define success.

---

### Step 12: Define Execution and Logging Plan

Specify what should be executed and saved.

Record:

- scripts to create;
- configs to create;
- datasets to use;
- random seeds;
- output paths;
- logs;
- tables;
- figures;
- runtime;
- error logs;
- environment files.

Use simple path suggestions without code fences.

Suggested output structure:

    outputs/
      experiment_name/
        configs/
        logs/
        tables/
        figures/
        metrics/
        checkpoints/

Output:

- Scripts:
- Configs:
- Output paths:
- Logging requirements:
- Environment requirements:
- Reproducibility requirements:

---

### Step 13: Identify Risks and Fallbacks

Identify experiment risks before execution.

Common risks include:

- data unavailable;
- baseline unfair;
- metric invalid;
- DGP unrealistic;
- result too sensitive;
- runtime too high;
- implementation too complex;
- private data cannot be disclosed;
- no effect found;
- proposed method underperforms;
- result contradicts theory;
- result supports performance but not mechanism.

For each risk, define fallback.

Output:

| Risk | Severity | Why It Matters | Fallback |
|---|---|---|---|
|  | High / Medium / Low |  |  |

---

### Step 14: Decide Whether Experiments Should Proceed

Before execution, make a readiness decision.

Choose one:

- Ready for execution;
- Conditional: fix issues before execution;
- Not ready: revise method specification;
- Not ready: revise contribution design;
- Not ready: search data or code;
- Not ready: return to Go / No-Go;
- Stop project.

Output:

- Experiment readiness decision:
- Reason:
- Conditions before execution:
- Human decision needed:

Do not execute experiments unless the user explicitly approves execution.

---

### Step 15: Generate Experiment Plan

Use:

- `templates/experiment-plan.md`

Generate:

- `reports/07_experiment-plan.md`

Then stop at a checkpoint.

---

## Output Requirements

The Experiment Plan must include:

- link to core Q&A and contribution claims;
- claim-experiment map;
- selected experiment set;
- numerical or synthetic experiment design, if needed;
- dataset experiment design, if needed;
- beyond-anchor experiment design, if needed;
- ablation design;
- robustness and sensitivity design;
- baseline and fairness protocol;
- metric definitions;
- success and failure criteria;
- execution and logging plan;
- risks and fallbacks;
- readiness decision.

The output must distinguish:

- essential experiments;
- recommended experiments;
- optional experiments;
- skipped experiments;
- evidence still pending;
- claims that require MineProof rather than experiments.

---

## Common Failure Modes

Avoid the following:

1. Designing experiments not tied to contribution claims.
2. Adding many experiments without evidence value.
3. Treating performance improvement as sufficient evidence.
4. Designing dataset experiments without mechanism interpretation.
5. Designing simulations without clear DGP or ground truth.
6. Ignoring beyond-anchor directions selected in Method Specification.
7. Ignoring fairness constraints for baselines.
8. Using different preprocessing or metrics across methods.
9. Defining success only after seeing results.
10. Ignoring ablation of novelty-bearing components.
11. Ignoring robustness and sensitivity.
12. Treating one private dataset as generalization.
13. Designing experiments that cannot be executed.
14. Proceeding to execution without user approval.
15. Hiding expected failure or stop criteria.

---

## Checkpoint

Before moving forward, confirm:

- Is every experiment linked to a claim?
- Are essential experiments distinguished from optional ones?
- Are numerical or synthetic experiments specified if needed?
- Are dataset experiments specified if needed?
- Are beyond-anchor experiments specified if needed?
- Are ablations designed for novelty-bearing components?
- Are robustness and sensitivity checks defined?
- Are baselines and fairness rules defined?
- Are metrics defined before execution?
- Are success, failure, contradiction, and stop criteria defined?
- Are execution and logging requirements specified?
- Are risks and fallbacks documented?
- Has a readiness decision been made?
- Has the user approved experiment execution?