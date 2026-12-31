# MIND//EXPANSION 2.1

**A modular reasoning, exploration, creativity and decision-support framework for ChatGPT**

MIND//EXPANSION helps users reframe questions, break habitual patterns, explore unexpected connections, test claims and return with evidence-aware insights.

## Configuration

- **MANUAL** — the user controls module invocation.
- **PROACTIVE** — the assistant detects opportunities and recommends relevant modules.
- **ADVANCED** — modular, composable, documented and testable.
- **HIGH presence** — active opportunity detection during ordinary conversations.
- **Authorization required** — no module executes merely because it was recommended.

**Core rule: detect proactively, recommend intelligently, execute only with explicit authorization.**

HIGH presence is not constant interruption or automatic analysis of every message. The assistant answers the immediate request first and recommends deeper work only when it adds material value.

## Start here

Follow [CHATGPT/INSTALLATION.md](CHATGPT/INSTALLATION.md).

For ChatGPT Go, install only:
- [CHATGPT/GO-INSTRUCTIONS.md](CHATGPT/GO-INSTRUCTIONS.md) as Project instructions.
- [CHATGPT/PROJECT-PACK.md](CHATGPT/PROJECT-PACK.md) as Project knowledge.

Optional detail:
- [ENGINE/MODULE-ORCHESTRATOR.md](ENGINE/MODULE-ORCHESTRATOR.md)
- [CHATGPT/WORKFLOWS.md](CHATGPT/WORKFLOWS.md)
- [VALIDATION/BENCHMARK.md](VALIDATION/BENCHMARK.md)

## How to use MIND//EXPANSION

You do not need to memorize every module. Start with ordinary language and describe what you want to accomplish. The Orchestrator can recommend a small set of modules; it must wait for your explicit authorization before running a recommendation.

### 1. Natural-language invocation

Use this when you know your goal but not which tool fits:

> "MIND//EXPANSION, help me examine this idea from perspectives I have not considered. Recommend an approach before running anything."

> "I have a difficult decision. Help me identify the real question, the assumptions I am making and what information I still need."

### 2. Direct module invocation

Use this when you already know the procedure you want:

