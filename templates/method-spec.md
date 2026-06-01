# Method Specification

## 0. Metadata

- Project name:
- Date:
- Current stage: Method Specification
- Status: Draft / Revised / Approved
- Based on:
  - Project Card:
  - Anchor Paper Notes:
  - Contribution Design:
  - Go / No-Go Report:
  - Reproduction Plan:
  - Reproduction Report:
  - Method Specification Workflow:
- Main user decision needed:

---

## 1. Method Overview

### 1.1 Method Name

- 

### 1.2 One-Sentence Description

Write one sentence describing the proposed method.

- 

### 1.3 Contribution Claim Supported

Which contribution claim does this method support?

- 

### 1.4 Method Status

Choose one:

- [ ] Conceptual draft
- [ ] Specification ready for implementation
- [ ] Implementation in progress
- [ ] Implemented but not validated
- [ ] Revised after experiments
- [ ] Unclear

### 1.5 Should This Method Proceed?

Choose one:

- [ ] Proceed to implementation planning
- [ ] Proceed to numerical experiment design
- [ ] Proceed to dataset experiment design
- [ ] Revise method specification
- [ ] Return to contribution design
- [ ] Return to Go / No-Go evaluation
- [ ] Prepare MineProof handoff
- [ ] Stop project

Reason:

- 

---

## 2. Link to Contribution Design

### 2.1 Unified Core Q&A

- Core question:
- Core answer:
- Boundary of knowledge to expand:
- Unified contribution lens:

### 2.2 Main Contribution

- 

### 2.3 Evidence-Claim Map Item

| Claim | Method Role | Required Evidence | Current Status |
|---|---|---|---|
|  |  |  | Evidence pending / MineProof pending / Partially supported / Supported / Unclear |

### 2.4 Why This Method Is Needed

Explain why the proposed contribution cannot be established without this method or method component.

- 

### 2.5 What This Method Does Not Claim

List claims that should not be made from this method.

- 
- 
- 

---

## 3. Relationship to Anchor Methods and Baselines

### 3.1 Main Anchor Method / Baseline

- Paper or baseline:
- Method name:
- Role in current project:

### 3.2 Relationship Type

Mark all that apply:

- [ ] Extends an anchor method
- [ ] Modifies an anchor method
- [ ] Replaces a baseline component
- [ ] Combines methodological ideas
- [ ] Introduces new data construction
- [ ] Introduces new estimator
- [ ] Introduces new test
- [ ] Introduces new optimization or decision rule
- [ ] Introduces new evaluation protocol
- [ ] Challenges an assumption
- [ ] Addresses a known failure mode
- [ ] Other:

### 3.3 Borrow / Modify / Challenge / Replace

| Category | Description |
|---|---|
| What we borrow |  |
| What we modify |  |
| What we challenge |  |
| What we replace |  |
| What we keep unchanged |  |
| Main comparison baseline |  |

### 3.4 Baseline Failure Mode Addressed

- 

### 3.5 Risk of Being Only a Minor Baseline Tweak

Choose one:

- [ ] Low
- [ ] Medium
- [ ] High
- [ ] Unclear

Explanation:

- 

---

## 4. Method Classification

Classify the method along multiple dimensions. Do not force it into one category.

### 4.1 Research Function

Mark all that apply:

- [ ] Estimation
- [ ] Inference
- [ ] Prediction
- [ ] Hypothesis testing
- [ ] Latent structure recovery
- [ ] Optimization
- [ ] Decision-making
- [ ] Measurement / data construction
- [ ] Evaluation / benchmarking
- [ ] Experimental design
- [ ] Other:

Primary research function:

- 

Secondary research functions:

- 

---

### 4.2 Method Form

Mark all that apply:

- [ ] Model
- [ ] Estimator
- [ ] Test
- [ ] Algorithm
- [ ] Policy
- [ ] Representation
- [ ] Decomposition
- [ ] Experimental protocol
- [ ] Data construction pipeline
- [ ] Benchmark framework
- [ ] Other:

