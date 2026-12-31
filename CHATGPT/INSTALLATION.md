# Install MIND//EXPANSION 2.0 in ChatGPT

This guide configures a ChatGPT Project to use the framework. The GitHub repository remains the canonical source of files.

## What to add

Minimum setup:
1. Project instructions: copy the contents of [INSTRUCTIONS.md](INSTRUCTIONS.md) into the Project's instruction field.
2. Project knowledge: upload [PROJECT-PACK.md](PROJECT-PACK.md).
3. Optional detailed references: upload the files listed below as needed.

Recommended detailed files:
- `ENGINE/COMMANDS.md`
- `ENGINE/ROUTER.md`
- `SKILLS/INDEX.md`
- `LENSES/README.md`
- `AGENTS/README.md`
- `LAB/README.md`
- `VALIDATION/PROTOCOL.md`
- `CORE/PROTOCOL.md`
- `CORE/SAFETY.md`
- `MODES/common.md` and any other modes you use frequently.

The self-contained `PROJECT-PACK.md` already contains the core command syntax and concise summaries of the available modules. You can start with that single knowledge file.

## Setup steps

1. Open ChatGPT and create a new **Project** from the sidebar.
2. Name it **MIND//EXPANSION**.
3. Open the Project's settings or instructions area.
4. Copy the full contents of `CHATGPT/INSTRUCTIONS.md` into the Project instructions.
5. Add `CHATGPT/PROJECT-PACK.md` to the Project's files/knowledge.
6. Optionally add the detailed module files listed above.
7. Start a new conversation inside the Project and type `/mx help`.

Interface labels can vary by app version. If you do not see a Project file or instruction control, open the Project menu and its settings.

## First test

Try these commands in the Project:
- `/mx help`
- `/mx skill pattern-breaker`
- `/mx lens systems-thinking`
- `/mx validate [a claim]`

Expected behavior:
- The assistant recognizes the command.
- It runs only the module you explicitly requested.
- It may recommend another module when genuinely useful.
- It asks before executing any recommended module.

## Keep it updated

When the GitHub project changes, upload the updated Project Pack and any changed detailed modules to the ChatGPT Project. ChatGPT does not automatically sync GitHub repository changes into Project knowledge.

## Troubleshooting

**It does not recognize a command:** check that the Project instructions were saved and begin the command with `/mx`.

**It recommends and runs a module without permission:** remind it: "Manual architecture: recommendation is not permission. Do not execute unrequested modules."

**It claims to have saved a Vault entry but no file exists:** ask it to provide a draft only. A successful repository or file write is required before claiming persistence.

**A module's full procedure is missing:** upload its detailed Markdown file from the GitHub repository.
