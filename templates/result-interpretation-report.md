# Result Interpretation Report

## 0. Metadata

- Project name:
- Date:
- Current stage: Result Interpretation
- Status: Draft / Revised / Approved
- Based on:
  - Contribution Design:
  - Go / No-Go Report:
  - Reproduction Report:
  - Method Specification:
  - Experiment Plan:
  - Experiment Outputs:
  - Result Interpretation Workflow:
- Main user decision needed:

---

## 1. Experiment Context

### 1.1 Experiment Name

- 

### 1.2 Experiment Type

Mark all that apply:

- [ ] Numerical experiment
- [ ] Synthetic experiment
- [ ] Dataset experiment
- [ ] Benchmark experiment
- [ ] Ablation study
- [ ] Robustness check
- [ ] Sensitivity analysis
- [ ] Placebo / falsification test
- [ ] Field / quasi-field experiment
- [ ] Beyond-anchor experiment
- [ ] Other:

### 1.3 Method Tested

- Proposed method:
- Method version:
- Implementation version:
- Related method specification:

### 1.4 Claim Tested

| Claim ID | Claim | Evidence Expected |
|---|---|---|
|  |  |  |

### 1.5 Dataset, DGP, or Benchmark

- Dataset / DGP / benchmark:
- Public / private / synthetic / constructed:
- Unit of observation:
- Time period, if relevant:
- Sample size:
- Key variables:

### 1.6 Baselines

| Baseline | Role | Implementation Status |
|---|---|---|
|  |  |  |

### 1.7 Metrics

| Metric | Definition | Direction | Claim Supported |
|---|---|---|---|
|  |  | Higher better / Lower better / Target range |  |

### 1.8 Expected Pattern Before Execution

- 

### 1.9 Actual Output Files

| Output Type | Path | Notes |
|---|---|---|
| Tables |  |  |
| Figures |  |  |
| Metrics |  |  |
| Logs |  |  |
| Configs |  |  |
| Other |  |  |

---

## 2. Execution Validity Check

Before interpreting results, check whether the experiment was executed validly.

### 2.1 Execution Validity Rating

Choose one:

- [ ] Valid
- [ ] Mostly valid with minor deviations
- [ ] Partially valid
- [ ] Invalid
- [ ] Unclear

### 2.2 Code and Implementation

- Code version:
- Method implementation version:
- Baseline implementation version:
- Commit hash or snapshot:
- Main scripts:

### 2.3 Data Validity

- Data version:
- Train/test split:
- Validation split:
- Preprocessing:
- Missing data handling:
- Leakage prevention:

### 2.4 Metric Validity

- Metrics match experiment plan?
  - [ ] Yes
  - [ ] No
  - [ ] Partially
  - [ ] Unclear
- Metric deviations:

### 2.5 Fairness Check

| Fairness Item | Status | Notes |
|---|---|---|
| Same train/test split | Yes / No / Partial / Unclear |  |
| Same available information | Yes / No / Partial / Unclear |  |
| Same preprocessing | Yes / No / Partial / Unclear |  |
| Same metric definition | Yes / No / Partial / Unclear |  |
| Same tuning budget | Yes / No / Partial / Unclear |  |
| Same random seed protocol | Yes / No / Partial / Unclear |  |
| Same computational budget | Yes / No / Partial / Unclear |  |
| Same access to labels or feedback | Yes / No / Partial / Unclear |  |

### 2.6 Failed or Missing Runs

| Run | Status | Reason | Impact |
|---|---|---|---|
|  | Pass / Fail / Missing / Partial |  |  |

### 2.7 Deviations from Experiment Plan

| Planned Item | Actual Execution | Reason for Deviation | Impact |
|---|---|---|---|
|  |  |  |  |

### 2.8 Can Results Be Interpreted?

- [ ] Yes
- [ ] Yes, with caveats
- [ ] No
- [ ] Unclear

Reason:

- 

### 2.9 Required Fixes Before Interpretation

- 

---

## 3. Main Results

### 3.1 Main Result Summary

Describe the result before explaining it.

- 

### 3.2 Direction of Results

- Proposed method performs better than baselines:
  - [ ] Yes
  - [ ] No
  - [ ] Partially
  - [ ] Unclear

Explanation:

- 

### 3.3 Result Magnitude

| Metric | Proposed Method | Best Baseline | Difference | Relative Difference | Notes |
|---|---:|---:|---:|---:|---|
|  |  |  |  |  |  |

### 3.4 Stability

| Stability Dimension | Result | Notes |
|---|---|---|
| Across random seeds | Stable / Unstable / Unclear |  |
| Across datasets | Stable / Unstable / Unclear |  |
| Across parameter settings | Stable / Unstable / Unclear |  |
| Across metrics | Stable / Unstable / Unclear |  |
| Across baselines | Stable / Unstable / Unclear |  |

### 3.5 Regimes Where Proposed Method Works

- 

### 3.6 Regimes Where Proposed Method Does Not Work

- 

### 3.7 Main Tables and Figures