Primary method form:

- 

Secondary method forms:

- 

---

### 4.3 Technical Family

Mark all that apply:

- [ ] Statistical modeling
- [ ] High-dimensional statistics
- [ ] Causal inference
- [ ] Factor / tensor methods
- [ ] Optimization
- [ ] Online learning / bandits
- [ ] Machine learning
- [ ] Bayesian methods
- [ ] Simulation-based methods
- [ ] LLM-assisted measurement
- [ ] Other:

Primary technical family:

- 

Secondary technical families:

- 

### 4.4 Why This Classification Matters

- 

---

## 5. Data Interface

### 5.1 Observation Unit

What does one observation, record, sample, event, or instance correspond to?

- 

### 5.2 Data Structure

Mark all that apply:

- [ ] Cross-sectional data
- [ ] Panel / longitudinal data
- [ ] Time series
- [ ] Event sequence
- [ ] Network / graph
- [ ] Matrix
- [ ] Tensor
- [ ] Text / document corpus
- [ ] Multimodal data
- [ ] Experimental data
- [ ] Observational data
- [ ] Simulated data
- [ ] Sequential decision data
- [ ] Partial feedback data
- [ ] Missing / censored data
- [ ] High-dimensional data
- [ ] Sparse data
- [ ] Other:

### 5.3 Required Fields

| Field | Meaning | Type | Required? | Notes |
|---|---|---|---|---|
|  |  |  | Yes / No |  |

### 5.4 Optional Fields

| Field | Meaning | When Used | Notes |
|---|---|---|---|
|  |  |  |  |

### 5.5 Actions, Treatments, Outcomes, Signals, or Feedback

- Action / decision variable:
- Treatment:
- Outcome:
- Signal:
- Feedback:
- Missingness / censoring indicator:
- Other:

### 5.6 Indexing Structure

Mark or describe applicable indexes:

- User:
- Item / product:
- Time:
- Category:
- Market:
- Firm:
- Platform:
- Experiment unit:
- Matrix row / column:
- Tensor mode:
- Network node / edge:
- Other:

### 5.7 Data Assumptions

| Assumption | Why Needed | Risk |
|---|---|---|
|  |  |  |

### 5.8 Unavailable Fields

List fields that would be useful but are unavailable.

| Field | Why Useful | Consequence of Missing |
|---|---|---|
|  |  |  |

### 5.9 Potential Unfair Information Advantage

Does the proposed method use information unavailable to baselines?

- [ ] Yes
- [ ] No
- [ ] Unclear

If yes:

- Extra information used:
- Why it is justified:
- Is it part of the contribution?
- How fairness will be controlled:

---

## 6. Target Object and Output

### 6.1 Target Object

Mark all that apply:

- [ ] Parameter
- [ ] Score
- [ ] Ranking
- [ ] Latent factor
- [ ] Embedding
- [ ] Tensor decomposition
- [ ] Estimate
- [ ] Confidence interval
- [ ] p-value
- [ ] Rejection decision
- [ ] Policy
- [ ] Allocation
- [ ] Prediction
- [ ] Representation
- [ ] Diagnostic metric
- [ ] Benchmark result
- [ ] Other:

Primary target object:

- 

### 6.2 Method Output

- 

### 6.3 Output Interpretation

What does the output mean?

- 

### 6.4 How the Output Supports the Contribution

- 

### 6.5 How the Output Will Be Evaluated

- 

### 6.6 What the Output Cannot Be Interpreted As

- 
- 
- 

---

## 7. Method Components

Decompose the proposed method into components.

| Component | Purpose | Input | Output | Borrowed / Modified / New / Implementation Detail | Claim Supported |
|---|---|---|---|---|---|
| Data construction |  |  |  |  |  |
| Measurement / signal extraction |  |  |  |  |  |
| Model specification |  |  |  |  |  |
| Objective / loss function |  |  |  |  |  |
| Estimation procedure |  |  |  |  |  |
| Optimization algorithm |  |  |  |  |  |
| Inference procedure |  |  |  |  |  |
| Uncertainty quantification |  |  |  |  |  |
| Prediction module |  |  |  |  |  |
| Decision rule |  |  |  |  |  |
| Evaluation protocol |  |  |  |  |  |

