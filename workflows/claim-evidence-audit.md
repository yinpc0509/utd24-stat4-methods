# Workflow: Claim-Evidence Audit

## Purpose

This workflow guides the assistant through the Claim-Evidence Audit stage under `utd24-stat4-methods`.

It should be used after Result Interpretation and before Paper-Ready Packaging.

The goal is not to summarize results or write paper claims. The goal is to audit whether each intended research claim is supported by sufficient evidence.

Claim-Evidence Audit should answer:

- What claims does the project want to make?
- What evidence supports each claim?
- Is the evidence sufficient, partial, pending, weak, contradictory, or missing?
- Are any claims overclaimed relative to the evidence?
- Which claims need downgrade, revision, additional experiments, MineProof support, or removal?
- Is the project ready for paper-ready packaging?
- If not, what additional work is required?

The expected output is:

- `reports/09_claim-evidence-audit.md`

---

## Position in the Workflow

This workflow should be used after:

- Project Intake,
- Anchor Paper Analysis,
- Contribution Design,
- Go / No-Go Evaluation,
- Reproduction Planning / Report, if needed,
- Method Specification,
- Experiment Design,
- Experiment Execution,
- Result Interpretation.

It should be used before:

- Paper-Ready Packaging,
- final paper writing,
- final contribution statement.

The intended pipeline is:

Project Intake  
→ Anchor Paper Analysis  
→ Contribution Design  
→ Go / No-Go Evaluation  
→ Reproduction Planning / Report  
→ Method Specification  
→ Experiment Design  
→ Experiment Execution  
→ Result Interpretation  
→ Claim-Evidence Audit  
→ Paper-Ready Packaging

---

## Core Principle

No claim should be stronger than its evidence.

The assistant must audit claims strictly. Positive experimental results should not automatically become strong paper claims. Each claim must be checked against the type, quality, scope, and limitations of the evidence.

Do not write:

- “The results prove the method is robust.”
- “The method generalizes well.”
- “The proposed approach improves decision quality.”
- “The method has valid inference.”

Instead write:

- “The sparsity robustness claim is partially supported by simulation, but real-data evidence is still missing.”
- “The generalization claim is overclaimed because only one private dataset has been tested.”
- “The inference validity claim is MineProof pending and cannot be stated as established.”
- “The decision-value claim is unsupported because the experiments report prediction metrics but no downstream decision metric.”

---

## When to Use

Use this workflow when:

- result interpretation has been completed;
- the project has experimental, reproduction, dataset, benchmark, or theoretical evidence;
- the user wants to know whether the evidence supports paper-level claims;
- the project is close to paper-ready packaging;
- the assistant needs to decide whether claims should be kept, downgraded, revised, or removed.

Do not use this workflow when:

- experiments have not been interpreted;
- execution validity has not been checked;
- the user only wants to design experiments;
- the user only wants to debug code;
- the project has no candidate claims;
- formal proof checking is needed, which should be delegated to MineProof.

---

## Inputs

This workflow should use the following materials.

### 1. Contribution Design

Source:

- `reports/02_contribution-design.md`

Use it to understand:

- unified core Q&A;
- main contribution;
- original claim-evidence map;
- Significancy, Theorization, and Generalization diagnosis;
- intended UTD24 / Stat4 / hybrid positioning.

### 2. Go / No-Go Report

Source:

- `reports/03_go-no-go-report.md`

Use it to understand:

- expected tier;
- best-case tier;
- evidence leverage;
- stopping conditions;
- project bottlenecks.

### 3. Reproduction Report

Source:

- `reports/05_reproduction-report.md`

Use it to understand:

- baseline reproduction status;
- baseline evidence;
- reproduction failures;
- claim-evidence updates from reproduction.

### 4. Method Specification

Source:

- `reports/06_method-spec.md`

Use it to understand:

- proposed method;
- novelty-bearing components;
- expected mechanism;
- beyond-anchor design requirements;
- fairness constraints;
- theory and MineProof needs.

### 5. Experiment Plan

Source:

- `reports/07_experiment-plan.md`

Use it to understand:

- planned claims;
- experiment purposes;
- baselines;
- metrics;
- success criteria;
- failure criteria;
- stop criteria.

### 6. Result Interpretation Report

Source:

- `reports/08_result-interpretation-report.md`

Use it to understand:

