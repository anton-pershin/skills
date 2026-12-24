---
name: spec-driven-development
description: Use when working with a SDD-compliant project
---

# Spec-driven development

Spec-driven development (SDD) defines a clear transformation: specification -> implementation. Specification (spec in short) is a contract defining what conditions an implementation should satisfy.

This skill explains how a SDD-compliant project is structured and how to manage it.

## 1. Fundamentals of SDD-compliant projects

**Background**. An SDD-compliant project is a system of subprojects and repos governed by the rules described in this section and built around specs and their implementations.
An SDD-compliant project can be developed by a human with AI agent assistance or completely autonomously by an AI agent.
We call it the **execution mode**: it can be either *manual* or *autonomous*.
The project structure is the same for all the execution modes but the rules may slightly vary as clarified in this skill.

**Solution and validation subprojects**. An SDD-compliant project is made of two subprojects: the solution subproject and, optionally, the validation subproject.
As the names suggest, the solution subproject contains the actual solution while the validation subproject contains a validation service validating how well any implementation produced by the solution subproject satisfies the acceptance criteria.
For projects with the manual execution mode, the validation subproject is optional and it is completely normal not to have one.
In this case, the SDD-compliant project and the solution subproject are the same entity.
For projects with the autonomous execution mode, it is **mandatory to setup the validation subproject**.

**Validation procedure**. If the validation subproject is set up, there is a formal protocol to validate any implementation resulting from the solution subproject.
The validation procedure in this case boils down to computing the acceptance criteria against a given implementation.
Each acceptance criterion can have only one of the following status:
- status "accepted" means that the implementation fully satisfies the criterion
- status "valid" means that the implementation is measurable but does not fully satisfy the criterion (i.e., all the metrics involving in the acceptance criterion can be computed using the implementation but at least one metric does not satisfy a certain condition in the acceptance criterion)
- status "invalid" means that the implementation cannot be measured (i.e., at least one metric fails to be computed using the implementation)

An implementation is called "accepted" if every acceptance criterion selected by every required full-validation profile has status "accepted" in the latest full-validation result for each required profile at the same solution commit, and all these results belong to the latest acceptance-contract revision.
The project is solved only after such an accepted implementation is integrated into main; no further development is needed.
An implementation is called "valid" if every acceptance criterion in those same results has status "accepted" or "valid" and at least one acceptance criterion has status "valid".
In this case, the implementation is subject to further development.
An implementation is called "invalid" if at least one acceptance criterion in those same results has status "invalid".
Such implementation is deemed incomplete and must be fixed before it is integrated into the main branch.

**Spec delivery and project completion**. A spec implementation is ready to merge when its spec requirements and spec-defined acceptance checks pass, all review no-pass items are resolved, and the latest full-validation result for every required profile at the same solution commit and the latest acceptance-contract revision is at least valid when a validation subproject exists. The overall implementation does not need to be accepted before the increment merges.
A project-level acceptance criterion that remains unmet is not automatically a review no-pass. If the spec explicitly makes that criterion or its threshold a requirement or acceptance check for this increment, however, it is a spec-level no-pass: continue the implementation or explicitly revise the spec's scope before merging.
Merging a spec implementation does not by itself prove project completion and does not close a linked investigation. The project is complete only when an accepted implementation has been integrated into main. An investigation closes only when its objective is achieved or the user decides to stop it.

**Validation profiles**. One validation service may serve several solution subprojects sharing the same functional and non-functional requirements (or their subsets) but possibly differing in strictness or scope.
A validation profile is a named, registered configuration defining the **full-validation** procedure for one solution subproject under one combination of models, datasets, execution population, and other relevant settings. It also selects the applicable acceptance criteria and thresholds.
The acceptance criteria and their statuses are always computed the same way — only the configuration varies.
A solution subproject may register several full-validation profiles, and different profiles may select different acceptance-criterion subsets. Each full-validation run evaluates exactly one profile. A criterion may be omitted from a profile when it is inapplicable under that profile's settings, but every constitution requirement must be covered by at least one profile required for project acceptance. The validation spec must identify at least one profile required for project acceptance; other profiles provide diagnostic evidence only.