Additional components:

- 

### 7.1 Components Not Used

List components that might seem relevant but are intentionally not used.

| Component Not Used | Reason |
|---|---|
|  |  |

---

## 8. Novelty-Bearing Components

Identify which components carry the actual methodological contribution.

Use the following labels:

- Core novelty
- Supporting novelty
- Borrowed component
- Implementation detail
- Unclear

| Component | Novelty Level | Why It Is or Is Not Novel | Evidence Needed |
|---|---|---|---|
|  | Core / Supporting / Borrowed / Implementation / Unclear |  |  |

### 8.1 Core Novelty

- 

### 8.2 Supporting Novelty

- 

### 8.3 Borrowed Components

- 

### 8.4 Implementation Details Not to Be Claimed as Contributions

- 

### 8.5 Novelty Risks

- 

---

## 9. Mechanism of Improvement

### 9.1 Baseline Failure Mode

What failure mode of the baseline or anchor method does the proposed method address?

- 

### 9.2 Proposed Mechanism

Why should the proposed method work better?

- 

### 9.3 Mechanism Type

Mark all that apply:

- [ ] Reduces bias
- [ ] Reduces variance
- [ ] Reduces regret
- [ ] Reduces prediction error
- [ ] Reduces noise
- [ ] Improves stability
- [ ] Handles sparsity
- [ ] Corrects selection
- [ ] Handles missingness / censoring
- [ ] Exploits low-rank structure
- [ ] Exploits temporal structure
- [ ] Exploits network structure
- [ ] Improves robustness
- [ ] Improves computational efficiency
- [ ] Enables valid inference
- [ ] Improves decision quality
- [ ] Improves interpretability
- [ ] Other:

### 9.4 Why the Method Addresses the Failure Mode

- 

### 9.5 Expected Advantage

- 

### 9.6 Evidence Needed

| Mechanism Claim | Evidence Needed | Source |
|---|---|---|
|  | Simulation / Dataset experiment / MineProof / Ablation / Robustness / Other |  |

### 9.7 MineProof Need

- [ ] Yes
- [ ] No
- [ ] Unclear

Reason:

- 

---

## 10. Beyond-Anchor Design Requirements

This section identifies what the anchor paper's method, experiment, data, or evaluation design does not capture but the user's contribution may need to capture.

This is a human-in-the-loop design gate. The assistant should propose options, but the researcher should choose which beyond-anchor directions to keep.

### 10.1 What the Anchor Paper Does Not Capture

Mark all that apply and explain.

- [ ] Missing mechanism
- [ ] Missing data regime
- [ ] Missing evaluation metric
- [ ] Missing baseline
- [ ] Missing real-world constraint
- [ ] Missing failure case
- [ ] Missing external validity evidence
- [ ] Missing theory or formal validity
- [ ] Missing downstream decision value
- [ ] Other:

Explanation:

- 

### 10.2 Why the Original Experimental Design Is Insufficient

Explain why the anchor paper's original design cannot fully support the current project's contribution claims.

- 

### 10.3 Candidate Beyond-Anchor Directions

| Direction | Type | What It Adds | Contribution Value | Cost | Researcher Decision |
|---|---|---|---|---|---|
|  | Mechanism / Setting / Evaluation / Theory / Data |  | High / Medium / Low | High / Medium / Low | Keep / Drop / Revise / Unclear |

### 10.4 Mechanism Extension Options

Use this when the project needs to reveal or validate a mechanism not captured by the anchor paper.

Mark all that apply:

- [ ] Sparsity
- [ ] Biased observation
- [ ] Missingness
- [ ] Censoring
- [ ] Endogeneity
- [ ] Long-tail distribution
- [ ] Nonstationarity
- [ ] Strategic behavior
- [ ] Multi-stage behavior
- [ ] Heterogeneous effects
- [ ] Uncertainty calibration
- [ ] Inference validity
- [ ] Failure-mode analysis
- [ ] Other:

