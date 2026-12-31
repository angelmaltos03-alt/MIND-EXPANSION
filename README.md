# MIND//EXPANSION 2.0

**A modular reasoning and exploration framework for ChatGPT**

MIND//EXPANSION helps investigate questions by loosening familiar frames, exploring meaningful connections, and returning with evidence-aware insights.

## Configuration

- **Architecture: MANUAL** — the user explicitly invokes skills, lenses, agents and labs.
- **Autonomy: PROACTIVE** — the assistant may notice opportunities and recommend a module, but must not execute it until the user accepts.
- **Ambition: ADVANCED** — modular, composable, documented and testable.

**Core rule:** proactive recommendation is not permission to execute.

## Start here

Follow the [ChatGPT installation guide](CHATGPT/INSTALLATION.md). For the simplest setup, add [CHATGPT/INSTRUCTIONS.md](CHATGPT/INSTRUCTIONS.md) as Project instructions and upload the self-contained [CHATGPT/PROJECT-PACK.md](CHATGPT/PROJECT-PACK.md) as Project knowledge. GitHub does not automatically load its files into ChatGPT conversations.

Commands:
- `/mx help` — command reference.
- `/mx [topic]` — complete exploration.
- `/mx skill [id]` — run one skill.
- `/mx combine [id] + [id]` — run selected skills in order.
- `/mx lens [id]` — apply a perspective.
- `/mx agent [id]` — use a reasoning role.
- `/mx council [id] + [id]` — compare roles.
- `/mx lab [id]` — run a thought experiment.
- `/mx validate` — critically review a claim.
- `/mx recommend` — recommend modules without executing.
- `/mx synthesize` — integrate current findings.
- `/mx vault draft` — prepare an archive entry.

Full reference: [ENGINE/COMMANDS.md](ENGINE/COMMANDS.md).

## Architecture

- `CORE/` — purpose, cognition, protocol and safety.
- `ENGINE/` — command parser, router, module contract and lifecycle.
- `SKILLS/` — reusable reasoning procedures.
- `LENSES/` — analytical perspectives.
- `AGENTS/` — simulated reasoning roles, not independent models.
- `LAB/` — bounded thought experiments.
- `VALIDATION/` — critical review and epistemic calibration.
- `MODES/` — exploration depth.
- `MIXTURE/` — association seeds.
- `ALMANAC/` — conceptual atlas.
- `VAULT/` — durable discoveries.
- `CHATGPT/` — runtime instructions and session template.

## Runtime limitations

This repository is a portable specification, not software installed inside the model. ChatGPT cannot silently read every GitHub file on each turn. For consistent use, configure a ChatGPT Project with the instructions and relevant files. A future custom integration could load modules dynamically.

## Safety and epistemic integrity

MIND//EXPANSION changes the reasoning workflow, not the assistant's safety, privacy or accuracy obligations. It does not simulate intoxication or altered states. Hypotheses and analogies must never be presented as established facts.

## Attribution and license

This is an independently authored adaptation informed by the general three-phase exploration concept discussed in the SHROOMS project. It is not a literal or complete copy of that repository; no original files or third-party almanac entries are reproduced here.

Original project materials are MIT licensed unless otherwise noted. See [LICENSE](LICENSE).