**Acceptance-contract revisions**. The required profile set and the complete resolved configuration of every required profile form the solution subproject's acceptance contract. Any change to this set or configuration, including threshold changes, profile replacement, or profile disabling, creates a new acceptance-contract revision. The latest acceptance-contract revision is the one registered in the current validation spec; results from earlier revisions cannot establish accepted status.
The validation service must compute the revision ID when creating the run record as the full SHA of the latest Git commit changing `.internal/validation-spec.md` or the registered profile configurations. For example, when profiles are stored in `config/profiles`, the command is `git log -1 --format=%H -- .internal/validation-spec.md config/profiles`. Validator implementation commits that do not change these sources do not create a new acceptance-contract revision.
Every validation run manifest and validation response must include `acceptance_contract_revision`. A full-validation result can certify acceptance only for the revision recorded in its manifest. The solution subproject treats this ID as opaque and obtains it from validation results; it does not need access to the validation subproject's repository.

**Full and partial validation**. Two validation scopes exist.
Full validation applies one selected registered profile to the acceptance contract defined by that profile. Only full-validation results may certify the "accepted" status.
Partial validation starts from a registered profile and applies a modified copy of that profile's configuration for feedback. It may change any configuration setting. Creating and adjusting the modified copy does not require revising the constitution or validation spec. Partial results are diagnostic and can never make an implementation "accepted", even when they execute as many episodes as a full run.
The validation service must expose each profile's current configuration and its machine-readable schema so that consumers can inspect and modify the configuration without knowing its format in advance. Every partial result must retain the base profile, its acceptance-contract revision ID, and its complete modified configuration. "Partial" is relative to the acceptance contract; it does not necessarily mean smaller or faster.

**Validation run records**. Every validation-service run must have a unique run ID and an automatically generated run manifest. The manifest must identify the exact solution commit and validator revision, acceptance-contract revision ID, any uncommitted validator changes, validation scope, base profile, complete resolved configuration, runtime, platform and dependency versions, run status, and run-directory path or URI. Each execution must create a new run record; a later run must never overwrite earlier run evidence.

**Repo system structure**. Each subproject (either a solution one or a validation one) is structured around a management repo and a number of implementation repos.
In a degenerate case, the management repo and the implementation repo are the same repo (so the subproject will have only one repo in total).
No matter what execution mode the project is set up with, **ask a user explicitly** what repo is a management repo and what repos are implementation repos if you are unsure.
All the SDD-related information is located in directory `.internal/` in the management repo.

**SDD-compliant project initiation**. Any SDD-compliant project starts from solution subproject initiation, i.e. creating the **constitution spec**. If this SDD-compliant project is going to have the validation subproject, then the "Acceptance criteria" section should only mention the fact that validation will be performed via the validation subproject and explain how to invoke the validation procedure. After completing the constitution spec in the solution subproject, we should create the **validation spec** in the validation subproject. Otherwise (no validation subproject), the actual acceptance criteria should be specified in the constitution spec and that's it.

### 1.1. Solution subproject initiation and development

#### 1.1.1. Types of specs

The solution subproject starts with the **constitution spec** describing the most fundamental information about the project, including the execution mode, and located at `.internal/constitution-spec.md`.
It is a spec by definition: any implementation satisfying the constitution spec solves the whole project.
However, it is hard to come up with such an implementation in one run so each project is executed via implementing a sequence of smaller-scale specs which could be of two types:
- **General spec** - specification of relatively large or complex components of the project requiring additional requirements analysis, insight and proposal. 
- **KISS spec** - specification of relatively small changes in the project (usually, bug fixing, small features etc.). Its core is test-driven development complemented with a spec-inclined planning.

Each spec should be located in `.internal/specs/` where it is stored as a markdown file `XX-[name]-[type]-spec.md` where `XX` is the issue number (or the next available number if the spec is created not out of the issue but in a different way), `[name]` is the spec name and `[type]` is the spec type (either `general` or `kiss`).
The spec structure for each particular type is described below.

### 1.1.2. Spec revisions

