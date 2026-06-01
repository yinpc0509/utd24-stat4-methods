# LaTeX Writing Rules

## 1. Purpose

`latex-writing-rules.md` defines operational rules for writing, editing, and integrating manuscript content into a LaTeX project under `utd24-stat4-methods`.

This file is not a LaTeX tutorial. It is a safety and consistency guide for converting audited research artifacts into LaTeX manuscript files without damaging project structure, references, labels, citations, theorem environments, figures, tables, or claim-evidence constraints.

It should be used together with:

- `references/manuscript-section-rules.md`
- `reports/10_paper-ready-package.md`
- `reports/11_anchor-writing-style-note.md`
- `reports/12_latex-manuscript-plan.md`, if available
- `reports/section-plans/*.md`, if available

---

## 2. Core Principle

LaTeX writing is not free text generation inside `.tex` files.

It is:

> evidence-constrained manuscript integration under an existing LaTeX project structure.

The assistant or Codex must preserve the integrity of the LaTeX project while inserting writing that is consistent with audited claims, section rules, and anchor-paper writing logic.

Do not:

- rewrite the entire manuscript unless explicitly requested;
- restructure the LaTeX project without permission;
- delete labels, citations, macros, theorem environments, or bibliography entries;
- introduce unsupported claims;
- write MineProof-pending statements as proven theorems;
- create figures, tables, algorithms, or equations without labels and references;
- add new packages unless necessary and approved.

---

## 3. Required Pre-Edit Inspection

Before editing any LaTeX file, inspect the existing project structure.

Check:

- main entry file, such as `main.tex`, `paper.tex`, or `manuscript.tex`;
- section file organization;
- bibliography files;
- macro files;
- theorem environment definitions;
- figure and table directories;
- build system, such as `latexmk`, `pdflatex`, `xelatex`, `bibtex`, or `biber`;
- existing labels and citation style;
- journal template constraints.

Record:

- main LaTeX file:
- section directory:
- bibliography file:
- macro file:
- theorem environment file:
- figure directory:
- table directory:
- build command:
- journal template:

Do not assume a file structure. Follow the existing structure unless the user explicitly asks for reorganization.

---

## 4. Do Not Break Existing Project Structure

### 4.1 Preserve Existing File Organization

If the project already has a structure such as:

    main.tex
    sections/
      introduction.tex
      literature.tex
      model.tex
      method.tex
      theory.tex
      experiments.tex
      conclusion.tex
    appendix/
      proofs.tex
      additional_experiments.tex
    figures/
    tables/
    references.bib

then use the existing structure.

Do not impose a new structure unless requested.

### 4.2 Avoid Large Unnecessary Rewrites

Prefer targeted edits.

Do not replace a full section if only one paragraph needs revision.

Do not rewrite stable text unless:

- it conflicts with audited claims;
- it is logically inconsistent;
- it is outdated after new evidence;
- the user asks for a rewrite.

### 4.3 Preserve User-Written Text When Possible

When existing text is acceptable, improve it locally instead of overwriting it.

If a substantial rewrite is necessary, explain why in the editing note or report.

---

## 5. Claim-Evidence Constraint

All LaTeX writing must respect the Claim-Evidence Audit.

Before writing a claim, check:

- Is this claim supported?
- Is it partially supported and therefore needs qualification?
- Is it MineProof pending?
- Was it marked as overclaimed?
- Was it marked as unsupported, contradicted, or removed?

Allowed language depends on evidence status:

| Audit Status | LaTeX Writing Rule |
|---|---|
| Supported | May be stated directly |
| Partially Supported | Must be qualified |
| Evidence Pending | Do not state as established |
| MineProof Pending | Do not state as theorem or proven result |
| Overclaimed | Must be downgraded before writing |
| Unsupported | Do not include as a claim |
| Contradicted | Include only as limitation or boundary condition if needed |
| Remove | Do not include |

Examples:

Allowed:

    The results provide evidence that the proposed estimator is more stable in sparse regimes.

Not allowed:

    The proposed estimator is robust in general.

Allowed:

    We conjecture that the estimator remains consistent under adaptive sampling; a formal proof is left for future work.

Not allowed:

    The estimator is consistent under adaptive sampling.

---

## 6. Section-Level Writing Discipline

Before drafting or editing a section, create or read a section plan.

A section plan should specify:

- section purpose;
- claim served;
- evidence used;
- anchor writing pattern;
- paragraph sequence;
- required equations;
- required tables or figures;
- citations needed;
- limitations to mention;
- appendix dependencies.

Do not draft a full LaTeX section without knowing:

- which claim the section supports;
- what evidence supports the claim;
- what paragraph logic the section follows;
- what should remain in the appendix;
- what claims must be avoided.

