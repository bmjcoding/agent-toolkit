# Agent Toolkit

Agent Toolkit provides shared agents, skills, rules, workflows, hooks, and bundle
manifests for Claude Code, GitHub Copilot for VS Code, and OpenAI Codex. The tool
directories contain adapters and installers. Installers can find supported artifacts in
[the distribution catalog](index.json).

[AGENTS.md](AGENTS.md) holds the shared instructions. The root `CLAUDE.md` loads them in
Claude Code with a single line, `@AGENTS.md`.

![Agent Toolkit ownership and adapter flow: canonical sources in skills/, rules/, agents/, workflows/, hooks/, and bundles/ feed index.json and tool adapters for Claude Code, GitHub Copilot, and OpenAI Codex, verified by scripts/ checks](docs/assets/architecture.png)

## Repository layout

```text
agent-toolkit/
  .claude/               # Repo-local Claude contribution assistant and supporting skills
  .github/               # GitHub CI, templates, and ownership metadata
  docs/
    adr/                  # Repo-wide architecture decisions
  agents/                 # Canonical shared agent instruction bodies
  hooks/                  # Canonical shared hook logic
  skills/                 # Canonical shared skills, categorized as skills/<category>/.../<slug>/
  rules/                  # Canonical shared rules
  workflows/              # Canonical shared workflow definitions
  bundles/                # Canonical shared bundle manifests
  scripts/                # Repo maintenance, validation, generation, and smoke scripts
  claude-code/            # Claude-native agents, commands, hook docs, generated rule adapters, scripts
  github-copilot/         # VS Code Copilot-native agents, prompts, instructions, hooks, scripts
  openai-codex/           # Codex-native agents, hooks, config templates, rule build assets
  index.json              # Generated distribution catalog for external installers
  AGENTS.md               # Primary shared instructions
  CLAUDE.md               # One-line Claude compatibility shim: @AGENTS.md
```

## Ownership model

- Root `skills/` is the single source of truth for shared skill content.
- Root `rules/` is the single source of truth for shared rule content.
- Root `agents/` is the single source of truth for shared agent instruction bodies.
- Root `workflows/` is the single source of truth for shared workflow bodies.
- Root `bundles/` is the single source of truth for shared bundle manifests.
- Root `hooks/` is the canonical shared owner of hook logic.
- `AGENTS.md` is the canonical shared instruction file.
- `CLAUDE.md` is a one-line Claude compatibility shim, not the canonical shared
  instruction source.
- Tool directories contain only tool-native assets or adapters:
  - `claude-code/`: Claude frontmatter wrappers, slash-command adapters, hook docs, generated rule adapters, install scripts.
  - `github-copilot/`: VS Code Copilot agent adapters, prompt adapters, generated instruction adapters, hook manifests/adapters, install scripts.
  - `openai-codex/`: Codex TOML agent adapters, hooks, config templates, rule composition assets.
- Canonical root `rules/` content is adapted into:
  - `claude-code/rules/`
  - `github-copilot/instructions/`
- Shared skills and shared rules are versioned once only in their canonical root
  changelogs.

## Distribution catalog

Each entry in `index.json` lists the component ID, kind, version, target tool, artifact
path, install metadata, checksum, and any bundle or capability metadata.

Regenerate the catalog with the following command.

```sh
node scripts/generate-index.js
```

Run the adapter and catalog smoke test.

```sh
node scripts/smoke-generated-assets.js
```

## Linting

Install the Node dependencies.

```sh
npm ci
```

Run the linters.

```sh
npm run lint
npm run lint:py
```

Apply the fixes supported by the linters.

```sh
npm run lint:fix
npm run lint:py:fix
```

`npm run lint` runs these checks.

- `eslint` for repository JavaScript
- `markdownlint-cli2` for Markdown docs and instruction files
- `prettier --check` for JSON and YAML

The repository pins npm through `packageManager`, requires uv `0.11.8` through
`pyproject.toml`, and invokes Ruff `0.15.12` through the pinned `uvx` command in
`package.json`.

## Local CI

After installing dependencies with `npm ci`, run the local CI checks.

```sh
npm run ci
```

`npm run ci` regenerates adapters and the catalog, runs `npm run check`, checks whitespace
with `git diff --check`, and scans committed, staged, unstaged, and untracked changes for
secret patterns. To compare against a specific base, run `npm run ci -- origin/main`
with the base you want to check.

## Install

### Claude Code

Claude Code loads agents, commands, hooks, rules, and skills from `~/.claude/`. The
following symlinks point Claude Code to this checkout.

```bash
TOOLKIT=$(pwd)
ln -sfn "$TOOLKIT/claude-code/agents"   ~/.claude/agents
ln -sfn "$TOOLKIT/claude-code/commands" ~/.claude/commands
ln -sfn "$TOOLKIT/hooks"                ~/.claude/hooks
ln -sfn "$TOOLKIT/claude-code/rules"    ~/.claude/rules
ln -sfn "$TOOLKIT/skills"               ~/.claude/skills
```

