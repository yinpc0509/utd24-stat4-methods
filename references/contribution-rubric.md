
# Contribution Rubric

## 1. Purpose

`contribution-rubric.md` provides the core evaluation framework for judging and designing the contribution of a research project under `utd24-stat4-methods`.

This file is not merely a scoring checklist. It is intended to help answer:

- Does the project expand the boundary of knowledge?
- What is the project's unified core Q&A?
- Is the research question important?
- Does the project theorize or scientificize a real problem?
- Are the conclusions generalizable beyond one narrow case?
- Do the theory, data, experiments, and methods jointly support a coherent contribution?

This rubric should be used during:

- Project Intake,
- Anchor Paper Analysis,
- Contribution Design,
- Claim-Evidence Audit,
- and Paper-Ready Packaging.

---

## 2. Fundamental View

### 2.1 What a Paper Does

The essence of writing a research paper is to expand the boundary of knowledge.

A paper expands knowledge through the process of:

> proposing a problem → analyzing the problem → solving the problem.

Therefore, a research project should not be evaluated only by whether it uses a new method, a new dataset, or a new experiment. It should be evaluated by whether it answers a valuable question.

---

### 2.2 Contribution Should Be Reduced to a Core Q&A

The core contribution of a research project should be reducible to a unified core Q&A.

Here, Q&A means:

- **Q:** What question does the research ask?
- **A:** What new answer does the research provide?
- **Boundary:** What boundary of knowledge does this answer expand?

Do not mechanically evaluate contribution by following the contribution list in a paper's introduction.

Many papers list contributions as:

- model contribution,
- theoretical contribution,
- algorithmic contribution,
- empirical contribution,
- managerial contribution.

These are often not independent contributions. They are usually components serving one higher-level core Q&A.

A strong project usually has a main contribution line:

> real problem → scientific expression → method/theory/experiment-based solution → return to real-world value.

It should not look like:

> contribution 1 + contribution 2 + contribution 3 + contribution 4.

---

### 2.3 The Three-Stage Logic of a Research Question

A strong research question should move through three stages.

#### 1. Originating from Reality

The problem should originate from a real operational, platform, market, statistical, or computational setting.

Avoid constructing a problem merely by stacking pieces of literature together. A "building-block" problem can easily become a spherical chicken in a vacuum:

- complex in setup,
- weak in real motivation,
- apparently novel but low in value,
- and solving a question few people care about.

#### 2. Rising Above Reality

Research should not stop at describing reality.

It should scientificize, formalize, theorize, or computationalize the real problem into an analyzable form.

Examples include:

- defining primitives,
- specifying a statistical object, estimand, hypothesis, optimization objective, or decision variable,
- building a model,
- deriving theoretical results,
- designing an algorithm,
- constructing an evaluable experimental framework.

#### 3. Returning to Reality

Any notion of "better" in the model should eventually be reflected in real-world or scientific value.

Examples include:

- profit improvement,
- cost reduction,
- efficiency gain,
- green economy,
- social benefit,
- platform performance,
- statistical validity,
- computational efficiency,
- decision quality,
- information value.

If theory or experiments cannot map back to real interpretation, they risk becoming technical decoration.

---

## 3. Core Contribution Diagnosis

Contribution Design should begin by diagnosing the project's unified core contribution. It should not begin by listing contribution points.

### 3.1 Unified Core Q&A

Every project should attempt to answer:

- What is the core question?
- Why does this question matter?
- Why has existing literature not answered it?
- What is the new answer?
- What boundary of knowledge does this answer expand?
- Do the method, theory, data, and experiments jointly serve this answer?

Recommended output format:

```text
Core Question:
Core Answer:
Boundary of Knowledge Expanded:
Unified Contribution Lens:
```

---

### 3.2 Contribution Coherence

Evaluate whether the project's contribution is coherent.

A coherent contribution usually has:

* one clear main question;
* one primary new perspective;
* methods, experiments, data, and theory organized around the main question;
* evidence mapped to claims;
* no unrelated modules added merely to make the project look richer.

A fragmented contribution often has:

* too many goals;
* weak connections between method, data, and experiments;
* contribution points that look like a menu;
* theory and empirical results serving different questions;
* managerial insight disconnected from the model;
* a loose combination of fashionable elements.

---

### 3.3 Main Contribution vs. Auxiliary Components

Distinguish the main contribution from auxiliary components.

The main contribution should be:

* the project's core Q&A;
* the part that most clearly expands the boundary of knowledge;
* the organizing lens that other methods, experiments, data, and theory support.

Auxiliary components may include:

* data cleaning,
* extra experiments,
* robustness checks,
* implementation details,
* visualization,
* supplementary baselines,
* application examples.

