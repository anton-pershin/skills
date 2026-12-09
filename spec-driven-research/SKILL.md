---
name: spec-driven-research
description: Use when working with SDR-based specifications
compatibility: opencode
---

# Spec-driven research

Spec-driven research (SDR) defines a clear transformation "specification -> implementation" in the context of scientific studies. Specification (spec in short) is a contract defining what conditions an implementation should satisfy. Any implementation satisfying the given spec is claimed to be valid. In SDR, an implementation should be understood a study/sub-study or a complementary piece of work.

This skill explains how a SDR-compliant project is structured and how to manage it.

## Background

SDR is centered around a concept of a research object. We typically consider the following research objects:
- Real-world object
- Mathematical model
- Computational model
- Computer program

Each research object is bounded by a set of assumptions/restrictions. Each research object has properties, can be observed (i.e., we can collect its observations) and can be associated with a representation (usually, a model, but a computer program is also a representation of a certain model). Typically, the object properties are discovered in observations and then a representation is built in such a way that the object properties are preserved. The ultimate goal of fundamental research is *understanding real-world objects* which we understand as discovering real-world object's properties and conceptualizing them in concise representations. It does not mean that any SDR project aims at this goal (that's far from truth) but this kind of goal is better to keep in mind.

Using this view, we classify SDR projects according to the following study types.
1. **Collection** - observing a research object. Sometimes making an observation is non-trivial and constitutes a study by itself.
2. **Empirical characterization** - discovering the research object's properties based on observations.
3. **Representation characterization** - analyzing the representation's own properties, with the hope that they will translate to the research object properties (these claims should later be confirmed through empirical characterization).
4. **Representation** - building a representation of the research object that preserves certain object properties.
5. **Refinement** - improving an existing representation to better preserve the research object's properties.
6. **Transfer** - applying a representation of research object A to research object B, cross-object generalization.

## SDR-compliant project

First of all, a SDR-compliant project is structured around a management repo and a number of implementation repos.
In a degenerate case, the management repo and the implementation repo are the same repo (so you will have only one repo in total).
**Ask a user explicitly** what repo is a management repo and what repos are implementation repos if you do not know.

All the SDR-related information is located in directory `.internal/` in the management repo.
Each SDR-compliant project starts with the **constitution spec** describing the most fundamental information about the project and located at `.internal/constitution-spec.md`.
It is a spec by definition: any implementation satisfying the constitution spec solves the whole project.
However, it is hard to come up with such an implementation in one run so each project is executed via implementing a sequence of smaller-scale specs which could be of the following types:
- **Theoretical spec**
- **Empirical spec**
- **Modelling spec**
- **Data spec**
- **Insight spec**
- **Infrastructure spec** - specification of relatively large or complex software tasks requiring additional requirement analysis, insight and proposal.
- **KISS spec** - specification of relatively small changes in the project (usually, bug fixing, small features etc.). Its core is test-driven development complemented with a spec-inclined planning.

Each spec should be located in `.internal/specs/` where it is stored as a markdown filw `XX-[name]-[type].md` where `XX` is a number starting from `01` and incremented with each new spec, `[name]` is the spec name and `[type]` is the spec type (either `theoretical-spec`, `empirical-spec`, `modelling-spec`, `data-spec`, `insight-spec`, `infrastructure-spec` or `kiss-spec`).
The spec structure for each particular type is described in `[type].md` next to this skill.

Note that any spec (including the constitution spec) may be revised retrospectively which invalidates any completed implementation associated with this spec (but those in progress can still be treated as valid because they have a chance to adapt to the changes).
It is important to allow for revisions because the projects may be uncertain and inconcrete at the very beginning and high-level project decisions may prove to be wrong during implementation.
However, you should **explicitly ask for the user's permission to perform any revision for any spec**.

## Workflows

### Workflow 1: create the constitution spec

1. Create a local git branch named `YYYYMMDD_constitution_spec_plan` in the management repo where `YYYYMMDD` stands from the current date.
2. Checkout this local branch and make sure all the future changes related to the constitution spec will be done and commited there.
3. Copy `constitution-spec.md` to `.internal/` as is.
4. Fill the constitution spec section by section so that after filling a particular section you stop and ask the user to review and only go to the next section after receiving user's approval.
5. Once the spec is filled, ask the user to confirm that the constitution spec is ready. If not, discuss amendments and apply them.
6. Commit `.internal/constitution-spec.md` to your local git branch and ask the user whether it is okay to rebase this branch to main. If yes, rebase it to main. If not, do nothing.
7. Tell the user that the constitution spec is done and stop here.

