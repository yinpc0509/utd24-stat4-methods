# File Map

This file maps the `utd24-stat4-methods` skill structure. It is a navigation aid, not a workflow or output template.

## Entry Point

| File | Role |
| --- | --- |
| `SKILL.md` | Main router, global rules, report numbering, stage gates, and invocation examples |

## Workflows

Workflows define executable procedures. They should state inputs, procedure, outputs, and checkpoint behavior.

| Stage | Workflow | Primary Output |
| --- | --- | --- |
| Project Intake | `workflows/project-intake.md` | `reports/00_project-card.md` |
| Anchor Paper Analysis | `workflows/anchor-paper-analysis.md` | `reports/01_anchor-paper-map.md` |
| Contribution Design | `workflows/contribution-design.md` | `reports/02_contribution-design.md` |
| Go / No-Go Evaluation | `workflows/go-no-go-evaluation.md` | `reports/03_go-no-go-report.md` |
| Reproduction | `workflows/reproduction.md` | `reports/04_reproduction-plan.md`, `reports/05_reproduction-report.md` |
| Method Specification | `workflows/method-specification.md` | `reports/06_method-spec.md` |
| Experiment Design | `workflows/experiment-design.md` | `reports/07_experiment-plan.md` |
| Result Interpretation | `workflows/result-interpretation.md` | `reports/08_result-interpretation-report.md` |
| Claim-Evidence Audit | `workflows/claim-evidence-audit.md` | `reports/09_claim-evidence-audit.md` |
| Paper-Ready Packaging | `workflows/paper-ready-packaging.md` | `reports/10_paper-ready-package.md` |
| Anchor Writing Style Analysis | `workflows/anchor-writing-style-analysis.md` | `reports/11_anchor-writing-style-note.md` |
| LaTeX Manuscript Writing | `workflows/latex-manuscript-writing.md` | `reports/12_latex-manuscript-plan.md`, `reports/section-plans/[section-name]-plan.md` |

## Templates

Templates define stable output formats. They should not duplicate full workflow logic.

| Template | Intended Artifact |
| --- | --- |
| `templates/project-card.md` | `reports/00_project-card.md` |
| `templates/anchor-paper-map.md` | `reports/01_anchor-paper-map.md` or `reports/anchor-notes/*.md` |
| `templates/contribution-design.md` | `reports/02_contribution-design.md` |
| `templates/go-no-go-report.md` | `reports/03_go-no-go-report.md` |
| `templates/reproduction-plan.md` | `reports/04_reproduction-plan.md` |
| `templates/reproduction-report.md` | `reports/05_reproduction-report.md` |
| `templates/method-spec.md` | `reports/06_method-spec.md` |
| `templates/experiment-plan.md` | `reports/07_experiment-plan.md` |
| `templates/result-interpretation-report.md` | `reports/08_result-interpretation-report.md` |
| `templates/claim-evidence-audit.md` | `reports/09_claim-evidence-audit.md` |
| `templates/paper-ready-package.md` | `reports/10_paper-ready-package.md` |
| `templates/anchor-writing-style-note.md` | `reports/11_anchor-writing-style-note.md` |
| `templates/latex-manuscript-plan.md` | `reports/12_latex-manuscript-plan.md` |
| `templates/section-draft-plan.md` | `reports/section-plans/[section-name]-plan.md` |

## References

References define global constraints and reusable evaluation standards.

| Reference | Role |
| --- | --- |
| `references/positioning.md` | Scope control, UTD24 / Stat4 / hybrid positioning, and MineProof boundary |
| `references/contribution-rubric.md` | Significancy, Theorization, Generalization, evidence alignment, and journal-fit diagnosis |
| `references/manuscript-section-rules.md` | Section-level manuscript writing constraints |
| `references/manuscript-section-blueprints.md` | Paragraph-level section blueprint library |
| `references/latex-writing-rules.md` | Template-first LaTeX editing and integration safety rules |

## Boundary Rules

- `SKILL.md` routes tasks; it should not become a full replacement for every workflow.
- Workflows describe how to act; templates describe what to output.
- References define global constraints and should be cited by workflows instead of copied repeatedly.
- MineProof remains an external proof-development and proof-verification workflow.
- User-provided LaTeX templates are authoritative; this skill must not impose a default manuscript file tree.