Use `references/manuscript-section-rules.md` as the default section-writing guide.

---

## 7. Labels, References, and Cross-References

### 7.1 Preserve Existing Labels

Do not rename existing labels unless necessary.

Before adding a new label, inspect existing label conventions.

Common conventions:

    \label{sec:introduction}
    \label{sec:model}
    \label{sec:method}
    \label{thm:main}
    \label{prop:regret}
    \label{lem:concentration}
    \label{fig:simulation}
    \label{tab:main_results}
    \label{alg:proposed_method}
    \label{eq:objective}

Use the project's existing style.

### 7.2 Every Major Object Needs a Label

Add labels for:

- sections;
- equations that are referenced;
- theorems;
- propositions;
- lemmas;
- algorithms;
- figures;
- tables;
- appendices.

### 7.3 Reference Labels Correctly

Use consistent references:

    Section~\ref{sec:model}
    Equation~\eqref{eq:objective}
    Theorem~\ref{thm:main}
    Figure~\ref{fig:simulation}
    Table~\ref{tab:main_results}
    Algorithm~\ref{alg:proposed_method}
    Appendix~\ref{app:proofs}

Do not write bare references such as:

    see the table below
    as shown earlier
    in the following figure

unless the object is immediately adjacent and not meant to be cross-referenced.

### 7.4 Avoid Broken References

After edits, check for:

- undefined labels;
- duplicate labels;
- unused labels that should be referenced;
- references to deleted objects;
- wrong object type, such as referring to a table as a figure.

---

## 8. Citations and Bibliography

### 8.1 Preserve Existing Citation Style

Follow the current project style:

- `\citep{}` / `\citet{}` for natbib;
- `\parencite{}` / `\textcite{}` for biblatex;
- `\cite{}` if the template uses basic citation commands.

Do not mix citation styles unless the project already does.

### 8.2 Do Not Invent Citations

Do not create fake BibTeX keys.

If a citation is needed but unavailable, write a TODO comment:

    % TODO: Add citation for sparse contextual bandits.

or use a placeholder only if the user permits:

    \citep{TODO_sparse_contextual_bandits}

### 8.3 Do Not Delete Bibliography Entries Casually

Do not remove `.bib` entries merely because they are not cited in the current section.

They may be used elsewhere.

### 8.4 Citation Placement

Citations should support specific claims, not decorate paragraphs.

Prefer:

    Existing work on high-dimensional inference studies valid confidence intervals under sparse models \citep{...}.

Avoid:

    This is an important problem \citep{...}.

unless the citation directly supports importance.

---

## 9. Macros and Notation

### 9.1 Inspect Existing Macros

Before writing notation, inspect macro files or preamble definitions.

Common files:

    macros.tex
    notation.tex
    commands.tex
    preamble.tex

Do not redefine existing macros without checking.

### 9.2 Use Existing Notation

If the project defines:

    \newcommand{\bX}{\mathbf{X}}
    \newcommand{\bbeta}{\boldsymbol{\beta}}
    \newcommand{\E}{\mathbb{E}}

use them consistently.

Do not switch between `X`, `\mathbf{X}`, and `\bX` without reason.

### 9.3 Avoid Macro Proliferation

Do not add new macros for one-time notation.

Add a macro only if:

- the notation appears repeatedly;
- it improves consistency;
- it follows existing style.

### 9.4 Do Not Overload Symbols

Do not use the same symbol for different objects.

If a symbol is already used, choose another symbol or revise notation consistently.

### 9.5 Define Before Use

Every symbol should be defined before or when it first appears.

Avoid using notation in the Introduction unless necessary.

---

## 10. Equations

### 10.1 Equation Placement

Equations should appear when they advance the argument.

Do not insert equations for decorative rigor.

### 10.2 Explain Every Important Equation

Before or after an equation, explain:

- what the equation defines;
- why it is needed;
- what each major term means;
- how it connects to the method, model, or result.

### 10.3 Number Only Referenced Equations

Use numbered equation environments for equations that are referenced.

Use unnumbered forms for intermediate expressions not referenced later.

### 10.4 Avoid Long Unreadable Equations

If an equation is too long:

- split it across lines;
- define intermediate quantities;
- move technical details to appendix.

### 10.5 Common Equation Environments

Use project conventions. Typical options include:

    equation
    align
    aligned
    gather
    multline

Do not introduce unusual equation environments unless already used.

---

## 11. Theorems, Lemmas, Propositions, and Assumptions

### 11.1 Inspect Existing Theorem Environments

