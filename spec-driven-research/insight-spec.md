## [Spec name]

### 1. Executive summary

#### 1.1 Spec description

[Describe what this insight study aims to map or synthesize and how it relates to the constitution]

#### 1.2 Spec motivation

[Why this survey/mapping matters now — fragmented literature, new terminology, emerging field, etc.]

### 2. Research questions

[List the specific questions this spec addresses. Each must be explicitly tagged with its constitution-level parent, e.g., RQ1.1 (child of RQ1 from constitution), RQ2.1 (child of RQ2).]

### 3. Scope

[Inclusion/exclusion criteria for literature and sources. What domains, time periods, publication venues, and languages are included or excluded.]

### 4. Search strategy

[Databases, keywords, Boolean queries, date ranges, snowballing procedure. Include any automated tools or scripts used.]

### 5. Analysis framework

[Define the structured set of dimensions, attributes, or features that will be extracted from each source. This is not the final taxonomy (which is the output), but the extraction schema — the questions we will ask every paper and how we will record the answers.

Specify:
- The list of extraction dimensions (e.g., mechanism type, theoretical complexity, empirical throughput, quality degradation, hardware constraints)
- Coding rules: how to classify ambiguous cases, how to handle missing data, how to record conflicting results
- Format of the extraction record (table, structured notes, spreadsheet columns)]

### 6. Synthesis framework

[How extracted data is organized into an organized narrative. This is the methodology of synthesis — the rules you follow before looking at the results, to prevent post-hoc rationalization.

Specify:
- **Organization**: How papers will be grouped (by category, chronologically, by methodology, etc.). What is the structure of the comparison matrix or taxonomy tree?
- **Gap identification**: How gaps are found. E.g., "Count papers per category; flag categories with < 3 papers or no empirical benchmarks as gaps."
- **Contradiction resolution**: How conflicting results between sources are handled. E.g., "When papers disagree on the same benchmark, record both with full citations, note hardware/dataset differences, and mark as 'unresolved discrepancy'."
- **Narrative structure**: How the final document will be organized. E.g., taxonomy → performance comparison → open problems; or chronological timeline → assumption tree → current state.]

### 7. Implementation plan

#### 7.1 Implementation repos

[List the repos expected to be involved in implementation]

#### 7.2 Deliverables

[Survey document, taxonomy table/diagram, gap analysis, bibliography, extraction table]

#### 7.3 Todo list

[High-level steps to complete this spec]
