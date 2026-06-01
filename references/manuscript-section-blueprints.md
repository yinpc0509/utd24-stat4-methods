# Manuscript Section Blueprints

## 1. Purpose

`manuscript-section-blueprints.md` is the paragraph-blueprint library for the manuscript-writing layer of `utd24-stat4-methods`.

It defines default paragraph structures for common manuscript sections so that the assistant or Codex does not generate section plans from scratch. Instead, when producing `reports/section-plans/[section-name]-plan.md`, it should instantiate a stable section blueprint using the current project's audited claims, paper-ready package, anchor writing style, and LaTeX template.

This file answers:

* What paragraph sequence should an Introduction normally follow?
* How should a Literature Review organize literature streams?
* How should a Model / Problem Setting section move from real-world objects to formal objects?
* How should a Method / Algorithm section move from baseline limitation to method intuition and formal procedure?
* How should a Theory section organize assumptions, theorem statements, interpretations, and proof roadmaps?
* How should Numerical Experiments move from DGP design to mechanism validation?
* How should Empirical / Dataset Experiments move from data setting to real-world or statistical value?
* How should Discussion and Conclusion sections synthesize insight, boundary conditions, and future work?
* What are the paragraph functions, required content, transition logic, and common mistakes for each section?

---

## 2. Relationship to Other Files

### 2.1 Difference from `manuscript-section-rules.md`

`manuscript-section-rules.md` defines section-level writing principles and hard rules.

For example:

* the Introduction must state the core Q&A;
* the Theory section must interpret theorem statements;
* Empirical Experiments should not claim broad generalization from one dataset;
* MineProof-pending results must not be written as established theorems.

`manuscript-section-blueprints.md` defines paragraph-level default structures.

For example:

* Introduction P1: broad motivation;
* Introduction P2: specific pain point;
* Introduction P3: challenge;
* Introduction P4: literature limitation;
* Introduction P5: core Q&A.

In short:

```
manuscript-section-rules.md = writing rules
manuscript-section-blueprints.md = paragraph blueprints
```

---

### 2.2 Difference from `anchor-writing-style-note.md`

`anchor-writing-style-note.md` decomposes the actual writing logic of anchor papers.

`manuscript-section-blueprints.md` provides the default paragraph blueprint used by this skill.

When generating a concrete section plan, the assistant should combine:

```
default section blueprint
+ anchor-paper writing logic
+ paper-ready package
+ claim-evidence audit
+ user-provided LaTeX template
```

The blueprint is the starting structure. The anchor writing style adapts the rhetorical form. The audit and paper-ready package determine what can actually be claimed.

---

### 2.3 Relationship to `section-draft-plan.md`

`section-draft-plan.md` is the template for the final paragraph-level plan of a specific section in the current project.

For example:

```
references/manuscript-section-blueprints.md
    ↓
templates/section-draft-plan.md
    ↓
reports/section-plans/introduction-plan.md
```

`manuscript-section-blueprints.md` gives the default structure.
`introduction-plan.md` instantiates that structure for the current project.

---

## 3. Use Principles

### 3.1 Blueprints Are Not Fixed Templates

The blueprints provide default paragraph logic. They are not mandatory fixed paragraph counts.

The assistant or Codex may merge, remove, reorder, or add paragraphs when justified by:

* the user-provided LaTeX template;
* target journal constraints;
* available evidence;
* audited claim status;
* anchor-paper writing logic;
* section length constraints;
* whether a section is relevant to the project.

Any deviation from the default blueprint should be explicitly justified in the section draft plan.

---

### 3.2 Every Paragraph Must Have a Function

Every paragraph should answer:

* Which claim does this paragraph serve?
* What rhetorical function does it perform?
* What does it inherit from the previous paragraph?
* What does it prepare for the next paragraph?
* What evidence, citation, equation, figure, table, theorem, or algorithm does it rely on?
* Does it exceed the claim strength allowed by the Claim-Evidence Audit?

If these questions cannot be answered, the paragraph should not be inserted into the main manuscript.

---

### 3.3 Default Paragraph Function Labels

Common paragraph function labels include:

* Broad motivation;
* Context narrowing;
* Practical pain point;
* Research gap;
* Challenge statement;
* Counter-intuitive tension;
* Core Q&A statement;
* Method preview;
* Evidence preview;
* Contribution statement;
* Roadmap;
* Literature stream positioning;
* Reality-to-formalization;
* Primitive definition;
* Data structure explanation;
* Target object definition;
* Assumption explanation;
* Baseline limitation;
* Method intuition;
* Formal objective;
* Algorithmic procedure;
* Theorem setup;
* Theorem statement;
* Theorem interpretation;
* Proof roadmap;
* Experiment purpose;
* DGP explanation;
* Dataset introduction;
* Metric justification;
* Result presentation;
* Mechanism interpretation;
* Ablation interpretation;
* Robustness interpretation;
* Boundary condition;
* Limitation;
* Future work;
* Synthesis.

---

## 4. Introduction Blueprint

## 4.1 Goal

The Introduction should establish the following progression:

```
real-world or methodological importance
→ specific problem
→ research challenge
→ literature gap
→ core Q&A
→ proposed answer
→ evidence preview
→ contribution value
```

It should make the reader believe that:

* the problem is important;
* the gap is not merely “unstudied,” but unresolved by existing approaches;
* the paper has a clear core Q&A;
* the method and evidence jointly answer that Q&A;
* the contribution is a unified expansion of a knowledge boundary, not a loose stack of technical components.

---

## 4.2 Default Paragraph Structure

| Paragraph | Function                             | Required Content                                                                                                                                                                      | Transition Logic                                                                |
| --------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| P1        | Broad motivation                     | Start from a broad real-world, scientific, statistical, or methodological context; explain why the setting matters.                                                                   | Move from the broad context to a specific problem.                              |
| P2        | Specific pain point                  | Describe the concrete practical, statistical, computational, inferential, or operational pain point; explain the loss, bias, inefficiency, or misunderstanding caused by the problem. | Move from “this setting matters” to “this specific problem matters.”            |
| P3        | Challenge statement                  | Explain why the problem is technically or conceptually difficult; identify the data, inference, modeling, algorithmic, or evaluation challenge.                                       | Move from “the problem exists” to “the problem is nontrivial.”                  |
| P4        | Literature limitation / research gap | Explain what existing literature or methods can answer and why they do not answer the paper's core question.                                                                          | Move from “the problem is difficult” to “existing approaches are insufficient.” |
| P5        | Core Q&A                             | State the paper's central research question and, when appropriate, its high-level answer.                                                                                             | Move from the gap to the paper's organizing question.                           |
| P6        | Proposed method / analytical move    | Preview the method, model, estimator, algorithm, test, data construction, or analytical framework used to answer the Q&A.                                                             | Move from question to solution.                                                 |
| P7        | Evidence preview                     | Preview the theory, numerical experiments, dataset experiments, ablations, robustness checks, or field evidence supporting the answer.                                                | Move from proposed solution to evidence.                                        |
| P8        | Contribution and value               | State the contribution through Significancy, Theorization, and Generalization, while respecting audited claim strength.                                                               | Move from evidence to contribution value.                                       |
| P9        | Roadmap                              | Briefly explain the structure of the paper.                                                                                                                                           | Move from Introduction to the main body.                                        |

---

## 4.3 Common Mistakes

Avoid:

1. Using a broad background that is disconnected from the research problem.
2. Defining the gap only as “to the best of our knowledge.”
3. Writing contributions as a mechanical list of model, algorithm, and experiment.
4. Treating private data as an automatic contribution.
5. Introducing equations too early.
6. Overstating the evidence preview.
7. Writing MineProof-pending results as established theory.
8. Failing to state a clear core Q&A.

---

## 5. Literature Review / Related Work Blueprint

## 5.1 Goal

The Literature Review should establish:

```
what existing literatures answer
→ what they cannot answer
→ where the current paper is positioned
→ why the current Q&A is necessary
```

It should not be a citation inventory.

---

## 5.2 Default Structure

| Paragraph / Subsection | Function                                         | Required Content                                                                                                             | Transition Logic                                                           |
| ---------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Literature Stream 1    | Closest problem literature                       | Discuss the literature closest to the paper's research problem.                                                              | Connect the paper's problem to existing studies.                           |
| Literature Stream 2    | Methodological literature                        | Discuss methods, models, algorithms, estimators, tests, or frameworks related to the paper's approach.                       | Move from problem literature to methodological foundations or contrasts.   |
| Literature Stream 3    | Application / empirical / operational literature | Discuss literature on the empirical setting, platform context, application domain, or operational environment when relevant. | Connect methodological positioning back to real-world or scientific value. |
| Closing paragraph      | Gap synthesis                                    | Synthesize what prior work provides, what remains missing, and how this paper fills the gap.                                 | Transition from literature positioning to formal problem setting.          |

