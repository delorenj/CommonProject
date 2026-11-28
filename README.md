# CommonProject

Copier template for creating new 33GOD ecosystem components with BMAD methodology, Plane ticket enforcement, and multi-agent development tooling.

## Features

- **Language Support**: Python, TypeScript, Rust
- **Event-Driven Architecture**: Optional [Bloodbank](https://github.com/delorenj/Bloodbank) integration
- **Plane Integration**: `.project.json` for ticket management and project config
- **Ticket Enforcement**: Git hooks enforce Plane ticket requirements
- **Code Review**: `.github/workflows/code-review.yml` reviews every pull request (see [Code Review](#code-review))
- [TODO] **BMAD Integration**: Full BMAD methodology structure by auto running `npx bmad-method@latest install`
- [TODO] Multiple-choice selection for different workflows: BMAD, GSD, GoogleAgentSkills, None.
- **Containerization**: Optional Docker + Docker Compose
- **GOD Documentation**: Auto-generated component documentation
- **Environment Management**: mise.toml + `.env` for reproducible environments
- **Secrets**: `.env.op` holds `op://DeLoSecrets/...` references, injected by mise
- **Multi-Agent Tooling**: Pre-configured prompts for Claude, Augment, OpenCode, Gemini, Codex, Copilot, Kimi

## Prerequisites

```bash
# Install Copier
uv tool install copier

# Or with pip
pip install copier

# Set up Plane API key (for automated project creation)
export PLANE_API_KEY="your-plane-api-key"
OR
[TODO] export PLANE_API_KEY=op://VaultName/Key/Field
# Get from: https://plane.delo.sh/<workspace>/settings/api-tokens/
```

## Quick Start

### Option 1: Automated Init (Recommended)

[TODO] One command handles everything: Plane project creation + Copier template:

> TASK - Implement the following:
> Currently, I have to run `copier copy --trust ~/code CommonProject .` globally, or `mise run init-project` while in the CommonProject source dir - but this is not ideal.
> I would rather run `commonProject .` globally.

```bash
# Interactive wizard - creates Plane project automatically
mise run init-project

# Or non-interactive (uses defaults)
mise run init-project-non-interactive

# With custom template
./scripts/init-project.sh --template gh:delorenj/CommonProject
```

The wizard will:

1. Ask for project details (name, description, type)
2. Create the Plane project automatically
3. Run Copier with all answers pre-filled
4. Output next steps

### Option 2: Manual Copier

```bash
# Create new project from template
copier copy gh:delorenj/CommonProject my-new-project

# Or from local template
copier copy /path/to/CommonProject my-new-project

# Answer the interactive questions
# Project will be generated in ./my-new-project/
```

## Skills

Install Node.js 24 or newer and the canonical Skillex CLI. **Skillex is never
pinned**: every project, desk and test runs the one latest `skillex` (on a 33GOD
host, the launcher in `~/.local/bin`, upgraded with
`33god-platform/scripts/cli-launchers.py upgrade @delorenj/skillex`). A per-repo pin
forks the skill engine, so the generated project has no `skills:sync` mise task and
no `npm:@delorenj/skillex` tools entry (retired with the 2026-10-10
skill-operation-task policy). `pj init` provisions a fresh project's skills through
skillex in its post-render parity pass, and `pj migrate mise.config-root` removes a
leftover task or pin from an older project.

Configure a canonical Skillex registry first, for example with
`PJ_SKILLS_REGISTRY_ROOT=/path/to/skillex`. A missing registry or invalid selection
fails with Skillex's actionable finding instead of silently skipping activation.
The template never clones or copies an alternative skill engine.

Edit `.agents/skills.json` and run `pj skills sync --scope project --project .`
(or `skillex sync --scope project --project .`) to apply selection changes. A set is
one `"set": "name"` string; the legacy `sets` array is refused (`pj skills normalize`
converts it). Copier refresh preserves existing manifest bytes, including
inheritance, exclusions, and an active pack. Skillex preserves foreign/BMAD content
and refuses conflicting roots. `pj migrate` relocates CLI-root skill entries
losslessly into `.agents/skills` so each root can become the alias, but never claims
foreign or installer-owned skills and never deletes content that is not a proven
duplicate. For what remains, preview with `pj skills migrate --project "<repo>"` and
apply the reviewed plan with `pj skills migrate --project "<repo>" --apply`.
Unrelated agent hooks remain independently configured.

For template acceptance, install Copier and pytest, then run
`bash .scripts/test-template.sh`. Tests render current tracked template bytes in
canonical `/tmp` fixtures and install the latest npm release. Before publication,
set `SKILLEX_TEST_TARBALL=/absolute/path/delorenj-skillex-<version>.tgz` to test a
prebuilt release candidate without rebuilding or depending on a source checkout.

## Core tasks

Every generated project ships `[tasks."docs:sync"]` in its `mise.toml` —
unconditional, no template question. It copies Markdown modified in the last
24 hours from `docs/`, `_bmad-output/`, and the repo root into a dated
snapshot at `Projects/<project_id>/<date>/` in an Obsidian vault, preserving
relative paths and any notes already in that day's folder, then writes a
`_docs-sync/Index.md` with percent-encoded links and opens it in Obsidian.

```bash
mise run docs:sync                      # last 24 hours, open the index
mise run docs:sync --hours 72           # wider window
mise run docs:sync --no-open            # headless (CI, SSH)
mise run docs:sync --vault /path/to/vault
```

The vault defaults to `$VAULT`, then `$OBSIDIAN_VAULT`, then
`~/code/DeLoDocs`, and must already exist and live outside the repository.
`<project_id>` comes from the generated `.project.json` (the repo directory
name for bare repos); the index heading uses `project_name`. The helper lives
at `.mise/scripts/docs-sync.py` and works on macOS, Linux, and Windows.

## Template Questions

The template asks for:

### Basic Configuration

- **Project Name**: Display name (e.g., "HoloCron", "VernonVoice")
- **Project Slug**: Directory/package name (auto-generated from name)
- **Description**: One-sentence project description

### Plane Integration

- **Workspace**: Plane workspace slug (default: 33god)
- **Project Name**
- **Project Identifier**: 2+ character ticket prefix (e.g., HOLO, VERN)

### Project Type

- **`project_type`**: `base` (default) or `obsidian-plugin`. Recorded in
  `.copier-answers.yml`; pjangler passes it (`pj init --obsidian-plugin`) and
  records it as `template.commonproject.project_type` in `.project.json`.

`obsidian-plugin` renders the whole base skeleton plus an Obsidian community
plugin vendored from the canonical
[obsidian-sample-plugin](https://github.com/obsidianmd/obsidian-sample-plugin)
(@ `07ceb81d`, 2026-08-02). Differences from upstream, all deliberate:

- `manifest.json` and `package.json` carry the project's identity. The plugin `id`
  and `name` drop "obsidian" and a trailing "plugin", because the community
  catalog rejects both.
- `src/` classes are named after the plugin (`TagWranglerPlugin`, …). The sample
  `registerInterval`/global click demos are removed, because
  `eslint-plugin-obsidianmd` fails the starter's own names and snippets.
- `eslint.config.mts` also ignores the CommonProject tooling (`.*`, `_bmad*`, `agents`).
- The workflows run on `[self-hosted, Linux, delonet]`. Release attestation runs
  only on public repos.
- `package.json` is `private` and `UNLICENSED`. Pick a license before you submit
  to the catalog.
- `mise run plugin:link [vault]` symlinks the repo into
  `$OBSIDIAN_VAULT/.obsidian/plugins/<id>`.
- Seed files (`package*.json`, `manifest.json`, `versions.json`, `src/**`, …) are
  in `_skip_if_exists`, so a re-render never resets them.

## Post-Generation Steps

> **Tip:** If you used `mise run init-project`, most of this is done automatically!

1. **Initialize Environment**

   ```bash
   cd my-new-project
   cp project.env.example .env
   # Edit .env with actual values (API keys, service URLs)
   mise trust
   ```

2. **Initialize Git**

   ```bash
   git init
   git add .
   git commit -m "Initial commit from template"
   ```

3. **Create Plane Ticket**

   ```bash
   # Create ticket in Plane (or it was already created for you!)
   # Move to "In Progress"
   git checkout -b <IDENTIFIER>-123-initial-setup
   ```

4. **Start Development**

   ```bash
   # With Docker
   docker compose up -d

   # Without Docker (Python example)
   mise run dev
   ```

## Code Review

Every generated project ships `.github/workflows/code-review.yml`. It is
unconditional — there is no template question to answer and no flag to forget —
so a new project has pull-request review from its first PR.

The workflow runs [`anthropics/claude-code-action@v1`](https://github.com/anthropics/claude-code-action)
on `pull_request` (`opened`, `synchronize`, `ready_for_review`, `reopened`). It
deliberately does **not** use `pull_request_target`, which would expose repo
secrets to code from forked PRs.

### Required secret: `AUTOMATICAI_GATEWAY_TOKEN`

**The workflow does nothing until this secret exists.** Without it the job still
triggers, but the action has no credential and the run fails.

The review calls Claude through the AutomaticAI gateway
(`https://api.automaticai.io`) on the operator's personal subscription, never
`api.anthropic.com` directly. `AUTOMATICAI_GATEWAY_TOKEN` is a per-repo gateway
token scoped to the personal `claude-opus-5.5` and `claude-sonnet-5.5` routes,
valid for 90 days. Mint and set it from `~/code/client-portal/gateway`:

```bash
python3 ops/gateway-tokens.py mint <repo>-code-review --days 90 \
  --models automaticai/personal/claude-opus-5.5 automaticai/personal/claude-sonnet-5.5
op read 'op://DeLoSecrets/<item-id>/<repo>-code-review' \
  | gh secret set AUTOMATICAI_GATEWAY_TOKEN -R <owner>/<repo>
```

Renew with `gateway-tokens.py rotate <repo>-code-review` and the same pipe.
Do not use `CLAUDE_CODE_OAUTH_TOKEN`: it authenticates against Anthropic
directly and bypasses the gateway. The workflow's first step runs
`.github/scripts/check-gateway-routing.sh`, which fails the job if the base URL,
token, `--model` or any model slot stops pointing at the gateway, or if the
action's `classify_inline_comments` / OIDC paths (both of which call Anthropic)
come back.

### Runner: self-hosted only

The job runs on `[self-hosted, Linux, delonet]`, never a GitHub-hosted label:
hosted minutes are billed and the budget is $0. Repos in the `AutomaticAI-io`
org use the org runners. A personal-account repo (`delorenj/...`) cannot see
them and needs a repo-level runner on big-chungus, registered with the
procedure in the `delonet-conventions` skill (`references/ci-runners.md`).

The job requests exactly `contents: read`, `pull-requests: read`,
and `issues: read` — read-only on the repo. There is no `id-token: write`: the
action uses the workflow's `GITHUB_TOKEN`, since its OIDC app-token exchange
calls `api.anthropic.com`.

## Updating Existing Projects

Copier supports updating projects when the template changes:

```bash
cd my-existing-project
copier update

# Or to a specific template version
copier update --vcs-ref=v1.2.0
```

## Template Development

### Repo Structure

Root-level files describe the template itself. Files in `template/` are what Copier renders into generated projects. See `AGENTS.md` for full development guidance.

### Testing

```bash
# Run all template test scenarios
bash .scripts/test-template.sh

# Test a single scenario
copier copy . /tmp/test-project --overwrite
```

### Adding New Project Types

1. Add the type to the `project_type` choices in `copier.yml`. Keep it an asked
   question: `when: false` answers are never recorded.
2. Add a derived `is_<type>` bool. Name every type-only path
   `{% if is_<type> %}NAME{% endif %}`, directories included, so a base render
   never sees it. Never ship a bare `.gitignore` or `.npmrc` name, because npm pack
   drops them from pjangler's tarball. Put shared-file differences in
   `{%- if is_<type> %}` blocks, and keep them out of `mise.toml.jinja` (see the
   note in pjangler's `evaluateMiseConditionals`).
3. Add the type to `PROJECT_TYPES` (and its sentinel files) in pjangler's
   `src/project/index.ts`, plus a CLI flag.
4. Add a render case in `tests/test_skillex_integration.py`.

### Adding Language Support

1. Add to `primary_language` choices in `copier.yml`
2. Create Dockerfile variant in templates
3. Add mise.toml tasks
4. Update AGENTS.md template with language-specific guidance