Auxiliary components should not be presented as parallel core contributions unless they independently expand the boundary of knowledge.

---

## 4. Three Value Dimensions

A research question and its contribution should be evaluated through three value dimensions:

> Significancy → Theorization → Generalization

These are not three separate contribution items. They are three evaluation lenses for the same unified core Q&A.

---

### 4.1 Significancy

#### 4.1.1 Definition

Significancy asks:

* Is the problem important?
* Does the contribution have real-world, strategic, scientific, or methodological value?
* What loss, inefficiency, misunderstanding, or blind spot would remain without this research?

Significancy is not established by simply claiming that a setting is important. It requires explaining:

* why the problem matters;
* whom it matters to;
* what the research improves;
* what mechanism drives the improvement;
* whether there is a counter-intuitive finding;
* and why that counter-intuition is valuable.

---

#### 4.1.2 Evaluation Questions

### Real-World Origin

* What real setting does the problem come from?
* Is the problem real, or artificially constructed to connect literatures?
* Can the problem be illustrated through a concrete scenario?

### Improvement Target

What does the research improve?

Possible targets include:

* profit,
* cost,
* efficiency,
* green economy,
* social benefit,
* platform performance,
* operational performance,
* statistical validity,
* computational efficiency,
* data value,
* decision quality,
* other outcomes.

### Improvement Mechanism

* Why does the improvement occur?
* Is the mechanism algorithmic, statistical, managerial, platform-based, behavioral, or structural?
* Is the improvement only numerical, or can the mechanism be explained?

### Innovation and Breakthrough

* Does the project identify a new scientific algorithmic principle?
* Does it propose a new managerial mode or operational mechanism?
* Does it reveal a new data structure or platform mechanism?
* Does it provide a new evaluation or experimental framework?

### Counter-Intuitive Value

* Is there a counter-intuitive conclusion?
* What would intuition suggest?
* Why is the intuition wrong?
* What loss would occur if one acted according to intuition?
* Does the counter-intuitive result reveal a new mechanism?

---

#### 4.1.3 Significancy Scoring

### Score 1: Weak Significancy

* The importance of the setting is vague.
* The project merely changes the application background.
* The improvement target is unclear.
* Real-world value is not explained.
* The problem looks like a literature assembly.
* Solving it would have limited value.

### Score 3: Moderate Significancy

* There is a clear real-world or methodological setting.
* The project can explain some value in cost, efficiency, accuracy, or decision quality.
* The mechanism is not yet strong.
* The counter-intuitive or strategic value is limited.
* The value is mainly supported by experimental results.

### Score 5: Strong Significancy

* The problem has clear strategic, practical, scientific, or methodological importance.
* The improvement target is concrete and important.
* The mechanism behind the improvement is explained.
* The project may produce counter-intuitive insight.
* It can explain what loss existing intuition or methods would cause.
* It has clear real-world or academic consequences.

---

### 4.2 Theorization

#### 4.2.1 Definition

Theorization asks:

* Does the project scientificize, formalize, or theorize a real problem?
* Does it transform a concrete setting into a more general analyzable problem?
* Does it provide deeper structural understanding beyond empirical observation?

Theorization does not always require a complex proof. However, a high-quality project should clearly express:

* primitives,
* target object,
* assumptions,
* model structure,
* mechanism,
* solution concept,
* evaluation logic.

For theory, algorithmic, and statistical methodology papers, theorization often further requires:

* theorem,
* closed-form solution,
* rate,
* bound,
* regret,
* asymptotic validity,
* recovery guarantee,
* approximation guarantee,
* or other formal results.

---

#### 4.2.2 Evaluation Questions

### Scientific Expression

* How is the real problem transformed into a scientific problem?
* Are the primitives clear?
* Is the statistical object, estimand, testing problem, optimization objective, or decision variable clearly defined?
* Is the model necessary rather than artificially complicated?

### Research Gap

* Is the gap clear?
* Is the gap challenging?
* Is the gap counter-intuitive or non-obvious?
* Does the gap go beyond "existing literature has not done this"?
* Can the gap be formally expressed?

### Formal Results

* Is there a closed-form solution?
* Are there theorem-based conclusions?
* Are there algorithmic guarantees?
* Is statistical validity established?
* Are there bounds or rates?
* Does the project provide a mechanism-level explanation?

### Insight Extraction

* Can the theoretical result be converted into managerial or statistical insight?
* Is the insight nontrivial?
* Does it have a counter-intuitive element?
* Does it explain a real phenomenon?

### Return to Reality

* How do the theoretical conclusions correspond to real mechanisms?
* Can examples, figures, simulations, or dataset experiments map the theory back to reality?
* Is the real setting a special case within the theoretical framework?