Selected mechanism extension:

- 

Reason:

- 

### 10.5 Setting Extension Options

Use this when the project needs a richer or more realistic setting than the anchor paper.

Mark all that apply:

- [ ] Move from synthetic data to real operational data
- [ ] Move from public benchmarks to private platform data
- [ ] Move from complete feedback to partial feedback
- [ ] Move from single-stage behavior to journey or funnel data
- [ ] Move from one firm/category/platform to multiple settings
- [ ] Add operational constraints not present in the anchor paper
- [ ] Add temporal, market, category, or population heterogeneity
- [ ] Other:

Selected setting extension:

- 

Reason:

- 

### 10.6 Evaluation Extension Options

Use this when the anchor paper's metrics do not measure what the user's contribution claims.

Mark all that apply:

- [ ] Ranking stability
- [ ] Inference validity
- [ ] Uncertainty calibration
- [ ] Downstream decision value
- [ ] Profit / cost / budget feasibility
- [ ] Regret
- [ ] Robustness
- [ ] External validity
- [ ] Fairness
- [ ] Interpretability
- [ ] Failure-case performance
- [ ] Other:

Selected evaluation extension:

- 

Reason:

- 

### 10.7 Theory Extension Options

Use this when the project needs formal reasoning not provided by the anchor paper.

Mark all that apply:

- [ ] Validity under adaptivity
- [ ] Recovery under sparse observations
- [ ] Regret bound
- [ ] Approximation bound
- [ ] Robustness under distribution shift
- [ ] Closed-form or structural insight
- [ ] Computational complexity
- [ ] Inference validity
- [ ] Other:

Selected theory extension:

- 

MineProof needed?

- [ ] Yes
- [ ] No
- [ ] Unclear

Reason:

- 

### 10.8 Data or Measurement Extension Options

Use this when the contribution requires constructing a new signal or data object absent from the anchor paper.

Mark all that apply:

- [ ] LLM-extracted structured signals
- [ ] Journey-induced comparisons
- [ ] Product-attribute-time tensor
- [ ] Operational indicators from platform behavior
- [ ] New benchmark
- [ ] New measurement framework
- [ ] New data procurement or data valuation object
- [ ] Other:

Selected data or measurement extension:

- 

Reason:

- 

### 10.9 Recommended Beyond-Anchor Direction

Choose one or more:

- [ ] Conservative extension: keep the anchor-paper evaluation and add only necessary baselines
- [ ] Mechanism extension: add new controlled settings to test the proposed mechanism
- [ ] Data-setting extension: add richer public or private data to show real-world relevance
- [ ] Evaluation extension: add new metrics aligned with the contribution
- [ ] Theory extension: hand off a formal claim to MineProof
- [ ] Combined extension: add a small number of mutually aligned extensions
- [ ] Other:

Recommended direction:

- 

Reason:

- 

### 10.10 Researcher Design Decision

The researcher should choose which beyond-anchor directions to keep.

Choose one or more:

- [ ] Keep the anchor-paper evaluation design
- [ ] Extend the mechanism setting
- [ ] Extend the data setting
- [ ] Extend the evaluation metrics
- [ ] Add a new failure-mode experiment
- [ ] Add a new downstream decision experiment
- [ ] Add a new inference-validity experiment
- [ ] Add a new external-validity dataset
- [ ] Add a MineProof handoff for theory extension
- [ ] Revise method specification before experiment design
- [ ] Other:

Decision:

- 

Decision rationale:

- 

### 10.11 Implications

#### Implication for Method Specification

- 

#### Implication for Experiment Design

- 

#### Implication for Evidence-Claim Map

- 

#### Implication for Journal-Tier Upside

- 

### 10.12 Beyond-Anchor Design Risk

| Risk | Severity | Why It Matters | Mitigation |
|---|---|---|---|
|  | High / Medium / Low |  |  |

---

