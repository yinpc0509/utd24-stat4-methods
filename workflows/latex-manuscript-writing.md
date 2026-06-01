# Workflow: LaTeX Manuscript Writing

## Purpose

This workflow guides the assistant through converting audited research artifacts into a LaTeX manuscript under `utd24-stat4-methods`.

It should be used after Paper-Ready Packaging and Anchor Writing Style Analysis.

The goal is not to freely generate a paper. The goal is to integrate writing into an existing or planned LaTeX project in a controlled, evidence-constrained, section-by-section manner.

This workflow should ensure that:

- the manuscript is built from audited claims;
- section writing follows `references/manuscript-section-rules.md`;
- LaTeX editing follows `references/latex-writing-rules.md`;
- anchor-paper rhetorical logic is used structurally, not copied;
- each section has a plan before drafting;
- labels, citations, macros, theorem environments, figures, and tables are preserved;
- unsupported, overclaimed, or MineProof-pending claims are not overstated.

The expected outputs are:

- `reports/12_latex-manuscript-plan.md`
- `reports/section-plans/[section-name]-plan.md`
- updated LaTeX manuscript files, if the user explicitly approves editing.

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
- Result Interpretation,
- Claim-Evidence Audit,
- Paper-Ready Packaging,
- Anchor Writing Style Analysis.

It should be used before or during:

- section-by-section manuscript drafting;
- LaTeX integration;
- manuscript consistency audit;
- journal-specific submission preparation.

The intended manuscript-writing layer is:

Paper-Ready Packaging  
→ Anchor Writing Style Analysis  
→ LaTeX Manuscript Planning  
→ Section Draft Planning  
→ LaTeX Section Drafting  
→ LaTeX Consistency Check  
→ Manuscript Audit

---

## Core Principle

LaTeX manuscript writing is evidence-constrained assembly under a target rhetorical structure.

It is not:

- free paper generation;
- unrestricted rewriting;
- copying from anchor papers;
- expanding claims for rhetorical strength;
- changing LaTeX project structure without permission.

The assistant must write only what is supported by the audited evidence and must integrate it into LaTeX without breaking the manuscript project.

The user-provided LaTeX template is authoritative. The assistant must adapt the manuscript plan to the template rather than adapting the template to the assistant's preferred structure.

Template-first rule: inspect and follow the provided LaTeX template. Do not assume, impose, or create a default manuscript structure unless the user explicitly requests it.

---

## When to Use

Use this workflow when:

- a paper-ready package exists;
- the user wants to write or revise a manuscript in LaTeX;
- anchor writing style notes are available or the user wants to follow an anchor paper structure;
- the project needs a manuscript plan before drafting;
- the user wants to draft Introduction, Related Work, Model, Method, Theory, Experiments, Discussion, or Conclusion;
- the user wants Codex to modify `.tex` files safely.

Do not use this workflow when:

- Claim-Evidence Audit has not been completed;
- Paper-Ready Packaging has not been completed;
- the user only wants experiment design;
- the user only wants result interpretation;
- the user only wants proof development;
- the user asks for unrestricted creative writing rather than evidence-constrained manuscript writing.

If audited claims are missing or unstable, return to Claim-Evidence Audit or Paper-Ready Packaging.

---

## Inputs

This workflow should use the following materials.

### 1. Paper-Ready Package

Source:

- `reports/10_paper-ready-package.md`

Use it as the controlling source for:

- final paper-level Q&A;
- final contribution statement;
- target journal positioning;
- paper narrative;
- method summary;
- evidence summary;
- final claim list;
- main tables and figures;
- limitations;
- paper outline;
- abstract skeleton;
- introduction blueprint;
- remaining TODOs.

### 2. Claim-Evidence Audit

Source:

- `reports/09_claim-evidence-audit.md`

Use it to enforce:

- supported claims;
- partially supported claims;
- downgraded claims;
- unsupported claims;
- overclaimed claims;
- contradicted claims;
- claims requiring MineProof;
- claims to remove.

### 3. Anchor Writing Style Note

Source:

- `reports/11_anchor-writing-style-note.md`
- or `reports/anchor-writing-style-notes/*.md`

Use it to guide:

- section-level structure;
- paragraph-level rhetorical function;
- transition logic;
- writing patterns;
- target-journal style.

Do not copy prose from the anchor paper.

### 4. Manuscript Section Rules

Source:

- `references/manuscript-section-rules.md`

Use it to enforce:

- Introduction structure;
- Literature Review structure;
- Model / Problem Setting structure;
- Method / Algorithm structure;
- Theory structure;
- Numerical Experiment structure;
- Empirical Experiment structure;
- Discussion and Conclusion structure.

### 5. LaTeX Writing Rules

Source:

- `references/latex-writing-rules.md`

