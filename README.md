# 🤖 AI-Aligned-GH: The Transparent GitHub CLI Wrapper for AI Attribution

[![84% Vibe_Coded](https://img.shields.io/badge/84%25-Vibe_Coded-ff69b4?style=for-the-badge&logo=claude&logoColor=white)](https://github.com/ai-ecoverse/vibe-coded-badge-action)

![create_a_modern_m_image](https://github.com/user-attachments/assets/969463fc-4276-4ed1-8e20-6fee8aafeb3c)

A drop-in wrapper for the GitHub CLI (`gh`). When an AI coding agent runs `gh`, the wrapper notices and makes the agent act through the [as-a-bot](https://github.com/ai-ecoverse/as-a-bot) GitHub App, so GitHub shows the action as performed by the agent on your behalf rather than by you. When you run `gh` yourself, nothing changes.

## 🎯 The Problem

When Claude, Cursor, Gemini and other agents use `gh` to open PRs, file issues or comment, those actions look exactly like yours. Reviewers can't tell human work from agent work, and the audit trail loses the fact that an AI was involved.

## 💡 The Solution

AI-Aligned-GH sits in front of the real `gh` and:

1. **Intercepts every `gh` call**, so agents don't need to change anything
2. **Detects AI agents** from environment variables and the process tree
3. **Swaps in an as-a-bot token** for write operations
4. **Attributes the action** as "you, via as-a-bot" instead of plain "you"

## 🚀 Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/ai-ecoverse/ai-aligned-gh/main/install.sh | sh

# Make sure ~/.local/bin comes before the real gh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

The installer writes the wrapper to `~/.local/bin/gh`. It never edits that file in place: it downloads to a staging file, checks it is a complete, executable shell script, and only then swaps it in with an atomic `mv`. A failed install leaves your existing `gh` untouched. An upgrade keeps the previous version as `~/.local/bin/gh.backup.<timestamp>`; to roll back:

```bash
cp ~/.local/bin/gh.backup.<timestamp> ~/.local/bin/gh
```

## 📋 Prerequisites

1. **GitHub CLI**: Install from [cli.github.com](https://cli.github.com/)
2. **GitHub App**: Install [as-a-bot](https://github.com/apps/as-a-bot) on your repositories
3. **Authentication**: Be authenticated with `gh auth login`
4. **jq** (recommended): For JSON parsing during token exchange

## 🔧 How It Works

```
AI Tool → gh (wrapper) → Detection → Token Exchange → gh (real) → GitHub API
                ↓                           ↓
           Our wrapper              as-a-bot service
```

The wrapper is a **transparent wrapper**, not a `gh` extension: agents keep calling plain `gh`, and the wrapper finds the real binary further down your `PATH`.

```bash
$ which -a gh
/home/user/.local/bin/gh    # Our wrapper (first in PATH)
/usr/bin/gh                  # Real gh CLI
```

**Detection.** The wrapper bundles the [am-i-ai](https://github.com/ai-ecoverse/am-i-ai) detection library, which checks agent environment variables and walks the process tree. No agent detected means the call goes straight to the real `gh`.

**Token exchange.** For a write operation by an agent, the wrapper works out the target repository (from `--repo` or the current checkout), gets a user-to-server token for the as-a-bot app, and runs the real `gh` with it. The first time, it starts a GitHub device flow and prints a URL and code for **you** to approve. Agents are told to pass these on to you, not to automate them. Approval finishes in the background; the agent then retries.

**Read-only operations** like `gh pr list` skip the exchange. So do `gh api graphql` calls whose inline query is plainly read-only. Mutations, queries read from a file or stdin, and explicit non-GET methods stay on the attributed path.

### `gh auth token` returns the bot token

When an agent runs `gh auth token`, it gets the as-a-bot token, not your personal token. That closes the easiest bypass: grabbing your token and calling the API with `curl`. If the bot token can't be issued yet, the command fails instead of falling back to your personal token. Humans still get their personal token.

### Stacked pull requests (`gh stack`)

The [`gh-stack`](https://docs.github.com/en/pull-requests/get-started/about-stacked-prs) extension talks to the GitHub API itself instead of calling back into `gh`. The wrapper therefore runs its write subcommands (`submit`, `sync`, `link`, `merge`, `unstack`, `checkout`) with the bot token in `GH_TOKEN`. Local and navigation subcommands stay fast, and new subcommands are gated by default.

Branch pushes are a separate path. `git push` authenticates through `gh auth git-credential`, which points at the real `gh`, so pushes (including `gh stack push`) are attributed to you. Commit authorship comes from `git config`, not from the token. Any other extension that calls the API directly has the same gap; audit it and add it next to `stack` in `is_safe_operation`.

## 🎮 Usage

Once installed, there is nothing to do. Agents keep calling `gh` as usual:

```bash
gh pr create --title "Add new feature" --body "..."
gh issue comment 123 --body "Fixed in latest commit"
```

The result on GitHub:

```
Without: trieloff opened pull request #123
With:    as-a-bot[bot] opened pull request #123 on behalf of @trieloff
```

### Debug Mode

```bash
GH_AI_DEBUG=true gh pr list
```

```
[DEBUG] Detected Claude in process tree
[INFO] AI detected: claude - checking for bot token exchange...
[INFO] Successfully exchanged token - actions will be attributed to bot
```

`gh auth status` also reports whether as-a-bot is authenticated.

### Testing AI Detection

Set an agent's environment variable to force detection:

```bash
CLAUDECODE=1 gh issue list
CURSOR_AGENT=1 gh pr view 123
```

### Working with Third-Party Repos

You can't install as-a-bot on a repo you don't own. Opt that repo (or a whole org) out of bot attribution, so agents use your personal token there:

```bash
gh impersonate someorg/somerepo   # one repo
gh impersonate someorg/*          # a whole org
gh impersonate --list
gh impersonate --remove someorg/somerepo
```

This is an explicit opt-in. For every other repo without the app, the wrapper still fails loudly, so you always know when attribution is missing.

### Skipping auth for specific commands (`gh allow-agent`)

Some writes, such as adding a PR to the merge queue, are awkward through as-a-bot. `gh allow-agent` lets one command pattern use your personal token:

```bash
gh allow-agent pr merge --auto
gh allow-agent --list
gh allow-agent --remove pr merge --auto
```

Allowlisted commands appear as you. A pattern matches when its words appear in order in the invocation: `pr merge --auto` matches `gh --repo owner/repo pr merge 42 --squash --auto`. The list starts empty, and broad patterns such as `pr`, `api graphql` or `auth token` are rejected. Entries live in `~/.config/ai-aligned-gh/allowcommands`.

## 🖼️ Attaching Images (`--attach`)

[gh 2.99.0](https://github.com/cli/cli/releases/tag/v2.99.0) attaches images and videos natively:

```bash
gh issue create --attach './repro.png#The error state'
gh pr comment 456 --attach ./result.mp4
```

When an agent runs `gh pr create` or `gh issue create`, the wrapper prints a short tip about `--attach`, or tells it to update an older `gh`. The old `gh image` command is retired: it prints the `--attach` equivalent and exits non-zero.

## 📝 Pull Request Template Safeguard

When an agent runs `gh pr create` (or `gh pr new`), the wrapper refuses until the agent has checked whether the repository defines PR templates. This pushes agents to use the template instead of writing an ad-hoc description.

1. The agent runs `gh pr create`; the wrapper exits 1 and prints the command to run.
2. The agent runs `gh api repos/<owner>/<repo>/contents/.github/PULL_REQUEST_TEMPLATE` (or `.../PULL_REQUEST_TEMPLATE.md`, or a file in that directory). A 404 counts too.
3. The wrapper records the check and lets `gh pr create` through for that repo for one hour.

The cache lives in `~/.cache/ai-aligned-gh/pr-template-checks/`; tune it with `PR_TEMPLATE_CACHE_TTL` and `PR_TEMPLATE_CACHE_DIR`. Humans are never asked.

## 🤖 Supported AI Tools

Detection comes from am-i-ai, which covers Aider, Amp, Auggie, Claude Code, Codex CLI, Crush, Cursor, Droid, Gemini CLI, GitHub Copilot CLI, Goose, Kimi CLI, OpenCode, Qwen Code, Zed AI and others. See [am-i-ai's Supported AI Tools](https://github.com/ai-ecoverse/am-i-ai#supported-ai-tools) for the full list and the environment variable for each.

## ⚙️ Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `GH_AI_DEBUG` | Enable debug output | `false` |
| `AS_A_BOT_URL` | as-a-bot service URL | `https://as-bot-worker.minivelos.workers.dev` |
| `GH_TOKEN` | GitHub token override | (uses `gh auth token`) |
| `PR_TEMPLATE_CACHE_TTL` | PR template check cache lifetime (seconds) | `3600` |
| `PR_TEMPLATE_CACHE_DIR` | PR template check cache directory | `~/.cache/ai-aligned-gh/pr-template-checks` |
| `AI_ALIGNED_GH_BIN` | Override path to the real `gh` (testing hook; unset in normal use) | (auto-detected) |
| `ALLOWCOMMANDS_FILE` | Override path to the command allowlist (testing hook; unset in normal use) | `~/.config/ai-aligned-gh/allowcommands` |

To run your own broker, see [as-a-bot's Quick Start](https://github.com/ai-ecoverse/as-a-bot#-quick-start).

### PATH Configuration

The wrapper **must** come before the real `gh` in your `PATH`. Check with `which -a gh`.

## 🔒 Security

- **Humans are unaffected**: without a detected agent, every call goes straight to the real `gh`.
- **Fails closed**: if an agent's write can't get a bot token (app not installed, not yet authorized, no repository context), the wrapper refuses. It never quietly uses your personal token. The only exceptions are repos you list with `gh impersonate` and commands you list with `gh allow-agent`.
- **You approve access**: the as-a-bot token comes from a device flow that you approve in your browser. A user-to-server token can do no more than both you and the app are allowed to.
- **Local token cache**: the bot token is cached in `~/.cache/ai-aligned-gh/token` with mode `600`. Your personal token is never handed to agents through `gh auth token`.

## 🔍 Verifying AI Attribution

Check whether an issue or comment came through as-a-bot:

```bash
gh api repos/OWNER/REPO/issues/NUMBER --jq '{
  user: .user.login,
  app: .performed_via_github_app.slug // "none"
}'
# {"user": "trieloff", "app": "as-a-bot"}
```

Use `.../issues/NUMBER/comments --jq '.[-1] | {...}'` for the latest comment; PR comments use the same endpoint.

- `user: you, app: as-a-bot`: correct, an agent acting for you
- `user: as-a-bot[bot], app: none`: an installation token, so the human is lost
- `user: you, app: none`: a plain human action

GitHub returns `performed_via_github_app` for issues, issue comments and PR comments, but **not** for pull request creation or PR reviews. This is a GitHub API limitation. More in [as-a-bot's Verify Attribution](https://github.com/ai-ecoverse/as-a-bot#-verify-attribution).

## 🚧 Troubleshooting

- **Wrapper not being called**: run `which -a gh`; `~/.local/bin/gh` must be listed first. Fix with `export PATH="$HOME/.local/bin:$PATH"`.
- **"GitHub App Installation Required" (your repo)**: install or configure [as-a-bot](https://github.com/apps/as-a-bot) for that repository.
- **"Third-Party Repository — App Not Installed"**: `gh impersonate owner/repo` (or `owner/*`), or allowlist a single command with `gh allow-agent`.
- **Token exchange fails**: check `gh auth status`, then retry with `GH_AI_DEBUG=true CLAUDECODE=1 gh pr list`.
- **AI not detected**: force detection with the agent's environment variable (for example `CLAUDECODE=1`). If your agent isn't recognised, see below.

## 🤝 Contributing

AI detection lives in am-i-ai and is bundled into `executable_gh`. Add new agents there ([Adding New AI Tools](https://github.com/ai-ecoverse/am-i-ai#adding-new-ai-tools)); the propagate-updates workflow brings them here. Wrapper changes are welcome as pull requests to this repo, with tests in the matching `test_*.sh`.

## 📜 License

Apache 2.0 - See LICENSE file for details

## 🔗 Related Projects

Part of the **[AI Ecoverse](https://github.com/ai-ecoverse/.github)** - a comprehensive ecosystem of tools for AI-assisted development:

- [ai-aligned-git](https://github.com/ai-ecoverse/ai-aligned-git) - Git wrapper: no `git add .` for agents, and their commits are attributed
- [ai-aligned-zsh](https://github.com/ai-ecoverse/ai-aligned-zsh) - a zsh that parses bash the way agents expect
- [ai-aligned-pkill](https://github.com/ai-ecoverse/ai-aligned-pkill) - GNU-semantics pkill and pgrep for agents on macOS
- [ai-aligned-xcode](https://github.com/ai-ecoverse/ai-aligned-xcode) - Xcode toolchain shim: one simulator per agent, budgeted builds
- [ai-aligned-chrome](https://github.com/ai-ecoverse/ai-aligned-chrome) - keeps test browsers out of the macOS login keychain
- [ai-aligned-bq](https://github.com/ai-ecoverse/ai-aligned-bq) - BigQuery cost guardrails: mandatory dry run, per-query cap, daily budget
- [ai-aligned-wrangler](https://github.com/ai-ecoverse/ai-aligned-wrangler) - steers agents from wrangler to the cf CLI
- [yolo](https://github.com/ai-ecoverse/yolo) - AI CLI launcher with worktree isolation
- [am-i-ai](https://github.com/ai-ecoverse/am-i-ai) - Shared AI detection library (powers this tool)
- [vibe-coded-badge-action](https://github.com/ai-ecoverse/vibe-coded-badge-action) - Badge showing AI-generated code percentage
- [gh-workflow-peek](https://github.com/ai-ecoverse/gh-workflow-peek) - Smarter GitHub Actions log filtering
- [upskill](https://github.com/ai-ecoverse/gh-upskill) - Install Claude/Agent skills from other repositories
- [as-a-bot](https://github.com/ai-ecoverse/as-a-bot) - GitHub App token broker for proper AI attribution

## 🙏 Acknowledgments

Inspired by [ai-aligned-git](https://github.com/ai-ecoverse/ai-aligned-git) by @trieloff: a transparent wrapper means agents don't need to be modified or trained to use special commands. They just work.
