# n8n MCP Skills

A portable set of **AI assistant skills** for building, debugging, and managing
[n8n](https://n8n.io) workflows through natural conversation. Each skill is a plain
Markdown instruction file that teaches your AI assistant how to work with n8n's REST
API and the [n8n-mcp](https://www.npmjs.com/package/n8n-mcp) server.

These skills are provided for participants of the n8n automation course. They are
tool-agnostic: use them with **Claude Desktop, Claude Code, ChatGPT Desktop, Codex**,
or any assistant that can read instruction files and call MCP servers.

## What's in here

| Skill | What it does |
|-------|--------------|
| `n8n-course` | Loads the training context — briefs the assistant on the learning environment |
| `n8n-build` | Builds and deploys a new workflow from scratch |
| `n8n-template` | Searches 2,700+ pre-built templates and deploys one |
| `n8n-debug` | Diagnoses and fixes failing workflows using execution data |
| `n8n-list` | Lists and inspects workflows, executions, and credentials |
| `n8n-inspect` | Deep-dives into a specific node — parameters, versions, examples |
| `n8n-explain` | Explains an n8n concept with diagrams and examples |
| `n8n-browser` | Handles UI-only tasks (credentials, community nodes, OAuth) via browser automation |

Each skill lives in `skills/<name>/SKILL.md`.

## Requirements

- A running **n8n instance** (self-hosted or cloud) with an API key.
- The **n8n-mcp** server for node documentation, template search, and workflow
  validation. See [SETUP.md](./SETUP.md).
- An AI assistant that can load skill/instruction files and connect to MCP servers.

The build, debug, template, explain, and inspect skills lean on the `n8n-mcp` server.
The list and browser skills mainly use the n8n REST API. Frontmatter in each `SKILL.md`
lists what that skill needs under `requiredSources`.

## Getting started

1. Follow [SETUP.md](./SETUP.md) to install the n8n-mcp server and connect it to your
   own n8n instance.
2. Replace the placeholder `https://your-n8n-instance.example.com` in the skills (or in
   your MCP config) with your instance URL.
3. Load a skill into your assistant. In assistants that support slash-command skills you
   can invoke them as `/n8n-build`, `/n8n-debug`, etc. In others, paste or attach the
   relevant `SKILL.md` as context.
4. Start with `n8n-course` for an orientation, then reach for the task-specific skills.

## Customizing

The skills use `https://your-n8n-instance.example.com` as a placeholder. Swap in your
real URL, and adapt the `n8n-browser` commands to whatever browser automation your
assistant provides (or perform those steps manually in the n8n UI).

## License

Copyleft. This project is licensed under the **GNU General Public License v3.0** — see
[LICENSE](./LICENSE). You're free to use, modify, and redistribute it, provided derivative
works stay under the same license.