### Workflow 2: create a non-constitution spec (theoretical, empirical etc.)

1. Create a local git branch named `YYYYMMDD_[spec_name]_[type]_spec_plan` in the management repo where `YYYYMMDD` stands from the current date.
2. Checkout this local branch and make sure all the future changes related to the spec will be done and commited there.
3. Copy `[type]-spec.md` to `.internal/specs/` as is and rename it according to the rules.
4. Fill the spec section by section so that after filling a particular section you stop and ask the user to review and only go to the next section after receiving user's approval.
5. Once the spec is filled, ask the user to confirm that the spec is ready. If not, discuss amendments and apply them.
6. Commit the spec to your local git branch and ask the user whether it is okay to rebase this branch to main. If yes, rebase it to main. If not, do nothing.
7. Tell the user that the spec is done and stop here.

### Workflow 3: implement a spec

1. Clarify which spec you should implement.
2. Create a local git branch `YYYYMMDD_[spec_name]_[type]_spec_impl` in each implementation repo and implement the plan as described in the "Implementation plan" section in the spec occassionally committing changes to this branch.
3. Once done, let the user review your implementation.
d. If the user is happy with your implementation, ask the user whether it is okay to rebase this branch to main. If yes, rebase it to main in each implementation repo. If not, do nothing.

### Workflow 4: plan a milestone

1. Create a local git branch named `YYYYMMDD_milestone_MX_plan` in the management repo where `YYYYMMDD` stands for the current date and `MX` is the milestone ID (e.g., `M2`).
2. Checkout this local branch and make sure all future changes related to the milestone plan will be done and committed there.
3. Copy `tasks-template.md` to `.internal/` as is and rename it to `tasks-MX.md` where `MX` is the milestone ID.
4. Fill the milestone header: set the milestone name, T as the current date and optionally reference the corresponding constitution roadmap expected result.
5. Ask the user how many people work on the milestone.
6. Identify the tasks (each task is expected to be completed in 1-3 weeks assuming one person working on it) required to achieve the milestone result. For each task:
   - Assign a sequential ID starting from 01
   - Write the task name (format: `XX - Task name`)
   - Set status to `Todo`
   - Set planned duration in weeks (take the number of people working on the milestone and milestone's strong scaling efficiency into account)
   - Add notes if needed
6. Ask the user to review the task plan. If changes are needed, apply them and re-review.
7. Once the user confirms the plan, commit `tasks-MX.md` to your local git branch and ask the user whether it is okay to rebase this branch to main. If yes, rebase it to main. If not, do nothing.
8. Tell the user that the milestone plan is done and stop here.

### Workflow 5: review an implementation 

**Manual execution mode**:
1. Clarify which implementation's PR you should review and clarify which spec it should be reviewed against.
2. Read the PR discussion up to the last message to understand the review progress.
3. Clone the corresponding branch to a temporary directory at `/tmp`.
4. Review the implementation using a suitable venv assigned to the project.
5. Select the review template based on the spec type (see `review-template...md` files next to this `SKILL.md`, fill it and send it to the PR discussion.
6. Stop and wait for user commands (e.g., make a review again following the implementation updates).

## SDR repository

Here is a standard SDR repository structure:

```
.internal/
code/
data/
papers/
progress/
README.md
.gitignore
```

### Directory structure

- **`.internal/`**: Specifications (`constitution-spec.md`, `specs/`), milestone plans (`tasks-MX.md`), and other internal planning documents. Fully tracked by Git.
- **`code/`**: Implementation code, scripts, and modules. Fully tracked by Git.
- **`data/`**: Datasets and model checkpoints. **DVC tracked** (raw files ignored, `.dvc` placeholders committed).
- **`papers/`**: Reference PDFs and LaTeX files. **DVC tracked** (files ignored, `.dvc` placeholders committed).
- **`progress/`**: Final reports, clean plots, and deliverables. Fully tracked by Git.
- **`README.md`**: Project topic, description, abstract, and key questions. Tracked by Git.

### Storage policy

- Use **Git** for code, specifications, reports, and plans.
- Use **DVC** for large, reusable artifacts (`data/`, `papers/`) to ensure versioning and avoid manual re-downloads.
- Use local storage only (via `.gitignore`) for ephemeral results which are not meant to be versioned.

### `.gitignore` template

```gitignore
# Ignore raw data and papers
data/*
!data/*.dvc
papers/*
!papers/*.dvc

# Ignore OS/IDE files
.DS_Store
*.pyc
__pycache__/
```
