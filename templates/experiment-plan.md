# Experiment Plan

## 0. Metadata

- Project name:
- Date:
- Current stage: Experiment Design
- Status: Draft / Revised / Approved
- Based on:
  - Contribution Design:
  - Go / No-Go Report:
  - Reproduction Plan:
  - Reproduction Report:
  - Method Specification:
  - Experiment Design Workflow:
- Main user decision needed:

---

## 1. Experiment Overview

### 1.1 Core Q&A

- Core question:
- Core answer:
- Boundary of knowledge to expand:
- Unified contribution lens:

### 1.2 Method Tested

- Proposed method:
- Method version:
- Baseline methods:
- Main mechanism tested:

### 1.3 Experiment Purpose

Mark all that apply:

- [ ] Validate mechanism
- [ ] Establish baseline comparison
- [ ] Test numerical performance
- [ ] Test recovery or estimation accuracy
- [ ] Test inference validity
- [ ] Test decision value
- [ ] Test robustness
- [ ] Test generalization
- [ ] Test beyond-anchor direction
- [ ] Identify failure cases
- [ ] Other:

Main purpose:

- 

### 1.4 Main Claims Tested

| Claim ID | Claim | Evidence Needed | Experiment Role |
|---|---|---|---|
| C1 |  |  |  |
| C2 |  |  |  |

---

## 2. Claim-Experiment Map

| Claim | Required Experiment | Evidence Type | Priority | Current Status |
|---|---|---|---|---|
|  |  | Numerical / Synthetic / Dataset / Benchmark / Ablation / Robustness / Sensitivity / MineProof | High / Medium / Low | Planned / Pending / Not needed / Unclear |

### 2.1 Claims Covered by This Plan

- 

### 2.2 Claims Not Covered by This Plan

| Claim | Why Not Covered | Needed Future Evidence |
|---|---|---|
|  |  |  |

### 2.3 Claims Requiring MineProof Rather Than Experiments

| Claim | Required Formal Result | MineProof Status |
|---|---|---|
|  |  | Pending / Not needed / Complete / Unclear |

---

## 3. Selected Experiment Set

| Experiment ID | Experiment Name | Type | Priority | Claim Supported | Status |
|---|---|---|---|---|---|
| E1 |  | Numerical / Synthetic / Dataset / Benchmark / Ablation / Robustness / Sensitivity / Placebo / Field | Essential / Recommended / Optional |  | Planned |
| E2 |  |  |  |  |  |

### 3.1 Essential Experiments

- 

### 3.2 Recommended Experiments

- 

### 3.3 Optional Experiments

- 

### 3.4 Experiments Explicitly Skipped

| Skipped Experiment | Reason | Risk |
|---|---|---|
|  |  |  |

---

## 4. Numerical or Synthetic Experiment Design

Complete this section if numerical or synthetic experiments are included.

### 4.1 Experiment Name

- 

### 4.2 Purpose

- 

### 4.3 DGP or Simulated Environment

Describe the data-generating process or simulated environment.

- 

### 4.4 Ground Truth

What is known in the simulation?

- 

### 4.5 Controlled Parameters

| Parameter | Meaning | Values / Range | Why It Matters |
|---|---|---|---|
|  |  |  |  |

### 4.6 Critical Regimes

Mark all that apply:

- [ ] Sparse regime
- [ ] Dense regime
- [ ] Low-noise regime
- [ ] High-noise regime
- [ ] Weak-signal regime
- [ ] Strong-signal regime
- [ ] Low-rank regime
- [ ] High-rank regime
- [ ] Low-dimensional regime
- [ ] High-dimensional regime
- [ ] Missing data regime
- [ ] Censored data regime
- [ ] Biased observation regime
- [ ] Endogenous regime
- [ ] Nonstationary regime
- [ ] Long-tail regime
- [ ] Model misspecification regime
- [ ] Other:

Notes:

- 

### 4.7 Baselines

| Baseline | Role | Expected Behavior |
|---|---|---|
|  |  |  |

### 4.8 Metrics

| Metric | Definition | Direction | Claim Supported |
|---|---|---|---|
|  |  | Higher better / Lower better / Target range |  |

### 4.9 Expected Pattern

- 

### 4.10 Failure or Contradiction Pattern

- 

### 4.11 Claim Supported

- 

---

## 5. Dataset Experiment Design

Complete this section if dataset experiments are included.

### 5.1 Experiment Name

- 

### 5.2 Dataset

