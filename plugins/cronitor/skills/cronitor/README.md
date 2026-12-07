# Cronitor agent skill

This folder is the skill of the public [cronitorio/agent-skills](https://github.com/cronitorio/agent-skills) repository. The package index in `../README.md` is published with it. It follows the [Agent Skills](https://agentskills.io) specification: `SKILL.md` carries the frontmatter and the routing that an agent reads first, `playbooks/` and `references/` hold the material it loads on demand, and `scripts/` holds helpers it can run.

## Install

With the skills CLI, from any project:

```bash
npx skills add cronitorio/agent-skills
```

Claude Code and Codex users can install the Cronitor plugin instead. It adds this skill and Cronitor's hosted MCP server together. In Claude Code:

```bash
claude plugin marketplace add cronitorio/agent-skills
claude plugin install cronitor@cronitor
```

In Codex:

```bash
codex plugin marketplace add cronitorio/agent-skills
codex plugin add cronitor@cronitor
```

The plugin lives in `plugins/cronitor` of the public repository, with its own copy of this skill. Keep plugin manifests out of this folder: Claude Code loads a skills folder that contains them as a plugin with no skills.

Or copy this folder to `~/.claude/skills/cronitor` (user scope) or `<project>/.claude/skills/cronitor` (project scope).

## Layout

| Path | Contents |
|------|----------|
| `SKILL.md` | When to use the skill, the request routing table, shared rules, connection triage, and a summary of each recipe |
| `playbooks/` | `sweep.md`, `new-error.md`, `incident.md`, `routines.md`: short lists of MCP calls and CLI commands for what happens after setup |
| `references/recipes.md` | The full agent quick start, identical to https://cronitor.io/docs/agent-quickstart.md at publish time |
| `references/mcp-tools.md` | Every hosted MCP tool with its purpose and API-key scope, generated from the server's tool registry |
| `references/cli-equivalents.md` | Task to MCP tool to CronitorCLI command to REST endpoint |
| `references/monitor-yaml.md` | The YAML document format shared by `cronitor sync`, `export_monitors`, and the Monitors API |
| `scripts/doctor.sh` | Reports which connection path (MCP, CLI, API key) is available without printing secrets |
| `scripts/find-schedulers.sh` | Read-only inventory of crontabs, Kubernetes CronJobs, scheduled GitHub Actions, Celery beat, Sidekiq-cron, whenever, and systemd timers |

## Keeping it current

The recipes are maintained in the Cronitor documentation and `references/recipes.md` is a copy of them; `references/mcp-tools.md` is rendered from the MCP tool registry. Regenerate both with `./bin/dev-manage render_agent_skill`; a unit test fails when either is stale. A GitHub Action publishes this folder and `../README.md` to the public repository whenever `skills/` changes on master. Bump `metadata.version` in `SKILL.md` when its behavior changes. The Claude Code and Codex plugin manifests carry this skill's version.

The playbooks are written by hand. A unit test validates every MCP call they show against the tool registry.
