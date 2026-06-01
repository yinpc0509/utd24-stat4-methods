# Reproduction Plan

## 0. Metadata

- Project name:
- Date:
- Current stage: Reproduction Planning
- Status: Draft / Revised / Approved
- Based on:
  - Project Card:
  - Anchor Paper Notes:
  - Contribution Design:
  - Go / No-Go Report:
  - Reproduction Workflow:
- Main user decision needed:

---

## 1. Reproduction Need Diagnosis

### 1.1 Reproduction Necessity

Choose one:

- [ ] Required
- [ ] Recommended
- [ ] Optional
- [ ] Not recommended
- [ ] Not feasible
- [ ] Unclear

### 1.2 Reason

Explain why reproduction is or is not needed.

- 

### 1.3 Risk If Skipped

What risk does the project face if reproduction is skipped?

- 

### 1.4 Expected Value If Completed

What value would successful reproduction add?

- 

### 1.5 Alternative If Skipped

If reproduction is skipped, what should replace it?

- [ ] Baseline reimplementation
- [ ] Conceptual reproduction
- [ ] Alternative baseline
- [ ] Numerical experiment
- [ ] Dataset experiment
- [ ] Return to contribution design
- [ ] Return to Go / No-Go evaluation
- [ ] Other:

Explanation:

- 

---

## 2. Researcher Decision

### 2.1 Decision

Choose one:

- [ ] Proceed to reproduction planning
- [ ] Search for code and data first
- [ ] Reimplement the baseline instead of reproducing the original paper
- [ ] Use conceptual reproduction only
- [ ] Skip reproduction with justification
- [ ] Return to contribution design
- [ ] Return to Go / No-Go evaluation
- [ ] Other:

### 2.2 Decision Rationale

- 

### 2.3 Approved by User?

- [ ] Yes
- [ ] No
- [ ] Pending

### 2.4 If Approval Is Pending

If user approval is pending, stop here and do not complete the full reproduction plan.

Human decision needed:

- 

---

## 3. Target Paper or Baseline

### 3.1 Target Paper

- Title:
- Authors:
- Venue / Year:
- Paper short name:
- Local path / link:

### 3.2 Role in Current Project

Mark all that apply:

- [ ] Main anchor paper
- [ ] Baseline source
- [ ] Method source
- [ ] Dataset source
- [ ] Experiment design source
- [ ] Simulation design source
- [ ] Limitation source
- [ ] Contrast paper
- [ ] Go / No-Go condition
- [ ] Other:

Explanation:

- 

### 3.3 Target Baseline or Method

- Baseline / method name:
- Why this baseline matters:
- Is it necessary for the main contribution?
  - [ ] Yes
  - [ ] No
  - [ ] Unclear

Reason:

- 

---

## 4. Reproduction Purpose

Mark all that apply.

- [ ] Establish a trustworthy baseline
- [ ] Verify an anchor paper limitation
- [ ] Understand the anchor paper mechanism
- [ ] Recover a benchmark comparison
- [ ] Reconstruct an experimental pipeline
- [ ] Check preprocessing and metric definitions
- [ ] Satisfy a Go / No-Go condition
- [ ] Build a unified evaluation framework
- [ ] Compare directly with the proposed method later
- [ ] Other:

### 4.1 Main Reproduction Purpose

- 

### 4.2 Link to Project Contribution

How does this reproduction support the project's contribution design?

- 

---

## 5. Reproduction Targets

Do not write “reproduce the paper.” Specify concrete targets.

| Target ID | Target Type | Figure/Table/Metric/Pattern | Dataset | Method/Baseline | Expected Result or Pattern | Success Criterion | Priority |
|---|---|---|---|---|---|---|---|
| R1 | Figure / Table / Metric / Simulation / Dataset experiment / Baseline / Pattern |  |  |  |  |  | High / Medium / Low |
| R2 |  |  |  |  |  |  |  |

### 5.1 Primary Target

- 

### 5.2 Secondary Targets

- 

### 5.3 Targets Explicitly Excluded

List paper results that will not be reproduced and explain why.

| Excluded Target | Reason for Exclusion |
|---|---|
|  |  |

---

## 6. Code Availability

### 6.1 Official Code

- Available:
  - [ ] Yes
  - [ ] No
  - [ ] Unknown