---

#### 4.2.3 Higher Forms of Theorization

### Closed-Form Solution

One of the strongest forms of theorization is a closed-form solution.

A closed-form solution can:

* characterize the optimal structure,
* reveal the mechanism,
* produce interpretable insight,
* show how parameters affect conclusions,
* connect theory to real decisions.

### Theorem-Based Conclusion

If a closed-form solution is not available, theorem-based conclusions may establish:

* consistency,
* asymptotic normality,
* regret bound,
* error bound,
* sample complexity,
* identification,
* recovery guarantee,
* valid inference,
* approximation ratio,
* optimality gap.

### Algorithmic Theoretical Contribution

For algorithmic research, solution contribution can be ranked as:

```text
Polynomial-time optimal solution
≥ Exact optimal algorithm
> Approximation algorithm with explicit bound or optimality gap
> Quality-efficiency tradeoff improvement
> Empirical comparison with existing algorithms only
```

For large-scale integer programming or complex computational problems, the contribution often lies in:

* higher efficiency under comparable solution quality;
* higher solution quality under comparable time budget;
* scalability;
* stability;
* implementability.

---

#### 4.2.4 Theorization Scoring

### Score 1: Weak Theorization

* The project mainly describes a real problem.
* Primitives are unclear.
* The gap is only "nobody has done this."
* There is no model, mechanism, or formal target.
* The method looks like an empirical combination.
* Theory or experiments do not explain why the method works.

### Score 3: Moderate Theorization

* The problem is clearly formalized.
* There is a model, method, or experimental framework.
* Some mechanism is explained.
* Theoretical results are limited.
* The gap is meaningful but not deeply challenging.
* Insights depend heavily on experimental results.

### Score 5: Strong Theorization

* The real problem is abstracted into a clear general problem.
* The gap is challenging or counter-intuitive.
* Primitives and target objects are clearly defined.
* The project provides a closed-form solution, theorem, guarantee, bound, or rigorous mechanism explanation.
* The theoretical result yields nontrivial insight.
* The result maps back to real-world value.

---

### 4.3 Generalization

#### 4.3.1 Definition

Generalization asks:

* Does the conclusion go beyond one dataset, firm, scenario, or parameter setting?
* Does the problem exist broadly?
* Can the method or conclusion transfer?

Generalization is not achieved by simply running more datasets. It requires explaining:

* the general existence of the problem;
* why the method applies to a class of problems;
* whether the conclusion holds under different conditions;
* where it fails;
* and whether failure cases can lead to new theoretical or practical patches.

---

#### 4.3.2 Evaluation Questions

### General Existence of the Problem

* Does the problem exist broadly?
* Is it specific to one firm, platform, or dataset?
* Can it be abstracted into a class of operational, statistical, or computational problems?

### Robustness and Sensitivity

* Is there robustness analysis?
* Is there sensitivity analysis?
* Do conclusions remain under key parameter changes?
* Do conclusions remain under changes in the data-generating process?
* Do conclusions remain under alternative baselines or metrics?

### Extensions

* Are extended settings considered?
* Are key assumptions relaxed or modified?
* Are additional constraints introduced?
* Are different markets, firms, platforms, datasets, or populations studied?

### Field Evidence and External Validity

* Is there a field experiment?
* Are there multiple firms or platforms?
* Are public and private datasets used complementarily?
* Is there evidence across scenarios?

### Failure and Patch

* When does the conclusion fail?
* Is the failure explained?
* Is a new theoretical or practical patch proposed?
* Can the patch be theorized and valued?
* Does the failure itself reveal a boundary condition?

---

#### 4.3.3 Generalization Scoring

### Score 1: Weak Generalization

* The result holds only in one specific dataset or setting.
* There is no robustness analysis.
* There is no sensitivity analysis.
* There are no extensions.
* Failure conditions are not discussed.
* The method is difficult to transfer.

### Score 3: Moderate Generalization

* There is some robustness or sensitivity analysis.
* The method appears applicable to a class of similar problems.
* External validity is limited.
* Extensions are incomplete.
* Boundary conditions are not fully clear.

### Score 5: Strong Generalization

* The problem is abstracted into a broadly existing problem class.
* Robustness, sensitivity, and extensions support the conclusion.
* There is cross-data, cross-setting, or field evidence.
* Boundary conditions are clearly stated.
* Failure cases are identified and explained.
* The conclusion extends the boundary of existing theory.

---

## 5. Evidence Alignment

Contribution cannot rely only on language. It requires an evidence path.

Each claim should correspond to at least one type of evidence:

