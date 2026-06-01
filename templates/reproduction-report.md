# Reproduction Report

## 0. Metadata

- Project name:
- Date:
- Current stage: Reproduction Reporting
- Status: Draft / Revised / Approved
- Based on:
  - Reproduction Plan:
  - Target Paper / Baseline:
  - Code Repository:
  - Dataset:
  - Execution Logs:
- Reproduction conducted by:
- Main user decision needed:

---

## 1. Reproduction Summary

### 1.1 Target

- Target paper / baseline:
- Target result:
- Target type:
  - [ ] Figure
  - [ ] Table
  - [ ] Metric
  - [ ] Simulation
  - [ ] Dataset experiment
  - [ ] Baseline
  - [ ] Qualitative pattern
  - [ ] Other:

### 1.2 Reproduction Level

Choose one:

- [ ] Exact reproduction
- [ ] Functional reproduction
- [ ] Baseline reimplementation
- [ ] Conceptual reproduction
- [ ] Reproduction not feasible
- [ ] Skipped with justification

### 1.3 Final Status

Choose one:

- [ ] Pass
- [ ] Partial Pass
- [ ] Fail
- [ ] Not Feasible
- [ ] Skipped with Justification
- [ ] Not yet completed

### 1.4 One-Sentence Conclusion

- 

### 1.5 Main Reason for Status

- 

---

## 2. Reproduction Target Details

### 2.1 Target Result

Describe the exact result that was attempted.

- 

### 2.2 Original Paper Result

Record the original value, pattern, table, figure, or qualitative conclusion.

- 

### 2.3 Why This Target Matters

Explain why this reproduction target matters for the current project.

- 

### 2.4 Link to Contribution Claim

Which contribution claim does this reproduction target support, weaken, or clarify?

- 

---

## 3. Code, Data, and Environment

## 3.1 Code Used

- Official code used:
  - [ ] Yes
  - [ ] No
  - [ ] Partially
  - [ ] Not available
- Third-party code used:
  - [ ] Yes
  - [ ] No
  - [ ] Partially
- Reimplemented code used:
  - [ ] Yes
  - [ ] No
  - [ ] Partially

### Code Source

| Code Source | Path / Link | Role | Notes |
|---|---|---|---|
|  |  |  |  |

### Code Modifications

List any modifications made to the original code.

| File / Module | Modification | Reason |
|---|---|---|
|  |  |  |

---

## 3.2 Data Used

- Original data used:
  - [ ] Yes
  - [ ] No
  - [ ] Partially
  - [ ] Not available
- Substitute data used:
  - [ ] Yes
  - [ ] No
- Synthetic data used:
  - [ ] Yes
  - [ ] No

### Data Sources

| Dataset | Source / Path | Original / Substitute / Synthetic | Notes |
|---|---|---|---|
|  |  |  |  |

### Data Deviations

Describe any deviations from the original paper's data.

- 

---

## 3.3 Environment

- Operating system:
- Programming language:
- Package manager:
- Key packages and versions:
- Hardware:
- GPU used:
  - [ ] Yes
  - [ ] No
- Runtime:

### Environment File or Log

- Path:

### Environment Deviations

Describe any deviations from the original paper's environment.

- 

---

## 4. Execution Record

## 4.1 Commands or Scripts Run

| Step | Command / Script | Purpose | Output Path | Status |
|---|---|---|---|---|
| 1 |  |  |  | Pass / Fail / Partial |
| 2 |  |  |  |  |

## 4.2 Configurations

| Config File | Purpose | Path |
|---|---|---|
|  |  |  |

## 4.3 Random Seeds

| Seed | Where Used | Notes |
|---|---|---|
|  |  |  |

## 4.4 Logs

| Log Type | Path | Notes |
|---|---|---|
| Runtime log |  |  |
| Error log |  |  |
| Metrics log |  |  |
| Other |  |  |

---

## 5. Results Obtained

## 5.1 Reproduced Metrics

| Metric | Original Result | Reproduced Result | Difference | Tolerance | Status |
|---|---:|---:|---:|---:|---|
|  |  |  |  |  | Pass / Partial Pass / Fail |

