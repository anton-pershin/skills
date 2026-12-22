## [Project name] validation spec

### 1. Repo structure

#### 1.1 Solution subproject management repos

[Specify the management repos of all the solution subprojects. It is needed to locate the constitution specs containing basic information about the projects and a list of functional and non-functional requirements]

#### 1.2 Validation subproject implementation repos

[List all the repos expected to be involved in any implementation of the validation subproject]

#### 1.3. Architecture type

[Select one of the available architecture types (see `references/architecture_types.md`)]

### 2. Validation metrics

[List all the validation metrics, which should be used to measure how well a solution satisfies the functional and non-functional requirements, together with their definitions. Each validation metric should be either numeric or boolean. Note that all the requirements must eventually be covered by the validation metrics. Tag the validation metrics as VM1, VM2 etc. Given that the requirements may be shared between several solution subprojects, here we need to list all of them.]

[Fill the table below mapping each functional and non-functional requirement to a subset of the validation metrics defined above.]

| FR/NFR | VMs |
|--------|-----|
| FR1 | VM1, VM2 , ... |
| FR2 | |
| FR3 | |

### 3. Acceptance criteria

[List all the acceptance criteria, which should be used to decide whether a solution satisfies the functional and non-functional requirements, together with their definitions. Each acceptance criterion should be expressed as a condition on one or more validation metrics. Thresholds participating in these conditions must be named parameters (e.g., `AC1.threshold`) with their default values specified here; full validation takes these values from the applicable registered profile of the corresponding solution subproject. If an acceptance criterion resolves to True, we say that the solution implementation is accepted with respect to this criterion. Note that the requirements of every solution subproject using this validation service must eventually be covered by the acceptance criteria. Tag the acceptance criterion as AC1, AC2 etc. Given that the requirements may be shared between several solution subprojects, here we need to list all of them.]

[Fill the table below mapping each functional and non-functional requirement to a subset of the acceptance criteria defined above.]

| FR/NFR | ACs |
|--------|-----|
| FR1 | AC1, AC2 , ... |
| FR2 | |
| FR3 | |

### 4. Validation profiles

[A validation profile is a named, registered full-validation configuration binding this validation service to one solution subproject and one combination of models, datasets, execution population, and other settings. A solution subproject may register several profiles for different combinations. Each full-validation run evaluates exactly one profile. Each profile must specify:

1. the solution subproject it belongs to;
2. the models, datasets, execution population, and other settings used by this profile;
3. the complete subset of acceptance criteria applicable under these settings — only these criteria are computed and reported for the run; a criterion may be omitted when inapplicable under these settings, but every constitution requirement must be covered by at least one profile required for project acceptance;
4. threshold overrides for full validation — any threshold parameter not overridden keeps its default value from Section 3;
5. whether the profile is required for project acceptance or provides diagnostic evidence only.
]

[Fill the table below summarizing the registered full-validation profiles. The `default` profile must always be defined. Each solution subproject must have at least one profile required for project acceptance.]

| Profile | Solution subproject | Models, datasets, and other settings | Full-validation ACs | Threshold overrides | Required for project acceptance |
|---------|---------------------|--------------------------------------|---------------------|---------------------|---------------------------------|
| default | | | | | |