- Dataset name:
- Public / private / proprietary / constructed:
- Source:
- Access status:
- Disclosure constraints:

### 5.3 Unit of Observation

- 

### 5.4 Data Structure

Mark all that apply:

- [ ] Cross-sectional
- [ ] Panel / longitudinal
- [ ] Time series
- [ ] Event sequence
- [ ] Network / graph
- [ ] Matrix
- [ ] Tensor
- [ ] Text / document corpus
- [ ] Multimodal
- [ ] Sequential decision data
- [ ] Partial feedback
- [ ] Missing / censored data
- [ ] High-dimensional data
- [ ] Sparse data
- [ ] Other:

### 5.5 Variables Required

| Variable | Meaning | Required? | Notes |
|---|---|---|---|
|  |  | Yes / No |  |

### 5.6 Split Design

- Train/test split:
- Validation split:
- Temporal split:
- Cross-validation:
- Leakage prevention:

### 5.7 Preprocessing

- 

### 5.8 Baselines

| Baseline | Role | Implementation Status | Fairness Risk |
|---|---|---|---|
|  |  |  |  |

### 5.9 Metrics

| Metric | Definition | Direction | Claim Supported |
|---|---|---|---|
|  |  | Higher better / Lower better / Target range |  |

### 5.10 Expected Pattern

- 

### 5.11 External Validity

What real-world or cross-setting relevance does this dataset provide?

- 

### 5.12 Limitations

What cannot be concluded from this dataset?

- 

### 5.13 Claim Supported

- 

---

## 6. Beyond-Anchor Experiment Design

Complete this section if Section 10 of `reports/06_method-spec.md` selected beyond-anchor directions.

| Beyond-Anchor Direction | Type | Experiment | Value Added | Cost | Success Criterion | Keep / Revise / Drop |
|---|---|---|---|---|---|---|
|  | Mechanism / Setting / Evaluation / Theory / Data |  | Significancy / Theorization / Generalization / Tier upside | High / Medium / Low |  |  |

### 6.1 What the Anchor Paper Did Not Capture

- 

### 6.2 What This Experiment Adds

- 

### 6.3 Contribution Value

Mark all that apply:

- [ ] Significancy
- [ ] Theorization
- [ ] Generalization
- [ ] Evidence leverage
- [ ] Journal-tier upside
- [ ] Other:

Explanation:

- 

### 6.4 Success Criterion

- 

### 6.5 Failure Criterion

- 

---

## 7. Ablation Design

| Component | Novelty Level | Ablation Design | Expected Result | Claim Tested | Priority |
|---|---|---|---|---|---|
|  | Core novelty / Supporting novelty / Borrowed / Implementation |  |  |  | High / Medium / Low |

### 7.1 Core Novelty Ablation

- 

### 7.2 Supporting Component Ablation

- 

### 7.3 What Ablation Would Falsify the Novelty Claim?

- 

---

## 8. Robustness and Sensitivity Design

| Check | Type | Purpose | Values / Alternatives | Expected Result | Claim Supported |
|---|---|---|---|---|---|
|  | Robustness / Sensitivity |  |  |  |  |

### 8.1 Key Robustness Checks

- 

### 8.2 Key Sensitivity Analyses

- 

### 8.3 Boundary Conditions to Identify

- 

### 8.4 Failure Regimes to Test

- 

---

## 9. Baseline and Fairness Protocol

### 9.1 Baseline List

| Baseline | Role | Source | Implementation Status | Fairness Risk |
|---|---|---|---|---|
|  |  | Reproduced / Reimplemented / Existing package / New implementation |  |  |

### 9.2 Shared Evaluation Conditions

Mark all that apply:

- [ ] Same train/test split
- [ ] Same available information
- [ ] Same preprocessing
- [ ] Same evaluation metric
- [ ] Same tuning budget
- [ ] Same random seed protocol
- [ ] Same time budget
- [ ] Same computational budget
- [ ] Same access to labels or feedback
- [ ] Same missingness / censoring handling
- [ ] Other:

### 9.3 Potential Unfair Advantages

| Potential Advantage | Why It Matters | Control |
|---|---|---|
|  |  |  |

### 9.4 Remaining Fairness Concerns

- 

---

## 10. Metric Definitions

Define all metrics before execution.

| Metric | Definition | Direction | Claim Supported | Implementation Risk |
|---|---|---|---|---|
|  |  | Higher better / Lower better / Target range |  |  |