Before adding formal results, inspect existing definitions:

    \newtheorem{theorem}{Theorem}
    \newtheorem{lemma}{Lemma}
    \newtheorem{proposition}{Proposition}
    \newtheorem{assumption}{Assumption}
    \newtheorem{corollary}{Corollary}

Use existing environments.

### 11.2 Do Not Create New Environment Names Casually

Do not introduce:

    result
    claim
    fact
    observation

unless the project already uses them or the user approves.

### 11.3 MineProof Constraint

Only write a result as a theorem, proposition, lemma, or corollary if:

- the proof exists;
- MineProof has verified or is working on it;
- the user explicitly wants a conjectural theorem draft.

If proof is not established, write:

    Conjecture
    Discussion
    Empirical observation
    Hypothesis

or move to future work.

### 11.4 Theorem Writing Structure

A theory result should follow this structure:

1. informal setup or intuition;
2. assumptions;
3. theorem statement;
4. interpretation;
5. proof sketch or pointer to appendix.

Do not state a theorem without explaining what it means.

### 11.5 Assumption Writing

Each assumption should have:

- formal statement;
- real-world interpretation;
- role in proof or method;
- limitation if violated.

---

## 12. Algorithms and Pseudocode

### 12.1 Use Existing Algorithm Environment

Check whether the project uses:

    algorithm
    algorithmic
    algorithm2e
    algpseudocode

Do not mix algorithm packages.

### 12.2 Algorithm Must Match Method Specification

Any algorithm in LaTeX must match `reports/06_method-spec.md`.

If implementation changed after experiments, update the Method Specification first.

### 12.3 Algorithm Labeling

Every algorithm should have:

- caption;
- label;
- clear input;
- clear output;
- numbered steps if supported by the environment.

### 12.4 Avoid Implementation Noise

Algorithm boxes should describe conceptual procedure, not low-level code details.

Avoid:

- file paths;
- cache settings;
- print statements;
- package-specific calls;
- debugging details.

---

## 13. Figures

### 13.1 Figure Inclusion Rules

Every figure should have:

- file path;
- caption;
- label;
- reference in the text;
- explanation of what the figure shows;
- connection to a claim or result.

Typical structure:

    \begin{figure}[t]
        \centering
        \includegraphics[width=0.8\textwidth]{figures/example.pdf}
        \caption{...}
        \label{fig:example}
    \end{figure}

Use the project's existing figure style.

### 13.2 Caption Rules

Captions should state:

- what is plotted;
- what the key comparison is;
- what the reader should learn;
- relevant data or experimental regime.

Avoid captions that only repeat axis labels.

### 13.3 Figure Placement

Do not place too many figures in the main text.

Use main text for:

- core mechanism figure;
- main performance result;
- key robustness or empirical figure.

Move secondary figures to appendix.

### 13.4 Figure File Safety

Do not rename or move figure files unless necessary.

If a figure is missing, insert a TODO rather than a broken include path.

---

## 14. Tables

### 14.1 Table Inclusion Rules

Every table should have:

- caption;
- label;
- reference in the text;
- clear column names;
- clear metric definitions;
- units if needed;
- note explaining significance markers if used.

### 14.2 Table Style

Follow the project's style. Common style:

    \begin{table}[t]
        \centering
        \caption{...}
        \label{tab:example}
        \begin{tabular}{...}
        ...
        \end{tabular}
    \end{table}

If the project uses `booktabs`, use:

    \toprule
    \midrule
    \bottomrule

Do not mix styles inconsistently.

### 14.3 Table Interpretation

Do not insert a table without interpreting it in text.

A result paragraph should answer:

- what is the main comparison;
- what is the magnitude;
- whether the result supports the claim;
- what limitation remains.

### 14.4 Main Text vs Appendix Tables

Main text tables should support core claims.

Move large, secondary, or diagnostic tables to appendix.

---

## 15. Appendix Integration

### 15.1 Appendix Should Be Referenced

Every appendix section should be referenced from the main text.

Use:

    Appendix~\ref{app:proofs}
    Appendix~\ref{app:additional_experiments}

### 15.2 Appendix Should Have Structure

Avoid dumping content into appendix.

Use sections such as:

    Additional Proofs
    Additional Simulation Results
    Robustness Checks
    Data Processing Details
    Additional Tables and Figures

### 15.3 Do Not Hide Core Evidence

If a result is essential for the main contribution, it should appear in the main text or be clearly summarized there.

Appendix can contain details, not the only evidence for the core claim.

---

## 16. Comments and TODOs

### 16.1 Use LaTeX Comments for Unresolved Items

Use comments for unresolved issues:

    % TODO: Add citation.
    % TODO: Verify theorem statement with MineProof.
    % TODO: Insert final simulation result table.
    % TODO: Check whether this claim is supported by audit.