The installer also supports a dry run and an installation check.

```sh
./claude-code/scripts/install.sh
./claude-code/scripts/install.sh --dry-run
./claude-code/scripts/install.sh --check
```

### GitHub Copilot for VS Code

VS Code Copilot loads agents, instructions, and prompts from `.github/`. Link those
directories to the adapters under `github-copilot/`.

```sh
TOOLKIT=$(pwd)
ln -sfn "$TOOLKIT/github-copilot/agents"       .github/agents
ln -sfn "$TOOLKIT/github-copilot/instructions" .github/instructions
ln -sfn "$TOOLKIT/github-copilot/prompts"      .github/prompts
```

For hooks, prefer `bash github-copilot/scripts/install.sh --target /path/to/project`. The
installer flattens the checked-in hook manifests into the `.github/hooks/*.json` shape
that Copilot expects at runtime.

The installer also supports a dry run and an installation check.

```sh
bash github-copilot/scripts/install.sh --target /path/to/project
bash github-copilot/scripts/install.sh --target /path/to/project --dry-run
bash github-copilot/scripts/install.sh --target /path/to/project --check
```

### OpenAI Codex

Codex reads `AGENTS.md` and loads shared skills from `skills/` at the repository root.

```sh
export AGENT_TOOLKIT_DIR="$(pwd)"
mkdir -p "$HOME/.codex/agents" .agents
cp openai-codex/agents/*.toml "$HOME/.codex/agents/"
ln -sfn "$AGENT_TOOLKIT_DIR/openai-codex/hooks/hooks.json" "$HOME/.codex/hooks.json"
mkdir -p "$HOME/.codex/openai-codex"
ln -sfn "$AGENT_TOOLKIT_DIR/openai-codex/hooks" "$HOME/.codex/openai-codex/hooks"
cp openai-codex/config.toml.template "$HOME/.codex/config.toml"
ln -sfn "$AGENT_TOOLKIT_DIR/skills" .agents/skills
```

The config template points to skill files under `${AGENT_TOOLKIT_DIR}/skills/`. If
you already have a Codex config, use the installer to add the default entries and keep
your existing settings. The `.agents/skills` symlink is an optional project-local
fallback for skill discovery. The `~/.codex/openai-codex/hooks` symlink lets Codex find
the generated hooks if the runtime shell does not export `AGENT_TOOLKIT_DIR`.

Run `bash openai-codex/scripts/install.sh` to repair executable permissions on hook
adapters in an older checkout.

## Versioning

All components use SemVer and Keep a Changelog 1.1.0.

Versions live in each component's `CHANGELOG.md` section headers, for example
`## [1.2.3] - 2026-04-28`. Release tags and tag-backed comparison links are
optional so the changelogs work in Bitbucket Data Center.

## Contributing

Add shared agents under `agents/<slug>/`, shared workflows under `workflows/<slug>/`,
shared skills under `skills/<category>/.../<slug>/`, and shared rules under `rules/<slug>/`.
Skill category directories are discovered recursively; do not hardcode the current
category set in scripts or docs. Add tool-specific adapters only when a runtime requires
a different format or discovery surface, then regenerate them with
`node scripts/sync-canonical-adapters.js` when applicable.

Before committing or opening a pull request, run the repo-local Claude
`contribution-assistant` in `.claude/agents/` or run `npm run ci`. Give each changed
component a new `## [X.Y.Z] - YYYY-MM-DD` changelog section with a bumped version.
If you are contributing an existing skill, use the prompt templates in
[CONTRIBUTING.md](CONTRIBUTING.md#contributing-an-existing-skill).

When shared content changes, CI regenerates the adapters and the catalog. Editing
`agents/frankenstein/AGENT.md` updates these paths.

- `claude-code/agents/`
- `github-copilot/agents/`
- `openai-codex/agents/`
- `index.json`

Editing a canonical workflow under `workflows/<slug>/WORKFLOW.md` updates these paths.

- `claude-code/commands/`
- `github-copilot/prompts/`
- `index.json`

Editing a canonical rule under `rules/<slug>/<slug>.md` updates these paths.

- `claude-code/rules/`
- `github-copilot/instructions/`
- `index.json`

Editing shared skills, indexed hook assets, or canonical bundle manifests also refreshes
`index.json`.

CI checks for stale adapters, generated hook files, and catalog entries on pull requests.
After a branch push, CI commits regenerated files to the branch if needed. CI also scans
changes for secrets.

See [AGENTS.md](AGENTS.md), [CONTRIBUTING.md](CONTRIBUTING.md), and [docs/adr/](docs/adr/)
for the detailed repo conventions.

## License

[Apache License 2.0](LICENSE).
