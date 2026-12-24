# Agent Skills

This repository centralizes operational procedures that guide AI agents through complex development tasks. Each skill provides structured phases, verification steps, safety checks, and repository-specific conventions.

## Available skills

| Skill | Description |
| --- | --- |
| [`symfony-major-upgrade`](./skills/symfony-major-upgrade/SKILL.md) | Upgrades Symfony applications to a major or minor version, including Composer dependencies, Flex recipes, deprecations, environment validation, migrations, and merge request documentation. |

## Installation

This repository is a plugin marketplace named `fuzip`. It provides one plugin, `agent-skills`, which contains all the skills above.

### GitHub Copilot CLI

```bash
copilot plugin marketplace add Fuzip/agent-skills
copilot plugin install agent-skills@fuzip
```

To update:

```bash
copilot plugin marketplace update fuzip
copilot plugin update agent-skills@fuzip
```

See the [Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference).

### Claude Code

```bash
claude plugin marketplace add Fuzip/agent-skills
claude plugin install agent-skills@fuzip
```

To update:

```bash
claude plugin marketplace update fuzip
claude plugin update agent-skills@fuzip
```

See [Install and manage plugins](https://code.claude.com/docs/en/plugins/install).

## Usage

Start a new session, then ask for the task, for example "Upgrade this project to Symfony 7.4". You can also invoke a skill directly:

| Agent | Command |
| --- | --- |
| GitHub Copilot CLI | `/symfony-major-upgrade` |
| Claude Code | `/agent-skills:symfony-major-upgrade` |