## 11. Formal Specification

Use this section to record notation, objective, formulas, algorithmic logic, or pseudocode. Do not include unsupported theoretical guarantees.

### 11.1 Notation

| Symbol | Meaning | Dimension / Domain |
|---|---|---|
|  |  |  |

### 11.2 Model or Objective

- 

### 11.3 Loss / Test Statistic / Policy Rule / Decomposition

- 

### 11.4 Constraints or Assumptions

| Constraint / Assumption | Role | Risk |
|---|---|---|
|  |  |  |

### 11.5 Algorithm Steps

1. 
2. 
3. 

### 11.6 Pseudocode

Use plain text or pseudocode. Avoid implementation-specific code unless necessary.

Indented pseudocode template:

    Algorithm: [Method Name]

    Input:
    Output:

    1.
    2.
    3.

### 11.7 What Is Still Informal

List parts that are not yet formalized.

- 
- 
- 

---

## 12. Fairness Constraints for Baseline Comparison

### 12.1 Shared Evaluation Conditions

Mark all that must be shared across proposed method and baselines:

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

### 12.2 Potential Unfair Advantages

| Potential Advantage | Why It Matters | Control |
|---|---|---|
|  |  |  |

### 12.3 If the Proposed Method Uses Extra Information

- Extra information:
- Why it is justified:
- Is it part of the contribution?
- How to compare fairly:

### 12.4 Comparison Protocol

- 

### 12.5 Remaining Fairness Risk

- 

---

## 13. Theory / MineProof Needs

### 13.1 Formal Claims Requiring Theory

| Theory Claim | Required Result | MineProof Needed? | Can Experiments Proceed Before Proof? | Risk |
|---|---|---|---|---|
|  |  | Yes / No / Unclear | Yes / No / Conditional |  |

### 13.2 Candidate Theorem Statements

- 

### 13.3 Possible Assumptions

- 

### 13.4 Expected Conclusion Type

Mark all that apply:

- [ ] Consistency
- [ ] Asymptotic normality
- [ ] Valid inference
- [ ] Regret bound
- [ ] Sample complexity
- [ ] Error bound
- [ ] Recovery guarantee
- [ ] Approximation guarantee
- [ ] Optimality
- [ ] Robustness guarantee
- [ ] Computational complexity
- [ ] Other:

### 13.5 MineProof TODO

1. 
2. 
3. 

### 13.6 Risk If Theory Fails

- 

---

## 14. Experiment Implications

### 14.1 Numerical Experiment Implications

What mechanism should be tested under controlled conditions?

Mark all that apply:

- [ ] Sparsity
- [ ] Noise
- [ ] Bias
- [ ] Missingness
- [ ] Censoring
- [ ] Endogeneity
- [ ] Long-tail distribution
- [ ] Sample size
- [ ] Signal strength
- [ ] Rank
- [ ] Dimension
- [ ] Dependence
- [ ] Nonstationarity
- [ ] Model misspecification
- [ ] Beyond-anchor mechanism identified in Section 10
- [ ] Other:

Notes:

- 

### 14.2 Dataset Experiment Implications

What real-data performance or validity should be tested?

Mark all that apply:

- [ ] Prediction
- [ ] Ranking
- [ ] Estimation accuracy
- [ ] Inference validity
- [ ] Stability
- [ ] Robustness
- [ ] Interpretability
- [ ] Cost / profit / decision quality
- [ ] External validity
- [ ] Benchmark performance
- [ ] Beyond-anchor setting identified in Section 10
- [ ] Other:

Notes:

- 

### 14.3 Beyond-Anchor Experiment Implications

Which beyond-anchor directions selected in Section 10 must be translated into experiments?

| Selected Beyond-Anchor Direction | Required Experiment | Claim Supported | Priority |
|---|---|---|---|
|  |  |  | High / Medium / Low |

### 14.4 Ablations Needed

| Component | Ablation Purpose | Expected Result |
|---|---|---|
|  |  |  |

### 14.5 Robustness Checks Needed