- Source / link:
- License:
- Language / framework:
- Last updated:
- Notes:

### 6.2 Third-Party Code

- Available:
  - [ ] Yes
  - [ ] No
  - [ ] Unknown
- Source / link:
- Trustworthiness:
- Notes:

### 6.3 Reimplementation Need

- [ ] Not needed
- [ ] Partial reimplementation needed
- [ ] Full reimplementation needed
- [ ] Unclear

Explanation:

- 

### 6.4 Code Risks

Mark all that apply:

- [ ] Missing official code
- [ ] Broken dependencies
- [ ] Unclear hyperparameters
- [ ] Hidden preprocessing
- [ ] Unclear random seeds
- [ ] Proprietary software dependency
- [ ] License restriction
- [ ] Runtime too high
- [ ] Other:

Notes:

- 

---

## 7. Data Availability

### 7.1 Original Data

- Available:
  - [ ] Yes
  - [ ] No
  - [ ] Unknown
- Source / link:
- Public / private / restricted:
- Access status:
- Notes:

### 7.2 Substitute Data

If original data are unavailable, identify possible substitutes.

| Substitute Dataset | Source | Similarity to Original | Risk |
|---|---|---|---|
|  |  | High / Medium / Low / Unclear |  |

### 7.3 Synthetic Data Need

- Is synthetic data needed?
  - [ ] Yes
  - [ ] No
  - [ ] Unclear

Purpose:

- [ ] Mechanism validation
- [ ] Conceptual reproduction
- [ ] Baseline testing
- [ ] Robustness
- [ ] Other:

Notes:

- 

### 7.4 Data Risks

Mark all that apply:

- [ ] Original data unavailable
- [ ] Private data restriction
- [ ] Missing variables
- [ ] Unclear preprocessing
- [ ] Different sample construction
- [ ] Different time period
- [ ] Inconsistent train/test split
- [ ] Selection bias
- [ ] Other:

Notes:

- 

---

## 8. Environment and Dependencies

### 8.1 Expected Environment

- Operating system:
- Programming language:
- Package manager:
- Key packages:
- Hardware requirement:
- GPU requirement:
- Expected runtime:

### 8.2 Environment Reproducibility

- [ ] Easy to reproduce
- [ ] Moderate risk
- [ ] High risk
- [ ] Unclear

Explanation:

- 

### 8.3 Environment Setup Plan

- 

### 8.4 Logging Requirements

Specify what must be saved.

- [ ] Commands
- [ ] Config files
- [ ] Random seeds
- [ ] Package versions
- [ ] Raw outputs
- [ ] Processed outputs
- [ ] Figures
- [ ] Tables
- [ ] Runtime logs
- [ ] Error logs
- [ ] Other:

Notes:

- 

---

## 9. Reproduction Level

Choose the appropriate reproduction level.

- [ ] Exact reproduction
- [ ] Functional reproduction
- [ ] Baseline reimplementation
- [ ] Conceptual reproduction
- [ ] Reproduction not feasible

### 9.1 Why This Level Is Appropriate

- 

### 9.2 What This Level Can Prove

- 

### 9.3 What This Level Cannot Prove

- 

### 9.4 Implication for Contribution Claims

- 

---

## 10. Minimal Viable Reproduction

### 10.1 Minimal Reproduction Task

What is the smallest useful reproduction task?

- 

### 10.2 Why It Is Sufficient

- 

### 10.3 What It Cannot Establish

- 

### 10.4 Priority

- [ ] High
- [ ] Medium
- [ ] Low

### 10.5 Stop Rule

When can reproduction stop?

- 

---

## 11. Evaluation Metrics

| Metric | Definition | Source | Implementation Notes | Risk |
|---|---|---|---|---|
|  |  | Paper / Code / Reimplemented / Other |  |  |

### 11.1 Primary Metric

- 

### 11.2 Secondary Metrics

- 

### 11.3 Metric Consistency Risk

- 

---

## 12. Success Criteria

Define success before execution.

### 12.1 Pass Criterion

Reproduction will be marked `Pass` if:

- 

### 12.2 Partial Pass Criterion

Reproduction will be marked `Partial Pass` if:

- 

### 12.3 Fail Criterion

Reproduction will be marked `Fail` if:

- 

### 12.4 Not Feasible Condition

Reproduction will be marked `Not Feasible` if:

- 

### 12.5 Skipped with Justification Condition

Reproduction will be marked `Skipped with Justification` if:

- 

### 12.6 Decision After Each Status

| Status | Decision |
|---|---|
| Pass |  |
| Partial Pass |  |
| Fail |  |
| Not Feasible |  |
| Skipped with Justification |  |

---

## 13. Execution Plan

Do not execute until separately approved.

### 13.1 Planned Steps

| Step | Action | Input | Output | Notes |
|---|---|---|---|---|
| 1 |  |  |  |  |
| 2 |  |  |  |  |

### 13.2 Scripts or Commands to Create

| Script / Command | Purpose | Expected Output |
|---|---|---|
|  |  |  |

### 13.3 Expected Output Files

| Output | Path | Purpose |
|---|---|---|
| Tables |  |  |
| Figures |  |  |
| Logs |  |  |
| Metrics |  |  |

### 13.4 Execution Approval

- Execution approved by user?
  - [ ] Yes
  - [ ] No
  - [ ] Pending

If pending, stop before running code.

---

## 14. Link to Contribution Claims

Each reproduction target must connect to the contribution design.

| Reproduction Target | Contribution Claim Supported | Significancy / Theorization / Generalization / Evidence Alignment | Status If Reproduced | Risk If Failed |
|---|---|---|---|---|
|  |  |  |  |  |

### 14.1 Claims That Depend on Reproduction

- 

### 14.2 Claims That Do Not Depend on Reproduction

- 

### 14.3 Evidence-Claim Map Update Needed?

- [ ] Yes
- [ ] No
- [ ] Unclear

Notes:

- 

---

## 15. Risks and Fallback Routes

| Risk | Severity | Why It Matters | Fallback Route |
|---|---|---|---|
| Data unavailable | High / Medium / Low |  |  |
| Code unavailable | High / Medium / Low |  |  |
| Environment broken | High / Medium / Low |  |  |
| Metric mismatch | High / Medium / Low |  |  |
| Preprocessing unclear | High / Medium / Low |  |  |
| Result mismatch | High / Medium / Low |  |  |
| Runtime too high | High / Medium / Low |  |  |
| Other |  |  |  |

### 15.1 Primary Fallback Route

Choose one:

- [ ] Search for alternative code
- [ ] Reimplement baseline
- [ ] Use conceptual reproduction
- [ ] Switch to public benchmark
- [ ] Design synthetic DGP
- [ ] Narrow reproduction target
- [ ] Return to contribution design
- [ ] Return to Go / No-Go evaluation
- [ ] Stop reproduction
- [ ] Other:

Reason:

- 

---

## 16. Reproduction Status Labels

Use one of the following after execution.

- [ ] Pass
- [ ] Partial Pass
- [ ] Fail
- [ ] Not Feasible
- [ ] Skipped with Justification
- [ ] Not yet executed

Current planned status:

- [ ] Not yet executed

---

## 17. Recommended Next Action

Choose one:

- [ ] Search for code and data
- [ ] Revise reproduction plan
- [ ] Execute reproduction
- [ ] Reimplement baseline
- [ ] Use conceptual reproduction
- [ ] Skip reproduction with justification
- [ ] Move to method specification
- [ ] Design numerical experiments
- [ ] Design dataset experiments
- [ ] Return to contribution design
- [ ] Return to Go / No-Go evaluation
- [ ] Stop project
- [ ] Other:

### Recommended Next Action

- 

### Required Artifact

- 

### Human Decision Needed

- 

---

## 18. Checkpoint

Before moving forward, confirm:

- [ ] Reproduction necessity has been diagnosed.
- [ ] Researcher decision has been recorded.
- [ ] Reproduction target is specific.
- [ ] Code availability is known or marked as unknown.
- [ ] Data availability is known or marked as unknown.
- [ ] Reproduction level has been selected.
- [ ] Minimal viable reproduction has been defined.
- [ ] Success criteria are defined before execution.
- [ ] Metrics are defined.
- [ ] Risks and fallback routes are documented.
- [ ] Reproduction targets are linked to contribution claims.
- [ ] Execution has not started without separate approval.
- [ ] Next action is selected.