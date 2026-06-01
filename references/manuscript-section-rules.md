# Manuscript Section Rules

## 1. Purpose

`manuscript-section-rules.md` defines section-level writing rules for the manuscript-writing layer of `utd24-stat4-methods`.

It guides the assistant or Codex in converting audited research artifacts into a LaTeX manuscript with a coherent academic structure.

This file answers:

- How should the Introduction be developed?
- How should the Literature Review support the research gap?
- How should the Model / Problem Setting move from reality to formalization?
- How should the Method / Algorithm section explain intuition, formal definition, and novelty?
- How should the Theory section present assumptions, theorems, and interpretations?
- How should Numerical Experiments validate mechanisms?
- How should Empirical / Dataset Experiments establish real-world relevance?
- How should the Discussion and Conclusion close the paper?
- What paragraph-level logic should each section follow?
- What writing failures should be avoided?

This file is not a LaTeX syntax guide and not a complete paper template. It is a manuscript-logic reference.

---

## 2. Core Writing Principles

### 2.1 Writing Is Not Free Generation

Manuscript writing is not free-form text generation from keywords.

It is:

> evidence-constrained assembly under a target journal's rhetorical structure.

Writing must obey three sources:

1. audited claims from `reports/09_claim-evidence-audit.md`;
2. final Q&A and contribution statement from `reports/10_paper-ready-package.md`;
3. rhetorical logic extracted from anchor papers.

---

### 2.2 Claim Strength Must Follow Evidence Strength

Every manuscript claim must match the strength of available evidence.

| Evidence Status | Allowed Language |
|---|---|
| Supported | We show / We demonstrate / We establish |
| Partially Supported | We provide evidence that / The results suggest |
| Evidence Pending | We hypothesize / We plan to test / We leave for future work |
| MineProof Pending | We conjecture / Formal proof remains pending |
| Unsupported | Do not state as a paper claim |
| Contradicted | Remove, downgrade, or state as a limitation / boundary condition |

Do not reintroduce claims marked as `Unsupported`, `Overclaimed`, `Contradicted`, or `Remove` in the Claim-Evidence Audit.

---

### 2.3 Contributions Must Serve a Unified Q&A

A paper contribution should not be written as a mechanical list of disconnected contributions.

Avoid default structures such as:

    Our contributions are threefold:
    1. We propose a model.
    2. We design an algorithm.
    3. We run experiments.

Instead, first clarify:

- Core Question:
- Core Answer:
- Boundary of Knowledge Expanded:

Then explain how the model, algorithm, theory, and experiments jointly support this core Q&A.

---

### 2.4 Each Section Must Serve a Clear Function

Every section must perform a specific argumentative role.

| Section | Core Function |
|---|---|
| Introduction | Establish importance, gap, challenge, core Q&A, and contribution |
| Literature Review | Explain what existing studies answer, what they cannot answer, and how the paper is positioned |
| Model / Problem Setting | Scientificize, formalize, and notate the research problem |
| Method / Algorithm | Explain how the paper solves the problem and why the method should work |
| Theory | Provide formal results and interpret their statistical, computational, or managerial meaning |
| Numerical Experiments | Validate mechanism, properties, and boundary conditions under controlled settings |
| Empirical / Dataset Experiments | Validate real-world relevance, external validity, and practical value |
| Discussion / Conclusion | Synthesize the answer, value, limitations, and future directions |

---

## 3. Introduction Rules

## 3.1 Goal of the Introduction

The Introduction should make the reader believe that:

1. the problem is important;
2. the problem is not solved by existing literature;
3. the problem is challenging;
4. the paper has a clear core Q&A;
5. the method, theory, and experiments jointly answer the Q&A;
6. the answer expands a meaningful knowledge boundary.

---

## 3.2 Recommended Paragraph Structure

### Paragraph 1: Broad Background and Importance

Function:

- Start from a broad real-world or methodological background.
- Explain why the setting matters.
- Establish reader interest and practical or scientific relevance.

It should answer:

- Where does the problem arise?
- Why is this setting important?
- How is it related to profit, cost, efficiency, social value, statistical validity, or scientific understanding?

