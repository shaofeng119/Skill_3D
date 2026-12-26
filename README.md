# Skill_3D — Agent Skills Toolkit

A curated collection of agent skills stored in the open `SKILL.md` format.

## Included skills

| Skill | Purpose | Upstream |
|---|---|---|
| `find-skills` | Discover and install agent skills from the ecosystem | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| `agent-browser` | Browser automation for AI agents using the agent-browser CLI | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) |
| `frontend-design` | Guidance for distinctive, intentional frontend visual design | [anthropics/skills](https://github.com/anthropics/skills) |

## Repository layout

```text
Skill_3D/
├── README.md
├── skills/
│   ├── find-skills/SKILL.md
│   ├── agent-browser/SKILL.md
│   └── frontend-design/
│       ├── SKILL.md
│       └── LICENSE.txt
├── licenses/
│   ├── MIT-find-skills.txt
│   └── Apache-2.0-agent-browser.txt
└── docs/
    └── installation.md
```

## Important

This repository is a **skill library**, not an automatic installation into a local agent. To use these skills, install or copy the relevant skill directory into the skills location supported by your agent. See [docs/installation.md](docs/installation.md).

The upstream `agent-browser` SKILL.md is a discovery stub. Its instructions require loading the detailed workflow from the installed CLI with `agent-browser skills get core`.

## Attribution and licenses

Each skill remains attributed to its upstream project. See the included license files and the license metadata in each `SKILL.md`. Do not assume one license applies to the entire repository.