| Robustness Check | Purpose | Related Claim |
|---|---|---|
|  |  |  |

### 14.6 Required Baselines

| Baseline | Why Required | Implementation Status |
|---|---|---|
|  |  |  |

### 14.7 Required Metrics

| Metric | Why Required | Implementation Status |
|---|---|---|
|  |  |  |

---

## 15. Implementation Interface

This section specifies the implementation interface but does not implement the method.

### 15.1 Proposed Interface Type

Choose one or more:

- [ ] Estimation / prediction interface
- [ ] Inference interface
- [ ] Online learning / decision interface
- [ ] Decomposition / representation interface
- [ ] Custom interface

### 15.2 Interface Specification

#### Estimation / Prediction Interface

- `fit(train_data)`
- `predict(test_data)`
- `evaluate(test_data)`

#### Inference Interface

- `estimate(data)`
- `infer(data)`
- `construct_ci(data)`
- `test(data)`

#### Online Learning / Decision Interface

- `initialize()`
- `select_action(context)`
- `observe_feedback(feedback)`
- `update()`
- `evaluate(policy_logs)`

#### Decomposition / Representation Interface

- `construct_tensor(data)`
- `fit_factor_model(data)`
- `transform(data)`
- `recover_latent_structure(data)`

#### Custom Interface

- 

### 15.3 Required Modules

| Module | Purpose | Input | Output |
|---|---|---|---|
|  |  |  |  |

### 15.4 Expected File Structure

Suggested structure:

    src/
      methods/
      baselines/
      data/
      evaluation/
      utils/
    experiments/
      configs/
      numerical/
      dataset/
    outputs/
      tables/
      figures/
      logs/

Modify as needed:

- 

### 15.5 Dependencies

- 

### 15.6 Logging Requirements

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
- [ ] Other:

Notes:

- 

### 15.7 Reproducibility Requirements

- 

---

## 16. Risks and Open Questions

### 16.1 Method Risks

| Risk | Severity | Why It Matters | Mitigation |
|---|---|---|---|
|  | High / Medium / Low |  |  |

### 16.2 Beyond-Anchor Design Risks

| Risk | Severity | Why It Matters | Mitigation |
|---|---|---|---|
|  | High / Medium / Low |  |  |

### 16.3 Open Questions for User

1. 
2. 
3. 

### 16.4 Open Questions for MineProof

1. 
2. 
3. 

### 16.5 Open Questions for Experiments

1. 
2. 
3. 

---

## 17. Method Readiness Gate

### 17.1 Readiness Decision

Choose one:

- [ ] Ready for implementation planning
- [ ] Ready for numerical experiment design
- [ ] Ready for dataset experiment design
- [ ] Conditional: revise minor details first
- [ ] Not ready: return to contribution design
- [ ] Not ready: return to Go / No-Go evaluation
- [ ] Not ready: revise beyond-anchor design
- [ ] Not ready: prepare MineProof handoff
- [ ] Stop project

### 17.2 Reason

- 

### 17.3 Conditions Before Proceeding

1. 
2. 
3. 

### 17.4 Human Decision Needed

- 

---

## 18. Checkpoint

Before moving forward, confirm:

- [ ] The method is linked to the project's unified core Q&A.
- [ ] The relationship to anchor methods and baselines is clear.
- [ ] The method type is classified.
- [ ] The data interface is clear.
- [ ] The target object and output are clear.
- [ ] Method components are specified.
- [ ] Novelty-bearing components are identified.
- [ ] The mechanism of improvement is stated.
- [ ] Beyond-anchor design requirements have been identified.
- [ ] The researcher has selected which beyond-anchor directions to keep.
- [ ] Beyond-anchor directions are linked to contribution claims.
- [ ] Fairness constraints for baseline comparison are defined.
- [ ] MineProof needs are recorded.
- [ ] Experiment implications are identified.
- [ ] The implementation interface is clear.
- [ ] Risks and open questions are recorded.
- [ ] A readiness decision has been made.
- [ ] The user has approved or selected the next stage.