Avoid:

- starting with dense technical terminology;
- starting with the proposed method;
- using a broad background that does not connect to the paper.

---

### Paragraph 2: Specific Problem / Pain Point

Function:

- Narrow the broad background into a concrete problem.
- State the practical, statistical, computational, or operational pain point.
- Make clear why the problem requires research attention.

It should answer:

- What is the specific difficulty?
- Where does the current data, decision, inference, modeling, or computation fail?
- What loss, bias, inefficiency, or misinterpretation occurs if the issue is ignored?

Avoid:

- describing the problem too vaguely;
- saying the problem is important without explaining the loss mechanism;
- lacking a concrete motivating example.

---

### Paragraph 3: Challenge

Function:

- Explain why the problem cannot be solved by directly applying existing methods.
- Establish the technical, statistical, computational, or operational challenge.
- Prepare the need for the proposed method.

It should answer:

- What makes the data structure difficult?
- Does the problem involve sparse feedback, partial observation, selection bias, high dimension, nonstationarity, endogeneity, or optimization complexity?
- Why would standard models or intuitive approaches fail?

Avoid:

- only saying that existing methods cannot handle the problem;
- failing to explain where the difficulty comes from;
- treating “not studied before” as sufficient.

---

### Paragraph 4: Literature Limitation / Research Gap

Function:

- Briefly identify the closest literature streams.
- State what they accomplish.
- Explain why they cannot answer the paper's core Q&A.

It should answer:

- Which literature streams are most relevant?
- What questions do they answer?
- Why do they not solve this paper's problem?
- Is the gap practical, theoretical, methodological, experimental, or evaluative?

Avoid:

- turning this paragraph into a mini literature review;
- listing citations without logic;
- using only “to the best of our knowledge” as the gap.

---

### Paragraph 5: Core Q&A

Function:

- State the paper's central research question.
- Make clear what the whole paper is organized around.

Possible forms:

    This paper asks whether / how / under what conditions ...

or:

    We study the following question: ...

It should answer:

- What exactly does the paper ask?
- Why is this question above the specific dataset or application?
- What knowledge boundary does it aim to expand?

Avoid:

- leaving the Q&A implicit;
- making the question sound like an engineering task;
- treating a technical move as the research question.

---

### Paragraph 6: Proposed Method / Analytical Move

Function:

- Briefly introduce how the paper answers the Q&A.
- Avoid technical overload.
- Emphasize the central methodological or analytical move.

It should answer:

- What method, model, estimator, algorithm, test, data construction, or experimental framework is proposed?
- How does it address the challenge?
- What is the key departure from prior methods?

Avoid:

- introducing full notation too early;
- listing every pipeline component;
- presenting every module as a contribution.

---

### Paragraph 7: Main Findings / Evidence Preview

Function:

- Preview the main theoretical, numerical, dataset, or field evidence.
- Explain how the evidence supports the answer.

It should answer:

- What does the theory establish?
- What mechanism do numerical experiments validate?
- What real-world value do dataset experiments show?
- How do robustness, ablation, or external-validity results support generalization?

Avoid:

- overclaiming;
- stating pending proof as established theory;
- using prediction metrics to claim decision value without downstream evidence.

---

### Paragraph 8: Contribution and Value

Function:

- Summarize the contribution from the unified Q&A.
- Explain Significancy, Theorization, and Generalization.
- Avoid a loose contribution list.

Recommended structure:

    This paper contributes by answering [core question] with [core answer].
    The contribution is significant because ...
    It is theorized through ...
    It generalizes through ...

Avoid:

- disconnected contribution lists;
- contributions not supported by evidence;
- presenting auxiliary components as the main contribution.

---

### Paragraph 9: Roadmap

Function:

- Briefly explain the paper structure.

Avoid:

- long roadmaps;
- repeating the contribution statement;
- writing a mechanical table of contents.

---

## 3.3 Hard Rules for Introduction

