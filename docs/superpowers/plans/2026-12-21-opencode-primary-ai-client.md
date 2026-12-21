# OpenCode as Primary AI Client Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or
> superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make OpenCode the only managed AI coding client, keep Claude desktop, and remove Claude Code, Codex, and
Gemini support from the dotfiles.

**Architecture:** Chezmoi templates drive everything: the AI tools prompt in `home/.chezmoi.toml.tmpl` selects
casks, ignore rules, and rtk setup. OpenCode gets the shared `~/.agents` instructions through a symlink and extra
skills and MCP servers through `opencode.json.tmpl`.

**Tech Stack:** chezmoi 2.75.0 (Go templates), Homebrew bundle, bash, OpenCode V2 JSONC config, rtk.

**Spec:** `docs/superpowers/specs/2026-12-21-opencode-primary-ai-client-design.md`

## Global Constraints

- AI tools choices are exactly `"claude" "opencode-desktop" "none"`; default `list "claude"` on every machine.
- Superpowers plugin entry is exactly `superpowers@git+https://github.com/obra/superpowers.git#semver:*`.
- `dataverse` MCP URL is exactly `https://mcp.dataverse.redhat.com/mcp/`; work machines only.
- Ansible skills path is exactly `~/git-checkouts/ansible-cc-plugins/plugins`; work machines only; never a chezmoi
  external.
- `context7` MCP server renders on all machines.
- Before Task 1, ask the user to commit or stash their uncommitted `.chezmoiversion` and `progress = false`
  changes, so Task 1 can commit `home/.chezmoi.toml.tmpl` whole. Commit only the paths each task names.
- Rendering `home/.chezmoi.toml.tmpl` calls `onepasswordRead`; the 1Password CLI must be signed in.
- Pre-commit (shellcheck, shfmt, markdownlint with 120-char lines, editorconfig) must pass on every commit.
- Commit messages use Conventional Commits, matching `git log` style (e.g. `refactor(ai-tools): ...`).

## Review Focus

- Saved data still lists old tools before `chezmoi init`: install script would reinstall removed casks. Task 4 runs
  `chezmoi init` before `chezmoi apply`; verify `chezmoi data` first.
- Existing unmanaged `~/.config/opencode/AGENTS.md` blocks the new symlink: Task 4 removes it after its content is in
  the repo (Task 3), then verifies the symlink target.
- `opencode-desktop` not selected: `~/.config/opencode/opencode.json` and the symlink still render (no ignore rule
  for `.config/opencode`); harmless, matches current behavior. Task 3 verifies the file is valid for non-work data.
- rtk run with a pre-existing `~/.claude/settings.json`: the cleanup must not delete it. Task 2 keeps the
  "only if freshly created" guard and verifies the rendered script.
- Non-work machine rendering `opencode.json`: must stay valid JSONC with `context7` only and no `skills` or other
  MCP servers. Task 3 renders with `--override-data '{"work":false}'`.

---

### Task 1: Narrow the AI tools prompt and uninstall removed clients

**Files:**

- Modify: `home/.chezmoi.toml.tmpl` (lines 69–71)
- Modify: `home/.chezmoiscripts/darwin/run_after_update_01_uninstall-update-packages.sh.tmpl`

**Interfaces:**

- Produces: `.preferences.aiTools` is a subset of `["claude", "opencode-desktop"]` after `chezmoi init`. Later
  tasks test only `has "claude"` / `has "opencode-desktop"` / truthiness.

- [ ] **Step 1: Confirm current render shows old choices**

Run: `grep -n 'choices := list "chatgpt"' home/.chezmoi.toml.tmpl`
Expected: one match at line 69.

- [ ] **Step 2: Edit the prompt**

Set `$choices` to `list "claude" "opencode-desktop" "none"`, keep `$ai_tools_default := list "claude"`, delete the
`{{- if $work -}}...opencode-desktop...{{- end -}}` line. Leave the `progress = false` block untouched.

- [ ] **Step 3: Verify the render**

Run: `chezmoi execute-template --init --no-tty < home/.chezmoi.toml.tmpl | grep -A1 'aiTools'`
Expected: `aiTools = ["claude"]` (no TTY returns the default because saved lists are not reused).

- [ ] **Step 4: Add uninstall entries**

In the uninstall script's `range $package := list` add `"chatgpt"`, `"claude-code"`, `"google-gemini"` alongside
`"docker"` and `"docker-desktop"`, sorted alphabetically.

- [ ] **Step 5: Verify the uninstall script renders and lints**

Run: `chezmoi execute-template < home/.chezmoiscripts/darwin/run_after_update_01_uninstall-update-packages.sh.tmpl
| tee /dev/stderr | shellcheck -s bash -`
Expected: rendered script contains `grep "^chatgpt$"`, `grep "^claude-code$"`, `grep "^google-gemini$"`; shellcheck
exits 0.

- [ ] **Step 6: Commit**