[Registered profiles are stored as config files `config/profiles/<name>.yaml` in the validation service implementation. The validation spec is the source of truth for full validation: the full-validation settings in these files must mirror this section, and every change to them or to the required profile set is a revision of the validation spec.

The required profile set and the complete resolved configuration of every required profile form the solution subproject's acceptance contract. Any change to this set or configuration creates a new acceptance-contract revision. When creating a run record, compute `acceptance_contract_revision` as the full SHA returned by `git log -1 --format=%H -- .internal/validation-spec.md config/profiles`. Include this ID in every run manifest and validation response. A full-validation result certifies only the recorded revision, and only results from the latest acceptance-contract revision can establish accepted status. The solution subproject treats the ID as opaque and does not need access to the validation repository.

Partial validation starts from a registered profile and applies a modified copy of that profile's configuration for feedback. The modified copy need not be registered or mirrored in this spec. Agents may change any configuration setting without revising this spec or the solution constitution, but partial results never certify acceptance. Retain the base profile, its acceptance-contract revision ID, and the complete modified configuration with every partial result.]

### 5. Overall validation service design

#### 5.1 High-level design

[Any validation service must support registered validation profiles and two validation scopes: full and partial. Each registered profile defines full validation. A profile may have its own configuration format and schema. The service must expose its current configuration and machine-readable schema. For a custom partial run, the consumer provides a registered profile name and a complete modified copy of that profile's configuration. The service must validate this copy against the profile's schema and reject unknown fields and invalid values. Full-validation interfaces use registered profiles unchanged and must reject unregistered configurations. The response of every validation run must include the base profile name, acceptance-contract revision ID, and validation scope. Only full-validation results produced with an unchanged registered profile may certify the "accepted" status; all partial-validation results are diagnostic. Any validation service should provide three ways of performing validation:
1. CLI (full validation)
  - There should be an executable script `validation_cli.py` which a user/agent would run via `python validation_cli.py repo=<clonable link to repo> commit=<commit hash> output_json=<path to output json> solution_overrides="<args separated by whitespaces>" profile=<profile name>` where `repo` and `commit` point at the solution implementation to validate, `output_json` points at the output file where the acceptance results will be saved to (see the json format in the "HTTP service" part), `solution_overrides` points at the arguments to be used to run the solution and `profile` selects a registered validation profile (default: `default`). This script performs full validation and must reject unregistered configurations.
2. CLI (partial validation)
  - There should be an executable script `validation_cli_partial.py` with the same interface plus a required `partial_config=<path to a complete modified profile configuration>` argument, but restricted to partial validation. Here, `profile` selects the registered base profile. The service must validate the supplied configuration against the base profile's schema. Partial results are diagnostic only and must retain the base profile, its acceptance-contract revision ID, and complete modified configuration.
3. HTTP service
  - There should be an executable script `validation_service.py` which a user would run via `python validation_service.py port=<port> profile=<profile name>` expecting that it will load the specified registered profile (default: `default`), listen to the specified port and accept HTTP requests:
    - endpoint `GET /profiles/{profile}/configuration` returns a json object `{"profile": "<registered profile name>", "schema": <JSON Schema for this profile's configuration>, "configuration": <complete current profile configuration>}`. The response must not expose secrets;
    - endpoint `/validate` (full validation) with a json payload `{"repo": "<clonable link to repo>", "commit": "<commit hash>", "solution_overrides": "<args separated by whitespaces>"}` where `solution_overrides` is optional (default: an empty string);
    - endpoint `/validate_partial` (partial validation) with the same payload format plus an optional `"profile": "<registered base profile name>"` field and a required `"configuration": <complete modified copy of the base profile configuration>` field. If `profile` is omitted, the service's active profile is used. The service must validate the supplied configuration against the base profile's schema.
    The expected answer is a json
```
{
  "run_id": "<unique validation run identifier>",
  "artifacts_location": "<path or URI of the run directory>",
  "profile": "<registered base profile name>",
  "acceptance_contract_revision": "<acceptance-contract revision ID>",
  "validation_scope": "<full or partial>",
  "AC1": {
    "status": "<accepted, valid or invalid>",
    "metrics_status": {
      "VM1": {
        "computation_status": "<computed or failed_to_compute>",
        "acceptance_status": "<accepted, rejected, or null>",
        "computed_value": <computed metric value if computation_status == computed and null otherwise>,
        "expected_value_or_threshold": "<expected value or threshold based on the acceptance criterion condition resolved via the active configuration>",
        "error_message": "<null if computation_status == computed and the actual error message otherwise>"
      },
      "VM2": ...,
      "VM3": ...
    }
  },
  "AC2": ...,
  "AC3": ...
}
```
    Only the acceptance criteria in scope of the active configuration appear in the response — criteria outside a partial configuration's scope are not reported, but this does not remove their requirements from the solution's acceptance contract.
    A metric's `acceptance_status` is `null` when its `computation_status` is `failed_to_compute`; otherwise, it is `accepted` or `rejected`.
Here is an explanation of the acceptance criterion status:
- status "accepted" means that all the criterion metrics have acceptance_status "accepted" 
- status "valid" means that all the criterion metrics have computation_status "computed" and at least one has acceptance_status "rejected"
- status "invalid" means that at least one criterion metric has computation_status "failed_to_compute"

Every validation run must have a unique run ID and a run-specific directory identified by a path or URI in `artifacts_location`. The run directory must contain:
- `run.json`: automatically generated run metadata, created immediately and updated as the run progresses;
- `result.json`: the complete response for every completed run, including every in-scope acceptance-criterion and validation-metric outcome;
- other retained metrics, logs, and artifacts referenced by `run.json`.

The `run.json` metadata must identify:
- the run ID and run directory;
- the solution repository and exact requested and verified commits;
- the validator source revision and, when the validator has uncommitted changes, their diff;
- the validation scope, base profile, acceptance-contract revision ID, and complete resolved configuration;
- runtime, platform, and dependency versions;
- the run status (`running`, `completed`, `failed`, or `aborted`).

Once the run reaches a terminal status, its evidence must remain unchanged by later runs. Every new execution must create a new run ID and run directory. Validation responses must include the run ID and `artifacts_location`; errors occurring after run creation must report the same identifiers. Run metadata and retained evidence must not expose secrets.
]

[Desribe the high-level design as one or several mermaid diagrams including the architectural features explained above. Follow the architecture type instructions while filling this section.]

#### 5.2 Core components

[List all the core components of the validation service. Follow the architecture type instructions while filling this section.]

### 6. Roadmap (optional)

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
