# Chezmoi Dotfiles Project

## Working with Chezmoi

The agent must look up chezmoi documentation (via context7 or similar) before suggesting chezmoi-specific solutions.
Do not guess based on general knowledge — chezmoi has specific mechanisms that are easy to misapply.

### Verify runtime behavior before asserting it

How chezmoi actually behaves at runtime — ordering, timing, when templates
render, when scripts run — is integral to setting up this repo's scripts and
templates. Such behavior is never "general knowledge," whether the question
comes from the user or from the agent's own reasoning: verify it before
asserting it, and especially before writing it into script comments or
documentation.

- Prefer context7 for documented behavior.
  If doc passages appear to conflict, treat the behavior as unknown rather
  than picking the reading that matches your assumption.
- When docs are silent or ambiguous, verify with an isolated probe instead
  of guessing:
  - chezmoi: `chezmoi --config <empty.toml> --source <tmp-src>
    --destination <tmp-dest> --persistent-state <tmp.db> apply`
    (adjust `PATH` to control what `lookPath` can see)
  - rtk: run `HOME=$(mktemp -d) rtk init <flags> --dry-run` before
    scripting any `rtk init` behavior
  - For scripts that modify files, prefer a write-enabled probe over
    `--dry-run` alone: check the resulting file list, symlink targets, and
    permissions, and run a second noninteractive apply. Content checks
    alone miss mode drift.

## Project Overview

A chezmoi-managed dotfiles repository supporting macOS (primary) and Linux (secondary).
Secrets are stored in 1Password and accessed via `op` CLI — never hardcode credentials.

## Repository Structure

- `.chezmoiroot` sets `home/` as the chezmoi source directory
- `home/` maps to `$HOME` on target machines
- `.assets/` contains reference configs (iTerm2 plist, VS Code settings) — ignored by chezmoi
- `.chezmoiexternal.toml.tmpl` pulls oh-my-zsh, plugins, fonts, and Alfred workflows from GitHub

## Chezmoi Naming Conventions

| Prefix/Suffix          | Meaning                                                     |
| ---------------------- | ----------------------------------------------------------- |
| `dot_`                 | File starts with `.` on target                              |
| `private_dot_`         | Private (0700/0600) dotfile                                 |
| `symlink_`             | Symlink on target                                           |
| `.tmpl`                | Go template — rendered before placement                     |
| `run_onchange_before_` | Script runs before apply, re-runs when content hash changes |
| `run_onchange_after_`  | Script runs after apply, re-runs when content hash changes  |
| `run_after_update_`    | Plain `run_after_` script; runs after every `chezmoi apply` |

## Script Execution Order

Scripts in `.chezmoiscripts/` run in alphabetical order within their category.
Numbering prefix (01*, 02*, 03\_) controls ordering within a phase:

1. `run_onchange_before_` — install packages (Homebrew)
2. Files are applied
3. `run_onchange_after_` — configure installed tools
4. `run_after_update_` — uninstall/upgrade packages and configure tools;
   `update_` is not a chezmoi attribute, so these are plain `run_after_`
   scripts that run after every `chezmoi apply`

## Template Data Variables

Defined in `.chezmoi.toml.tmpl` — key variables available in templates:

- `.personal` / `.work` / `.ephemeral` / `.headless` — machine type booleans
- `.osid` — combined OS identifier (e.g., `darwin`, `linux-fedora`)
- `.install.containers` / `.install.golang` / `.install.iac` / `.install.python` — tooling groups toggles
- `.preferences.aiTools` / `.chatApps` / `.collabApps` / `.meetApps` / `.manageDock` — selectable app preferences

## Testing Templates

```bash
# Render a template to stdout
chezmoi execute-template --file home/path/to/file.tmpl

# Test .chezmoi.toml.tmpl with simulated prompts
chezmoi execute-template --init --promptString email=test@example.com < home/.chezmoi.toml.tmpl

# Preview what chezmoi would change
chezmoi diff
```

## Pre-commit Hooks

The following checks run on every commit via `.pre-commit-config.yaml`:

- **shellcheck** / **shfmt** — shell script linting and formatting
- **markdownlint** / **yamllint** — markdown and YAML linting
- **gitleaks** — secret detection
- **editorconfig-checker** — consistent formatting
- Standard checks: large files, merge conflicts, trailing whitespace, private keys

`home/.chezmoiscripts/run_after_install-pre-commit-hooks.sh.tmpl` installs the hooks on every apply, in this repo and
in the global git template (`init.templateDir`), so future clones of repos with a `.pre-commit-config.yaml` get them too.

## Adding Packages

Homebrew packages are managed in `home/.chezmoiscripts/darwin/run_onchange_before_install-packages.sh.tmpl`.
Add entries to the appropriate list variable:

- `$taps` — Homebrew taps
- `$brews` — CLI formulae
- `$casks` — GUI applications
- `$mas_apps` — Mac App Store apps (requires app name + numeric ID)

Conditional packages go inside the relevant `{{ if }}` block (`.personal`, `.work`, `.install.containers`, etc.).

## Agent integrations

OpenCode is the managed AI coding client. Its config is
`home/private_dot_config/opencode/opencode.json.tmpl`: the superpowers plugin
updates itself via its `#semver:*` version constraint, and work machines load
extra skills via the `skills` entry. rtk initializes OpenCode's hooks in
`home/.chezmoiscripts/darwin/run_onchange_after_05_rtk-init.sh.tmpl`.

Shared instructions and skills belong in the cross-runtime locations described below.

## Cross-runtime agent files

- `AGENTS.md` is the canonical repository instruction file.
- Shared user instructions are sourced from `home/private_dot_agents/AGENTS.md`.
- `~/.config/opencode/AGENTS.md` symlinks to the shared `~/.agents/AGENTS.md`.
- Shared skills are sourced from `home/private_dot_agents/skills/`; OpenCode discovers `~/.agents/skills` natively.