- The final core Q&A must appear.
- The gap must be challenging, not merely unstudied.
- The writing must connect real-world importance to scientific formalization.
- No claim unsupported by audit should appear.
- The contribution must not be a disconnected list.
- The Introduction must not begin with technical details.
- Private data should not be presented as an automatic contribution.

---

## 4. Literature Review / Related Work Rules

## 4.1 Goal of Literature Review

The Literature Review should not show how many papers have been read.

It should explain:

> What existing literatures answer, what they cannot answer, and how this paper is positioned relative to them.

---

## 4.2 Recommended Structure

### Stream 1: Closest Problem Literature

Function:

- Introduce the literature closest to the paper's problem.
- Explain its core questions and answers.
- Clarify how the current paper's Q&A differs.

It should answer:

- What does this literature study?
- What has it solved?
- What remains unresolved?
- How does this paper extend or depart from it?

---

### Stream 2: Methodological Literature

Function:

- Introduce the technical literature that the paper uses or speaks to.
- Explain what is borrowed and what is changed.

It should answer:

- Which methods are most relevant?
- Under what settings do they work?
- How does the current paper differ in data structure, target object, or evaluation criterion?

---

### Stream 3: Application / Platform / Operational Literature

Function:

- For UTD24-oriented or hybrid papers, situate the paper in an applied or operational research stream.
- Explain why the real-world problem matters.

It should answer:

- What does the application literature focus on?
- How does this paper differ in data structure, mechanism, or decision objective?
- Does this paper offer a new operational or managerial insight?

---

### Closing Gap Paragraph

Function:

- Synthesize the literature gap.
- State the paper's position.
- Transition into the Model / Problem Setting section.

Recommended structure:

    Taken together, existing studies provide [A] and [B], but they do not address [core gap]. This paper fills this gap by ...

---

## 4.3 Hard Rules for Literature Review

- Do not write an annotated bibliography.
- Do not list papers one by one without logic.
- Each literature stream must support the research gap.
- Do not rely only on “existing studies have not considered...”
- Explain why existing approaches cannot answer the paper's Q&A.
- The end of the section must push the reader toward the core Q&A.

---

## 5. Model / Problem Setting Rules

## 5.1 Goal

The Model / Problem Setting section should:

> transform the real-world problem into a scientific problem that can be modeled, estimated, tested, optimized, or experimentally evaluated.

This section should complete the transition from reality to formalization.

---

## 5.2 Recommended Structure

### 5.2.1 Problem Setting Overview

Function:

- Explain the research object in natural language.
- Describe the data-generating or decision environment.
- Tell the reader what the later notation represents in reality.

---

### 5.2.2 Primitives and Notation

Function:

- Define sets, indices, variables, and primitives.
- Introduce notation gradually.
- Avoid dumping symbols all at once.

It may include:

- units;
- time, stage, market, product, or user indices;
- observed variables;
- latent variables;
- actions, treatments, outcomes, or feedback;
- missingness, censoring, or partial-observation structure.

---

### 5.2.3 Data Structure

Function:

- Clarify whether the data are cross-sectional, panel, time series, matrix, tensor, network, journey-level, partial-feedback, or high-dimensional sparse data.
- Explain why this data structure matters.

---

### 5.2.4 Target Object

Function:

- Define what the paper estimates, tests, recovers, optimizes, predicts, or constructs.

Possible target objects include:

- parameter;
- latent factor;
- ranking;
- preference score;
- treatment effect;
- policy;
- confidence interval;
- test decision;
- optimal allocation;
- representation.

---

### 5.2.5 Assumptions

Function:

- State the model assumptions.
- Explain their real-world meanings.
- Distinguish necessary assumptions from technical assumptions.

Each assumption should be followed by:

- why it is needed;
- what real-world condition it represents;
- what happens if it is violated;
- whether robustness or extensions address it.

---

### 5.2.6 Scope and Abstraction

Function:

- State what the model captures.
- State what it abstracts away.
- Prevent overinterpretation.

---

## 5.3 Hard Rules for Model / Problem Setting

