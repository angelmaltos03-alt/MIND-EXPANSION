# Install MIND//EXPANSION 2.0 in ChatGPT Go

This is the lean setup for ChatGPT Go. The GitHub repository remains the canonical source; ChatGPT does not sync it automatically.

## Minimum setup — only 2 files

1. **Project instructions:** copy all of [GO-INSTRUCTIONS.md](GO-INSTRUCTIONS.md) into the Project instructions field.
2. **Project knowledge:** upload [PROJECT-PACK.md](PROJECT-PACK.md).

Start with only these two items. The Project Pack contains the command interface and concise module summaries. Add detailed module files only when a specific workflow needs them.

## Install on iPhone

1. Open ChatGPT and go to **Projects** (from the sidebar or Explore area).
2. Tap **+** to create a Project.
3. Name it **MIND//EXPANSION**.
4. Open the Project, tap its **•••** menu, then **Project settings**.
5. Paste the complete contents of `GO-INSTRUCTIONS.md` into **Instructions** and save.
6. In the Project's sources/files area, add `PROJECT-PACK.md`.
7. Open a new chat inside the Project and run the checks below.

If the iPhone app does not show the file/source control, open the same Project on chatgpt.com and add the file there.

## First checks

Run one at a time:
- `/mx help`
- `/mx status`
- `/mx skill pattern-breaker`
- `/mx lens systems-thinking`

Expected behavior:
- It recognizes the commands as conversational instructions, not terminal commands.
- It runs only the module explicitly requested.
- It may recommend one additional module, but asks before running it.
- It uses concise output by default and expands when requested.

## Go-friendly operating rules

- Keep only the two core files in the Project initially.
- Add a detailed module file only if you need its full procedure; do not upload the whole repository.
- Invoke one module at a time unless you explicitly request a combination.
- Use `threshold` or `light` for quick exploration; use `common`, `strong`, or `heroic` when you deliberately want more depth.
- The current ChatGPT Projects help page lists a limit of 25 files per Project for Go and Plus, with up to 10 files uploaded at once. The two-file setup stays comfortably below that limit.

## Updating

When the GitHub repository changes, replace the Project Pack or add the updated detailed file manually. GitHub changes do not automatically update Project knowledge.

## Troubleshooting

**Commands are not recognized:** confirm the Project instructions were saved and start commands with `/mx`.

**A module runs without permission:** say, "Manual architecture: recommendation is not permission. Do not execute unrequested modules."

**A detailed procedure is missing:** upload that module's Markdown file from GitHub. Until then, the assistant must use only the summary in Project Pack and say so.

**Vault says an entry was saved:** require a successful real file write; otherwise it is only a draft.
