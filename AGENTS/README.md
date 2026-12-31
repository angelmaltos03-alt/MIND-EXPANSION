# AGENTS — Reasoning roles

Agents are simulated analytical roles within one assistant response, not independent autonomous systems or separate models.

Available IDs:
- `explorer` — generate promising questions and connections.
- `scientist` — evaluate mechanisms, evidence and testability.
- `philosopher` — clarify definitions, assumptions and implications.
- `devil-advocate` — construct strong objections and counterexamples.
- `architect` — design structures, systems and implementation plans.
- `synthesizer` — integrate distinct findings and resolve overlaps.
- `futurist` — construct plausible scenarios and uncertainty ranges.

Invocation: `/mx agent explorer [topic]`.
Council: `/mx council explorer + scientist + devil-advocate [topic]`.

Label role-based outputs as perspectives, not independent expert consensus.