- interpreted results;
- mechanism match or mismatch;
- baseline failure analysis;
- ablation interpretation;
- robustness interpretation;
- beyond-anchor result interpretation;
- updated claims;
- recommended next action.

### 7. MineProof Outputs, If Any

Sources may include:

- MineProof theorem notes;
- proof sketches;
- lemma audits;
- theorem verification reports.

Use them only if available. If theory is required but not available, mark the claim as `MineProof pending` or `Unsupported`.

---

## Interaction Policy

Do not ask the user to manually complete the full audit template.

Instead:

1. Extract candidate claims from existing artifacts.
2. Draft an audit table mapping each claim to evidence.
3. Mark unsupported, overclaimed, contradictory, or pending claims clearly.
4. Ask at most three high-impact clarification questions if they affect whether the project can proceed to paper-ready packaging.
5. Do not upgrade claim strength for rhetorical reasons.
6. Do not hide weak, failed, or contradictory evidence.
7. Do not proceed to Paper-Ready Packaging unless claims are sufficiently supported or explicitly downgraded.
8. If claims are not supportable, recommend additional evidence, claim revision, or project stopping.

---

## Claim Categories

Audit claims by category. A project may contain multiple types of claims.

### 1. Core Q&A Claim

The main claim answering the project's unified core Q&A.

Example:

- “The proposed method provides a reliable way to recover latent preference signals from sparse and selectively observed platform data.”

### 2. Method Claim

Claims about method performance, validity, robustness, accuracy, efficiency, or stability.

Examples:

- “The proposed estimator reduces bias under selective observation.”
- “The algorithm improves recovery accuracy under sparse feedback.”
- “The method is computationally scalable.”

### 3. Mechanism Claim

Claims about why the method works.

Examples:

- “The improvement comes from the uncertainty-weighted comparison module.”
- “The baseline fails because it treats selectively observed feedback as complete observations.”

### 4. Theory Claim

Claims requiring formal proof.

Examples:

- consistency;
- asymptotic normality;
- valid inference;
- regret bound;
- recovery guarantee;
- approximation guarantee;
- optimality;
- complexity guarantee.

### 5. Generalization Claim

Claims about broader applicability.

Examples:

- “The method applies to a class of platform-generated partial-feedback data.”
- “The result is robust across sparsity levels, signal strengths, and datasets.”

### 6. Significancy Claim

Claims about real-world, strategic, operational, statistical, or scientific value.

Examples:

- “Ignoring selective observation can cause costly ranking errors.”
- “The method improves downstream decision quality.”
- “The method reveals a counter-intuitive operational mechanism.”

### 7. Managerial or Operational Insight Claim

Claims about implications for managerial, platform, operational, or decision practice.

Examples:

- “Platforms should prioritize uncertainty-aware preference recovery when feedback is sparse.”
- “The proposed measurement changes which products should be promoted.”

### 8. Beyond-Anchor Claim

Claims enabled by going beyond the anchor paper's original design.

Examples:

- “The method remains effective in partial-feedback regimes not studied by the anchor paper.”
- “The new evaluation metric reveals a failure mode hidden by standard RMSE.”

---

## Evidence Types

Evidence may include:

- anchor paper comparison;
- reproduction result;
- baseline reimplementation;
- numerical experiment;
- synthetic experiment;
- dataset experiment;
- public benchmark;
- private dataset evidence;
- ablation study;
- robustness check;
- sensitivity analysis;
- placebo or falsification test;
- field experiment;
- MineProof theorem;
- formal derivation;
- qualitative case evidence;
- expert or domain validation.

The assistant must distinguish evidence types and their limitations.

---

## Audit Status Labels

Use the following labels for each claim.

### Supported

The claim is supported by appropriate, valid, and sufficiently strong evidence.

Use this only when:

- evidence directly matches the claim;
- execution validity is acceptable;
- baseline comparison is fair;
- scope of evidence matches scope of claim;
- no major unresolved contradiction exists.

### Partially Supported

The claim is supported in some regimes, datasets, metrics, or evidence types, but not fully.

Use this when:

- evidence supports a narrower version of the claim;
- robustness is incomplete;
- dataset evidence exists but theory is missing;
- simulation supports the mechanism but real-data evidence is pending;
- some failure cases remain unresolved.

### Evidence Pending

