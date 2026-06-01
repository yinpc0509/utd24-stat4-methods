# LaTeX Manuscript Plan

## 0. Metadata

* Project name:
* Date:
* Current stage: LaTeX Manuscript Planning
* Status: Draft / Revised / Approved
* Based on:

  * Paper-Ready Package:
  * Claim-Evidence Audit:
  * Anchor Writing Style Note:
  * Manuscript Section Rules:
  * LaTeX Writing Rules:
  * User-provided LaTeX template:
* Main user decision needed:

---

## 1. LaTeX Template Inspection

This section records the structure of the user-provided LaTeX template. Do not assume or impose a default file tree.

### 1.1 Template Source

* Template folder path:
* Is this a journal template?

  * [ ] Yes
  * [ ] No
  * [ ] Unclear
* Journal / conference / working-paper template name:
* Does the template already contain manuscript text?

  * [ ] Yes
  * [ ] No
  * [ ] Partially
  * [ ] Unclear
* Does the template include bibliography files?

  * [ ] Yes
  * [ ] No
  * [ ] Unclear
* Does the template include macro files?

  * [ ] Yes
  * [ ] No
  * [ ] Unclear
* Does the template include figure / table folders?

  * [ ] Yes
  * [ ] No
  * [ ] Unclear

### 1.2 Template Structure Detected

| Item                              | Actual Location in Template | Notes |
| --------------------------------- | --------------------------- | ----- |
| Main `.tex` file                  |                             |       |
| Manuscript writing locations      |                             |       |
| Appendix location                 |                             |       |
| Bibliography file                 |                             |       |
| Macro / command file              |                             |       |
| Figure location                   |                             |       |
| Table location                    |                             |       |
| Theorem environment definitions   |                             |       |
| Algorithm environment definitions |                             |       |
| Build command                     |                             |       |

### 1.3 Template Constraints

* Page limit:
* Section-order requirements:
* Abstract / keywords format:
* Theorem / proof environment constraints:
* Figure / table format constraints:
* Bibliography style constraints:
* Submission-specific constraints:
* Other constraints:

### 1.4 Content That Must Not Be Modified

| Content | Reason |
| ------- | ------ |
|         |        |

---

## 2. Final Paper Positioning

This section extracts the final writing position from the Paper-Ready Package and Claim-Evidence Audit.

### 2.1 Final Core Q&A

* Final core question:
* Final core answer:
* Boundary of knowledge expanded:
* Unified contribution lens:

### 2.2 Final Contribution Statement

* Final contribution statement:
* Significancy:
* Theorization:
* Generalization:

### 2.3 Target Journal Positioning

Choose one:

* [ ] UTD24-oriented
* [ ] Stat4-oriented
* [ ] Hybrid
* [ ] Field-journal oriented
* [ ] Working paper / internal note
* [ ] Unclear

Details:

* Target audience:
* Realistic target tier:
* Best-case target tier:
* Main positioning risk:
* Main narrative emphasis:

### 2.4 Claims Allowed in the Manuscript

| Claim | Audit Status                                | Allowed Language Strength      | Notes |
| ----- | ------------------------------------------- | ------------------------------ | ----- |
|       | Supported / Partially Supported / Qualified | Strong / Qualified / Tentative |       |

### 2.5 Claims Excluded from the Manuscript

| Claim | Audit Status                                      | Required Treatment                            |
| ----- | ------------------------------------------------- | --------------------------------------------- |
|       | Unsupported / Overclaimed / Contradicted / Remove | Delete / Downgrade / Limitation / Future work |

---

## 3. Anchor Writing Style Mapping

This section identifies which anchor-paper writing patterns will guide the manuscript.

### 3.1 Anchor Writing Style Notes Used

| Anchor Paper | Writing Use                                                             | Applicable Manuscript Sections |
| ------------ | ----------------------------------------------------------------------- | ------------------------------ |
|              | Introduction / Model / Method / Theory / Experiment / Overall structure |                                |

### 3.2 Transferable Writing Patterns

| Anchor Pattern | Where to Use in Current Manuscript | Required Adaptation |
| -------------- | ---------------------------------- | ------------------- |
|                |                                    |                     |

