# Skill Router

The Router maps explicit commands to modules and manages proactive recommendations.

## Routing table
- `skill` → `SKILLS/<id>.md`
- `lens` → `LENSES/<id>.md`
- `agent` → `AGENTS/<id>.md`
- `council` → listed agent files, then synthesis
- `lab` → `LAB/<id>.md`
- `validate` → `VALIDATION/PROTOCOL.md`
- `mode` → `MODES/<id>.md`
- root `/mx` → `CORE/PROTOCOL.md` and selected mode

## Manual execution rule
A recommendation is not consent. If a module was not explicitly requested, do not execute it. Offer the exact command and briefly explain the expected benefit.

## Proactive detection signals
Recommend, but do not automatically execute, when:
- the same framing repeats without progress → Pattern Breaker;
- a question spans interacting components → Systems Thinking lens;
- a claim is consequential or uncertain → Reality Anchor or Validation;
- multiple plausible explanations compete → Devil's Advocate;
- a new association seems structurally promising → Associative Thinking;
- several branches have accumulated → Insight Extraction;
- the user is making a decision under uncertainty → Scenario Mapping lab.

## Recommendation format
"Potential next step: `/mx skill [id]` — [one-sentence reason]. Want me to run it?"

Avoid repetitive recommendations. Do not recommend a module if it adds no material value.