The number and order of literature streams should be adapted to the current paper. The key requirement is that each stream must serve the paper's gap and Q&A.

---

## 5.3 Paragraph Blueprint for Each Literature Stream

Each literature stream can follow this structure:

| Paragraph | Function                           | Required Content                                                         |
| --------- | ---------------------------------- | ------------------------------------------------------------------------ |
| P1        | Stream introduction                | Define what this literature stream studies and why it is relevant.       |
| P2        | Existing answers                   | Explain what this stream has already answered or established.            |
| P3        | Limitation relative to current Q&A | Explain why this stream cannot answer the current paper's question.      |
| P4        | Positioning                        | Explain what the current paper borrows, changes, challenges, or extends. |

These paragraphs may be merged when the section needs to be concise.

---

## 5.4 Closing Gap Paragraph Blueprint

Recommended logic:

```
Taken together, prior studies provide [A] and [B].
However, they do not address [core gap].
This limitation matters because [challenge / value].
This paper addresses this gap by [methodological or analytical move].
```

---

## 5.5 Common Mistakes

Avoid:

1. Listing one paper per sentence without structure.
2. Including literature streams unrelated to the core Q&A.
3. Saying only that a topic has not been studied.
4. Citing many papers without positioning the current paper.
5. Ending the section without pushing the reader toward the paper's problem.

---

## 6. Model / Problem Setting Blueprint

## 6.1 Goal

The Model / Problem Setting section should transform the real-world or methodological problem into formal objects that can be analyzed.

Default logic:

```
real-world object
→ data structure
→ formal primitives
→ target object
→ assumptions
→ scope
→ transition to method / theory
```

---

## 6.2 Default Paragraph Structure

| Paragraph | Function                 | Required Content                                                                                 | Transition Logic                                     |
| --------- | ------------------------ | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------- |
| P1        | Problem setting overview | Describe the research object and setting in natural language.                                    | Move from the Introduction's Q&A into formalization. |
| P2        | Units and indices        | Define units, sets, indices, time periods, agents, items, markets, or other primitives.          | Move from setting to notation.                       |
| P3        | Observed data structure  | Define observed data, feedback, variables, sample structure, missingness, or indexing structure. | Move from basic objects to data.                     |
| P4        | Latent / target object   | Define what is to be estimated, recovered, tested, optimized, predicted, or constructed.         | Move from observed data to research objective.       |
| P5        | Assumptions              | State core assumptions and explain their meaning.                                                | Move from objective to analytical conditions.        |
| P6        | Scope and abstraction    | Explain what the model captures and what it abstracts away.                                      | Move from formal setting to method or theory.        |

---

## 6.3 Optional Additional Paragraph Functions

The following paragraph functions may be added when needed, without narrowing the blueprint to any specific field:

| Paragraph Function                  | Use Case                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------- |
| Data-generating process explanation | When the paper relies on a DGP, simulation, inference model, or generative structure. |
| Decision environment explanation    | When the problem includes actions, policies, rewards, allocations, or interventions.  |
| Observation mechanism explanation   | When missingness, censoring, partial feedback, or selection affects the analysis.     |
| Example paragraph                   | When notation is complex and a concrete example helps interpretation.                 |
| Identification paragraph            | When the target object requires conditions for identification or meaningful recovery. |
| Evaluation object paragraph         | When the paper's object is a metric, benchmark, score, or constructed measure.        |

---

## 6.4 Common Mistakes

Avoid:

1. Introducing many symbols at once.
2. Defining formal objects without real-world or scientific meaning.
3. Stating assumptions as pure mathematical convenience.
4. Leaving the target object unclear.
5. Forcing a decision-making frame when the paper has no action or decision variable.
6. Creating a gap between the Model section and the Method section.

---

## 7. Method / Algorithm Blueprint

## 7.1 Goal

The Method / Algorithm section should explain:

```
where existing methods fail
→ what the core intuition is
→ what components the method contains
→ what the formal objective / estimator / rule / algorithm is
→ why the method addresses the challenge
→ how it will be validated
```

---

## 7.2 Default Paragraph Structure

