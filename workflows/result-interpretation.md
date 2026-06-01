# Workflow: Result Interpretation

## Purpose

This workflow guides the assistant through interpreting numerical, simulation, dataset, benchmark, ablation, robustness, or field-experiment results under `utd24-stat4-methods`.

It should be used after experiments have been designed and executed, but before Claim-Evidence Audit and Paper-Ready Packaging.

The goal is not to immediately turn experimental results into paper claims. The goal is to understand what the results actually show, what they do not show, why they occurred, and how they affect the project's contribution design.

Result Interpretation should answer:

- Were the experiments executed validly?
- What are the main results?
- Are the results consistent with the expected mechanism in the Method Specification?
- Do the results support, weaken, or contradict the contribution claims?
- Are the results merely performance improvements, or do they reveal a mechanism?
- Do the results support Significancy, Theorization, and Generalization?
- Are there unexpected findings, failure cases, or boundary conditions?
- What additional experiments, revisions, or audits are needed?

The expected output is:

- `reports/08_result-interpretation-report.md`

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
- Experiment Execution.

It should be used before:

- Claim-Evidence Audit,
- Paper-Ready Packaging,
- final paper writing.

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

Experimental results are not automatically contributions.

The assistant must first interpret what the results show and what they do not show before converting them into paper claims.

Do not write:

- “The method works.”
- “The proposed method outperforms baselines.”
- “The results support the contribution.”

Instead write:

- “The proposed method improves RMSE in sparse regimes, but the advantage disappears in dense regimes.”
- “The result supports the sparsity mechanism but does not yet support generalization to real platform data.”
- “The ablation suggests that the new weighting module is responsible for most of the gain.”
- “The result is consistent with the expected mechanism, but a robustness check is needed before the claim can be stated strongly.”
- “The result contradicts the expected mechanism and requires method revision or claim downgrade.”

---

## When to Use

Use this workflow when:

- numerical experiments have been executed;
- simulation results are available;
- public or private dataset experiments are available;
- benchmark comparisons have been run;
- ablation or robustness results are available;
- a field experiment or quasi-experiment result is available;
- the user wants to understand whether experimental results support the project.

Do not use this workflow when:

- experiments have not yet been executed;
- the user only wants to design experiments;
- the user asks only for code debugging;
- the user asks for a final paper contribution statement before results are interpreted;
- the task is a formal proof audit, which should be handled by MineProof.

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
- claims that experiments were meant to support.

### 2. Go / No-Go Report

Source:

- `reports/03_go-no-go-report.md`

Use it to understand:

- project tier diagnosis;
- evidence leverage;
- result that would make the project worth pushing;
- result that would stop the project;
- major risks.

### 3. Reproduction Report

Source:

- `reports/05_reproduction-report.md`

Use it to understand:

- baseline status;
- reproduction success or failure;
- baseline behavior;
- deviations from original results;
- claim-evidence updates from reproduction.

### 4. Method Specification

Source:

- `reports/06_method-spec.md`

Use it to understand:

- proposed method;
- target object;
- mechanism of improvement;
- novelty-bearing components;
- baseline failure mode;
- beyond-anchor design requirements;
- fairness constraints;
- theory and MineProof needs;
- experiment implications.

### 5. Experiment Plan

Source:

- `reports/07_experiment-plan.md`

Use it to understand:

- experiment purpose;
- hypotheses or claims tested;
- datasets or DGPs;
- baselines;
- metrics;
- ablations;
- robustness checks;
- expected patterns;
- success criteria.

### 6. Experiment Outputs

Use available outputs such as:

- result tables;
- figures;
- metric logs;
- raw outputs;
- processed outputs;
- experiment configs;
- random seeds;
- runtime logs;
- error logs;
- notebooks;
- scripts;
- dataset versions.

---

## Interaction Policy

Do not ask the user to manually complete the full result-interpretation template.

Instead:

1. Read available experiment outputs and prior artifacts.
2. Draft a result interpretation report.
3. Mark uncertain items as `Unclear`, `Needs user decision`, `Evidence pending`, or `Additional experiment needed`.
4. Do not overclaim from positive results.
5. Do not hide negative, weak, unstable, or contradictory results.
6. Ask at most three clarification questions if they affect interpretation or next-stage decisions.
7. Do not proceed to Claim-Evidence Audit until execution validity and result interpretation are sufficiently clear.
8. If results are invalid, incomplete, or unfair, recommend rerunning or revising experiments before claim audit.