Use it to enforce:

- LaTeX project inspection;
- label preservation;
- citation discipline;
- macro discipline;
- theorem environment discipline;
- figure and table rules;
- appendix allocation;
- compilation safety.

### 6. User-Provided LaTeX Template

Use the user-provided LaTeX folder or manuscript template as the authoritative project structure.

The assistant must inspect the actual template before making any writing or editing plan.

Do not assume default file names, directory names, bibliography structure, macro files, figure paths, appendix layout, or build commands.

The template may use any structure, including but not limited to:

- a single `.tex` file;
- a journal-provided class file;
- multiple section files;
- custom macro files;
- custom bibliography style;
- custom theorem environments;
- custom figure or table directories;
- Overleaf-style project structure;
- publisher-specific submission structure.

Follow the provided template exactly unless the user explicitly requests restructuring.

If no LaTeX template is available, do not impose a default file tree. Ask the user to provide the template or ask for permission before proposing a minimal structure.

---

## Interaction Policy

Do not write or edit the entire manuscript at once unless the user explicitly asks.

Instead:

1. Inspect or infer the LaTeX project structure.
2. Generate a manuscript plan.
3. Generate a section draft plan before drafting a section.
4. Ask for user approval or selection when the section direction is ambiguous.
5. Draft or edit one section at a time.
6. Preserve existing labels, citations, macros, environments, and file structure.
7. Mark missing citations, missing results, or MineProof-pending items with explicit TODOs.
8. Do not state claims stronger than the Claim-Evidence Audit permits.
9. Do not proceed to the next section automatically without a checkpoint unless the user explicitly approves batch drafting.

---

## Writing and Integration Principles

### 1. Plan Before Writing

Before drafting any manuscript section, produce or read a section plan.

A section plan must specify:

- section purpose;
- claim served;
- evidence used;
- anchor writing pattern;
- paragraph sequence;
- required equations;
- required algorithms;
- required figures and tables;
- citations needed;
- limitations to mention;
- appendix dependencies;
- claims to avoid.

### 2. Use Anchor Papers Structurally, Not Textually

Anchor papers should guide:

- rhetorical flow;
- section organization;
- paragraph function;
- transition logic;
- placement of equations, theorems, figures, and experiments.

Do not copy:

- wording;
- sentence templates too closely;
- claim language stronger than current evidence;
- paper-specific motivation that does not apply.

### 3. Preserve LaTeX Integrity

Do not damage:

- labels;
- citations;
- macros;
- theorem environments;
- bibliography files;
- figure paths;
- table formatting;
- journal template commands;
- build system.

### 4. Maintain Claim Discipline

Every manuscript paragraph must serve a claim, transition, definition, evidence explanation, or limitation.

If a paragraph cannot answer the following questions, it should not be inserted:

- Which claim does this serve?
- What evidence supports it?
- Which previous and next logical step does it connect?
- Does it exceed audited claim strength?
- Does it belong in main text or appendix?

### 5. Do Not Hide Limitations

Limitations, boundary conditions, MineProof-pending items, and evidence gaps should be handled explicitly.

Do not omit them merely to make the paper sound stronger.

---

## Procedure

### Step 1: Check Manuscript-Writing Readiness

Before planning or editing, confirm readiness.

Ask:

- Is `reports/10_paper-ready-package.md` available?
- Is `reports/09_claim-evidence-audit.md` available?
- Are final claims stable?
- Are unsupported or removed claims excluded?
- Are MineProof-pending claims identified?
- Is the target manuscript structure known?
- Is a LaTeX project available?

Output:

- Manuscript-writing readiness:
- Blocking issues:
- Claims allowed:
- Claims excluded:
- MineProof-pending items:
- Human decision needed:

If readiness is insufficient, return to Paper-Ready Packaging or Claim-Evidence Audit.

---

### Step 2: Inspect Existing LaTeX Project

If a LaTeX project exists, inspect its structure before editing.

Identify:

- main entry file;
- section files;
- appendix files;
- macro or notation files;
- bibliography files;
- figure directories;
- table directories;
- theorem environments;
- algorithm environments;
- citation style;
- build command.

Output:

| Item | Detected Value | Notes |
|---|---|---|
| Main file |  |  |
| Section directory |  |  |
| Appendix directory |  |  |
| Bibliography file |  |  |
| Macro file |  |  |
| Figure directory |  |  |
| Table directory |  |  |
| Citation style |  |  |
| Theorem environments |  |  |
| Algorithm environment |  |  |
| Build command |  |  |

If no LaTeX template exists, stop and ask the user to provide the target LaTeX template or explicitly approve creating a new minimal structure.

Do not propose or create a default manuscript file tree unless the user asks for it.

If the provided template does not contain obvious section files, inspect how the template expects manuscript content to be organized before suggesting where to write.