- Notation must be introduced gradually.
- Every formal object should have a real-world interpretation.
- Assumptions should not look like pure mathematical convenience.
- Do not force a decision-making frame if there is no action or decision variable.
- The target object must be clear.
- The section should naturally transition to method, algorithm, or theory.

---

## 6. Method / Algorithm Rules

## 6.1 Goal

The Method / Algorithm section should explain:

> how the paper solves the formalized problem and why the proposed method addresses the identified challenge.

---

## 6.2 Recommended Structure

### 6.2.1 Baseline Limitation

Function:

- First explain where existing methods or intuitive baselines fail.
- Establish why the proposed method is necessary.

---

### 6.2.2 Method Intuition

Function:

- Explain the method intuition before equations.
- Let the reader understand the core idea before formal details.

Possible phrasing:

    The key idea is to ...

or:

    To address this issue, we exploit ...

---

### 6.2.3 Method Components

Function:

- Decompose the method into components.
- Distinguish core novelty, supporting novelty, borrowed components, and implementation details.

---

### 6.2.4 Formal Objective / Estimator / Algorithm

Function:

- Present the objective, loss, estimator, test statistic, policy rule, or algorithm.
- Explain the role of each term.

---

### 6.2.5 Pseudocode / Algorithm Box

Function:

- Use when the method has multiple steps.
- It should support, not replace, textual explanation.

---

### 6.2.6 Computational or Statistical Properties

Function:

- Discuss complexity, scalability, convergence, stability, or statistical properties.
- Any unproven property must be marked as conjectural or assigned to theory / MineProof.

---

### 6.2.7 Link to Experiments

Function:

- State which components will be tested in ablation.
- State which mechanisms will be tested in simulations.
- State which claims require dataset experiments.

---

## 6.3 Hard Rules for Method / Algorithm

- Do not treat an engineering pipeline as a methodological contribution.
- Do not treat implementation details as novelty.
- Explain what changes relative to baselines.
- Explain the expected mechanism.
- Do not state unverified theory as established.
- The method must align with the experiment's baseline-comparison protocol.

---

## 7. Theory Rules

## 7.1 Goal

The Theory section should not be a list of theorems.

It should answer:

> how the formal result explains the core Q&A and produces nontrivial insight.

---

## 7.2 Recommended Structure

### 7.2.1 Theory Question

Function:

- State what theoretical question is being answered.
- Explain why formal analysis is needed.

---

### 7.2.2 Assumptions

Function:

- Explain assumptions before the theorem.
- State both real-world meaning and technical role.

---

### 7.2.3 Theorem Intuition

Function:

- Provide intuition before the formal theorem.
- Reduce reader burden.

---

### 7.2.4 Formal Theorem

Function:

- State the theorem precisely.
- Do not write conjectures as theorems.

---

### 7.2.5 Interpretation

Function:

- Interpret the theorem after stating it.
- Explain how parameters affect the conclusion.
- Extract managerial, statistical, computational, or methodological insight.

---

### 7.2.6 Proof Roadmap

Function:

- Provide only the proof idea in the main text.
- Put technical proofs in the appendix.

---

### 7.2.7 Connection Back to Reality

Function:

- Explain how the theorem maps back to the real problem.
- Explain its practical, statistical, or methodological value.

---

## 7.3 Hard Rules for Theory

- Theorem statements should not be decorative.
- Every theorem must support the core Q&A.
- Every assumption should be explained.
- Every theorem should be followed by interpretation.
- MineProof-pending results must not be written as theorems.
- Proof details should not overwhelm the main narrative.

---

## 8. Numerical Experiments Rules

## 8.1 Goal

Numerical experiments should:

> validate mechanisms, theoretical properties, method advantages, and boundary conditions under controlled settings.

They are not merely benchmark runs.

---

## 8.2 Recommended Structure

### 8.2.1 Experiment Purpose

Function:

- State which claim the experiment tests.
- Explain whether it validates mechanism, recovery, inference validity, regret, robustness, or boundary conditions.

---

### 8.2.2 DGP / Simulation Design

Function:

- Define the data-generating process.
- Explain why the DGP corresponds to the paper's mechanism.
- State the ground truth.

---

