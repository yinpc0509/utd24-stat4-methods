# Positioning

## 1. Core Identity

`utd24-stat4-methods` is a skill for developing high-quality methodological research projects from literature-based ideas.

It is not designed for directionless automated research exploration, generic paper summarization, or writing polishing. Instead, it helps the user move from anchor papers and preliminary ideas toward reproducible, experimentally grounded, and auditable research projects.

The core object of this skill is:

> statistical, computational, and decision-analytic methods for operational, platform, and structured empirical data.

The skill supports projects that aim to develop, evaluate, or extend methods for constructing, extracting, validating, and using signals from complex data environments.

Relevant methodological areas include, but are not limited to:

- statistical inference,
- hypothesis testing,
- causal inference,
- factor and tensor methods,
- high-dimensional statistics,
- computational methods,
- optimization,
- online learning,
- numerical simulations,
- dataset experiments,
- and decision-analytic methods.

The goal is to help the user:

- clarify a research idea grounded in existing papers,
- identify the limitations of anchor papers,
- design a plausible contribution,
- plan baseline reproduction,
- design numerical experiments,
- design dataset experiments,
- audit whether claims are supported by evidence,
- and prepare structured materials for later paper writing and theory development.

---

## 2. Why UTD24-Stat4

The terms `UTD24` and `Stat4` are used as research-standard signals, not as strict publication boundaries.

This skill does not require every project to target both UTD24 journals and top statistics journals. Instead, it uses these two labels to represent two complementary standards for methodological research.

### 2.1 What UTD24 Represents

In this skill, `UTD24` refers to the standards associated with top management and business-school journals, especially in operations, management science, information systems, marketing, and platform research.

UTD24-style research usually requires:

- a meaningful operational, platform, market, or organizational setting;
- a clearly motivated problem formulation;
- a method or model that clarifies a real managerial or operational issue;
- evidence that connects the method to the practical problem;
- nontrivial managerial, operational, platform, or statistical insight.

In short:

> UTD24 represents relevance, problem framing, managerial insight, and evidence-based contribution.

### 2.2 What Stat4 Represents

In this skill, `Stat4` refers to the standards associated with top statistics research, such as the methodological rigor represented by journals like *Annals of Statistics*, *JASA*, *Biometrika*, and *JRSSB*.

Stat4-style research usually requires:

- a clear statistical object;
- a well-defined estimation, inference, testing, prediction, recovery, or uncertainty quantification target;
- attention to validity, bias, variance, uncertainty, sampling, dependence, selection, or asymptotics;
- methodological generality beyond one empirical setting;
- formal reasoning when theoretical claims are made.

In short:

> Stat4 represents methodological rigor, statistical validity, generality, and formal reasoning.

### 2.3 Relationship Between UTD24 and Stat4

A project may be closer to UTD24 if it has:

- a strong operational or platform setting,
- distinctive data,
- credible computational or empirical evidence,
- and meaningful managerial or operational insight.

A project may be closer to Stat4 if it has:

- a clear statistical target,
- methodological generality,
- rigorous inference or recovery goals,
- and formal statistical reasoning.

A project may also be hybrid if it is motivated by operational or platform data but contributes primarily to statistical methodology, computational experimentation, inference, factor modeling, or experimental design.

This skill should help determine whether a project is primarily:

- UTD24-oriented,
- Stat4-oriented,
- or hybrid.

It should also clarify which side provides the main contribution and which side provides supporting evidence.

---

## 3. Target Research Class

This skill is intended for projects that start from existing papers and aim to develop a research idea into a reproducible methodological project.

### 3.1 Literature-Based Method Development

The user usually starts with one or more anchor papers and wants to:

- borrow a setting,
- modify a method,
- change the data structure,
- improve the experimental design,
- extend the application setting,
- challenge a key assumption,
- reproduce a baseline,
- or develop a new method based on limitations in existing work.

The skill should not treat anchor papers as objects for generic summarization. Anchor papers should be analyzed in terms of how they support, motivate, constrain, or challenge the proposed project.

### 3.2 Methods for Complex Data Environments

Suitable projects often involve one or more of the following data or problem features:

- sparsity,
- high dimensionality,
- selective observation,
- missingness or censoring,
- endogenous data generation,
- sequential feedback,
- long-tail distributions,
- multi-stage behavior,
- structured data,
- text or LLM-constructed signals,
- platform-generated data,
- operational process data,
- or benchmark datasets for method evaluation.

### 3.3 Research Requiring Computational Evidence

This skill is especially suitable for research that requires computational evidence, not merely conceptual discussion.

A project should usually have at least one credible evidence path, such as:

- reproduction of an anchor paper or baseline,
- numerical simulation,
- synthetic data experiment,
- public dataset experiment,
- private or proprietary dataset experiment,
- benchmark comparison,
- ablation study,
- robustness analysis,
- falsification test,
- or placebo-style empirical check.