* theory,
* algorithmic guarantee,
* numerical simulation,
* synthetic experiment,
* public dataset experiment,
* private dataset experiment,
* field experiment,
* ablation,
* robustness analysis,
* sensitivity analysis,
* reproduction,
* placebo or falsification test.

---

### 5.1 Evidence-Claim Mapping

The Contribution Design stage should build:

```text
Claim → Required Evidence → Current Status → Risk
```

Example:

```text
Claim: The proposed method is more reliable under sparse feedback.
Required Evidence: Simulation with controlled sparsity + dataset experiment.
Current Status: Not yet validated.
Risk: Baseline fairness and DGP design.
```

---

### 5.2 Evidence Strength

Different forms of evidence have different strength.

#### Weak Evidence

* A single case;
* one reported result;
* no baseline;
* no robustness;
* no ablation;
* no mechanism explanation.

#### Moderate Evidence

* Baselines are included;
* multiple parameter settings are tested;
* basic robustness is provided;
* dataset experiments are included;
* but mechanism explanation is limited.

#### Strong Evidence

* Baselines are reproduced;
* simulations test the mechanism;
* dataset experiments validate real-world relevance;
* ablations identify the source of improvement;
* robustness and sensitivity support generalization;
* theory or MineProof results support formal claims;
* claim-evidence alignment is explicit.

---

## 6. Journal-Fit Diagnosis

This rubric is not a final journal recommendation tool. It is intended to diagnose which contribution logic the project is closer to.

---

### 6.1 UTD24-Oriented Contribution

A UTD24-oriented project usually has:

* a strong real-world setting;
* a clear operational, platform, marketing, or IS problem;
* data or experiments that support managerial relevance;
* insights that return to practice;
* methods that serve the real problem;
* interpretable mechanisms;
* contribution beyond technical improvement.

Risks include:

* the method is too technical while the managerial problem is weak;
* the project has data but lacks theorization;
* the business setting is strong but the method is ordinary;
* managerial insight is added only after the fact.

---

### 6.2 Stat4-Oriented Contribution

A Stat4-oriented project usually has:

* a clear statistical object;
* methodological generality;
* well-defined inference, testing, estimation, recovery, prediction, or uncertainty goals;
* theoretical properties or formal validity as a central concern;
* applications that illustrate methodological value.

Risks include:

* the empirical setting dominates while the statistical problem is unclear;
* theoretical results are weak;
* the method is only an application of existing tools to new data;
* experiments do not reveal statistical properties.

---

### 6.3 Hybrid Contribution

A hybrid project usually has:

* a strong real-world data setting;
* a statistical or computational methodological problem arising from that setting;
* a method that generalizes to a class of operational or platform data problems;
* experiments and theory that jointly support the contribution;
* insights with both real-world and methodological value.

Risks include:

* touching both sides but satisfying neither;
* UTD24 reviewers finding the project too technical;
* statistics reviewers finding the project too applied;
* the main contribution being unclear;
* failure to explain which side provides the core contribution and which side provides supporting evidence.

---

## 7. Contribution Design Output

After using this rubric, the Contribution Design stage should output:

```text
1. Unified Core Q&A
2. Boundary of Knowledge Expanded
3. Significancy Diagnosis
4. Theorization Diagnosis
5. Generalization Diagnosis
6. Evidence-Claim Map
7. UTD24 / Stat4 / Hybrid Fit
8. Main Contribution vs. Auxiliary Components
9. Weaknesses and Risks
10. Required Next Evidence
11. MineProof TODO, if theory is needed
```

---

## 8. Common Failure Modes

Avoid the following errors when using this rubric:

1. Treating a paper's contribution section as the true contribution analysis.
2. Presenting contribution as a list of disconnected items.
3. Treating "the literature has not done this" as a sufficient gap.
4. Treating a complex real-world setting as automatic significancy.
5. Treating a new dataset as an automatic contribution.
6. Treating simulations as universal validation.
7. Treating method assembly as methodological innovation.
8. Packaging an intuitive conclusion as managerial insight.
9. Using theoretical results as decoration.
10. Reporting performance improvement without explaining mechanism.
11. Ignoring failure conditions.
12. Failing to distinguish main contribution from auxiliary materials.
13. Trying to satisfy both UTD24 and Stat4 without a unified contribution line.
14. Failing to build a claim-evidence map.
15. Claiming theoretical guarantees before MineProof validation.

---

## 9. Guiding Principle

The guiding principle of this rubric is:

> Contribution is not a stack of modules. It is the advancement of the boundary of knowledge through a unified core Q&A. Significancy explains why the question matters. Theorization explains how the real problem is scientificized and turned into deeper conclusions. Generalization explains why the conclusion is not an isolated case.

Data, algorithms, experiments, and theory should all serve this unified contribution rather than becoming loose contribution points of their own.