### 16.2 Do Not Leave Vague TODOs

Avoid:

    % TODO: fix

Prefer:

    % TODO: Replace this placeholder with the final sparse-regime RMSE result from reports/08_result-interpretation-report.md.

### 16.3 Do Not Hide Problems

If a claim is unsupported or a result is missing, add an explicit TODO or exclude the claim.

---

## 17. Main Text vs Appendix Writing

Before inserting content, decide where it belongs.

### Main Text

Use for:

- final core Q&A;
- main contribution statement;
- key model;
- core method;
- main theorem or formal insight;
- main numerical result;
- main empirical result;
- main interpretation;
- main limitation.

### Appendix

Use for:

- full proofs;
- additional derivations;
- secondary experiments;
- robustness checks;
- sensitivity checks;
- data-cleaning details;
- auxiliary tables;
- implementation notes.

### Exclude

Do not include:

- unsupported claims;
- contradicted claims;
- unrelated experiments;
- repetitive tables;
- results without interpretive value;
- low-value appendix inflation.

---

## 18. Editing Workflow

When editing LaTeX, follow this workflow.

### Step 1: Inspect

Identify:

- file to edit;
- section purpose;
- relevant labels;
- citations;
- macros;
- theorem environments;
- figures and tables.

### Step 2: Plan

Before writing, state:

- what paragraph or subsection will be added or revised;
- which claim it supports;
- which evidence it uses;
- which source artifact it relies on;
- whether it belongs in main text or appendix.

### Step 3: Edit

Make targeted changes.

Preserve:

- existing labels;
- citations;
- macros;
- theorem environments;
- section structure;
- user-written text where appropriate.

### Step 4: Check

After editing, check:

- LaTeX syntax;
- unmatched braces;
- broken labels;
- missing citations;
- missing figures;
- duplicated labels;
- unsupported claims;
- MineProof-pending overclaims;
- consistency with section rules.

### Step 5: Report

Summarize:

- files changed;
- sections changed;
- claims added;
- evidence used;
- TODOs remaining;
- compilation risks.

---

## 19. Compilation and Build Safety

### 19.1 Identify Build Command

Before compiling, identify the expected build command.

Examples:

    latexmk -pdf main.tex
    pdflatex main.tex
    bibtex main
    biber main
    xelatex main.tex

Use the existing project instructions if available.

### 19.2 Do Not Change Build System Casually

Do not switch from BibTeX to Biber, or from pdfLaTeX to XeLaTeX, unless required and approved.

### 19.3 Common Compile Issues to Check

Check for:

- missing packages;
- undefined control sequences;
- missing braces;
- missing bibliography entries;
- undefined references;
- duplicate labels;
- missing figure files;
- table width overflow;
- algorithm package conflicts;
- theorem environment conflicts.

### 19.4 If Compilation Fails

Do not keep editing blindly.

Diagnose:

- first error;
- file and line number;
- likely cause;
- minimal fix.

Then apply the fix and recheck.

---

## 20. Writing Quality Rules

### 20.1 Avoid Empty Academic Phrases

Avoid:

- “It is worth noting that...”
- “This problem is very important...”
- “The results are promising...”
- “This paper makes several contributions...”
- “To the best of our knowledge...” without substance.

Prefer precise claims:

- “The main difficulty is that feedback is observed only after selection, which makes naive comparison biased.”
- “The simulation isolates this mechanism by varying the sparsity level while holding signal strength fixed.”

### 20.2 Use Claim-Constrained Language

If evidence is partial, use qualified language.

Examples:

    The results suggest that ...
    In the sparse regimes considered here, ...
    Under the simulated DGP, ...
    In our private platform dataset, ...

### 20.3 Avoid Overloaded Paragraphs

Each paragraph should have one main function.

A paragraph should not simultaneously:

- introduce background;
- review literature;
- define notation;
- state contribution;
- interpret experiments.

Split overloaded paragraphs.

### 20.4 End Paragraphs with Forward Motion

Where possible, each paragraph should prepare the next logical step.

Examples:

- motivation paragraph → specific problem;
- problem paragraph → challenge;
- challenge paragraph → gap;
- method intuition → formal objective;
- main result → mechanism interpretation;
- failure case → boundary condition.

---

## 21. Final LaTeX Integration Rule

Before adding any manuscript text to LaTeX, the assistant must be able to answer:

- Which section does this text belong to?
- Which claim does it support?
- What evidence supports it?
- Which artifact authorizes this claim?
- Does it follow the section rules?
- Does it preserve existing labels, citations, macros, and structure?
- Does it belong in main text, appendix, or exclusion?
- Does it introduce any compile risk?

If these questions cannot be answered, do not insert the text yet.