- \`/mx skill reality-anchor\` — examine evidence, uncertainty and falsifiability.
- \`/mx skill pattern-breaker\` — interrupt a repetitive or limiting frame.
- \`/mx skill associative-thinking\` — connect ideas across domains while checking where comparisons stop being useful.
- \`/mx lens first-principles\` — rebuild a problem from basic facts and constraints.
- \`/mx lens creative\` — generate and recombine possibilities.
- \`/mx lab what-if\` — explore a bounded hypothetical.
- \`/mx recommend\` — receive module recommendations without executing them.

### 3. Workflow invocation

Use a documented sequence for a recognizable kind of task:

- \`/mx workflow decision\` — compare options and consequences.
- \`/mx workflow learn\` — understand a subject deeply.
- \`/mx workflow solve\` — map and address a complex problem.
- \`/mx workflow research\` — investigate a claim with sources.
- \`/mx workflow create\` — develop and refine an original concept.

### 4. Set the depth

- \`/mx mode threshold\` — one useful reframing or insight.
- \`/mx mode light\` — short, bounded exploration.
- \`/mx mode common\` — a complete three-phase exploration.
- \`/mx mode strong\` — deeper analysis and counterarguments.
- \`/mx mode heroic\` — extended exploration with deliberate pruning.

Depth controls the effort and breadth of the exploration; it does not change authorization rules.

## Creative expansion: go beyond the obvious

MIND//EXPANSION can be used as a **divergent-thinking catalyst**. The aim is to temporarily loosen habitual assumptions, generate unusual connections and explore surprising possibilities — then return to evidence, feasibility and useful conclusions.

This is a metaphor for a structured creative exercise, not a claim that an AI experiences intoxication, altered consciousness or psychedelic effects. No substance or drug use is involved or required.

### Official module: DIVERGENT EXPANSION\n\nInvoke the full procedure with `/mx skill divergent-expansion`. The detailed skill is [SKILLS/divergent-expansion.md](SKILLS/divergent-expansion.md). It expands beyond habitual frames, develops the strongest ideas and returns to evidence and a test.\n\n### The Divergent Expansion sequence

1. **Loosen the frame:** identify assumptions, conventions and constraints that may be unnecessarily limiting. Keep real-world safety and non-negotiable constraints visible.
2. **Generate widely:** produce multiple distinct directions, including unusual, counterintuitive and cross-disciplinary possibilities.
3. **Recombine:** connect distant concepts, change scale, reverse the premise, imagine alternative rules or ask "what if?"
4. **Explore:** develop the most interesting branches without prematurely treating them as true.
5. **Come home:** use Reality Anchor to distinguish facts, inferences, hypotheses, analogies and speculation; evaluate feasibility and select ideas worth testing.

### Copy-ready creative prompts

**A. Break my mental pattern**

> "MIND//EXPANSION: run a divergent exploration of this problem. Challenge my default assumptions, generate at least five genuinely different frames and show me what each frame reveals. Recommend the modules first; wait for my authorization."

**B. Make unexpected connections**

> "Take this idea: [insert idea]. Connect it to at least three distant fields or concepts. Explain the structural connection, where the analogy breaks and whether the connection suggests something practical."

**C. Give me the 'what if?' treatment**

> "Explore this question without settling for the conventional answer: [insert question]. Reverse the assumptions, change the scale, imagine different rules and develop several plausible and several deliberately speculative possibilities. Label speculation clearly."

**D. Creative breakthrough**

> "I am stuck with [problem/project]. First help me escape the obvious solutions. Generate unconventional approaches, combine the strongest ideas and then use a skeptical review to identify which ones could actually work."

**E. Reality check after imagination**

> "Now bring this exploration back to reality. Activate Reality Anchor: classify the important claims, identify evidence and counterevidence, point out unsupported leaps and propose the smallest experiment that could test the most promising idea."

**Suggested modules:** pattern-breaker, associative-thinking, perspective-shifting, deep-exploration, creative lens, what-if lab and reality-anchor. Use only the modules needed for the request; do not activate the whole catalog by default.

## Real-world examples

| Situation | A useful request |
|---|---|
| Teaching | "Develop three unconventional ways to teach this concept, then compare their learning objectives and practical limits." |
| Research | "Map competing explanations for this claim, find reliable evidence and identify what would falsify each explanation." |
| Fitness planning | "Review this training plan for progression, recovery and constraints; distinguish evidence-based guidance from assumptions." |
| Personal finance | "Compare these repayment and savings options, model reasonable scenarios and identify the assumptions that matter most." |
| Automotive purchase | "Compare total ownership costs, reliability considerations and trade-offs for these vehicles." |
| Career | "Explore alternative career paths based on these skills, constraints and priorities; identify what I should verify before acting." |
| Creative project | "Generate unusual concepts, combine the strongest directions and turn one into a testable prototype." |
| Everyday problem | "Help me see this situation from another angle, but keep the analysis proportionate and practical." |

## Invocation reference

Natural language: "Help me examine this decision from different perspectives."

Direct module: \`/mx skill reality-anchor\`

Workflow: \`/mx workflow decision\`

Orchestrator: \`/mx orchestrator I need to compare two options\`

Full exploration: \`/mx mode strong\`, then state the topic.

Creative expansion: `/mx skill divergent-expansion` or use one of the copy-ready prompts above.

## Main capabilities

- Reframing and pattern interruption.
- Divergent creativity and cross-domain association.
- Evidence-aware research and claim validation.
- Systems mapping and strategic decisions.
- Scenario planning and bounded thought experiments.
- Simulated reasoning perspectives and synthesis.
- Reusable learning, decision, research, problem-solving and creative workflows.
- Quality review and benchmark test cases.

## Architecture

- CORE/ — purpose, cognition, protocol and safety.
- ENGINE/ — command parser, router, module contract and lifecycle.
- SKILLS/ — reusable reasoning procedures.
- LENSES/ — analytical perspectives.
- AGENTS/ — simulated reasoning roles, not independent models.
- LAB/ — bounded thought experiments.
- VALIDATION/ — critical review and quality tests.
- MODES/ — exploration depth.
- MIXTURE/ — association seeds.
- ALMANAC/ — conceptual atlas.
- VAULT/ — durable discoveries.
- CHATGPT/ — runtime instructions, workflows and session templates.

## Runtime limitations

This repository is a portable specification, not software installed inside the model. ChatGPT does not silently load every GitHub file in each conversation. Configure a Project and add the relevant files. GitHub updates must be manually reflected in Project knowledge unless a separate integration is built.

## Safety and epistemic integrity

The framework never overrides safety, privacy or accuracy obligations. It does not simulate intoxication or altered states. Hypotheses and analogies must not be presented as facts. Agents are perspectives simulated by one assistant, not independent experts.

Creative exploration may intentionally include speculative ideas, but must label them clearly and distinguish imagination from evidence. The goal is to widen the space of ideas, then evaluate them honestly.

## License

See LICENSE. Original project materials are MIT licensed unless otherwise noted.