---

## Result Interpretation Principles

### 1. Execution Validity Before Interpretation

Before interpreting results, check whether the experiment was executed correctly.

Invalid execution cannot support contribution claims.

### 2. Description Before Explanation

First describe what happened. Then explain why it may have happened.

Do not jump from a result table directly to a contribution claim.

### 3. Mechanism Before Performance

Performance improvement alone is not enough.

The assistant should ask whether the result supports the expected mechanism from the Method Specification.

### 4. Claim Discipline

A result may support one claim but not another.

For example, simulation may support a mechanism but not external validity. A private dataset may support real-world relevance but not statistical validity.

### 5. Negative Results Are Informative

Failures, weak results, and boundary cases should be interpreted rather than ignored.

They may suggest:

- method revision;
- claim downgrade;
- new robustness checks;
- boundary conditions;
- theory patches;
- project stopping.

### 6. Beyond-Anchor Interpretation

If the experiment was designed to go beyond the anchor paper, interpret whether the new mechanism, setting, metric, or data regime actually adds contribution value.

Ask whether the beyond-anchor direction strengthens Significancy, Theorization, Generalization, or journal-tier upside.

---

## Procedure

### Step 1: Summarize the Experiment Context

Identify what experiment was run and why.

Answer:

- What experiment was executed?
- Which method specification did it test?
- Which contribution claim did it target?
- Which dataset, simulation DGP, or benchmark was used?
- Which baselines were included?
- Which metrics were reported?
- What was the expected pattern?

Output:

- Experiment name:
- Experiment type:
- Method tested:
- Claim tested:
- Dataset or DGP:
- Baselines:
- Metrics:
- Expected pattern:
- Actual output files:

---

### Step 2: Check Execution Validity

Before interpreting results, assess whether the experiment is valid.

Check:

- code version;
- data version;
- method implementation version;
- baseline implementation status;
- train/test split;
- preprocessing;
- metric definitions;
- random seeds;
- tuning budget;
- computational budget;
- failed runs;
- missing outputs;
- data leakage;
- unfair information advantage;
- deviations from experiment plan.

Use the following validity labels:

- Valid
- Mostly valid with minor deviations
- Partially valid
- Invalid
- Unclear

Output:

- Execution validity:
- Deviations from experiment plan:
- Data leakage risk:
- Baseline fairness risk:
- Metric validity risk:
- Missing or failed runs:
- Can results be interpreted?
- If not, what must be fixed?

If execution is invalid, stop and recommend rerun, correction, or experiment redesign.

---

### Step 3: Describe the Main Results

Describe results before explaining them.

Answer:

- What are the main numerical results?
- Which method performs best?
- Under what regimes does the proposed method improve?
- Under what regimes does it not improve?
- What is the magnitude of the improvement?
- Is the result stable across seeds, datasets, or parameter settings?
- Are confidence intervals, standard errors, or variability measures available?
- Are there surprising patterns?

Output:

- Main result:
- Direction:
- Magnitude:
- Stability:
- Regimes where proposed method works:
- Regimes where proposed method does not work:
- Unexpected patterns:
- Result tables / figures:

---

### Step 4: Compare Results Against Expected Mechanism

Compare observed results with the mechanism stated in `reports/06_method-spec.md`.

Ask:

- What mechanism was expected?
- Does the observed pattern match the mechanism?
- Is the improvement strongest where the mechanism predicts it should be?
- Does the method fail where the mechanism predicts difficulty?
- Does the result suggest a different mechanism?
- Does the result look like tuning advantage rather than true mechanism?
- Does the mechanism require additional ablation or theory?

Use the following match labels:

- Match
- Partial match
- Mismatch
- Unclear

Output:

- Expected mechanism:
- Observed pattern:
- Mechanism match:
- Explanation:
- Alternative mechanism:
- Additional evidence needed:

---

### Step 5: Analyze Baseline Failure Modes

Identify whether and why baselines fail.

Ask:

- Which baseline fails?
- Under what regime does it fail?
- Does the failure match the baseline failure mode in the Method Specification?
- Is the baseline failure meaningful or artificial?
- Is the baseline implementation fair?
- Does the failure support the proposed method's mechanism?
- Does the baseline failure suggest a new boundary condition?

Output:

- Baseline failure mode observed:
- Regime where failure occurs:
- Why baseline fails:
- Whether failure is meaningful:
- Whether this supports our mechanism:
- Baseline fairness concern:
- Follow-up needed:

---

### Step 6: Interpret Ablation Results

If ablations are available, interpret which components matter.

Ask:

- Which component contributes most to performance or validity?
- Does removing the novelty-bearing component weaken results?
- Are auxiliary components driving results instead of the claimed novelty?
- Does ablation support the mechanism?
- Does any component appear unnecessary?
- Does ablation suggest method simplification?

Output:

- Key ablation result:
- Component that matters:
- Component that does not matter:
- Does ablation support novelty claim?
- Does method need simplification?
- Additional ablation needed:

---

### Step 7: Interpret Robustness and Sensitivity Results

If robustness or sensitivity results are available, interpret generality.

Ask:

- Are results stable across parameter changes?
- Are results stable across datasets, time periods, categories, markets, or populations?
- Are results stable across alternative metrics?
- Are results stable across baseline variants?
- Which assumptions are fragile?
- Which parameter regimes reveal failure?
- Do robustness results support Generalization?

Output:

- Robustness result:
- Sensitivity result:
- Stable regimes:
- Fragile regimes:
- Boundary conditions:
- Generalization implication:
- Additional robustness needed:

---

### Step 8: Interpret Beyond-Anchor Results

If the experiment was designed to go beyond the anchor paper, evaluate whether the beyond-anchor design added value.

Ask:

- Which beyond-anchor direction was tested?
- Was it a mechanism extension, setting extension, evaluation extension, theory extension, or data/measurement extension?
- Did it reveal something the anchor paper's original design could not show?
- Did it strengthen Significancy, Theorization, or Generalization?
- Did it increase the project's journal-tier upside?
- Was the added complexity justified by the result?
- Should the beyond-anchor direction be kept, revised, or dropped?

Output:

- Beyond-anchor direction tested:
- What it revealed:
- Contribution value:
- Cost-benefit judgment:
- Keep / revise / drop:
- Implication for experiment design:
- Implication for contribution claims:

---

### Step 9: Identify Unexpected Results

Interpret results that were surprising, contradictory, or not predicted.

Ask:

- Which result was unexpected?
- Is it positive or negative?
- Could it be caused by implementation, data, metric, or randomness?
- Does it suggest a new mechanism?
- Does it contradict the contribution hypothesis?
- Does it require rerun or additional diagnostics?
- Could it become a counter-intuitive insight?

Output:

- Unexpected result:
- Type: positive / negative / contradictory / unclear
- Possible explanation:
- Threat to project:
- Potential insight:
- Follow-up experiment needed:

---

### Step 10: Identify Failure Cases and Boundary Conditions

Identify where the proposed method does not work.

Ask:

- Under what conditions does the method fail?
- Is failure expected or unexpected?
- Is failure due to data, model assumptions, baseline strength, missing component, or implementation?
- Is the failure acceptable given the contribution claim?
- Does the failure define a boundary condition?
- Can failure be theorized?
- Does it require a patch to the method?
- Does it require claim downgrade?

Output:

- Failure case:
- Boundary condition:
- Explanation:
- Acceptable or not:
- Need for method patch:
- Need for theory patch:
- Claim downgrade needed:

---

### Step 11: Evaluate Contribution Implications

Interpret results through the three contribution dimensions.

### 11.1 Significancy Implication

Ask:

- Do results show that the problem matters?
- Do results show meaningful improvement in profit, cost, efficiency, statistical validity, decision quality, or another target?
- Do results show that intuitive or existing approaches cause loss?
- Do results reveal a valuable counter-intuitive pattern?

Output:

- Significancy implication:
- Strengthened / weakened / unchanged:
- Evidence still needed:

### 11.2 Theorization Implication

Ask:

- Do results support the proposed mechanism?
- Do results reveal a formalizable pattern?
- Do results suggest a theorem, bound, or structural explanation?
- Do results require MineProof support?
- Do results contradict expected theory?

