## Summary

[State what changed and why in two or three sentences. Link the spec and, when applicable, the issue and investigation. Write "Closes #<issue_number>" at a new line if the relevant issue is available]

## Design

[Explain the selected design in one short paragraph. Use the diagram to show the changed components, behavior, or data flow rather than the whole project architecture.]

```mermaid
flowchart LR
  Input[Input or current state] --> Change[Changed component or behavior]
  Change --> Output[Output or new state]
```

## Example

[Give one concrete before/after, input/output, or Given/When/Then example showing how the change behaves.]

## Evidence

- **Tests**: [List the checks performed and their outcomes.]
- **Acceptance-contract revision**: [Record the latest revision ID shared by the reported full-validation runs, or write "not applicable".]
- **Full validation**: [Give the latest run ID for every required profile at this solution commit, or write "not applicable".]
- **Run directories**: [Store the corresponding paths or URIs returned as `artifacts_location`, or write "not applicable".]

[Summarize the evidence needed to understand this PR; do not reproduce the complete validation result.]