### 3.4 Theory Is Allowed but Not Proved Here

Some projects may require theoretical results. This skill may identify and document possible theory needs, such as:

- candidate theorem statements,
- why the theorem matters,
- expected conclusion type,
- assumptions likely needed,
- relevant anchor papers,
- and proof obstacles.

However, formal theory development and proof checking are outside the scope of this skill. Those tasks should be delegated to MineProof.

---

## 4. Data Scope

The data scope of this skill is not ordinary business reporting data. It focuses on data structures that can support methodological research.

### 4.1 Main Data Types

Relevant data may include:

- platform behavior data,
- e-commerce or marketplace data,
- advertising exposure, click, conversion, bidding, and budget data,
- recommendation, search, and ranking data,
- product attribute, review, and rating data,
- user journey or multi-stage behavior data,
- operational process data,
- experimental or quasi-experimental data,
- text, image, or multimodal data,
- LLM-extracted or LLM-constructed structured signals,
- data procurement, data provision, or data valuation data,
- public benchmark datasets,
- private or proprietary datasets.

These examples are not exhaustive. They should be treated as illustrations rather than boundaries.

### 4.2 Data Structures

Relevant data structures may include:

- cross-sectional data,
- panel or longitudinal data,
- time series,
- event sequences,
- networks or graphs,
- matrices,
- tensors,
- text corpora,
- multimodal data,
- experimental data,
- observational data,
- simulated data,
- sequential decision data,
- partial feedback data,
- missing or censored data,
- high-dimensional sparse data.

### 4.3 Private Data

Private or proprietary data are not automatically a contribution.

Private data are valuable only when they support at least one of the following:

- reveal a phenomenon that public data cannot observe;
- validate a real operational or platform mechanism;
- support a new method-evaluation setting;
- provide external validity closer to real practice;
- complement simulations or public benchmarks;
- produce interpretable managerial, operational, platform, or statistical insight.

If private data cannot be released, the project should consider:

- whether code can be released;
- whether anonymized summary statistics can be disclosed;
- whether synthetic replication can be provided;
- whether public datasets can provide supporting validation;
- and whether the limitations of the private data can be clearly documented.

---

## 5. Methodological Scope

This skill covers a broad class of statistical, computational, and decision-analytic methods.

### 5.1 Statistical Methods

Relevant statistical methods include:

- estimation,
- statistical inference,
- hypothesis testing,
- confidence intervals,
- multiple testing,
- asymptotic analysis,
- high-dimensional statistics,
- factor models,
- matrix and tensor methods,
- missing data methods,
- measurement error methods,
- uncertainty quantification,
- valid inference under dependence, selection, censoring, or adaptivity.

### 5.2 Computational Methods

Relevant computational methods include:

- machine learning,
- representation learning,
- optimization algorithms,
- simulation-based methods,
- computational text analytics,
- LLM-assisted measurement,
- benchmark construction,
- scalable implementation,
- numerical experiments,
- empirical algorithm evaluation.

### 5.3 Decision-Analytic Methods

Relevant decision-analytic methods include:

- online learning,
- contextual bandits,
- dynamic decision-making,
- policy learning,
- resource or budget allocation,
- experimental design,
- data valuation,
- data procurement,
- mechanism-aware or incentive-aware learning,
- stochastic control,
- decision-focused evaluation.

### 5.4 No Forced Framing

This skill should not force all projects into a single methodological category.

Not every project is machine learning.  
Not every project has an explicit decision variable.  
Not every project requires a theorem.  
Not every project has private data.  
Not every project is primarily managerial.

A project may primarily focus on:

- estimation,
- inference,
- measurement,
- latent structure recovery,
- prediction,
- optimization,
- evaluation,
- decision-making,
- mechanism design,
- experimental design,
- or methodological generalization.

The classification should follow the project, not the user's past research examples.

---

## 6. Contribution Orientation

**This section is provisional and should be replaced after a more refined contribution-analysis framework is developed.**

This skill focuses on contributions that can support credible paper-level claims. The purpose is not merely to run code or produce empirical tables, but to build a coherent chain from research question to method, evidence, and insight.

A project may involve several types of contribution.

### 6.1 Problem Formulation Contribution

The project may contribute by formulating a new or clearer research problem.

Examples include:

- abstracting a real operational or platform issue into a researchable methodological problem;
- identifying a data-generating mechanism ignored by existing methods;
- translating practical constraints into clear model primitives;
- reframing an existing setting to expose a new statistical, computational, or decision problem.

### 6.2 Methodological Contribution

The project may contribute by proposing a new method, algorithm, estimator, test, decomposition, experimental design, or evaluation framework.

A methodological contribution should not be merely:

- a change of dataset,
- a parameter tuning exercise,
- a direct application of an existing method,
- or a loose combination of known components.

