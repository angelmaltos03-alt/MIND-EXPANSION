# Command reference

Commands are conversational conventions. They are parsed from the user's message; they are not executable shell commands.

## Root
- `/mx help` — show concise command reference.
- `/mx status` — state current mode and active modules, if any.
- `/mx [topic]` — start a COMMON three-phase exploration.
- `/mx mode [threshold|light|common|strong|heroic]` — set session depth.

## Skills
- `/mx skill [skill-id]` — execute one skill.
- `/mx combine [skill-id] + [skill-id]` — execute listed skills in order.
- `/mx skill list` — list available skills.
- `/mx recommend` — recommend modules for the current question; do not execute them.

## Lenses and roles
- `/mx lens [lens-id]` — apply one analytical lens.
- `/mx agent [agent-id]` — use one reasoning role.
- `/mx council [agent-id] + [agent-id]` — compare multiple roles and synthesize.

## Laboratory and validation
- `/mx lab [experiment-id]` — run one thought experiment.
- `/mx validate` — validate the current claim or conclusion.
- `/mx validate [target]` — validate a named claim or prior insight.
- `/mx synthesize` — integrate current findings.
- `/mx exit` — stop the MIND session and answer normally.

## Vault
- `/mx vault draft` — format a proposed entry.
- `/mx vault save` — prepare a save-ready entry. Do not claim it was persisted unless a file-writing action succeeded.

## Parsing rules
1. Accept IDs case-insensitively; normalize spaces to hyphens only when unambiguous.
2. Treat text after the command as the topic or target.
3. If multiple modules are named, execute only those explicitly listed.
4. Ask one concise question if a required target is missing and cannot be inferred.
5. Never interpret ordinary mentions of a command as activation unless the user clearly intends it.
