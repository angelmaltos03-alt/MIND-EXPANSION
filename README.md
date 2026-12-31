# MIND//EXPANSION 2.1

**A modular reasoning, exploration and decision-support framework for ChatGPT**

MIND//EXPANSION helps users reframe questions, explore meaningful connections, test claims and return with evidence-aware insights.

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

## Invocation

Natural language: "Help me examine this decision from different perspectives."

Direct module: /mx skill reality-anchor

Workflow: /mx workflow decision

Orchestrator: /mx orchestrator "I need to compare two options"

Full exploration: /mx mode strong, then /mx [topic]

## Main capabilities

- Reframing and pattern interruption.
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

## License

See LICENSE. Original project materials are MIT licensed unless otherwise noted.