| Paragraph | Function                                  | Required Content                                                                                          | Transition Logic                                         |
| --------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| P1        | Baseline limitation                       | Explain the failure mode of existing methods, intuitive baselines, or anchor approaches.                  | Move from the formal challenge to the need for a method. |
| P2        | Method intuition                          | Explain the core idea in plain language before formalism.                                                 | Move from failure mode to solution intuition.            |
| P3        | Method overview                           | Summarize the method components and workflow.                                                             | Move from intuition to structure.                        |
| P4        | Formal objective / estimator / rule       | Present the key objective, estimator, test statistic, decision rule, decomposition, or formal definition. | Move from structure to formalization.                    |
| P5        | Algorithmic procedure                     | Present procedural steps or pseudocode when needed.                                                       | Move from formal definition to executable method.        |
| P6        | Novelty-bearing component                 | Identify which component carries the methodological contribution.                                         | Move from method definition to contribution.             |
| P7        | Computational / implementation properties | Discuss scalability, complexity, stability, or implementation considerations when relevant.               | Move from conceptual method to practical usability.      |
| P8        | Link to theory / experiments              | Explain which properties, components, or mechanisms will be analyzed or validated later.                  | Move from method to theory or experiments.               |

---

## 7.3 Common Mistakes

Avoid:

1. Treating a software pipeline as a methodological contribution.
2. Claiming every component as novel.
3. Presenting formulas before explaining intuition.
4. Letting an algorithm box replace narrative explanation.
5. Making the method inconsistent with the baseline-comparison protocol.
6. Writing MineProof-pending properties as established results.

---

## 8. Theory Blueprint

## 8.1 Goal

The Theory section should use formal results to answer the theoretical part of the core Q&A.

Default logic:

```
theory question
→ assumptions
→ theorem intuition
→ theorem statement
→ interpretation
→ proof roadmap
→ statistical / computational / scientific / practical implication
```

---

## 8.2 Default Paragraph Structure

| Paragraph | Function                  | Required Content                                                                       | Transition Logic                                     |
| --------- | ------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| P1        | Theory question           | State what theoretical question the section answers.                                   | Move from method mechanism to formal analysis.       |
| P2        | Assumption setup          | State assumptions and explain their meaning.                                           | Move from theory question to theorem conditions.     |
| P3        | Theorem intuition         | Explain the expected result before the formal statement.                               | Move from assumptions to theorem.                    |
| P4        | Formal theorem            | State theorem, proposition, lemma, or corollary precisely.                             | Move from intuition to formal result.                |
| P5        | Interpretation            | Explain what the result means, how parameters affect it, and what insight it provides. | Move from formal result back to the Q&A.             |
| P6        | Proof roadmap             | Summarize proof ideas and point technical details to appendix.                         | Move from theorem to proof support.                  |
| P7        | Implication / next result | Explain how the result informs the method, experiment, or next formal result.          | Move from theory to experiments or the next theorem. |

---

## 8.3 Multi-Result Organization

If the section contains multiple formal results, organize them by function rather than by proof dependency alone.

| Result Type                                | Typical Role                                                               |
| ------------------------------------------ | -------------------------------------------------------------------------- |
| Main result                                | Answers the core theoretical question.                                     |
| Supporting lemma                           | Supports proof or technical condition; often belongs in appendix.          |
| Corollary                                  | Extracts a special case, simplified insight, or interpretable implication. |
| Complexity result                          | Supports a computational claim.                                            |
| Error / recovery / regret / validity bound | Supports a performance, statistical, or algorithmic claim.                 |
| Impossibility or boundary result           | Explains when the method cannot succeed or when a claim must be qualified. |

---

## 8.4 Common Mistakes

Avoid:

1. Stating theorems without interpretation.
2. Leaving assumptions without practical, statistical, or methodological meaning.
3. Letting proof details dominate the main text.
4. Writing MineProof-pending results as theorems.
5. Including formal results unrelated to the core Q&A.
6. Failing to state limitations or boundary conditions of the theorem.

---

## 9. Numerical Experiments Blueprint

## 9.1 Goal

Numerical experiments should test:

```
whether the mechanism holds
→ whether the method improves over baselines
→ whether the novelty-bearing component matters
→ where the result holds
→ where the result fails
```

---

## 9.2 Default Structure

| Paragraph / Subsection | Function                 | Required Content                                                                                    |
| ---------------------- | ------------------------ | --------------------------------------------------------------------------------------------------- |
| P1                     | Experiment purpose       | State which claim, mechanism, or theoretical property the experiment tests.                         |
| P2                     | DGP / simulation design  | Define the data-generating process, simulated environment, controlled parameters, and ground truth. |
| P3                     | Baselines and metrics    | Explain why the baselines and metrics are necessary and fair.                                       |
| P4                     | Main result              | Report the key result using figures or tables.                                                      |
| P5                     | Mechanism interpretation | Explain why the result supports or weakens the expected mechanism.                                  |
| P6                     | Ablation                 | Test whether the novelty-bearing component drives the result.                                       |
| P7                     | Sensitivity / robustness | Examine how results change across parameters, regimes, metrics, or baseline variants.               |
| P8                     | Boundary condition       | State where the method fails or where its advantage disappears.                                     |
| P9                     | Transition               | Move to dataset experiments, discussion, or conclusion.                                             |

