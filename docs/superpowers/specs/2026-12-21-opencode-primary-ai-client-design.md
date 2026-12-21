# OpenCode as the primary AI client

## Intent

OpenCode becomes the only AI coding client managed by this repo. It gives access to every needed model, so the
other clients (ChatGPT/Codex, Claude Code, Gemini) are uninstalled and their config is removed. Claude desktop stays
installed for chat and Cowork. The OpenCode config must stay model-agnostic: any model running in OpenCode should
find the same instructions, skills, and MCP servers.

## Goals

- Install only Claude desktop and/or OpenCode desktop through the AI tools prompt.
- Uninstall `chatgpt`, `claude-code`, and `google-gemini` casks on machines that have them.
- Give OpenCode the shared instructions (`~/.agents/AGENTS.md`) and skills (`~/.agents/skills`) on every machine.
- Carry over the portable pieces of the Claude Code and Codex setups (work skills, MCP servers).
- Keep plugins current without a custom update script.

## Non-goals

- Deleting existing `~/.claude`, `~/.codex`, or `~/.gemini` directories on disk (the user removes them manually).
- Porting Claude Code hooks or Claude-specific plugins to OpenCode.
- Fixing the `mcp-atlassian` server name expected by the ansible skills (follow-up in that repo).
- Fixing `promptMultichoiceOnce` re-prompting for the other multichoice preferences (separate fix).

## Anti-goals

- Company defaults (model, providers, agents) added to the personal OpenCode config; they stay in the
  work-only `~/opencode.jsonc` external.
- Chezmoi running `git pull` on `~/git-checkouts/ansible-cc-plugins` (the user develops in it and it can be dirty).
- Superpowers tracking unreleased commits on `main`.

## Constraints

- The user does not use the Claude desktop Code tab, so nothing reads `~/.claude`.
- `promptMultichoiceOnce` in chezmoi 2.75.0 does not reuse a saved list; it re-prompts on every `chezmoi init`
  (verified by probe). Saved data only changes on `chezmoi init`, so the user must run it after this change.
- OpenCode reads `~/.config/opencode/AGENTS.md` and only falls back to `~/.claude/CLAUDE.md` when that file is
  missing. An unmanaged `~/.config/opencode/AGENTS.md` (Context7 block only) currently hides the shared file.
- OpenCode discovers `~/.agents/skills` natively, and loads extra skill folders from the `skills` config array.
- OpenCode package plugins auto-update only when the entry follows a branch or range, such as `#semver:*`.
- `rtk init --opencode` always writes Claude Code settings too.
- `home/.chezmoi.toml.tmpl` has unrelated uncommitted user edits (`progress = false`); preserve them.

## Approaches

1. **Narrow the AI tools prompt to `claude` and `opencode-desktop` (chosen).** Keeps the multichoice so Claude
   desktop can be installed alongside OpenCode; removes Claude Code, Codex, and Gemini support entirely.
2. Replace the prompt with a single OpenCode yes/no. Rejected: the user wants Claude desktop on all machines and
   wants the choice to remain.
3. Keep `~/.claude` managed for the Claude desktop Code tab. Rejected: the user does not use the Code tab.

## Design

### AI tools prompt (`home/.chezmoi.toml.tmpl`)

- Choices: `claude`, `opencode-desktop`, `none`. Default: `claude` on all machines (remove the work override).
- No filtering of stale saved values; the plan instructs the user to run `chezmoi init`, pick `claude` and
  `opencode-desktop`, then `chezmoi apply`.

### Uninstall and removal

- Add `chatgpt`, `claude-code`, `google-gemini` to the uninstall list in
  `run_after_update_01_uninstall-update-packages.sh.tmpl`.
- Delete `home/private_dot_codex/`, `home/private_dot_claude/`,
  `run_onchange_after_01_install-cc-plugins.sh.tmpl`, and `run_after_update_03_uninstall-update-cc-plugins.sh.tmpl`.
- Remove the `.claude/**` and `.codex/**` blocks from `home/.chezmoiignore.tmpl` and the Claude block from
  `home/private_dot_config/git/ignore.tmpl`.

### OpenCode config

- Add `home/private_dot_config/opencode/symlink_AGENTS.md.tmpl` pointing to `~/.agents/AGENTS.md`.
- Move the Context7 instruction block from the unmanaged `~/.config/opencode/AGENTS.md` into
  `home/private_dot_agents/AGENTS.md`.
- In `opencode.json.tmpl`:
  - `plugins`: `superpowers@git+https://github.com/obra/superpowers.git#semver:*`.
  - `context7` MCP server rendered on all machines; remaining MCP servers stay work-only.
  - Add the work-only `dataverse` remote MCP server (`https://mcp.dataverse.redhat.com/mcp/`).
  - Work-only `skills` entry: `~/git-checkouts/ansible-cc-plugins/plugins`.
- No update script: OpenCode updates superpowers itself; ansible skills are read live from the checkout.

### rtk (`run_onchange_after_05_rtk-init.sh.tmpl`)

- Remove the Claude Code, Gemini, and Codex sections.
- OpenCode section always applies the "remove `~/.claude/settings.json` if rtk just created it" cleanup.
- Update the header comment (no more `~/.claude/CLAUDE.md` / `~/.codex/AGENTS.md` symlinks).

### Docs

- Update the "Agent integrations" and "Cross-runtime agent files" sections of `AGENTS.md`.

### Plugins dropped

claude-code-setup, claude-md-management, security-guidance, skill-creator, sosreport.

## Left to the builder

- Exact wording of comments and docs.
- Verification commands (template renders, `chezmoi diff`, OpenCode config schema check, pre-commit).