### 8.2.3 Baselines and Metrics

Function:

- Explain why each baseline is necessary and fair.
- Explain why each metric corresponds to the claim.

---

### 8.2.4 Main Result

Function:

- Report the result first.
- Then interpret the result.
- Avoid only saying that the proposed method outperforms baselines.

---

### 8.2.5 Mechanism Interpretation

Function:

- Explain whether the result matches the expected mechanism in the Method Specification.
- Explain why baselines fail.

---

### 8.2.6 Ablation / Sensitivity / Robustness

Function:

- Test whether the novelty-bearing component matters.
- Identify parameter sensitivity and boundary conditions.

---

### 8.2.7 Boundary Conditions

Function:

- State where the method fails.
- If possible, explain failures as theoretical or practical boundaries.

---

## 8.3 Hard Rules for Numerical Experiments

- Simulations must serve mechanism or theory.
- The DGP must be explained.
- Metrics must correspond to claims.
- Do not report only average performance.
- Ablations must correspond to novelty-bearing components.
- Failure results must not be hidden.
- Do not use simulation alone to claim real-world validity.

---

## 9. Empirical / Dataset Experiments Rules

## 9.1 Goal

Empirical / Dataset Experiments should:

> validate real-world relevance, external validity, and practical usefulness in real or semi-real data.

---

## 9.2 Recommended Structure

### 9.2.1 Data Setting

Function:

- Introduce the data source.
- Explain why the dataset is suitable for the paper's Q&A.
- Explain the real-world background.

---

### 9.2.2 Sample Construction

Function:

- Explain how the sample is constructed.
- Explain filtering rules.
- Discuss potential selection issues.

---

### 9.2.3 Variables and Measures

Function:

- Define variables.
- Explain key metrics.
- If constructed measures are used, explain their construction logic.

---

### 9.2.4 Evaluation Protocol

Function:

- Explain train/test split, temporal split, baselines, and metrics.
- Prevent data leakage.
- Define fair comparison.

---

### 9.2.5 Main Results

Function:

- Report main results.
- Explain how they correspond to real-world value.

---

### 9.2.6 Heterogeneity / Mechanism Evidence

Function:

- Explain where the effect is stronger across groups, time periods, categories, markets, or data regimes.
- Connect heterogeneity to mechanism.

---

### 9.2.7 Robustness and External Validity

Function:

- Explain whether results are robust.
- State where they can and cannot be generalized.

---

### 9.2.8 Managerial / Operational Interpretation

Function:

- For UTD24-oriented papers, explain operational or managerial meaning.
- Do not stop at metric improvement.

---

## 9.3 Hard Rules for Empirical / Dataset Experiments

- Private data are not automatically a contribution.
- Data construction must be transparent.
- Prediction accuracy does not automatically imply decision value.
- One dataset does not justify broad generalization.
- External-validity limitations must be stated.
- Managerial insight must be supported by mechanism or evidence.

---

## 10. Discussion Rules

## 10.1 Goal

The Discussion section should explain:

> what the results mean, where they apply, where they do not apply, and what they imply for theory and practice.

---

## 10.2 Recommended Structure

### 10.2.1 Main Insight

Function:

- Extract the most important insight.
- Do not repeat result tables.

---

### 10.2.2 Boundary Conditions

Function:

- State the conditions under which results hold.
- Explain failure cases.

---

### 10.2.3 Implications

Function:

- Explain implications for management, platforms, statistical methods, or theory.
- Do not go beyond audited claims.

---

### 10.2.4 Limitations

Function:

- State data, method, theory, and external-validity limitations.

---

### 10.2.5 Future Work

Function:

- Suggest future research directions.
- Do not push missing core evidence into future work.

---

## 10.3 Hard Rules for Discussion

- Do not introduce unsupported new claims.
- State failure cases clearly.
- Limitations should not be purely formal.
- Future work should not compensate for missing core evidence.

---

## 11. Conclusion Rules

## 11.1 Goal

The Conclusion should close the paper rather than introduce new content.

---

## 11.2 Recommended Structure

### Paragraph 1: Restate Core Q&A and Answer