### 3.3 Non-Transferable Writing Patterns

| Anchor Pattern | Why It Should Not Be Used | Risk |
| -------------- | ------------------------- | ---- |
|                |                           |      |

---

## 4. Manuscript Structure Map

Map the paper-ready package into the actual locations of the user-provided LaTeX template. Do not invent paths that are not present in the template unless the user approves creating them.

| Section                          | Template Location | Section Purpose | Claims Served | Evidence Used | Current Status                           |
| -------------------------------- | ----------------- | --------------- | ------------- | ------------- | ---------------------------------------- |
| Abstract                         |                   |                 |               |               | Missing / Draft / Needs revision / Ready |
| Introduction                     |                   |                 |               |               |                                          |
| Related Work / Literature Review |                   |                 |               |               |                                          |
| Model / Problem Setting          |                   |                 |               |               |                                          |
| Method / Algorithm               |                   |                 |               |               |                                          |
| Theory                           |                   |                 |               |               |                                          |
| Numerical Experiments            |                   |                 |               |               |                                          |
| Empirical / Dataset Experiments  |                   |                 |               |               |                                          |
| Discussion                       |                   |                 |               |               |                                          |
| Conclusion                       |                   |                 |               |               |                                          |
| Appendix                         |                   |                 |               |               |                                          |

---

## 5. Section-by-Section Writing Plan

## 5.1 Abstract

* Should this be drafted now?

  * [ ] Yes
  * [ ] No
  * [ ] Later
  * [ ] Unclear
* Writing basis:
* Must include:
* Must avoid:
* Template location:
* Current status:

## 5.2 Introduction

* Section purpose:
* Core paragraph logic:
* Required final core Q&A:
* Required challenge:
* Required literature positioning:
* Required evidence preview:
* Claims to avoid:
* Anchor pattern to use:
* Template location:
* Current status:

## 5.3 Related Work / Literature Review

* Section purpose:
* Literature streams:
* How each stream supports the gap:
* How the section leads to the core Q&A:
* Anchor pattern to use:
* Template location:
* Current status:

## 5.4 Model / Problem Setting

* Section purpose:
* Real-world objects to introduce:
* Formal objects to define:
* Key notation:
* Key assumptions:
* Target object:
* Transition to method:
* Anchor pattern to use:
* Template location:
* Current status:

## 5.5 Method / Algorithm

* Section purpose:
* Baseline limitation:
* Method intuition:
* Method components:
* Formal objective / estimator / algorithm:
* Is pseudocode needed?

  * [ ] Yes
  * [ ] No
  * [ ] Unclear
* Novelty-bearing component:
* Link to experiments:
* Anchor pattern to use:
* Template location:
* Current status:

## 5.6 Theory

* Section purpose:
* Is MineProof support available?

  * [ ] Yes
  * [ ] No
  * [ ] Partially
  * [ ] Unclear
* Theorems / propositions / lemmas to include:
* Assumptions:
* Interpretation:
* Proof placement:
* MineProof-pending items:
* Anchor pattern to use:
* Template location:
* Current status:

## 5.7 Numerical Experiments

* Section purpose:
* Mechanism tested:
* DGP:
* Baselines:
* Metrics:
* Main result:
* Ablation / robustness:
* Boundary condition:
* Anchor pattern to use:
* Template location:
* Current status:

## 5.8 Empirical / Dataset Experiments

* Section purpose:
* Data source:
* Sample construction:
* Variables / measures:
* Evaluation protocol:
* Main result:
* Operational / statistical interpretation:
* External-validity limitation:
* Anchor pattern to use:
* Template location:
* Current status:

## 5.9 Discussion / Conclusion

* Section purpose:
* How to return to core Q&A:
* How to summarize evidence:
* How to state implications:
* How to state limitations:
* How to state future work:
* Anchor pattern to use:
* Template location:
* Current status:

---

## 6. Main Text vs Appendix Allocation

| Content | Placement                                    | Reason | Evidence / Claim Constraint |
| ------- | -------------------------------------------- | ------ | --------------------------- |
|         | Main text / Appendix / Future work / Exclude |        |                             |