---

### Step 3: Build the LaTeX Manuscript Plan

Generate:

- `reports/12_latex-manuscript-plan.md`

The plan should map paper-ready content into LaTeX sections.

For each section, specify the location in the provided LaTeX template.

This may be:

- a standalone section file;
- a region inside a single manuscript file;
- a journal-template command block;
- an appendix file;
- a placeholder marked by the user;
- or another template-specific location.

Do not invent paths that are not present in the template unless the user approves creating them.

Use:

| Section | Template Location | Purpose | Claims Served | Evidence | Status |
|---|---|---|---|---|---|
| Introduction |  |  |  |  | Missing / Draft / Needs revision / Ready |
| Related Work |  |  |  |  |  |
| Model / Problem Setting |  |  |  |  |  |
| Method / Algorithm |  |  |  |  |  |
| Theory |  |  |  |  |  |
| Numerical Experiments |  |  |  |  |  |
| Empirical Experiments |  |  |  |  |  |
| Discussion / Conclusion |  |  |  |  |  |
| Appendix |  |  |  |  |  |

---

### Step 4: Select the Next Section to Draft or Revise

Do not draft all sections automatically.

Select the next section based on:

- user request;
- manuscript priority;
- dependency order;
- evidence readiness;
- available section plan.

Recommended order:

1. Introduction plan;
2. Model / Problem Setting;
3. Method / Algorithm;
4. Theory, if ready;
5. Numerical Experiments;
6. Empirical Experiments;
7. Related Work;
8. Discussion / Conclusion;
9. Abstract.

Reason:

- Introduction clarifies narrative.
- Model and Method stabilize technical content.
- Experiments depend on method and evidence.
- Related Work is easier after final positioning is clear.
- Abstract should usually be written late.

Output:

- Selected section:
- Reason:
- Required section plan:
- Human decision needed:

---

### Step 5: Generate Section Draft Plan

Before drafting a section, generate:

- `reports/section-plans/[section-name]-plan.md`

The section draft plan must include:

- section objective;
- section-level claims;
- paragraph sequence;
- rhetorical function of each paragraph;
- evidence used;
- required citations;
- equations, algorithms, figures, and tables;
- transitions from previous and to next section;
- claims to avoid;
- limitations to include;
- appendix references.

Use a paragraph plan table:

| Paragraph | Function | Main Message | Evidence / Citation | Link to Previous | Link to Next | LaTeX Objects |
|---|---|---|---|---|---|---|
| P1 |  |  |  |  |  |  |

Do not draft the section until the plan is complete or the user explicitly asks for direct drafting.

---

### Step 6: Draft or Revise the Section in LaTeX

When drafting, follow:

- `references/manuscript-section-rules.md`;
- `references/latex-writing-rules.md`;
- the section draft plan;
- anchor writing style note;
- claim-evidence audit.

Draft in LaTeX-compatible prose.

When using equations:

- define symbols before use;
- label referenced equations;
- explain each important equation.

When using theorems:

- verify theorem status;
- use existing theorem environments;
- include interpretation after theorem;
- direct proof to appendix.

When using figures or tables:

- add caption;
- add label;
- reference in text;
- interpret result in text;
- do not include missing file paths without TODO.

When using citations:

- use existing citation style;
- do not invent BibTeX keys;
- add TODO comments for missing citations.

---

### Step 7: Integrate with Existing LaTeX Files

If editing files is approved:

- edit the correct section file;
- preserve existing labels and citations;
- avoid large rewrites unless necessary;
- add TODO comments for missing items;
- update `main.tex` only if section inclusion is missing and user approves;
- update appendix files only if needed.

Do not:

- change build system;
- add packages without need;
- rename files casually;
- move figures or tables casually;
- delete existing bibliography entries.

Output after editing:

- files changed;
- sections changed;
- labels added;
- citations added or TODO;
- figures/tables added or TODO;
- claims added;
- evidence used;
- compilation risks.

---

### Step 8: Check Section Consistency

After drafting or editing a section, check:

- Does the section serve the planned claim?
- Does it follow section rules?
- Does it follow anchor writing logic where appropriate?
- Does it use only audited claims?
- Are unsupported claims avoided?
- Are MineProof-pending items marked correctly?
- Are equations, figures, tables, and algorithms referenced?
- Are labels unique?
- Are citations valid or marked TODO?
- Does the section transition properly from previous and to next section?
- Does it create compile risks?

Output:

- Section consistency status:
- Claim consistency:
- Evidence consistency:
- LaTeX consistency:
- Transition quality:
- Remaining TODOs:

---

### Step 9: Handle Main Text vs Appendix Allocation

For each drafted material, decide whether it belongs in:

- main text;
- appendix;
- future work;
- exclusion.

