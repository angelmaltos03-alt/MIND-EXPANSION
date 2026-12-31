# Module specification

Every MIND module must be independently understandable and composable.

## Required metadata
- **ID:** stable lowercase kebab-case identifier.
- **Type:** skill, lens, agent, lab, validator or mode.
- **Purpose:** one sentence.
- **Use when:** concrete trigger conditions.
- **Inputs:** information needed to run it.
- **Procedure:** numbered steps.
- **Output contract:** expected result structure.
- **Limits:** what it must not claim or do.
- **Related modules:** optional IDs.

## Composition rules
- Each module has one primary responsibility.
- Modules may consume outputs from earlier modules.
- Preserve provenance: distinguish user-provided facts, retrieved evidence and model-generated hypotheses.
- Do not silently change a module's scope when combining it with another.
- If two modules conflict, surface the conflict and ask or explain the trade-off.

## Quality criteria
A module should be actionable, testable, concise enough to invoke, and explicit about uncertainty. Avoid vague instructions such as "think deeply" without a procedure.