```bash
git add home/.chezmoi.toml.tmpl \
  home/.chezmoiscripts/darwin/run_after_update_01_uninstall-update-packages.sh.tmpl
git commit -m "refactor(ai-tools): limit ai tools to claude desktop and opencode, uninstall other clients"
```

### Task 2: Remove Claude Code and Codex config, simplify rtk

**Files:**

- Delete: `home/private_dot_claude/` (both symlink templates)
- Delete: `home/private_dot_codex/` (config and symlink)
- Delete: `home/.chezmoiscripts/darwin/run_onchange_after_01_install-cc-plugins.sh.tmpl`
- Delete: `home/.chezmoiscripts/darwin/run_after_update_03_uninstall-update-cc-plugins.sh.tmpl`
- Modify: `home/.chezmoiignore.tmpl` (remove `.claude/**` and `.codex/**` blocks; keep `.agents/**` and
  `.opencode/**` blocks)
- Modify: `home/private_dot_config/git/ignore.tmpl` (remove the `claude-code` block)
- Modify: `home/.chezmoiscripts/darwin/run_onchange_after_05_rtk-init.sh.tmpl`

**Interfaces:**

- Consumes: Task 1's `.preferences.aiTools` values.

- [ ] **Step 1: Delete the files**

Run: `git rm -r home/private_dot_claude home/private_dot_codex
home/.chezmoiscripts/darwin/run_onchange_after_01_install-cc-plugins.sh.tmpl
home/.chezmoiscripts/darwin/run_after_update_03_uninstall-update-cc-plugins.sh.tmpl`

- [ ] **Step 2: Edit the ignore files**

Remove the two blocks from `.chezmoiignore.tmpl` and the `claude-code` block from `git/ignore.tmpl`.

- [ ] **Step 3: Rewrite the rtk script**

Keep the outer `{{ if and (lookPath "rtk") .preferences.aiTools -}}` guard and the version line. Remove the
`claude-code`, `google-gemini`, and `chatgpt` sections. The `opencode-desktop` section always uses the
fresh-file guard (drop the inner `{{ if not (has "claude-code" ...) }}`/`{{ else }}` branch):
record whether `~/.claude/settings.json` exists, run `rtk init --global --opencode --hook-only --auto-patch`, and
remove the file plus `rmdir ~/.claude` only when it did not exist before. Rewrite the header comment: hooks only,
OpenCode plugin in `~/.config/opencode/plugins`, `~/.config/opencode/AGENTS.md` is a symlink into the chezmoi-managed
`~/.agents/AGENTS.md`, and rtk's `--opencode` also writes Claude Code settings which are cleaned up.

- [ ] **Step 4: Verify nothing references removed tools**

Run: `grep -rnE 'claude-code|chatgpt|google-gemini|\.codex|private_dot_claude' home --include='*.tmpl'
--include='*.sh' --include='*.toml'`
Expected: only the uninstall list entries from Task 1 and the `~/.claude/settings.json` cleanup in the rtk script.

- [ ] **Step 5: Verify renders**

Run: `chezmoi execute-template --override-data '{"preferences":{"aiTools":["opencode-desktop"]}}'
< home/.chezmoiscripts/darwin/run_onchange_after_05_rtk-init.sh.tmpl | shellcheck -s bash -`
Expected: exit 0; output contains one `rtk init --global --opencode --hook-only --auto-patch` and the
`if [ ! -e "$opencode_claude_settings" ]` guard.

Run: `chezmoi execute-template --override-data '{"preferences":{"aiTools":["claude"]}}'
< home/.chezmoiscripts/darwin/run_onchange_after_05_rtk-init.sh.tmpl`
Expected: no `rtk init` lines.

Run: `chezmoi managed | grep -E '^\.(claude|codex)'`
Expected: no output.

- [ ] **Step 6: Commit**

```bash
git add home/.chezmoiignore.tmpl home/private_dot_config/git/ignore.tmpl \
  home/.chezmoiscripts/darwin/run_onchange_after_05_rtk-init.sh.tmpl
git commit -m "refactor(ai-tools): remove claude code and codex configuration"
```

### Task 3: Make OpenCode load shared instructions, skills, and MCP servers

**Files:**

- Create: `home/private_dot_config/opencode/symlink_AGENTS.md.tmpl` (content: `{{ .chezmoi.homeDir
  }}/.agents/AGENTS.md`, same form as the deleted Claude symlink)
- Create: `home/private_dot_agents/docs/tools/context7.md` (the Context7 block from
  `~/.config/opencode/AGENTS.md`, without the `<!-- context7 -->` markers, under a `# Context7` heading)
- Modify: `home/private_dot_agents/AGENTS.md` (add a `## Tools` map entry:
  `- Library, API, and CLI documentation: ~/.agents/docs/tools/context7.md`)
- Modify: `home/private_dot_config/opencode/opencode.json.tmpl`

**Interfaces:**

- Produces: `~/.config/opencode/AGENTS.md` → `~/.agents/AGENTS.md` symlink (Task 4 applies it).

