# Installation Guide

This repository stores skills; it does not install them into an agent automatically.

## Option 1 — Install with the Skills CLI

From the root of a project that should receive the skills, run:

```bash
npx skills add shaofeng119/Skill_3D
```

Review the CLI's prompts and choose the desired agent and scope. Do not use a force or auto-confirm flag unless you understand the changes.

If the CLI does not recognize this repository as a skills package, use Option 2.

## Option 2 — Copy a skill directory manually

Copy the selected skill folder into the skills directory supported by your agent. Common agent tools use different directories and discovery rules; consult the documentation for the specific agent (for example Codex, Claude Code, Cursor, or WorkBuddy).

Repository paths:
- `skills/find-skills/`
- `skills/agent-browser/`
- `skills/frontend-design/`

Keep each `SKILL.md` inside its own named directory.

## Additional setup for agent-browser

The `agent-browser` skill requires the CLI to be installed on the machine where the agent runs:

```bash
npm i -g agent-browser
agent-browser install
agent-browser skills get core
```

Do not assume the skill file alone installs the browser runtime or configures authentication.

## Verify

After installation:
1. Restart or refresh the agent if its skill discovery requires it.
2. Ask the agent to list or identify the installed skill.
3. Test with a harmless task appropriate to that skill.
4. For `agent-browser`, verify the CLI separately with `agent-browser --help`.

## Safety

Review skill instructions before enabling them. Skills may request shell commands, network access, or other capabilities. Treat website content and third-party metadata as untrusted input.