## 5.2 Reproduced Figures

| Figure | Original Pattern | Reproduced Pattern | Output Path | Status |
|---|---|---|---|---|
|  |  |  |  | Pass / Partial Pass / Fail |

## 5.3 Reproduced Tables

| Table | Original Result | Reproduced Result | Output Path | Status |
|---|---|---|---|---|
|  |  |  |  | Pass / Partial Pass / Fail |

## 5.4 Qualitative Pattern

If the target is a qualitative pattern, describe whether it was reproduced.

- Original pattern:
- Reproduced pattern:
- Match quality:
  - [ ] Strong
  - [ ] Partial
  - [ ] Weak
  - [ ] No match
  - [ ] Unclear

Notes:

- 

---

## 6. Comparison with Original Paper

## 6.1 Overall Comparison

- Original result:
- Reproduced result:
- Difference:
- Within success criterion?
  - [ ] Yes
  - [ ] Partially
  - [ ] No
  - [ ] Unclear

## 6.2 Possible Explanations for Difference

Mark all that apply:

- [ ] Different data
- [ ] Different preprocessing
- [ ] Different train/test split
- [ ] Different random seed
- [ ] Different hyperparameters
- [ ] Different software environment
- [ ] Different metric definition
- [ ] Missing implementation detail
- [ ] Original result may be sensitive or unstable
- [ ] Original result may be difficult to reproduce
- [ ] Unknown
- [ ] Other:

Explanation:

- 

## 6.3 Materiality of Difference

Does the difference materially affect the current project?

- [ ] Yes
- [ ] No
- [ ] Partially
- [ ] Unclear

Reason:

- 

---

## 7. Deviations from Reproduction Plan

List all deviations from `reports/04_reproduction-plan.md`.

| Planned Item | Actual Execution | Reason for Deviation | Impact |
|---|---|---|---|
|  |  |  |  |

### 7.1 Data Deviations

- 

### 7.2 Code Deviations

- 

### 7.3 Environment Deviations

- 

### 7.4 Metric Deviations

- 

### 7.5 Preprocessing Deviations

- 

---

## 8. Status Assessment

## 8.1 Final Reproduction Status

Choose one:

- [ ] Pass
- [ ] Partial Pass
- [ ] Fail
- [ ] Not Feasible
- [ ] Skipped with Justification

## 8.2 Status Rationale

Explain why this status was assigned.

- 

## 8.3 What the Status Means

### If Pass

- What has been established?
- What claim does this support?
- What remains unproven?

### If Partial Pass

- What was reproduced?
- What was not reproduced?
- Is the partial result enough for the current project?
- What additional work is needed?

### If Fail

- Why did reproduction fail?
- Is the failure fixable?
- Does the failure weaken the project?
- Should the project return to Go / No-Go evaluation?

### If Not Feasible

- What makes reproduction infeasible?
- Is baseline reimplementation possible?
- Is conceptual reproduction possible?
- Is an alternative baseline needed?

### If Skipped with Justification

- Why was reproduction skipped?
- What evidence will replace it?
- What risk remains?

---

## 9. Failure Diagnosis, If Any

Complete this section if the status is `Fail`, `Partial Pass`, or `Not Feasible`.

### 9.1 Failure Type

Mark all that apply:

- [ ] Data unavailable
- [ ] Code unavailable
- [ ] Code broken
- [ ] Dependency issue
- [ ] Environment issue
- [ ] Missing preprocessing details
- [ ] Metric mismatch
- [ ] Hyperparameter ambiguity
- [ ] Runtime issue
- [ ] Result mismatch
- [ ] Insufficient documentation
- [ ] Proprietary dependency
- [ ] Other:

### 9.2 Root Cause

- 

### 9.3 Fixability

Choose one:

- [ ] Easy to fix
- [ ] Fixable with moderate effort
- [ ] Difficult to fix
- [ ] Not fixable
- [ ] Unclear

Explanation:

- 

### 9.4 Cost to Fix

- 

### 9.5 Recommended Fallback

Choose one:

- [ ] Retry reproduction
- [ ] Search for alternative code
- [ ] Reimplement baseline
- [ ] Use conceptual reproduction
- [ ] Switch to public benchmark
- [ ] Design synthetic DGP
- [ ] Return to contribution design
- [ ] Return to Go / No-Go evaluation
- [ ] Stop project
- [ ] Other:

Reason:

- 

---

## 10. Claim-Evidence Update

Update the evidence-claim map from `reports/02_contribution-design.md`.

| Claim | Reproduction Target | Result Status | Evidence Update | Remaining Risk |
|---|---|---|---|---|
|  |  | Pass / Partial Pass / Fail / Not Feasible / Skipped | Strengthened / Weakened / Still pending / Contradicted |  |

## 10.1 Claims Strengthened

- 

## 10.2 Claims Weakened

- 

## 10.3 Claims Still Pending

- 

## 10.4 Claims Contradicted, If Any

- 

## 10.5 Does the Contribution Design Need Revision?

- [ ] Yes
- [ ] No
- [ ] Unclear

Reason:

- 

---

## 11. Implications for Project Decision

## 11.1 Does This Affect Go / No-Go Status?

- [ ] Yes
- [ ] No
- [ ] Unclear

Explanation:

- 

## 11.2 Does This Affect Journal-Tier Diagnosis?

- [ ] Yes
- [ ] No
- [ ] Unclear

Explanation:

- 

## 11.3 Does This Affect Evidence Leverage?

- [ ] Yes
- [ ] No
- [ ] Unclear

Explanation:

- 

## 11.4 Does This Affect Baseline Choice?

- [ ] Yes
- [ ] No
- [ ] Unclear

Explanation:

- 

## 11.5 Does This Affect Method Design?

- [ ] Yes
- [ ] No
- [ ] Unclear

Explanation:

- 

---

## 12. Recommended Next Action

Choose one:

- [ ] Continue reproduction
- [ ] Revise reproduction plan
- [ ] Reimplement baseline
- [ ] Use conceptual reproduction
- [ ] Search for alternative code/data
- [ ] Move to method specification
- [ ] Design numerical experiments
- [ ] Design dataset experiments
- [ ] Return to contribution design
- [ ] Return to Go / No-Go evaluation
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

## 13. Reproducibility Package

Record the artifacts that should be preserved.

| Artifact | Path | Required? | Notes |
|---|---|---|---|
| Code snapshot |  | Yes / No |  |
| Config files |  | Yes / No |  |
| Environment file |  | Yes / No |  |
| Data processing script |  | Yes / No |  |
| Metrics output |  | Yes / No |  |
| Figures |  | Yes / No |  |
| Tables |  | Yes / No |  |
| Logs |  | Yes / No |  |
| Error logs |  | Yes / No |  |
| Notes |  | Yes / No |  |

---

## 14. Final Reproduction Statement

Write a concise final statement.

Use one of the following styles.

For `Pass`:

> The target result was reproduced within the predefined success criteria. This supports [claim] by establishing [baseline/evidence]. Remaining limitations are [limitations].

For `Partial Pass`:

> The reproduction partially succeeded. It reproduced [successful part] but did not reproduce [failed part]. This provides limited support for [claim], but [risk] remains.

For `Fail`:

> The reproduction failed because [reason]. This weakens [claim or evidence path] and requires [fallback or project revision].

For `Not Feasible`:

> Reproduction is not feasible because [reason]. The project should use [alternative route] if the contribution still requires comparable evidence.

For `Skipped with Justification`:

> Reproduction was skipped because [reason]. This decision is acceptable only if [replacement evidence] is provided.

### Draft

- 

---

## 15. Checkpoint

Before moving forward, confirm:

- [ ] The reproduction target is clearly identified.
- [ ] The reproduction level is recorded.
- [ ] Code, data, and environment are documented.
- [ ] Commands or scripts are recorded.
- [ ] Results are saved with paths.
- [ ] Original and reproduced results are compared.
- [ ] Deviations from the plan are documented.
- [ ] Final reproduction status is assigned.
- [ ] Failure diagnosis is completed if needed.
- [ ] Claim-evidence map is updated.
- [ ] Implications for project decision are stated.
- [ ] Next action is selected.
- [ ] No failed or inconsistent result is hidden.