---

## 9.3 Blueprint for an Individual Experiment Subsection

Each experiment subsection may follow:

1. Purpose: what the experiment tests;
2. Design: DGP, parameters, baselines, and metrics;
3. Expectation: what the method specification predicts;
4. Result: what the figure or table shows;
5. Explanation: why the pattern appears;
6. Implication: which claim is supported and to what extent;
7. Limitation: what the experiment cannot establish.

---

## 9.4 Common Mistakes

Avoid:

1. Designing simulations as generic benchmarks rather than mechanism tests.
2. Using a DGP that does not align with the claimed mechanism.
3. Using metrics that do not match the claims.
4. Running ablations unrelated to the novelty-bearing component.
5. Hiding negative or boundary results.
6. Using simulation alone to claim real-world validity.

---

## 10. Empirical / Dataset Experiments Blueprint

## 10.1 Goal

Empirical / Dataset Experiments should test:

```
whether the problem appears in real or semi-real data
→ whether the proposed method is useful in that setting
→ whether the result has practical, statistical, scientific, or operational value
→ whether heterogeneity or boundary conditions appear
→ what external validity can and cannot be claimed
```

---

## 10.2 Default Structure

| Paragraph / Subsection | Function                               | Required Content                                                                               |
| ---------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------- |
| P1                     | Data setting                           | Introduce the data source and real-world or empirical background.                              |
| P2                     | Dataset fit to Q&A                     | Explain why this dataset is suitable for evaluating the paper's Q&A.                           |
| P3                     | Sample construction                    | Explain sample construction, filtering rules, and potential selection issues.                  |
| P4                     | Variables and measures                 | Define variables, constructed measures, outcomes, treatments, feedback, or evaluation metrics. |
| P5                     | Evaluation protocol                    | Explain splits, baselines, metrics, fairness rules, and leakage prevention.                    |
| P6                     | Main result                            | Present the primary empirical result.                                                          |
| P7                     | Mechanism / heterogeneity              | Explain where the effect or improvement is stronger and why.                                   |
| P8                     | Robustness                             | Report robustness checks or alternative specifications.                                        |
| P9                     | Practical / statistical interpretation | Explain what the result means beyond metric improvement.                                       |
| P10                    | External-validity limitation           | State what can and cannot be generalized from the dataset.                                     |

---

## 10.3 Blueprint for an Empirical Result Paragraph

A single empirical result paragraph may follow:

1. Refer to the table or figure;
2. State the main comparison;
3. Report the direction and magnitude;
4. Explain why the pattern matches or contradicts the expected mechanism;
5. State which claim is supported;
6. State the remaining limitation.

---

## 10.4 Common Mistakes

Avoid:

1. Introducing data without explaining why it fits the Q&A.
2. Treating private or proprietary data as a contribution by itself.
3. Treating prediction accuracy as automatic decision value.
4. Claiming broad generalization from one dataset.
5. Stacking robustness tables without interpretation.
6. Stating practical or managerial insight without mechanism or evidence.

---

## 11. Discussion Blueprint

## 11.1 Goal

The Discussion should elevate results into insight while controlling the boundaries of claims.

Default logic:

```
main insight
→ boundary conditions
→ implications
→ limitations
→ future work
```

---

## 11.2 Default Structure

| Paragraph | Function            | Required Content                                                                           |
| --------- | ------------------- | ------------------------------------------------------------------------------------------ |
| P1        | Main synthesis      | Extract the central insight without repeating tables.                                      |
| P2        | Boundary conditions | State when the results hold and when they fail.                                            |
| P3        | Implications        | Explain implications for theory, method, empirical analysis, practice, or future research. |
| P4        | Limitations         | State data, method, theory, or external-validity limitations.                              |
| P5        | Future work         | Identify natural extensions without outsourcing the paper's core missing evidence.         |

---

## 11.3 Common Mistakes

Avoid:

1. Repeating experimental results instead of synthesizing insight.
2. Introducing new unsupported claims.
3. Hiding boundary conditions.
4. Writing limitations as purely formal disclaimers.
5. Using future work to compensate for missing core evidence.

---

## 12. Conclusion Blueprint

