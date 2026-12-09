## [Project name] constitution spec

### 1. Executive summary

#### 1.1 Research topic

[Name the research topic]

#### 1.2 Abstract

[Brief layman description of the project, up to 5 sentences]

#### 1.3 Motivation

[Why this research deserves attention, up to 5 sentences]

### 2. Research object

#### 2.1 Object layer

[Select one: Real-world object / Mathematical model / Computational model / Computer program]

#### 2.2 Description

[What exactly is O? Be specific: "RANS closure for separated turbulent flow", not "turbulence modelling". Briefly describe what the upper-layer and lower-layer objects are for this object.]

#### 2.3 Assumptions / Restrictions

[List the bounding conditions that define O. What is assumed to hold? What is deliberately excluded?]

### 3. Knowledge gap

[What is currently known about O and what is missing, uncertain, or contradictory? Describe the state of knowledge and identify the specific gaps this program aims to fill.]

### 4. Research questions

[List the core questions about O this program tries to answer, explicitly derived from the knowledge gap. Tag each question as RQ1, RQ2, etc. These tags will be referenced in follow-up specs. Examples: "RQ1: Can we reduce simulation cost by 10x while maintaining accuracy for separated flow?", "RQ2: What is the theoretical sample complexity for learning X?"]

### 5. Research value

[Why answering these RQs is non-trivial and has not already been addressed. Explain the barriers — theoretical, methodological, computational, or empirical — that make these questions worth studying.]

### 6. Study type

[Select one from the list provided in SKILL.md and give a brief clarification of what knowledge we expect to produce about O.]

### 7. Resources & constraints

[List applicable resources and constraints: compute, data, budget, time, personnel, hardware, software, ethics/IRB, publication, external dependencies]

### 8. Validation philosophy

[What counts as a valid result in this project? Examples: "Proof with no unverified assumptions", "Statistically significant improvement over baseline (p < 0.05) across >= 3 datasets", "Simulation agrees with analytical solution within 1% relative error"]

### 9. Roadmap

#### 9.1 Milestones

[Fill the table below with result-driven milestones, each lasting 1-3 months assuming one full-time person. These are time-indexed as T+n relative to an undefined start point T. For each milestone, include the estimated strong scaling efficiency: T_1 / (N * T_N), where T_1 is completion time for one worker and T_N for N workers.]

| ID | Name | Expected result | Time index | Strong scaling efficiency |
|-----------|-------|-----------------|------------|---------------------------|
| M1 | | | | |
| M2 | | | | |
| M3 | | | | |

#### 9.2 Long-term vision

[3+ year horizon, high-level direction beyond the milestone scope]
