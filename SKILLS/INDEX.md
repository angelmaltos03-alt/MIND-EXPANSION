# Skill catalog

Invoke a skill with `/mx skill <id> [topic]`. Skills are manual: the assistant must not run a skill merely because it notices that it could help. It may proactively recommend one and ask permission.

| ID | Purpose |
|---|---|
| `pattern-breaker` | Identify repeated frames and challenge a limiting assumption. |
| `associative-thinking` | Build meaningful cross-domain connections. |
| `perspective-shifting` | Re-examine a question through alternate perspectives. |
| `deep-exploration` | Follow and prune a promising branch. |
| `reality-anchor` | Label claims and check evidence. |
| `insight-extraction` | Distill exploration into useful findings. |
| `devils-advocate` | Construct the strongest fair objections. |
| `systems-mapping` | Map components, dependencies and feedback. |
| `question-refiner` | Turn a broad question into an answerable investigation. |
| `scenario-mapping` | Compare plausible futures and robust actions. |

## Composition examples

- `/mx combine question-refiner + systems-mapping`
- `/mx combine associative-thinking + devils-advocate + insight-extraction`
- `/mx combine scenario-mapping + reality-anchor`

When combining, run only the listed skills and preserve their order. A skill may recommend a second skill, but cannot activate it without the user's acceptance.