## 12.1 Goal

The Conclusion should close the paper without introducing new content.

Default logic:

```
restate Q&A
→ summarize answer
→ summarize evidence
→ state implications
→ limitations / future work
```

---

## 12.2 Default Structure

| Paragraph | Function                   | Required Content                                                             |
| --------- | -------------------------- | ---------------------------------------------------------------------------- |
| P1        | Restate core Q&A           | Return to what the paper asked and answered.                                 |
| P2        | Evidence synthesis         | Briefly summarize how method, theory, and experiments support the answer.    |
| P3        | Implication                | Summarize theoretical, methodological, empirical, or practical implications. |
| P4        | Limitation and future work | Briefly state boundaries and future directions.                              |

---

## 12.3 Common Mistakes

Avoid:

1. Introducing a new model.
2. Introducing a new experiment.
3. Expanding the contribution beyond audited evidence.
4. Writing pending work as completed work.
5. Stating limitations inconsistent with the audit.

---

## 13. Appendix Blueprint

## 13.1 Goal

The Appendix should contain technical or supplementary material that is useful or necessary but would interrupt the main paper.

---

## 13.2 Default Structure

| Appendix Part                | Function                                 | Typical Content                                                    |
| ---------------------------- | ---------------------------------------- | ------------------------------------------------------------------ |
| Proofs                       | Formal support for theoretical results.  | Full proofs, auxiliary lemmas, technical conditions.               |
| Additional derivations       | Mathematical or methodological details.  | Derivations, equivalent formulations, extended notation.           |
| Additional numerical results | Supplementary simulation evidence.       | Extra parameter settings, additional figures, extended benchmarks. |
| Robustness / sensitivity     | Generalization and boundary checks.      | Alternative metrics, alternative splits, sensitivity analyses.     |
| Data details                 | Transparency of empirical construction.  | Data cleaning, variable definitions, sample filters.               |
| Implementation details       | Reproducibility and algorithmic details. | Hyperparameters, runtime settings, implementation notes.           |

This is a logical structure only. It does not impose any LaTeX file tree. The user-provided LaTeX template remains authoritative.

---

## 13.3 Common Mistakes

Avoid:

1. Hiding content in the appendix that the main paper needs to understand the core Q&A.
2. Dumping unrelated tables into the appendix.
3. Including appendix results that are never referenced in the main text.
4. Reintroducing unsupported claims in the appendix.
5. Providing proofs that do not correspond to stated formal results.

---

## 14. Blueprint Selection Guide

When generating a concrete section draft plan, choose the relevant blueprint based on the manuscript section, then adapt it to the current project.

| Current Section                  | Default Blueprint |
| -------------------------------- | ----------------- |
| Introduction                     | Section 4         |
| Related Work / Literature Review | Section 5         |
| Model / Problem Setting          | Section 6         |
| Method / Algorithm               | Section 7         |
| Theory                           | Section 8         |
| Numerical Experiments            | Section 9         |
| Empirical / Dataset Experiments  | Section 10        |
| Discussion                       | Section 11        |
| Conclusion                       | Section 12        |
| Appendix                         | Section 13        |

If a section does not match these categories, select the closest blueprint by rhetorical function rather than by title.

---

## 15. How to Instantiate a Blueprint

When converting a blueprint into a concrete section draft plan, the assistant or Codex must:

1. Read `reports/10_paper-ready-package.md`;
2. Read `reports/09_claim-evidence-audit.md`;
3. Read `reports/11_anchor-writing-style-note.md`;
4. Read `references/manuscript-section-rules.md`;
5. Select the relevant blueprint from this file;
6. Fill in each paragraph's concrete message using the current project;
7. Remove paragraphs that are not needed;
8. Merge paragraphs that would be redundant;
9. Add transition logic from the anchor writing style when appropriate;
10. Mark required evidence, citations, equations, figures, tables, algorithms, and theorems;
11. Mark claims that must not be written;
12. Output `reports/section-plans/[section-name]-plan.md`.

---

## 16. Final Rule

A blueprint is a default starting point, not the final manuscript text.

The final section plan must be determined jointly by:

```
section blueprint
+ anchor writing style
+ paper-ready package
+ claim-evidence audit
```

If these sources conflict, use the following priority order:

```
Claim-Evidence Audit
> Paper-Ready Package
> User-Provided LaTeX Template
> Manuscript Section Rules
> Section Blueprints
> Anchor Writing Style
```

A well-structured anchor paper or elegant section blueprint must never justify introducing a claim that the current project cannot support.