- Restate what the paper asked.
- Restate the paper's answer.

### Paragraph 2: Summarize Evidence

- Briefly summarize how method, theory, and experiments support the answer.

### Paragraph 3: State Implications

- Explain theoretical, methodological, or practical implications.

### Paragraph 4: Limitations and Future Work

- Briefly state boundaries and future directions.

---

## 11.3 Hard Rules for Conclusion

- Do not introduce a new model, experiment, or claim.
- Do not expand the contribution beyond the audited evidence.
- Do not write pending work as completed.
- The conclusion must match the audited final claims.

---

## 12. Appendix Rules

## 12.1 Goal of the Appendix

The appendix should contain technical materials that are necessary or useful but would interrupt the main paper.

Examples:

- full proofs;
- auxiliary lemmas;
- additional simulations;
- robustness checks;
- sensitivity analyses;
- data-processing details;
- additional tables and figures;
- algorithm implementation details;
- supplementary diagnostics.

---

## 12.2 Hard Rules for Appendix

- The main paper should not require the appendix to understand the core Q&A.
- Core evidence should not be hidden in the appendix.
- Appendix results must still obey the Claim-Evidence Audit.
- Appendix materials should be clearly numbered and referenced.

---

## 13. Main Text vs Appendix Allocation

## 13.1 Main Text Should Include

- core Q&A;
- final contribution statement;
- key model or method;
- key theorem or formal insight;
- main numerical evidence;
- main empirical evidence;
- main interpretation;
- main limitation.

## 13.2 Appendix May Include

- proof details;
- extended derivations;
- secondary experiments;
- robustness;
- sensitivity;
- data-cleaning details;
- additional tables;
- implementation notes.

## 13.3 Content to Exclude

Exclude:

- unsupported claims;
- contradicted claims;
- experiments unrelated to the core Q&A;
- low-value appendix inflation;
- repetitive tables;
- results without interpretive value.

---

## 14. Section Transition Rules

Sections must connect logically.

### Introduction → Literature Review

Transition logic:

- Introduction states the gap.
- Literature Review explains how the gap stands relative to existing work.

### Literature Review → Model

Transition logic:

- The unresolved gap must be formalized.
- The Model section defines the object of analysis.

### Model → Method

Transition logic:

- The Model section defines the problem.
- The Method section provides the solution.

### Method → Theory

Transition logic:

- The Method section proposes the mechanism.
- The Theory section analyzes its properties or guarantees.

### Theory → Experiments

Transition logic:

- Theory provides formal insight.
- Experiments test mechanisms, boundaries, or real-world relevance.

### Numerical Experiments → Empirical Experiments

Transition logic:

- Numerical experiments validate mechanisms.
- Empirical experiments examine effectiveness in real data.

### Experiments → Discussion / Conclusion

Transition logic:

- Experiments provide evidence.
- Discussion and Conclusion interpret value and boundaries.

---

## 15. Common Failure Modes

Avoid the following during manuscript writing:

1. Introduction background is too broad and disconnected from the problem.
2. Gap is only “not studied before.”
3. Contribution is written as a loose list.
4. Literature Review becomes citation piling.
5. Model section introduces too much notation too quickly.
6. Assumptions lack real-world interpretation.
7. Method section treats a pipeline as contribution.
8. Theory section states theorems without interpretation.
9. Numerical experiments report only performance.
10. Empirical experiments use one dataset to claim broad generalization.
11. Managerial insight lacks evidence.
12. Conclusion introduces new claims.
13. Appendix accumulates irrelevant results.
14. Writing reintroduces claims removed by audit.
15. MineProof-pending results are written as theorems.

---

## 16. Final Writing Rule

Every manuscript section must follow this rule:

> First identify which core Q&A and claim the section serves, then decide what content to write, what evidence to use, and whether the material belongs in the main text or appendix.

If a paragraph cannot answer the following questions, it should not appear in the main text:

- Which claim does this paragraph serve?
- What evidence supports it?
- Which previous and next logical steps does it connect?
- Does it exceed the claim strength allowed by the audit?