Output:

- Theorization implication:
- Strengthened / weakened / unchanged:
- MineProof need:
- Evidence still needed:

### 11.3 Generalization Implication

Ask:

- Do results hold across settings?
- Do robustness or sensitivity checks support generality?
- Are boundary conditions clear?
- Are additional datasets or regimes needed?
- Do failure cases define the limits of the contribution?

Output:

- Generalization implication:
- Strengthened / weakened / unchanged:
- Evidence still needed:

---

### Step 12: Update Claims

Update the contribution claims based on the results.

Use the following status labels:

- Strengthened
- Partially strengthened
- Still pending
- Weakened
- Contradicted
- Should be downgraded
- New claim suggested

Use a table:

| Claim | Related Result | Interpretation | Updated Status | Required Next Evidence |
|---|---|---|---|---|
|  |  |  |  |  |

Ask:

- Which claims are strengthened?
- Which claims remain pending?
- Which claims are weakened?
- Which claims are contradicted?
- Which claims should be downgraded?
- Did results suggest a new claim?
- Should any claim be removed?

---

### Step 13: Recommend Next Action

Based on result interpretation, recommend the next stage.

Possible next actions include:

- rerun experiments due to execution validity issues;
- run additional numerical experiments;
- run additional dataset experiments;
- add ablation;
- add robustness or sensitivity checks;
- revise method specification;
- revise contribution design;
- prepare MineProof handoff;
- proceed to Claim-Evidence Audit;
- return to Go / No-Go Evaluation;
- stop project.

Output:

- Recommended next action:
- Reason:
- Required artifact:
- Human decision needed:

Do not proceed to Claim-Evidence Audit unless the results are sufficiently interpretable.

---

### Step 14: Generate Result Interpretation Report

Use:

- `templates/result-interpretation-report.md`

Generate:

- `reports/08_result-interpretation-report.md`

The report should be written as an interpretation of evidence, not as a paper-ready contribution claim.

---

### Step 15: Stop at Checkpoint

After generating the result interpretation report, stop.

Do not proceed automatically to Claim-Evidence Audit.

Ask whether the researcher wants to:

- run more experiments,
- revise the method,
- revise the contribution,
- hand off theory to MineProof,
- or proceed to Claim-Evidence Audit.

---

## Output Requirements

The Result Interpretation Report must include:

- experiment context;
- execution validity check;
- main result description;
- comparison with expected mechanism;
- baseline failure analysis;
- ablation interpretation, if applicable;
- robustness and sensitivity interpretation, if applicable;
- beyond-anchor result interpretation, if applicable;
- unexpected results;
- failure cases and boundary conditions;
- contribution implications;
- claim update;
- recommended next action;
- checkpoint decision.

The report must distinguish:

- observed results;
- assistant interpretation;
- unsupported claims;
- failure cases;
- evidence still needed;
- claims that should be downgraded;
- claims ready for audit.

---

## Common Failure Modes

Avoid the following:

1. Turning experimental results directly into paper claims.
2. Ignoring execution validity.
3. Ignoring failed runs.
4. Ignoring data leakage or unfair comparison.
5. Reporting only favorable results.
6. Treating performance improvement as mechanism evidence.
7. Treating one dataset as generalization.
8. Ignoring ablation results that weaken the novelty claim.
9. Ignoring robustness failures.
10. Treating beyond-anchor experiments as valuable just because they are new.
11. Failing to distinguish result description from result interpretation.
12. Failing to update the evidence-claim map.
13. Refusing to downgrade claims when results are weak.
14. Ignoring boundary conditions.
15. Proceeding to Claim-Evidence Audit before results are interpretable.
16. Proceeding to paper writing before audit.

---

## Checkpoint

Before moving forward, confirm:

- Was the experiment executed validly?
- Are the main results described clearly?
- Are results compared against the expected mechanism?
- Are baseline failure modes interpreted?
- Are ablation, robustness, and sensitivity results interpreted if available?
- Are beyond-anchor results interpreted if available?
- Are unexpected results and failure cases recorded?
- Are implications for Significancy, Theorization, and Generalization stated?
- Are claims updated based on evidence?
- Is the recommended next action clear?
- Has the researcher approved moving to Claim-Evidence Audit?