### 10.1 Primary Metric

- 

### 10.2 Secondary Metrics

- 

### 10.3 Metrics Explicitly Not Used

| Metric Not Used | Reason |
|---|---|
|  |  |

---

## 11. Success, Failure, and Stop Criteria

Define interpretation rules before execution.

| Experiment | Success | Partial Success | Failure | Contradiction | Stop / Rerun Rule |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

### 11.1 Result That Would Support the Project

- 

### 11.2 Result That Would Weaken the Project

- 

### 11.3 Result That Would Stop the Project

- 

### 11.4 Result That Would Require Claim Downgrade

- 

---

## 12. Execution and Logging Plan

Do not execute until separately approved.

### 12.1 Planned Scripts

| Script | Purpose | Input | Output |
|---|---|---|---|
|  |  |  |  |

### 12.2 Planned Configs

| Config | Purpose | Parameters |
|---|---|---|
|  |  |  |

### 12.3 Output Structure

Suggested structure:

    outputs/
      experiment_name/
        configs/
        logs/
        tables/
        figures/
        metrics/
        checkpoints/

Modify as needed:

- 

### 12.4 Random Seeds

- 

### 12.5 Logging Requirements

Mark all that apply:

- [ ] Config files
- [ ] Random seeds
- [ ] Package versions
- [ ] Data version
- [ ] Model parameters
- [ ] Runtime logs
- [ ] Error logs
- [ ] Metrics
- [ ] Figures
- [ ] Tables
- [ ] Checkpoints
- [ ] Failed runs
- [ ] Other:

Notes:

- 

### 12.6 Execution Approval

- Execution approved by user?
  - [ ] Yes
  - [ ] No
  - [ ] Pending

If pending, stop before running experiments.

---

## 13. Risks and Fallbacks

| Risk | Severity | Why It Matters | Fallback |
|---|---|---|---|
| Data unavailable | High / Medium / Low |  |  |
| Baseline unfair | High / Medium / Low |  |  |
| Metric invalid | High / Medium / Low |  |  |
| DGP unrealistic | High / Medium / Low |  |  |
| Result too sensitive | High / Medium / Low |  |  |
| Runtime too high | High / Medium / Low |  |  |
| Implementation too complex | High / Medium / Low |  |  |
| Private data cannot be disclosed | High / Medium / Low |  |  |
| No effect found | High / Medium / Low |  |  |
| Proposed method underperforms | High / Medium / Low |  |  |
| Result contradicts theory | High / Medium / Low |  |  |
| Other |  |  |  |

### 13.1 Primary Risk

- 

### 13.2 Primary Fallback

- 

---

## 14. Experiment Readiness Gate

### 14.1 Readiness Decision

Choose one:

- [ ] Ready for execution
- [ ] Conditional: fix issues before execution
- [ ] Not ready: revise method specification
- [ ] Not ready: revise contribution design
- [ ] Not ready: search data or code
- [ ] Not ready: return to Go / No-Go
- [ ] Stop project

### 14.2 Reason

- 

### 14.3 Conditions Before Execution

1. 
2. 
3. 

### 14.4 Human Decision Needed

- 

---

## 15. Recommended Next Action

Choose one:

- [ ] Execute experiments
- [ ] Revise experiment plan
- [ ] Revise method specification
- [ ] Search data or code
- [ ] Add missing baseline
- [ ] Add ablation design
- [ ] Add robustness design
- [ ] Prepare MineProof handoff
- [ ] Return to contribution design
- [ ] Return to Go / No-Go evaluation
- [ ] Stop project
- [ ] Other:

Recommended next action:

- 

Reason:

- 

Required artifact:

- 

---

## 16. Checkpoint

Before moving forward, confirm:

- [ ] Every experiment is linked to a claim.
- [ ] Essential experiments are distinguished from optional ones.
- [ ] Numerical or synthetic experiments are specified if needed.
- [ ] Dataset experiments are specified if needed.
- [ ] Beyond-anchor experiments are specified if needed.
- [ ] Ablations are designed for novelty-bearing components.
- [ ] Robustness and sensitivity checks are defined.
- [ ] Baselines and fairness rules are defined.
- [ ] Metrics are defined before execution.
- [ ] Success, failure, contradiction, and stop criteria are defined.
- [ ] Execution and logging requirements are specified.
- [ ] Risks and fallbacks are documented.
- [ ] A readiness decision has been made.
- [ ] The user has approved or selected the next stage.