The claim may be plausible but required evidence has not yet been produced.

Use this when:

- the experiment has been planned but not executed;
- required data are not yet analyzed;
- ablation or robustness is missing;
- baseline reproduction is pending.

### MineProof Pending

The claim requires formal proof or proof checking that has not been completed.

Use this for theory claims that cannot be established by experiments alone.

### Overclaimed

The claim is stronger than the available evidence.

Use this when:

- one dataset is used to claim generalization;
- prediction performance is used to claim decision value;
- simulation is used to claim real-world validity;
- empirical performance is used to claim valid inference;
- private data are used to claim broad external validity without additional support.

### Unsupported

The claim lacks direct evidence.

Use this when:

- no relevant result exists;
- evidence does not match the claim;
- the result is invalid or too weak;
- the claim is mostly rhetorical.

### Contradicted

Available evidence goes against the claim.

Use this when:

- results show the opposite pattern;
- ablation undermines the novelty claim;
- robustness checks fail in central regimes;
- baseline outperforms the proposed method where the proposed method should win.

### Remove

The claim should be removed from the project.

Use this when:

- the claim is unsupported and not essential;
- supporting it would require disproportionate new work;
- it distracts from the unified core Q&A.

---

## Evidence Strength Levels

For each piece of evidence, classify strength.

### Strong Evidence

Evidence is strong when:

- execution validity is high;
- the evidence directly matches the claim;
- baselines are fair;
- metrics are appropriate;
- results are stable;
- ablation supports the mechanism;
- robustness or sensitivity checks support generalization;
- theory supports formal claims when required.

### Moderate Evidence

Evidence is moderate when:

- result direction is supportive;
- baseline comparison is mostly fair;
- some robustness exists;
- but evidence scope is limited;
- mechanism is partially supported;
- one important evidence type remains missing.

### Weak Evidence

Evidence is weak when:

- only one result is available;
- no ablation exists;
- no robustness exists;
- baseline fairness is uncertain;
- metric only indirectly supports the claim;
- execution validity has issues;
- effect size is small or unstable.

### Invalid Evidence

Evidence is invalid when:

- execution validity fails;
- data leakage is likely;
- baseline comparison is unfair;
- metric is miscomputed;
- result cannot be reproduced or interpreted;
- output does not correspond to the intended experiment.

---

## Procedure

### Step 1: Extract Candidate Claims

Extract candidate claims from:

- Contribution Design;
- Method Specification;
- Experiment Plan;
- Result Interpretation Report;
- user-stated goals;
- draft paper materials, if available.

Group claims into categories:

- Core Q&A claim;
- Method claim;
- Mechanism claim;
- Theory claim;
- Generalization claim;
- Significancy claim;
- Managerial or operational insight claim;
- Beyond-anchor claim.

Output:

| Claim ID | Claim | Category | Source | Importance |
|---|---|---|---|---|
|  |  | Core / Method / Mechanism / Theory / Generalization / Significancy / Managerial / Beyond-anchor |  | Core / Supporting / Optional |

---

### Step 2: Normalize Claim Strength

Rewrite each claim into an auditable form.

Avoid vague or inflated language.

Examples:

Original claim:

- “The method is robust.”

Auditable claim:

- “The method maintains lower recovery error than baselines when sparsity increases from level A to level B in the controlled simulation.”

Original claim:

- “The method improves platform decisions.”

Auditable claim:

- “Using the proposed score for ranking improves the downstream decision metric D relative to baseline B on dataset X.”

Output:

| Claim ID | Original Claim | Auditable Claim | Scope |
|---|---|---|---|
|  |  |  | Simulation / Dataset / Theory / General / Specific |

---

### Step 3: Map Evidence to Claims

For each claim, list evidence.

Use:

| Claim ID | Evidence | Evidence Type | Evidence Source | Directness |
|---|---|---|---|---|
|  |  | Reproduction / Numerical / Dataset / Ablation / Robustness / MineProof / Other |  | Direct / Indirect / Weak / Not relevant |

Ask:

- Does the evidence directly test the claim?
- Is the evidence from simulation, dataset, theory, or field setting?
- Does evidence match the claim's scope?
- Is the evidence sufficient for the intended claim strength?
- Does any evidence contradict the claim?

---

### Step 4: Audit Execution Validity of Evidence