- [ ] **Step 1: Copy the Context7 block into the repo**

Create `context7.md` from `sed -n '/<!-- context7 -->/,/<!-- context7 -->/p' ~/.config/opencode/AGENTS.md`, strip
the markers, reflow to 120 chars. Add the map entry to the shared `AGENTS.md`.

- [ ] **Step 2: Create the symlink template**

- [ ] **Step 3: Edit `opencode.json.tmpl`**

- `plugins`: the exact superpowers entry from Global Constraints.
- Move `context7` out of the `{{- if .work }}` block so `mcp.servers` always renders with `context7`; work-only
  servers (`workspace-mcp`, `slack`, `atlassian`, `redhat-docs`, new `dataverse` as `{"type": "remote", "url":
  ...}`) stay inside a `{{- if .work }}` block within `servers`.
- Add work-only `"skills": ["~/git-checkouts/ansible-cc-plugins/plugins"]`.
- Update the header comment: MCP servers other than context7 and the skills entry render only on work machines.

- [ ] **Step 4: Verify work render is valid and complete**

Run: `chezmoi execute-template < home/private_dot_config/opencode/opencode.json.tmpl
| sed -E '/^[[:space:]]*\/\//d' | jq '{plugins, skills, servers: (.mcp.servers | keys)}'`
Expected: plugins `["superpowers@git+https://github.com/obra/superpowers.git#semver:*"]`, skills
`["~/git-checkouts/ansible-cc-plugins/plugins"]`, servers
`["atlassian","context7","dataverse","redhat-docs","slack","workspace-mcp"]`.

- [ ] **Step 5: Verify non-work render**

Same command with `--override-data '{"work":false}'`.
Expected: skills `null`, servers `["context7"]`, jq exits 0.

- [ ] **Step 6: Verify the symlink target**

Run: `chezmoi execute-template < home/private_dot_config/opencode/symlink_AGENTS.md.tmpl`
Expected: `/Users/carogers/.agents/AGENTS.md`.

- [ ] **Step 7: Commit**

```bash
git add home/private_dot_config/opencode/symlink_AGENTS.md.tmpl \
  home/private_dot_config/opencode/opencode.json.tmpl \
  home/private_dot_agents/AGENTS.md home/private_dot_agents/docs/tools/context7.md
git commit -m "feat(opencode): load shared instructions, ansible skills, and context7 everywhere"
```

### Task 4: Update repo docs and apply on this Mac

**Files:**

- Modify: `AGENTS.md` ("Agent integrations" and "Cross-runtime agent files" sections)

- [ ] **Step 1: Update `AGENTS.md`**

"Agent integrations": OpenCode config is `home/private_dot_config/opencode/opencode.json.tmpl`; plugins update
themselves via `#semver:*`; work skills come from the `skills` entry; no Claude Code plugin scripts. "Cross-runtime
agent files": `~/.config/opencode/AGENTS.md` symlinks to the shared `~/.agents/AGENTS.md`; OpenCode discovers
`~/.agents/skills` natively; drop the Claude Code `~/.claude/skills` line. Keep the repo `CLAUDE.md` import line.

- [ ] **Step 2: Run pre-commit on all changed files**

Run: `pre-commit run --all-files`
Expected: all hooks pass.

- [ ] **Step 3: Commit**

```bash
git add AGENTS.md
git commit -m "docs(agents): describe opencode as the primary ai client"
```

- [ ] **Step 4: Re-initialize data (user action, interactive)**

Ask the user to run `chezmoi init` and pick `claude` and `opencode-desktop` (the chat, collab, and meet prompts
will also re-ask). Then run: `chezmoi data --format json | jq -c .preferences.aiTools`
Expected: `["claude","opencode-desktop"]`.

- [ ] **Step 5: Remove the unmanaged OpenCode AGENTS.md and preview**

Run: `mv ~/.config/opencode/AGENTS.md "$TMPDIR/opencode-AGENTS.md.bak"` then `chezmoi diff`
Expected: diff shows the new symlink, `opencode.json` changes, and the new docs file; no `.claude`/`.codex` entries.

- [ ] **Step 6: Apply (user confirms first)**

Run: `chezmoi apply`
`run_after_update_01_...` is a plain `run_after_` script (`update_` is not a chezmoi attribute), so it runs on every
apply and removes the three casks.

- [ ] **Step 7: Verify on the machine**

Run: `brew list --cask | grep -E '^(chatgpt|claude-code|google-gemini)$'` → no output; `brew list --cask claude`
still succeeds.
Run: `readlink ~/.config/opencode/AGENTS.md` → `/Users/carogers/.agents/AGENTS.md`
Run: `opencode mcp list` → lists `context7` and the work servers including `dataverse` (sign-in may be pending).
Run: `opencode debug config` → shows `~/.config/opencode/opencode.json` as a source.
Ask the user to start a new OpenCode session and confirm `ansible-scrum-master` and `humanizer` appear as skills.