| Table / Figure | Main Message | Path |
|---|---|---|
|  |  |  |

### 3.8 Initial Interpretation

- 

---

## 4. Comparison Against Expected Mechanism

### 4.1 Expected Mechanism from Method Specification

- 

### 4.2 Observed Pattern

- 

### 4.3 Mechanism Match

Choose one:

- [ ] Match
- [ ] Partial match
- [ ] Mismatch
- [ ] Unclear

### 4.4 Explanation

- 

### 4.5 Alternative Mechanism

Could another mechanism explain the result?

- [ ] Yes
- [ ] No
- [ ] Unclear

If yes:

- Alternative mechanism:
- How to test it:

### 4.6 Is This More Than Performance Improvement?

- [ ] Yes
- [ ] No
- [ ] Partially
- [ ] Unclear

Explanation:

- 

### 4.7 Additional Evidence Needed

- 

---

## 5. Baseline Failure Analysis

### 5.1 Baseline Failure Mode Observed

- 

### 5.2 Baseline Failure Table

| Baseline | Failure Regime | Failure Pattern | Meaningful or Artificial? | Notes |
|---|---|---|---|---|
|  |  |  | Meaningful / Artificial / Unclear |  |

### 5.3 Does Baseline Failure Match Method Specification?

- [ ] Yes
- [ ] No
- [ ] Partially
- [ ] Unclear

Explanation:

- 

### 5.4 Does This Support the Proposed Mechanism?

- [ ] Yes
- [ ] No
- [ ] Partially
- [ ] Unclear

Reason:

- 

### 5.5 Baseline Fairness Concern

- 

### 5.6 Follow-Up Needed

- 

---

## 6. Ablation Interpretation

Complete this section if ablation results are available.

### 6.1 Key Ablation Result

- 

### 6.2 Ablation Table

| Component Removed or Replaced | Result Change | Interpretation | Supports Novelty Claim? |
|---|---|---|---|
|  |  |  | Yes / No / Partially / Unclear |

### 6.3 Component That Matters Most

- 

### 6.4 Component That Does Not Matter

- 

### 6.5 Does Ablation Support the Novelty-Bearing Component?

- [ ] Yes
- [ ] No
- [ ] Partially
- [ ] Unclear

Explanation:

- 

### 6.6 Does the Method Need Simplification?

- [ ] Yes
- [ ] No
- [ ] Unclear

Reason:

- 

### 6.7 Additional Ablation Needed

- 

---

## 7. Robustness and Sensitivity Interpretation

Complete this section if robustness or sensitivity results are available.

### 7.1 Robustness Result

- 

### 7.2 Sensitivity Result

- 

### 7.3 Robustness and Sensitivity Table

| Check | Result | Interpretation | Related Claim |
|---|---|---|---|
|  | Stable / Fragile / Mixed / Unclear |  |  |

### 7.4 Stable Regimes

- 

### 7.5 Fragile Regimes

- 

### 7.6 Boundary Conditions

- 

### 7.7 Generalization Implication

- 

### 7.8 Additional Robustness Needed

- 

---

## 8. Beyond-Anchor Result Interpretation

Complete this section if the experiment was designed to go beyond the anchor paper.

### 8.1 Beyond-Anchor Direction Tested

Mark all that apply:

- [ ] Mechanism extension
- [ ] Setting extension
- [ ] Evaluation extension
- [ ] Theory extension
- [ ] Data or measurement extension
- [ ] Other:

### 8.2 What the Anchor Paper Could Not Show

- 

### 8.3 What This Experiment Revealed

- 

### 8.4 Contribution Value

Mark all that apply:

- [ ] Strengthens Significancy
- [ ] Strengthens Theorization
- [ ] Strengthens Generalization
- [ ] Improves evidence leverage
- [ ] Raises journal-tier upside
- [ ] Reveals boundary condition
- [ ] Reveals failure case
- [ ] Does not add clear contribution value
- [ ] Unclear

Explanation:

- 

### 8.5 Cost-Benefit Judgment

- [ ] Worth keeping
- [ ] Revise
- [ ] Drop
- [ ] Unclear

Reason:

- 

### 8.6 Implication for Experiment Design

- 

### 8.7 Implication for Contribution Claims

- 

---

## 9. Unexpected Results

### 9.1 Unexpected Result Summary

- 

### 9.2 Unexpected Result Type

Choose one or more:

- [ ] Positive surprise
- [ ] Negative surprise
- [ ] Contradictory result
- [ ] Null result
- [ ] Unstable result
- [ ] Unclear result
- [ ] Other:

### 9.3 Possible Explanation

- 

### 9.4 Threat to Project

- [ ] Low
- [ ] Medium
- [ ] High
- [ ] Unclear

Reason:

- 

### 9.5 Potential Insight

Could the unexpected result become a useful insight?

- [ ] Yes
- [ ] No
- [ ] Unclear

Explanation:

- 

### 9.6 Follow-Up Experiment Needed

- 

---

## 10. Failure Cases and Boundary Conditions

### 10.1 Failure Case

- 

### 10.2 Boundary Condition