For each evidence item, check whether the result itself is valid.

Use prior reports:

- Reproduction Report;
- Experiment Plan;
- Result Interpretation Report;
- execution logs.

Check:

- data validity;
- code validity;
- baseline fairness;
- metric correctness;
- train/test split;
- random seeds;
- failed runs;
- leakage risk;
- deviations from plan.

Output:

| Evidence | Execution Validity | Main Validity Risk | Usable for Audit? |
|---|---|---|---|
|  | Valid / Mostly valid / Partially valid / Invalid / Unclear |  | Yes / No / Conditional |

Invalid evidence cannot support strong claims.

---

### Step 5: Audit Evidence Strength

For each claim-evidence pair, classify evidence strength.

Use:

- Strong;
- Moderate;
- Weak;
- Invalid;
- Unclear.

Output:

| Claim ID | Evidence | Strength | Reason |
|---|---|---|---|
|  |  | Strong / Moderate / Weak / Invalid / Unclear |  |

---

### Step 6: Audit Scope Match

Check whether evidence scope matches claim scope.

Examples:

- Simulation evidence cannot by itself support broad real-world validity.
- One private dataset cannot by itself support broad generalization.
- Prediction accuracy cannot by itself support downstream decision value.
- Empirical coverage cannot replace formal validity if the claim is theoretical.
- An ablation in one setting cannot establish universal mechanism.

Output:

| Claim ID | Claim Scope | Evidence Scope | Scope Match | Required Scope Revision |
|---|---|---|---|---|
|  |  |  | Match / Partial / Mismatch / Unclear |  |

---

### Step 7: Audit Significancy, Theorization, and Generalization

Audit the project-level contribution dimensions.

### 7.1 Significancy Audit

Ask:

- Does evidence show the problem matters?
- Does evidence show meaningful improvement in the target outcome?
- Does evidence explain the mechanism behind improvement?
- Does evidence support a counter-intuitive or practically important insight?
- Does evidence show loss from conventional or intuitive methods?

Output:

- Significancy status:
- Evidence:
- Weakness:
- Required revision:

### 7.2 Theorization Audit

Ask:

- Does evidence support the formalized mechanism?
- Are theory claims supported by MineProof or formal derivation?
- Are algorithmic or statistical claims properly proven or marked pending?
- Is the insight deeper than empirical performance?
- Is the theoretical framing connected back to reality?

Output:

- Theorization status:
- Evidence:
- MineProof pending items:
- Weakness:
- Required revision:

### 7.3 Generalization Audit

Ask:

- Does evidence support applicability beyond one setting?
- Are robustness and sensitivity analyses sufficient?
- Are boundary conditions identified?
- Are failure cases explained?
- Does external validity evidence match the claim?

Output:

- Generalization status:
- Evidence:
- Boundary conditions:
- Weakness:
- Required revision:

Use status labels:

- Strong;
- Moderate;
- Weak;
- Pending;
- Overclaimed.

---

### Step 8: Identify Overclaims

Identify claims that exceed available evidence.

Common overclaims include:

- claiming generalization from one dataset;
- claiming decision value from prediction metrics;
- claiming mechanism from aggregate performance;
- claiming theory from empirical results;
- claiming robustness without sensitivity checks;
- claiming external validity from private data only;
- claiming novelty when ablation shows the new component is not important.

Output:

| Claim ID | Overclaim Type | Why Overclaimed | Required Fix |
|---|---|---|---|
|  | Generalization / Decision value / Mechanism / Theory / Robustness / External validity / Novelty / Other |  | Downgrade / Add evidence / Remove |

---

### Step 9: Identify Contradictions and Failure Cases

Identify evidence that contradicts claims.

Ask:

- Does any result go against the expected mechanism?
- Does any baseline outperform the proposed method in the claimed regime?
- Does any ablation undermine the novelty-bearing component?
- Does robustness fail in a central setting?
- Does theory fail to support a formal claim?
- Does a failure case require claim downgrade or method revision?

Output:

| Claim ID | Contradictory Evidence | Severity | Required Action |
|---|---|---|---|
|  |  | High / Medium / Low | Revise claim / Revise method / Add experiment / Remove claim / Return to Go-No-Go |

---

### Step 10: Assign Final Claim Status

Assign one final status to each claim:

- Supported;
- Partially Supported;
- Evidence Pending;
- MineProof Pending;
- Overclaimed;
- Unsupported;
- Contradicted;
- Remove.

Output:

| Claim ID | Auditable Claim | Final Status | Reason | Required Action |
|---|---|---|---|---|
|  |  |  |  |  |

---

### Step 11: Decide Claim Revision

For each claim, decide whether to:

- keep as is;
- narrow scope;
- weaken language;
- add qualifier;
- move to limitation;
- move to future work;
- require more evidence;
- hand off to MineProof;
- remove.

Output:

| Claim ID | Revision Decision | Revised Claim |
|---|---|---|
|  | Keep / Narrow / Weaken / Qualify / Move to limitation / Future work / More evidence / MineProof / Remove |  |

Examples:

Overclaimed:

- “The method generalizes to platform data.”

Revised:

- “The method is robust across controlled sparsity and signal-strength regimes, with preliminary evidence on one private platform dataset.”

Overclaimed:

- “The method improves decision quality.”

Revised:

- “The method improves ranking accuracy, which may support downstream decision quality; direct decision-value experiments remain pending.”

---

### Step 12: Decide Project-Level Readiness

Evaluate whether the project is ready for Paper-Ready Packaging.

Choose one:

- Ready for paper-ready packaging;
- Ready with claim downgrades;
- Not ready: additional experiments needed;
- Not ready: MineProof needed;
- Not ready: method revision needed;
- Not ready: contribution redesign needed;
- Return to Go / No-Go evaluation;
- Stop project.

Ask:

- Are core claims supported?
- Are unsupported claims removed or downgraded?
- Are theory claims proven or marked pending?
- Is the evidence sufficient for the target tier?
- Are limitations explicit?
- Are next actions clear?

Output:

- Project readiness:
- Reason:
- Required actions before packaging:
- Human decision needed:

---

### Step 13: Generate Claim-Evidence Audit Report

Use:

- `templates/claim-evidence-audit.md`

Generate:

- `reports/09_claim-evidence-audit.md`

The report should be strict, explicit, and actionable.

---

### Step 14: Stop at Checkpoint

After generating the audit report, stop.

Do not proceed automatically to Paper-Ready Packaging.

Ask whether the researcher wants to:

- revise claims;
- run more experiments;
- prepare MineProof handoff;
- downgrade target tier;
- return to contribution design;
- or proceed to Paper-Ready Packaging.

---

## Output Requirements

The Claim-Evidence Audit Report must include:

- extracted claims;
- normalized auditable claims;
- evidence mapped to claims;
- evidence validity assessment;
- evidence strength assessment;
- scope match assessment;
- Significancy, Theorization, and Generalization audit;
- overclaim identification;
- contradiction and failure-case identification;
- final claim status;
- claim revision decisions;
- project-level readiness decision;
- recommended next action.

The report must distinguish:

- supported claims;
- partially supported claims;
- pending claims;
- overclaimed claims;
- unsupported claims;
- contradicted claims;
- claims to remove;
- claims requiring MineProof.

---

## Common Failure Modes

Avoid the following:

1. Treating positive results as sufficient for broad claims.
2. Failing to normalize vague claims into auditable claims.
3. Ignoring evidence scope.
4. Using simulation to claim real-world validity without qualification.
5. Using prediction metrics to claim decision value without downstream evidence.
6. Claiming theory without MineProof.
7. Ignoring failed robustness checks.
8. Ignoring ablations that weaken novelty.
9. Ignoring baseline fairness issues.
10. Hiding contradictory evidence.
11. Treating private data as automatic generalization.
12. Keeping unsupported claims for rhetorical strength.
13. Proceeding to paper-ready packaging before core claims are supported or downgraded.
14. Failing to recommend concrete claim revisions.
15. Failing to stop the project when core claims are contradicted.

---

## Checkpoint

Before moving forward, confirm:

- Are all candidate claims extracted?
- Are claims rewritten into auditable form?
- Is each claim mapped to evidence?
- Is evidence validity checked?
- Is evidence strength classified?
- Is evidence scope matched to claim scope?
- Are overclaims identified?
- Are contradictions identified?
- Are Significancy, Theorization, and Generalization audited?
- Is a final status assigned to each claim?
- Are claim revisions specified?
- Is project-level readiness decided?
- Has the researcher approved the next stage?