# Published Skills

This directory contains the repository's public, installable Agent Skills.

These packages are the canonical distribution surface for tools such as `npx skills add`.

The structure follows the standard Vercel / Agent Skills repository format:

- `skills/<skill-name>/SKILL.md`

The root `plugin.json` also packages this directory as an [Agent Plugins](https://agent-plugins.org/) v1.1.0 plugin for compatible clients.

Repository-local indexes and authoring notes live under `docs/skills/`.

The published npm package also ships this directory, and `bgm --skill [operate|develop] [reference]` prints these files verbatim, so an agent can read the current skill from the installed CLI without copying or linking anything.

## Available Skills

### `bgm-cli-operate`

Location: `skills/bgm-cli-operate/SKILL.md`

Use this when an agent needs to install `bgm-cli` if necessary and then operate it safely for an end user.

Main capabilities:

- detect whether `bgm` or `./bgm` is already available
- install `bgm-cli` on macOS, Linux, or Windows when it is missing
- choose between remote managed install and repository-local install-path flows
- set up auth with `bgm --init` / `bgm auth login` as the recommended official login path, while keeping Access Token as the second channel
- run deterministic reads and supported writes after setup, including episode reads and progress updates, book progress reads and writes, blog reads, timeline reads, supported timeline writes, and experimental blog comment writes
- prefer hosted official Turnstile first and fall back to the local helper when needed
- explain episode-progress constraints, community boundaries, and common troubleshooting steps

### `bgm-cli-develop`

Location: `skills/bgm-cli-develop/SKILL.md`

Use this when an agent needs to change code or docs in the `bgm-cli` repository itself.

Main capabilities:

- onboard quickly into repository structure and ownership
- apply implementation conventions and change boundaries
- preserve auth, collection, episode-progress, and output behavior
- use the lightweight default verification path

## Install Examples

List skills in this repository:

```bash
npx skills add aronnaxlin/bgm-cli --list
```

Install the operator skill for OpenCode globally:

```bash
npx skills add aronnaxlin/bgm-cli --skill bgm-cli-operate -g -a opencode -y
```

Install the development skill for Codex globally:

```bash
npx skills add aronnaxlin/bgm-cli --skill bgm-cli-develop -g -a codex -y
```

Install both skills from the current local checkout:

```bash
npx skills add . --skill bgm-cli-operate --skill bgm-cli-develop -a opencode -y
```