- 

### 10.3 Explanation

- 

### 10.4 Is Failure Acceptable Given the Contribution Claim?

- [ ] Yes
- [ ] No
- [ ] Partially
- [ ] Unclear

Reason:

- 

### 10.5 Need for Method Patch

- [ ] Yes
- [ ] No
- [ ] Unclear

Patch idea:

- 

### 10.6 Need for Theory Patch

- [ ] Yes
- [ ] No
- [ ] Unclear

MineProof implication:

- 

### 10.7 Need for Claim Downgrade

- [ ] Yes
- [ ] No
- [ ] Unclear

Claim to downgrade:

- 

---

## 11. Contribution Implications

## 11.1 Significancy Implication

### Does the result strengthen Significancy?

- [ ] Strengthened
- [ ] Weakened
- [ ] Unchanged
- [ ] Unclear

### Interpretation

- 

### Evidence Still Needed

- 

---

## 11.2 Theorization Implication

### Does the result strengthen Theorization?

- [ ] Strengthened
- [ ] Weakened
- [ ] Unchanged
- [ ] Unclear

### Interpretation

- 

### MineProof Need

- [ ] Yes
- [ ] No
- [ ] Unclear

### Evidence Still Needed

- 

---

## 11.3 Generalization Implication

### Does the result strengthen Generalization?

- [ ] Strengthened
- [ ] Weakened
- [ ] Unchanged
- [ ] Unclear

### Interpretation

- 

### Evidence Still Needed

- 

---

## 11.4 Overall Contribution Implication

- 

---

## 12. Claim Update

Use the following status labels:

- Strengthened
- Partially strengthened
- Still pending
- Weakened
- Contradicted
- Should be downgraded
- New claim suggested
- Should be removed

| Claim | Related Result | Interpretation | Updated Status | Required Next Evidence |
|---|---|---|---|---|
|  |  |  |  |  |

### 12.1 Claims Strengthened

- 

### 12.2 Claims Partially Strengthened

- 

### 12.3 Claims Still Pending

- 

### 12.4 Claims Weakened

- 

### 12.5 Claims Contradicted

- 

### 12.6 Claims That Should Be Downgraded

- 

### 12.7 New Claims Suggested

- 

### 12.8 Claims That Should Be Removed

- 

---

## 13. Recommended Next Action

Choose one:

- [ ] Rerun experiments due to execution validity issues
- [ ] Run additional numerical experiments
- [ ] Run additional dataset experiments
- [ ] Add ablation
- [ ] Add robustness or sensitivity checks
- [ ] Revise method specification
- [ ] Revise contribution design
- [ ] Prepare MineProof handoff
- [ ] Proceed to Claim-Evidence Audit
- [ ] Return to Go / No-Go Evaluation
- [ ] Stop project
- [ ] Other:

### Recommended Next Action

- 

### Reason

- 

### Required Artifact

- 

### Human Decision Needed

- 

---

## 14. Interpretation Readiness Gate

### 14.1 Are Results Ready for Claim-Evidence Audit?

Choose one:

- [ ] Yes
- [ ] Yes, with caveats
- [ ] No, additional experiments needed
- [ ] No, method or experiment design must be revised
- [ ] No, execution validity issue must be fixed
- [ ] Unclear

### 14.2 Reason

- 

### 14.3 Conditions Before Claim-Evidence Audit

1. 
2. 
3. 

### 14.4 Researcher Decision Needed

- 

---

## 15. Final Interpretation Statement

Write a concise interpretation statement.

Use one of the following styles.

For strong supportive results:

> The results support [claim] because [observed pattern] matches [expected mechanism]. The evidence is strongest in [regime] and remains limited by [limitation].

For partial support:

> The results partially support [claim]. They show [supportive evidence], but [missing evidence or failure case] prevents a stronger claim.

For weak or contradictory results:

> The results weaken or contradict [claim] because [observed pattern] does not match [expected mechanism]. The project should [revise method / downgrade claim / run diagnostics / return to Go-No-Go].

For unexpected insight:

> The unexpected result suggests [new mechanism or boundary condition]. It may become a useful insight if supported by [follow-up evidence].

### Draft

- 

---

## 16. Checkpoint

Before moving forward, confirm:

- [ ] Execution validity has been checked.
- [ ] Main results are described clearly.
- [ ] Results are compared against the expected mechanism.
- [ ] Baseline failure modes are interpreted.
- [ ] Ablation results are interpreted if available.
- [ ] Robustness and sensitivity results are interpreted if available.
- [ ] Beyond-anchor results are interpreted if available.
- [ ] Unexpected results are recorded.
- [ ] Failure cases and boundary conditions are recorded.
- [ ] Significancy implications are stated.
- [ ] Theorization implications are stated.
- [ ] Generalization implications are stated.
- [ ] Claims are updated based on evidence.
- [ ] Claims that require downgrade are identified.
- [ ] Recommended next action is selected.
- [ ] Readiness for Claim-Evidence Audit is assessed.
- [ ] The researcher has approved or selected the next stage.