Use:

| Material | Placement | Reason | Evidence Constraint |
|---|---|---|---|
|  | Main text / Appendix / Future work / Exclude |  |  |

Move or mark material accordingly.

Core claims and main evidence should not be hidden in appendix.

Secondary robustness, long proofs, extended derivations, and diagnostic results usually belong in appendix.

---

### Step 10: Perform Local Compilation Check, If Approved

If the environment supports compilation and the user approves, run the appropriate build command.

Use the project build system.

Examples:

    latexmk -pdf main.tex
    pdflatex main.tex
    bibtex main
    biber main
    xelatex main.tex

Do not change build system unless necessary.

If compilation fails:

- identify the first error;
- locate file and line;
- diagnose likely cause;
- apply minimal fix;
- recheck if appropriate.

Output:

- build command:
- build status:
- errors:
- warnings:
- fixes applied:
- unresolved compilation issues:

---

### Step 11: Update Manuscript Plan and TODOs

After drafting or editing, update the manuscript plan or section plan.

Record:

- section status;
- completed paragraphs;
- missing citations;
- missing results;
- missing figures or tables;
- MineProof-pending items;
- claim-evidence concerns;
- compile issues;
- next recommended section.

Output:

- updated section status:
- remaining TODOs:
- next section recommendation:
- human decision needed:

---

### Step 12: Repeat Section-by-Section

Continue only with user approval.

For each new section:

1. select section;
2. generate section draft plan;
3. draft or revise section;
4. integrate into LaTeX;
5. check consistency;
6. update TODOs;
7. stop at checkpoint.

Do not run a full manuscript rewrite unless explicitly requested.

---

### Step 13: Manuscript-Wide Consistency Check

After several sections are drafted, perform a manuscript-wide check.

Check:

- final Q&A consistency;
- contribution consistency;
- notation consistency;
- claim-evidence consistency;
- section transition quality;
- citation consistency;
- figure/table numbering and references;
- theorem status;
- main text vs appendix allocation;
- repeated or contradictory claims;
- limitations and boundary conditions.

Output:

- manuscript consistency status:
- major issues:
- minor issues:
- required revisions:
- ready for manuscript audit?
- human decision needed:

---

### Step 14: Stop at Checkpoint

After each major action, stop.

Ask whether the researcher wants to:

- revise the current section;
- draft the next section;
- create another section plan;
- run a compilation check;
- perform manuscript-wide consistency audit;
- return to Paper-Ready Package;
- return to Claim-Evidence Audit.

---

## Output Requirements

This workflow may produce different outputs depending on the stage.

### If planning the manuscript

Output:

- `reports/12_latex-manuscript-plan.md`

### If planning a section

Output:

- `reports/section-plans/[section-name]-plan.md`

### If drafting or revising LaTeX

Output:

- updated `.tex` files, if approved;
- edit summary;
- claim-evidence consistency note;
- LaTeX consistency note;
- TODO list.

### If checking consistency

Output:

- manuscript consistency report or local section consistency note.

All outputs must distinguish:

- drafted text;
- LaTeX edits;
- evidence-supported claims;
- TODOs;
- MineProof-pending items;
- missing citations;
- compile risks;
- human decisions needed.

---

## Common Failure Modes

Avoid the following:

1. Writing the full manuscript before planning sections.
2. Drafting sections without checking Claim-Evidence Audit.
3. Copying prose from anchor papers.
4. Overfitting the manuscript to one anchor paper.
5. Reintroducing unsupported or overclaimed claims.
6. Writing MineProof-pending claims as established theorems.
7. Changing LaTeX project structure without permission.
8. Deleting labels, citations, macros, or bibliography entries.
9. Inventing BibTeX keys.
10. Adding equations without explaining them.
11. Adding figures or tables without captions, labels, and textual interpretation.
12. Writing model notation before defining symbols.
13. Treating a pipeline as a contribution in the Method section.
14. Reporting experiments without mechanism interpretation.
15. Hiding core evidence in appendix.
16. Ignoring limitations and boundary conditions.
17. Proceeding to the next section without checkpoint.
18. Running compilation fixes blindly without diagnosing the first error.

---

## Checkpoint

Before moving forward, confirm:

- Is the manuscript-writing readiness clear?
- Has the LaTeX project structure been inspected?
- Has the manuscript plan been created or updated?
- Has the next section been selected?
- Has a section draft plan been created before drafting?
- Are claims constrained by audit?
- Are section rules followed?
- Are anchor writing patterns used structurally, not copied?
- Are LaTeX labels, citations, macros, and environments preserved?
- Are missing citations or results marked TODO?
- Are MineProof-pending items marked correctly?
- Are main text and appendix allocations clear?
- Are compilation risks identified?
- Has the researcher approved the next writing or editing step?