# Workflow: Project Intake

## Purpose

This workflow converts a user's preliminary, literature-based research idea into a structured project card.

It should be used at the beginning of a new research project, before anchor paper analysis, contribution design, reproduction, coding, or experiment planning.

The goal is to clarify what the user wants to build and what information is needed next.

## Starting Assumption

The user is not asking for directionless automated research exploration.

The user usually has:
- one or more anchor papers,
- a rough idea inspired by those papers,
- a possible methodological extension,
- a candidate data setting,
- or a computational experiment in mind.

The assistant should help structure the idea, not replace the user's research judgment.

## Inputs

Collect or infer the following information:

1. Anchor papers
   - Which papers are the starting point?
   - Are PDFs, links, citations, or code available?
   - Which paper is the main anchor?

2. Preliminary idea
   - What does the user want to change, extend, combine, or test?
   - Is the idea about method, model, data, experiment, application, or decision process?

3. Research setting
   - What data are involved?
   - What units are observed?
   - What is sparse, biased, structured, endogenous, or sequential?
   - Is there an explicit decision/action, or is the task mainly inference, testing, representation, or structure recovery?

4. Intended contribution
   - What may be new?
   - Why might the problem matter?
   - Which existing limitation is being addressed?
   - Is the contribution expected to be methodological, empirical, computational, theoretical, or managerial/statistical?

5. Data availability
   - Is there a public dataset?
   - Is there a private dataset?
   - Is the dataset unique?
   - Is synthetic data needed?

6. Code availability
   - Is there official code from the anchor paper?
   - Is there third-party code?
   - Are there known baselines with implementations?
   - Is reproduction feasible?

7. Target outlet logic
   - Is the project closer to UTD24-style operations/platform/marketing/IS research?
   - Is it closer to statistics methodology?
   - Is it hybrid?
   - Is the current idea too applied, too technical, or under-motivated?

8. Theory boundary
   - Is a theorem likely needed?
   - If yes, what kind of theorem might be needed?
   - Do not attempt the proof here.
   - Record this as a MineProof TODO.

## Procedure

### Step 1: Restate the idea

Restate the user's idea in a precise but provisional form.

Use the structure:

- Starting point:
- Observed limitation:
- Proposed change:
- Intended validation:
- Possible contribution:

Do not overclaim novelty.

### Step 2: Classify the project along four dimensions

Classify the project along four separate dimensions. Do not force the project into a single category.

#### 2.1 Research Objective

What is the primary research objective?

- Estimation
- Inference
- Prediction
- Hypothesis testing
- Causal identification
- Measurement / data construction
- Latent structure recovery
- Optimization
- Decision-making / policy design
- Mechanism design / incentives
- Experiment design
- Evaluation / benchmarking
- Methodological unification or generalization
- Other:

#### 2.2 Methodological Core

What is the main methodological core?

- Statistical modeling
- High-dimensional statistics
- Bayesian methods
- Econometric methods
- Causal inference
- Experimental design
- Machine learning
- Representation learning
- Matrix / tensor methods
- Optimization
- Online learning / bandits
- Dynamic programming / stochastic control
- Simulation-based methods
- Computational social science / text analytics
- LLM-assisted measurement or data construction
- Other:

#### 2.3 Data or Problem Structure

What structure makes the problem nontrivial?

- Sparse data
- High-dimensional data
- Panel data
- Time-series data
- Network data
- Matrix or tensor data
- Text or multimodal data
- Partial feedback
- Missing or censored data
- Selection bias
- Endogenous data generation
- Strategic behavior
- Dynamic or sequential data
- Long-tail distribution
- Heterogeneous treatment or response
- Multiple agents or markets
- Other:

#### 2.4 Validation Mode

How can the idea be validated?

- Theoretical result
- Numerical simulation
- Synthetic experiment
- Public dataset experiment
- Private/proprietary dataset experiment
- Benchmark comparison
- Ablation study
- Robustness analysis
- Case study
- Reproduction of anchor paper
- Empirical falsification or placebo test
- Other:

If the project has no explicit action, policy, or decision variable, do not force it into a decision-making frame. Instead, classify it under estimation, inference, measurement, latent structure recovery, prediction, or evaluation as appropriate.

### Step 3: Identify the research object and data unit

Clarify what is being studied and what each observation represents.

Do not rely only on application-specific labels such as products, users, campaigns, or reviews. Identify the object at a methodological level.

#### 3.1 Unit of analysis

What is the main unit being analyzed?

Examples:
- individual unit
- item/product/unit of content
- firm/organization/platform
- market/category/region
- user/session/journey
- treatment/control unit
- variable/feature/covariate
- document/text/review
- node/edge/subgraph
- matrix row/column entry
- tensor mode/entry
- time period/event
- algorithm/policy
- dataset/source/provider
- latent factor/component
- other:

#### 3.2 Observational unit

What does one row, record, sample, event, or observation correspond to?

Examples:
- one user-item interaction
- one product-time observation
- one firm-year observation
- one treatment-unit observation
- one experimental subject
- one transaction
- one text document
- one time period
- one network edge
- one matrix/tensor entry
- one simulated instance
- one policy episode
- other:

#### 3.3 Target quantity or object to recover

What is the target of estimation, inference, recovery, prediction, or optimization?

Examples:
- mean, coefficient, parameter, or functional
- treatment effect or heterogeneous effect
- latent factor, embedding, or representation
- low-rank structure
- hypothesis or rejection decision
- prediction rule
- ranking or score
- policy or decision rule
- optimal allocation
- causal effect
- uncertainty measure
- test statistic or confidence interval
- value of information or data
- other:

#### 3.4 Outcome, signal, or feedback

What is observed as the outcome, signal, or feedback?

Examples:
- continuous outcome
- binary outcome
- count outcome
- ranking/comparison
- text-derived signal
- click/view/purchase/event
- treatment response
- reward/cost/profit
- missingness/censoring indicator
- network tie
- time-to-event outcome
- experimental response
- other:

#### 3.5 Data structure

Clarify the data structure.

Mark all that apply:
- cross-sectional
- panel / longitudinal
- time series
- event sequence
- network / graph
- matrix
- tensor
- text / document corpus
- multimodal data
- experimental data
- observational data
- simulated data
- sequential decision data
- partial feedback data
- missing/censored data
- high-dimensional data
- sparse data
- other:

#### 3.6 Role of decisions or interventions

Clarify whether the project involves an explicit action, policy, intervention, or design variable.

- If yes, specify the decision/intervention and its feedback.
- If no, classify the task as estimation, inference, measurement, prediction, structure recovery, evaluation, or explanation rather than decision-making.

### Step 4: Identify the anchor-paper relationship

For each anchor paper, mark the intended relationship:

- borrow setting,
- borrow method,
- borrow benchmark,
- borrow proof idea,
- borrow dataset,
- borrow experiment design,
- challenge assumption,
- fix limitation,
- extend to new data,
- combine with another literature.

If this cannot yet be done, mark it as unresolved.

### Step 5: Draft the contribution hypothesis

Create a provisional contribution hypothesis.

It should be written as:

> The project may contribute by [methodological or analytical move], which addresses [limitation of anchor literature] in settings with [data/problem feature], and can be evaluated through [reproduction/numerical experiment/dataset experiment].

This is only a hypothesis, not a confirmed claim.

### Step 6: Identify feasibility and risk

Record:

- data risk,
- code/reproduction risk,
- baseline risk,
- identification/inference risk,
- experiment design risk,
- journal-fit risk,
- theory risk,
- scope risk.

### Step 7: Generate the Project Card

Use `templates/project-card.md`.

The output should be saved or presented as:

- `reports/00_project-card.md`

### Step 8: Stop at checkpoint

After generating the Project Card, do not proceed automatically to implementation.

Ask for or record the user's decision on the next stage:

- revise project idea,
- analyze anchor papers,
- build contribution rubric,
- search for code,
- plan reproduction,
- plan data/simulation,
- hand theory questions to MineProof.

## Output Requirements

The Project Card should be concise but complete.

It should distinguish:

- known information,
- user assumptions,
- assistant interpretation,
- unresolved questions,
- next actions.

Use labels such as:

- Confirmed
- Inferred
- Unclear
- Needs user decision
- MineProof pending

## Common Failure Modes

Avoid the following:

1. Turning the task into broad literature monitoring.
2. Inventing a new topic unrelated to the user's anchor papers.
3. Claiming novelty before comparing with anchor papers.
4. Jumping to coding before defining contribution.
5. Treating all projects as decision-making problems.
6. Ignoring whether data and code are available.
7. Treating private data as automatically valuable.
8. Treating simulation as a substitute for real validation.
9. Writing theoretical claims without proof.
10. Overfitting the project to one dataset without discussing generality.

## Interaction Policy

Do not ask the user to manually complete the full project-card template.

Instead:
1. Draft the Project Card from the user's message and available project files.
2. Mark missing information as `Unclear`, `Unknown`, or `Needs user decision`.
3. Ask at most 3 high-impact clarification questions, only when needed to choose the next stage.
4. Do not block progress on minor missing details.
5. Stop after the Project Card and wait for the user's decision before proceeding to anchor paper analysis, reproduction, or implementation.