Any spec, including the constitution spec, may be revised retrospectively. After a revision, a completed implementation associated with the spec is no longer certified against the revised spec. An implementation in progress may continue while being adapted to the changes.
It is important to allow for revisions because the project requirements may be uncertain and inconcrete at the very beginning and high-level project decisions may prove to be wrong during implementation.
The execution mode determines which revisions require user approval; see the approval matrix under "Workflows".

### 1.1.3. Investigations

An **investigation** is durable memory for an open-ended objective, such as improving an acceptance criterion without knowing the solution in advance or finding the cause of a problem. It connects observations, experiments, evidence, decisions, and future candidates. It is not a spec and does not change requirements.

- Store investigations as `.internal/investigations/[name].md` in the management repo of the subproject that owns the objective. Use a stable name based on the objective, not a spec number. Copy `investigation.md` from this skill when creating one.
- Several specs may belong to one investigation. Keep the investigation active across them until its objective is achieved or the user decides to stop it. Retain closed investigations as project memory.
- Before proposing an experiment or a related spec, read the relevant active investigations to avoid repeating earlier work.
- Update the investigation after every material experiment or finding. Include negative and inconclusive results, the decision and its rationale, and links to durable evidence.
- Commit and push investigation updates with the related work so that future sessions can resume them. Do not keep the only record in a chat or a temporary directory.
- Use contexts to distinguish results obtained with different implementations, validation setups, runtimes, execution environments, profiles, or important settings. For validation-related investigations, record `acceptance_contract_revision` in `Validation setup` and create a new context whenever this ID changes.
- Creating and updating an investigation does not require spec-approval permission in either execution mode. Requirement and spec changes still follow their normal revision rules.

### 1.1.4. Other solution subproject materials

To ease the project maintenance, we also support the terminology document `.internal/terminology.md` and keep the overall solution design in constitution and validation specs up-to-date.
While formulating any follow-up specs, it is important to **avoid inventing new terms and definitions as much as possible**.
That's why we need the terminology document -- it allows us to track all the terms used in our specs.
In the manual execution mode, if adding new terms is absolutely necessary, you need to ask for permission explicitly.
Similarly, in the manual execution mode, you need to ask for permission explicitly if you want to amend the overall solution design in constitution and validation specs.
In the autonomous execution mode, it is completely up to you to revise the terminology document while you cannot modify the overall solution design in the constitution spec.

If the project has the validation subproject, append every completed, failed, or aborted full-validation run to `.internal/validation-results.md`. Record its run ID, related spec when applicable, profile, acceptance-contract revision, solution commit, run status, and the run-directory path or URI returned as `artifacts_location`. For every completed run, all acceptance-criterion and validation-metric outcomes must be available at `<run directory>/result.json`. Never replace an earlier run entry with a newer run. Investigations should cite validation runs by run ID and run directory instead of duplicating run metadata.

### 1.2. Validation subproject initiation and development

The validation subproject starts with the **validation spec** describing acceptance criteria corresponding to the functional and non-functional requirements and the implementation details of the validation service.
It is located at `.internal/validation-spec.md`.
Note that the functional and non-functional requirements are specified in the **constitution spec** so the **validation spec** intentionally depend on them.

Since a validation service may still be a non-trivial software, it may also require a number of general/KISS specs which should be located in `.internal/specs/` just like any solution subproject.
See "Solution subproject initiation and development" for details associated with general and KISS specs.

The validation subproject is always in the manual execution mode, no exceptions.

The validation spec must register one or more full-validation profiles for each solution subproject and identify at least one profile required for project acceptance; any other profiles provide diagnostic evidence only. Every change to a registered full-validation profile or required profile set is a revision of the validation spec and thus goes through the manual workflow. Creating or changing a partial-validation configuration is not a validation-spec revision, including when it is used by an autonomous solution subproject.

### 1.3. Multi-component projects (specification refinement)

**Specification refinement.** An implementation satisfying a spec's conditions may itself be a set of child SDD-compliant projects: the child projects' specs refine the parent spec's requirements, and the leaf implementations are code. A project may delegate any subset of its core components to child projects; components not delegated are implemented directly in the project's implementation repos as usual. A project with no delegated components is the ordinary case; a project with all components delegated is called *composite*; a project with some delegated components is called *hybrid*. These names are descriptive conveniences only — the rules are the same for all projects, and delegation is decided per core component.