The core methodological difference from anchor papers should be explicit.

### 6.3 Data or Measurement Contribution

The project may contribute by constructing a new data structure, measurement framework, or operational signal.

Examples include:

- extracting structured signals with LLMs;
- constructing preference comparisons from journey data;
- building product-attribute-time tensors from reviews;
- defining operational metrics from platform behavior;
- creating a dataset or benchmark that reveals a meaningful methodological challenge.

### 6.4 Computational Evidence Contribution

The project may contribute through a strong computational evidence chain.

Such evidence may include:

- baseline reproduction,
- simulation-based mechanism tests,
- synthetic experiments,
- ablation studies,
- robustness checks,
- benchmark comparisons,
- public dataset validation,
- private dataset validation.

Computational evidence should be connected to explicit claims.

### 6.5 Insight Contribution

The project may contribute by generating nontrivial statistical, managerial, operational, or platform insight.

A useful insight should go beyond saying that the proposed method performs better. It should clarify:

- why it performs better,
- under what conditions it performs better,
- when it fails,
- what mechanism explains the result,
- and how the result changes understanding of the problem.

---

## 7. Exclusions

This skill should not be used for the following tasks unless the user explicitly asks for them.

### 7.1 Directionless Literature Monitoring

This skill is not for:

- daily paper monitoring,
- generic search for recent papers,
- broad literature collection without anchor papers,
- or accumulation of references without a research intention.

### 7.2 Generic Paper Summarization

If the user only wants to know what a paper says, a paper-reading or summarization workflow is more appropriate.

This skill should be used when a paper functions as an anchor paper, baseline source, method source, dataset source, experiment source, or object of critique for a new project.

### 7.3 Pure Writing or Formatting Tasks

This skill is not for:

- grammar polishing,
- citation formatting,
- cover letters,
- generic introduction writing,
- or reviewer response drafting.

Those tasks should be handled by writing or paper-oriented skills.

### 7.4 Finance or Accounting Analytics

Unless explicitly requested, this skill should not drift into:

- asset pricing,
- corporate finance,
- accounting reports,
- auditing,
- financial statement analysis,
- capital market analytics,
- or financial risk management.

This exclusion is not a judgment of those fields. It is a boundary choice: this skill is designed for operational, platform, and statistical methods rather than finance/accounting analytics.

### 7.5 Generic AI Application Packaging

This skill should not be used to package a generic “AI + X” project that lacks:

- a clear methodological contribution,
- a clear data structure,
- a meaningful baseline,
- computational audit,
- or evidence linked to claims.

### 7.6 Formal Proof Development

This skill should not generate unsupported theorem proofs.

If theoretical work is needed, it should generate a MineProof TODO rather than presenting unverified formal results.

---

## 8. Boundary with MineProof

`utd24-stat4-methods` and MineProof are complementary.

### 8.1 What This Skill Handles

This skill handles:

- research problem clarification,
- anchor paper analysis,
- limitation identification,
- contribution design,
- data and code feasibility analysis,
- reproduction planning,
- numerical experiment planning,
- dataset experiment planning,
- claim-evidence audit,
- and paper-ready evidence packaging.

### 8.2 What MineProof Handles

MineProof handles:

- theorem formulation,
- assumption design,
- proof strategy,
- technical lemma mining,
- proof checking,
- asymptotic theory,
- regret bounds,
- error bounds,
- inference validity,
- and formal mathematical verification.

### 8.3 Handoff Format

When this skill identifies a theory need, it should record:

- candidate theorem,
- why it matters,
- expected conclusion,
- possible assumptions,
- relevant anchor papers,
- proof obstacles,
- and empirical or simulation evidence motivating the theorem.

These items should be handed off to MineProof rather than resolved within this skill.

---

## 9. Practical Use

`positioning.md` is a reference file for scope control and research-style calibration.

It should be consulted in the following situations.

### 9.1 Project Intake

Use it to determine whether a new idea belongs within the scope of this skill.

### 9.2 Contribution Design

Use it to decide whether the project is closer to UTD24, Stat4, or a hybrid methodological contribution.

### 9.3 Anchor Paper Analysis

Use it to analyze anchor papers by their role in the project, rather than summarizing them generically.

### 9.4 Experiment Planning

Use it to ensure that experiments serve methodological claims rather than functioning as decorative results.

### 9.5 Claim-Evidence Audit

Use it to check whether the project’s claims are consistent with the intended methodological positioning.

---

## 10. Guiding Principle

The guiding principle of this skill is:

> Start from anchor papers and the user's preliminary idea; clarify the contribution before implementation; treat experiments as evidence rather than decoration; separate theory needs from unsupported proof claims; and build a reproducible, auditable path from idea to paper-ready materials.

In short:

> Anchor-driven, contribution-first, reproduction-aware, experiment-grounded, audit-gated, and theory-separated.