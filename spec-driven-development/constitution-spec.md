## [Project name] constitution spec

### 1. Executive summary

#### 1.1. Project description 

[Describe in 3-4 sentences what we want to have in this project in the end]

#### 1.2. Project motivation

[Explain in 2-3 sentences why we actually need this project to be implemented in the first place]

#### 1.3. Implementation repos

[List all the repos expected to be involved in any implementation. Entries may be code repos or management repos of child SDD-compliant projects if the project delegates core components to them (see SKILL.md, "Multi-component projects").]

#### 1.4. Architecture type

[Select one of the available architecture types (see `references/architecture_types.md`)]

#### 1.5. Execution mode

[Set either manual or autonomous]

### 2. Requirement analysis

#### 2.1. Functional requirements

[List functional requirements (what functionality must be implementated) and tag them as FR1, FR2 etc.]

#### 2.2. Non-functional requirements

[List non-functional requirements (performance metrics, fault recovery etc.) and tag them as NFR1, NFR2 etc.]

#### 2.3. Preferences

[List preferences (soft requirements which won't be validated, e.g. project structure, libraries etc.) and tag them as P1, P2 etc.]

### 3. Acceptance criteria

[If the project has the validation subproject, then just write "any implementation is validated by the validation subproject" and clarify how the validation procedure should be invoked (either via CLI or HTTP). Otherwise, describe how we will check whether the implementation satisfy the functional and non-functional requirements. In the case of software projects, it is done via tests. Note that preferences from the requirement analysis are not validated.]

### 4. Overall solution design

#### 4.1. High-level design

[One or several mermaid diagram describing the high-level design. Follow the architecture type instructions while filling this section.]

#### 4.2. Core components

[List all the core components of the solution. Follow the architecture type instructions while filling this section.]

### 5. Roadmap (optional)

[Fill the table below with result-driven milestones necessary to create an implementation. Status can be "To do", "Doing" and "Done". By default, all the milestones have status "To do"]

| ID | Name | Status | Expected result |
|----|------|--------|-----------------|
| M1 | | | |
| M2 | | | |
| M3 | | | |

[Fill the mermaid diagram showing a graph of causal dependencies between milestones. It must be clear what milestones are sequential and what may be achieved concurrently.]

```mermaid
flowchart TD
  M1 --> M2
  M2 --> M3
```