**Declaring delegation.** In any spec's "Implementation repos" section, entries may be code repos or management repos of child projects. In "Overall solution design", each core component records its implementation location: internal implementation repos, or a named child project. A child project is an ordinary SDD-compliant project of its own (constitution spec, general/KISS specs, and optionally a validation subproject); recursion has no depth limit.

**Requirement linking.** A parent spec's requirements keep their FR1/NFR1 tags. A delegated functional requirement additionally records:
- Owner: exactly one child project;
- Refinement: the FR IDs in the child project's spec that refine this requirement;
- Relies on: FR IDs of interface contracts whose satisfaction this requirement depends on.

Interface contracts are ordinary FRs owned by the provider component's spec — the component whose acceptance evidence establishes contract satisfaction. A consumer cites the contract; it never restates it. If no component can be named the natural provider (e.g., a shared schema), the parent spec owns the contract FR.

Child project specs cite the parent FR IDs they refine in their requirement analysis (e.g., "refines parent FR3"). The parent spec is the single source of truth for the link graph: each link is produced and owned by the parent spec, never by the child.

**Acceptance.** Internal FRs are satisfied by this project's own acceptance procedure; delegated FRs are satisfied by the child projects' accepted implementations; composition-level acceptance criteria (cross-component invariants, end-to-end behavior) are specified in the parent spec and checked against the composition of the internal implementation and the child projects' states. All components being accepted does not by itself imply the parent project is accepted — the same way merging a spec implementation does not prove project completion. For a project with delegated components, validation run manifests and full-validation results identify the set of component states (child project commits) instead of a single solution commit.

**Evolution.** Architecture changes are executed as parent-level general or KISS specs (create, split, merge, or retire child projects; change interface contracts). Changing the delegation status of a core component is a revision of the overall solution design and follows the approval matrix. Revising a delegated FR or a relied-on contract follows the normal revision rules: implementations certified against the pre-revision spec are no longer certified.

## 2. Software development principles

Below is a list of principles any SDD-compliant project **must** follow.

### Test-driven development code

- Implement automated testing
- Write easy-to-test code
- Focus on low complexity (KISS principle)

### Coupling reduction

- Encapsulate components well
- Limit global state changes
- Favor local over global dependencies

### SOLID principle

- Single responsibility: oen class, one job
- Open/closed: extend without modifying
- Dependency inversion: abstract high-level modules

### Design patterns

- Utilize proven design frameworkds
- Solve common design issues
- Promote code reusability

### Moderate abstraction

- Balance abstraction levels
- Avoid premature optimization
- Simplify complex logic (KISS principle)

### Robustness

- Handle exceptions gracefully
- Validate all user input
- Anticipate and manage failures

### Clean code

- Write self-explanatory clean code
- Refactor redundant code

### Configuration and external LLM access

- **MUST keep runtime-configurable literals out of source code.** Store all prompts and other runtime-configurable literals, including model names, thresholds, and paths, in configuration files. Source code must reference configuration values rather than duplicate them.
- **MUST configure external LLM access through configuration files.** Include API key and base URL settings whose defaults come from `LLM_API_KEY` and `LLM_BASE_URL`, respectively; assume both environment variables are available. Configuration files may override these defaults. Keep model and generation parameters in configuration files, and never commit credential values.

### Continuous refactoring

- Improve code iteratively
- Keep codebase clean

### Documentation

- Comment complex logic clearly
- Update docs and readme files regularly

## 3. Workflows

While working with a SDD-compliant project, you may be asked to participate in one of the following workflows. Strictly adhere to them.

**Never commit credentials or any other sensitive information. Check all changes for sensitive information before every push.**

The execution mode determines approvals and responsibilities as follows:

| Action | Manual execution | Autonomous execution |
|--------|------------------|----------------------|
| Create or update an investigation | Allowed | Allowed |
| Create a general/KISS spec | Ask for final user confirmation | No user confirmation |
| Revise "Requirement analysis" or a general spec's "Implementation repos" | Ask for user permission | Allowed |
| Revise other general/KISS spec sections | Allowed | Allowed |
| Add new terms to `.internal/terminology.md` | Ask for user permission before adding | Allowed |
| Create or revise the constitution or validation spec | Follow the manual workflow | Switch to the manual workflow |
| Create an issue | Allowed | Ask for user permission before creation |
| Perform full validation | User performs it or delegates it to the agent | Agent performs it |
| Integrate an approved PR into main | User | User |

### 3.1. Workflow 1: create the constitution spec

**Manual execution mode only**

1. Create a local git branch named `YYYYMMDD_constitution_spec` in the management repo of the solution subproject where `YYYYMMDD` stands for the current date.
2. Checkout this local branch and make sure all the future changes related to the constitution spec will be done and commited there.
3. Copy `constitution-spec.md` to `.internal/` as is.
4. Fill the constitution spec section by section so that after filling a particular section you stop and ask the user to review and only go to the next section after receiving user's approval.
5. Once the constitution spec is filled, review it for consistency, clarity, conciseness and alignment with the SDD software development principles. Output to the user the results of your review.
6. Ask the user to confirm that the constitution spec is ready. If not, discuss amendments and apply them.
7. Copy `terminology.md` to `.internal/` and list the key terms used in the constitution spec and the corresponding definitions.
8. Once the terminology document is filled, ask the user to confirm that its content is correct. If not, discuss amendments and apply them.
9. Commit `.internal/constitution-spec.md` and `.internal/terminology.md` to your local git branch, push the local branch to the origin and open a pull/merge request.

### 3.2. Workflow 2: create the validation spec

**Manual execution mode only**

1. Create a local git branch named `YYYYMMDD_validation_spec` in the management repo of the validation subproject where `YYYYMMDD` stands for the current date.
2. Checkout this local branch and make sure all the future changes related to the validation spec will be done and commited there.
3. Copy `validation-spec.md` to `.internal/` as is.
4. Fill the validation spec section by section so that after filling a particular section you stop and ask the user to review and only go to the next section after receiving user's approval.
5. Once the validation spec is filled, review it for consistency, clarity, conciseness and alignment with the SDD software development principles. Output to the user the results of your review.
6. Ask the user to confirm that the validation spec is ready. If not, discuss amendments and apply them.
7. Copy `terminology.md` to `.internal/` and list the key terms used in the validation spec and their definitions. Include relevant shared terms from the solution constitution specs.
8. Once the terminology document is filled, ask the user to confirm that its content is correct. If not, discuss amendments and apply them.
9. Commit `.internal/validation-spec.md` and `.internal/terminology.md` to your local git branch, push the local branch to the origin and open a pull/merge request.

### 3.3. Workflow 3: create a general spec or a KISS spec

**Investigation-first rule for both execution modes**: if the objective is open-ended and the solution requires experiments, do not create the implementation spec immediately.

When starting a new investigation, create a branch named `YYYYMMDD_[investigation_name]_investigation` and use a dedicated worktree for the investigation and its experimental work. Commit and push investigation updates from that worktree. First create or resume the investigation, record the initial context, and conduct the necessary experiments while keeping the investigation up to date. After selecting a candidate design, return to this workflow and create the spec. Add a link to the investigation in the spec description or requirement analysis, and link the spec from the investigation. A straightforward change with a known design does not require an investigation.

1. Create and checkout a local branch named `YYYYMMDD_[spec_name]_[type]_spec` in the management repo where `YYYYMMDD` stands for the current date. In autonomous mode, this must be the solution subproject's management repo; in manual mode, it may belong to the solution or validation subproject. Commit all related changes to this branch.
2. Copy `[type]-spec.md` to `.internal/specs/` as is and rename it according to the rules.
3. Fill the spec and review it for consistency, clarity, conciseness, and alignment with the SDD software development principles. Use as little new terminology as possible. In manual mode, output the review results to the user.
4. If new terminology is necessary, obtain the permission required by the approval matrix before adding it. Then amend `.internal/terminology.md` if necessary. If the constitution or validation spec requires amendments, follow the approval matrix and manual workflow.
5. Finalize according to the execution mode:
   - **Manual**: ask the user to confirm that the spec is ready and discuss any requested amendments. Commit the spec and any related amendments, then push the branch to the origin.
   - **Autonomous**: commit the spec and any related amendments, rebase the branch to main, and push to the origin.