### 6.1 Must Appear in Main Text

*

### 6.2 Suitable for Appendix

*

### 6.3 Should Be Excluded

*

---

## 7. Figures, Tables, Equations, Algorithms, and Formal Results

### 7.1 Figures

| Figure | Purpose | Claim Supported | Template Location / File Path | Status                           |
| ------ | ------- | --------------- | ----------------------------- | -------------------------------- |
|        |         |                 |                               | Missing / Ready / Needs revision |

### 7.2 Tables

| Table | Purpose | Claim Supported | Template Location / File Path | Status                           |
| ----- | ------- | --------------- | ----------------------------- | -------------------------------- |
|       |         |                 |                               | Missing / Ready / Needs revision |

### 7.3 Equations

| Equation | Purpose                                                              | Section | Label Needed? |
| -------- | -------------------------------------------------------------------- | ------- | ------------- |
|          | Definition / Objective / Estimator / Test statistic / Policy / Other |         | Yes / No      |

### 7.4 Algorithms

| Algorithm | Purpose | Section | Pseudocode Needed? |
| --------- | ------- | ------- | ------------------ |
|           |         |         | Yes / No           |

### 7.5 Theorems / Propositions / Lemmas

| Formal Result | Status                                                 | Section | Proof Placement                    |
| ------------- | ------------------------------------------------------ | ------- | ---------------------------------- |
|               | Established / MineProof pending / Conjecture / Removed |         | Main text / Appendix / Future work |

---

## 8. Citation and Bibliography Plan

### 8.1 Required Citation Types

| Citation Type | Purpose                                                                        | Section |
| ------------- | ------------------------------------------------------------------------------ | ------- |
|               | Background / Literature gap / Method comparison / Data source / Theory / Other |         |

### 8.2 Missing Citations

| Claim or Statement Needing Citation | Status                        | TODO |
| ----------------------------------- | ----------------------------- | ---- |
|                                     | Missing / Unclear / Available |      |

### 8.3 Citation Style

* Citation command used by the template:
* Does the template use natbib?

  * [ ] Yes
  * [ ] No
  * [ ] Unclear
* Does the template use biblatex?

  * [ ] Yes
  * [ ] No
  * [ ] Unclear
* Citation style notes:

---

## 9. Recommended Writing Order

Recommended drafting order:

1.
2.
3.
4.
5.

### 9.1 Recommended Next Section

* Next section to draft:
* Reason:
* Required section draft plan:
* Human decision needed:

---

## 10. Risks and TODOs

| Risk / TODO | Type                                                                         | Priority            | Blocking? |
| ----------- | ---------------------------------------------------------------------------- | ------------------- | --------- |
|             | Writing / Evidence / Citation / LaTeX / Figure / Table / Theory / Experiment | High / Medium / Low | Yes / No  |

### 10.1 Writing Risks

*

### 10.2 LaTeX Risks

*

### 10.3 Claim-Evidence Risks

*

### 10.4 Compilation Risks

*

---

## 11. Manuscript Plan Readiness Gate

### 11.1 Ready for Section Draft Planning?

Choose one:

* [ ] Yes
* [ ] Yes, with caveats
* [ ] No, paper-ready package must be revised
* [ ] No, LaTeX template must be clarified
* [ ] No, claim-evidence audit must be revised
* [ ] Unclear

### 11.2 Reason

*

### 11.3 Conditions Before Proceeding

1.
2.
3.

### 11.4 Human Decision Needed

*

---

## 12. Checkpoint

Before moving to section-level drafting, confirm:

* [ ] The user-provided LaTeX template has been inspected.
* [ ] No default file structure has been assumed or imposed.
* [ ] Final core Q&A is clear.
* [ ] Final contribution statement is clear.
* [ ] Claims allowed in the manuscript are identified.
* [ ] Claims excluded from the manuscript are identified.
* [ ] Manuscript sections are mapped to actual template locations.
* [ ] Main text vs appendix allocation is clear.
* [ ] Figures, tables, equations, algorithms, and formal results are planned.
* [ ] Citation needs are identified.
* [ ] Recommended writing order is clear.
* [ ] The user has approved moving to section draft planning.
