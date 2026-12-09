## Spec-driven development skill: development notes

This file tracks known issues and deferred improvements in the skill itself. It does **not** define SDD rules for SDD-compliant projects.

### Deferred structural issues

| ID | Issue |
|----|-------|
| D1 | Manual projects without a validation subproject need a well-defined route to whole-project acceptance. Full-validation-only certification wording currently does not cover constitution-defined test acceptance. |
| D2 | Acceptance criteria may contain general boolean conditions, but criterion-status derivation currently behaves like a conjunction of metric predicates. Define the intended semantics for OR and other expressions. |
| D3 | Multi-repo implementations need an exact repository-to-commit identity and coordinated PR/validation workflow, or an explicit one-implementation-repo constraint. |
| D4 | Constitution/validation revisions need a dedicated revision path. Creation workflows currently copy blank templates and must not be applied to existing specs. |
| D5 | Six architecture types in `references/architecture_types.md` are listed but have no definitions or design instructions. The user plans to complete them. |

### Remaining workflow issues

| ID | Issue |
|----|-------|
| W1 | The post-review validation cycle is not explicit enough. Define the ordered transition: address review, update spec/investigation and commit, validate when applicable, append and commit history, push, refresh PR evidence, then wait for review. Apply the invalid/failed/aborted retry loop there too. |
| W2 | `SKILL.md` says both that an accepted implementation must be integrated into main and that any implementation satisfying the constitution solves the project. Reconcile the latter statement with the integration requirement. |
| W3 | General partial-validation wording requires an explicit registered profile name, while CLI/HTTP interfaces allow default or active-profile selection. Align the general wording with those interface rules. |
| W4 | The transition from an investigation branch/worktree to a spec branch does not specify branch lineage or how the investigation document is carried forward. |

### Validation-contract follow-ups

| ID | Issue |
|----|-------|
| V1 | The profile specification requires datasets, execution population, and other full-validation settings, but its summary table has no designated place for them. Add per-profile details or links and anchor `config/profiles/` to a specific repo/root. |
| V2 | Full-profile coverage should guarantee that every applicable requirement maps to enabled ACs and required VMs. Replace ambiguous "eventually covered" wording and clarify disabling an AC that covers multiple requirements. |
| V3 | Explicitly include `solution_overrides` in the resolved run configuration and `run.json`; clarify which overrides are permitted when the run is intended to certify acceptance. |
| V4 | Define how CLI-only consumers obtain a profile's configuration schema without relying on the HTTP configuration endpoint. |
| V5 | Clarify whether CLI `output_json` is the same file as `<run directory>/result.json` or a byte-identical copy, and how the CLI exposes the run ID and artifact location. |

### Intentionally ignored

- Relative links to `references/architecture_types.md` break when templates are copied without the reference directory. The user has chosen to ignore this minor documentation issue.