### 3.4. Workflow 4: implement a spec

Autonomous implementation is available only for the solution subproject.

1. Identify the spec to implement.
2. Checkout or create branch `YYYYMMDD_[spec_name]_[type]_spec` in each implementation repo. In the management repo, this branch should contain the spec.
3. Implement the spec, occasionally committing changes. Follow the approval matrix for any spec revision. If a validation service exists, use partial validation for feedback when useful. If the spec belongs to an investigation, update it after every material experiment or finding, including the resulting decisions and next candidates.
4. Push the branches to the origin and ensure that the spec and any linked investigation reflect the implementation.
5. If the solution subproject has an associated validation subproject, perform full validation according to the approval matrix for every required profile. Append every completed, failed, or aborted full run to `.internal/validation-results.md`, creating it from the skill template if necessary, and commit the history to the management branch. If the implementation is invalid or any required run fails or is aborted, return to step 3 for any necessary changes and repeat steps 3–5 until every required profile has a result of at least valid for the latest pushed solution commit under the latest acceptance-contract revision.
6. In autonomous mode, decide whether the improvement to the overall acceptance criteria is sufficient. If not, return to step 3 and continue improving the implementation and spec. The spec's goal need not be the ultimate project goal.
7. Follow the PR review loop. For implementation changes made during review, update the spec and any linked investigation. If a validation subproject exists, repeat full validation for every required profile and append the new run history before continuing the loop, ensuring that every required profile has a recorded full run for the latest solution commit with a result of at least valid under the latest acceptance-contract revision.
8. Wait for the user to integrate the approved PR into main. Only after that integration:
   - **Manual**: stop.
   - **Autonomous**: stop if the overall implementation is accepted. Otherwise, decide how to reduce the remaining gap. Resume or create an investigation for an open-ended objective before creating another spec; create a straightforward next spec directly.

### 3.5. Workflow 5: review an implementation

**Manual execution mode**:
1. Clarify which implementation's PR you should review and clarify which spec it should be reviewed against.
2. Read the PR discussion up to the last message to understand the review progress.
3. Clone the corresponding branch to a temporary directory at `/tmp`.
4. Review the implementation using a suitable venv assigned to the project.
5. Fill the review template and send it to the PR discussion.

### 3.6. Workflow 6: create an issue

1. Clarify which problem should be formed as an issue and which repo it belongs to (not necessarily one of the project's implementation repos).
2. Obtain the approval required by the execution-mode matrix.
3. Fill the issue template and create the issue in the repo.

### 3.7. PR review loop

1. Push the branch to the origin and create a pull request with name `Implemented XX: [spec_name]` where `XX` is the issue number (or the spec number if it was created not out of the issue but in a different way). Fill the PR body using `pr-template.md`.
2. Your implementation will be reviewed independently so stop and wait for the feedback from a reviewer.
3. Once you get the review, address all the no-pass points by modifying your implementation and commit and push the changes together with a brief comment highlighting how you addressed the reviewer's comments. The review comments will also contain advisory points -- they are also useful, so pay some attention to them (but it is still up to you to address them or not). Update the PR body when your changes affect its design, example, or evidence.
4. Then wait for the feedback again and continue this loop (i.e., jump to step 2) until no "no-pass" items are left.
5. Finally, when no "no-pass" items are left, send a message to the PR discussion thread highlighting that the implementation is ready for the user to integrate into main.

## 4. Templates

| Template | File |
|-|-|
| Constitution spec | `constitution-spec.md` |
| Validation spec | `validation-spec.md` |
| General spec | `general-spec.md` |
| KISS spec | `kiss-spec.md` |
| Investigation | `investigation.md` |
| Full-validation history | `validation-results.md` |
| Terminology template | `terminology.md` |
| Review template | `review-template.md` |
| Issue template | `issue-template.md` |
| PR body template | `pr-template.md` |
