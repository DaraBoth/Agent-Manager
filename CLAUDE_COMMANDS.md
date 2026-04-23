# Claude Code — Command Cheatsheet

> **Quick reference for every Claude Code command.** Type `/` inside a session to see autocomplete.
> **Offline reference** — kept locally on purpose. Update manually from [docs.anthropic.com/en/docs/claude-code](https://docs.anthropic.com/en/docs/claude-code) when you're online.

---

## 📖 How to Use This Guide

- **CLI commands** → Run in your terminal before starting a session
- **Slash commands** → Type inside an active Claude Code session
- **`<arg>`** = required, **`[arg]`** = optional

---

## 🚀 Getting Started (Terminal)

```bash
# Start interactive session
claude

# Start with a question
claude "explain this project"

# One-shot mode (prints answer and exits)
claude -p "explain this function"

# Pipe input
cat logs.txt | claude -p "find errors in these logs"

# Continue last session
claude -c

# Continue last session with new question
claude -c -p "now fix the bug you found"

# Resume a named session
claude -r "my-session" "continue working"

# Update Claude Code
claude update

# Check version
claude -v
```

---

## 🔑 Authentication (Terminal)

```bash
# Log in
claude auth login

# Log in via console (no browser)
claude auth login --console

# Log out
claude auth logout

# Check auth status
claude auth status
```

---

## ⚙️ CLI Flags (Terminal)

### Most Used Flags

| Flag | Short | What It Does | Example |
|------|-------|-------------|---------|
| `--print` | `-p` | One-shot mode (no interactive session) | `claude -p "query"` |
| `--continue` | `-c` | Continue last session | `claude -c` |
| `--resume` | `-r` | Resume a named session | `claude -r "auth-fix"` |
| `--model` | | Switch AI model | `claude --model opus` |
| `--name` | `-n` | Name current session | `claude -n "my-feature"` |
| `--add-dir` | | Add extra working directories | `claude --add-dir ../lib` |
| `--help` | | Show all flags | `claude --help` |
| `--verbose` | | Show detailed output | `claude --verbose` |
| `--version` | `-v` | Show installed version | `claude -v` |

### Output & Format

| Flag | What It Does | Example |
|------|-------------|---------|
| `--output-format` | Set output format: `text`, `json`, `stream-json` | `claude -p --output-format json "query"` |
| `--json-schema` | Force structured JSON output | `claude -p --json-schema '{...}' "query"` |
| `--bare` | Minimal output (faster startup) | `claude --bare -p "query"` |

### Model & Performance

| Flag | What It Does | Example |
|------|-------------|---------|
| `--model` | Choose model (`sonnet`, `opus`, etc.) | `claude --model claude-sonnet-4-6` |
| `--effort` | Set thinking effort: `low`, `medium`, `high`, `max` | `claude --effort high` |
| `--fallback-model` | Fallback if primary model fails | `claude -p --fallback-model sonnet "query"` |
| `--max-turns` | Limit conversation turns | `claude -p --max-turns 3 "query"` |
| `--max-budget-usd` | Set spending cap | `claude -p --max-budget-usd 5.00 "query"` |

### Permissions & Security

| Flag | What It Does | Example |
|------|-------------|---------|
| `--permission-mode` | Set mode: `default`, `plan`, `auto`, `bypassPermissions` | `claude --permission-mode plan` |
| `--allowedTools` | Whitelist specific tools | `claude --allowedTools "Bash(git *)" "Read"` |
| `--disallowedTools` | Block specific tools | `claude --disallowedTools "Edit"` |

### System Prompt

| Flag | What It Does | Example |
|------|-------------|---------|
| `--system-prompt` | Replace system prompt entirely | `claude --system-prompt "You are a Java expert"` |
| `--system-prompt-file` | Load system prompt from file | `claude --system-prompt-file ./prompt.txt` |
| `--append-system-prompt` | Add to default system prompt | `claude --append-system-prompt "Always use TypeScript"` |
| `--append-system-prompt-file` | Append from file | `claude --append-system-prompt-file ./rules.txt` |

### Advanced

| Flag | What It Does | Example |
|------|-------------|---------|
| `--worktree` / `-w` | Use git worktree for parallel work | `claude -w feature-auth` |
| `--tmux` | Run in tmux (with worktree) | `claude -w feature-auth --tmux` |
| `--mcp-config` | Load MCP server config | `claude --mcp-config ./mcp.json` |
| `--debug` | Enable debug output | `claude --debug "api,mcp"` |
| `--debug-file` | Write debug logs to file | `claude --debug-file ./debug.log` |
| `--init` | Initialize CLAUDE.md in project | `claude --init` |
| `--chrome` | Enable Chrome browser integration | `claude --chrome` |
| `--remote` | Start a web session | `claude --remote "Fix the bug"` |
| `--teleport` | Transfer session to web | `claude --teleport` |
| `--from-pr` | Start from a PR | `claude --from-pr 123` |
| `--fork-session` | Fork when resuming | `claude --resume abc --fork-session` |
| `--agent` | Use a custom agent | `claude --agent my-agent` |

---

## 💬 Slash Commands (Inside Session)

### Session Management

| Command | What It Does |
|---------|-------------|
| `/clear` | Wipe conversation history and start fresh |
| `/compact [instructions]` | Compress conversation to free context. Optional: guide what to keep |
| `/resume [session]` | Resume a previous session |
| `/rename [name]` | Rename current session |
| `/branch [name]` | Create a branch of the current session |
| `/exit` or `/quit` | End the session |
| `/export [filename]` | Export conversation to a file |
| `/recap` | Get a summary of the current session |
| `/rewind` | Rewind to a previous checkpoint |

### Context & Information

| Command | What It Does |
|---------|-------------|
| `/context` | Show current context window usage |
| `/cost` | Show token usage and cost for this session |
| `/stats` | Show session statistics |
| `/status` | Show current status |
| `/usage` | Show usage information |
| `/extra-usage` | Show extra usage details |
| `/help` | Show all available commands |

### Code & Debugging

| Command | What It Does |
|---------|-------------|
| `/diff` | Show uncommitted changes in an interactive viewer |
| `/debug [description]` | Start a structured debugging session |
| `/review [PR]` | Review a pull request |
| `/ultrareview [PR]` | Deep review with extra compute (uses extra credits) |
| `/plan [description]` | Create a structured plan before coding |
| `/ultraplan <prompt>` | Create detailed plan with extra compute |
| `/simplify [focus]` | Simplify the current code. e.g. `/simplify focus on readability` |
| `/pr-comments [PR]` | Address PR review comments |
| `/autofix-pr [prompt]` | Auto-fix lint/type errors in a PR |
| `/security-review` | Run a security review on the codebase |
| `/batch <instruction>` | Run instruction across multiple files in parallel |

### Configuration

| Command | What It Does |
|---------|-------------|
| `/config` or `/settings` | Open settings |
| `/model [model]` | Switch model mid-session |
| `/effort [level]` | Set thinking effort: `low`, `medium`, `high`, `max`, `auto` |
| `/fast [on\|off]` | Toggle fast mode (quicker but less thorough) |
| `/permissions` | View/edit permission rules |
| `/fewer-permission-prompts` | Auto-configure to reduce permission prompts |
| `/color [color]` | Change UI color: `red`, `blue`, `green`, `purple`, etc. |
| `/theme` | Toggle light/dark theme |
| `/vim` | Toggle Vim keybindings |
| `/keybindings` | View keyboard shortcuts |
| `/tui [default\|fullscreen]` | Switch between default and fullscreen rendering |
| `/statusline` | Configure status line display |
| `/voice [hold\|tap\|off]` | Toggle voice dictation |

### Project & Tools

| Command | What It Does |
|---------|-------------|
| `/init` | Create CLAUDE.md for current project |
| `/memory` | Manage persistent memory files (CLAUDE.md) |
| `/add-dir <path>` | Add extra working directory |
| `/doctor` | Diagnose installation health |
| `/mcp` | Manage MCP servers |
| `/plugin` | Manage plugins |
| `/reload-plugins` | Reload installed plugins |
| `/skills` | List available skills |
| `/agents` | List available agents |
| `/hooks` | Manage hooks |
| `/chrome` | Open Chrome browser integration |

### Session Transfer

| Command | What It Does |
|---------|-------------|
| `/teleport` or `/tp` | Transfer session to web |
| `/desktop` or `/app` | Open desktop app |
| `/mobile` or `/ios` or `/android` | Transfer to mobile |
| `/remote-control` or `/rc` | Start remote control session |

### Other Useful

| Command | What It Does |
|---------|-------------|
| `/copy [N]` | Copy last N messages to clipboard |
| `/btw <question>` | Ask a side question without derailing current task |
| `/feedback [report]` or `/bug` | Report a bug or feedback |
| `/loop [interval] [prompt]` | Run a prompt on a schedule. e.g. `/loop 5m check deploy` |
| `/schedule [description]` | Create a scheduled routine |
| `/sandbox` | Toggle sandbox mode |
| `/focus` | Toggle fullscreen rendering |
| `/passes` | Show model passes information |
| `/insights` | View AI insights |
| `/release-notes` | View latest release notes |
| `/upgrade` | Upgrade Claude Code |
| `/stickers` | Fun stickers 🎉 |

---

## ⌨️ Keyboard Shortcuts

| Shortcut | What It Does |
|----------|-------------|
| `Tab` | Accept suggestion / autocomplete |
| `Shift+Tab` | Toggle auto-accept permissions |
| `Ctrl+C` | Cancel current generation |
| `Ctrl+D` | Exit session |
| `↑` / `↓` | Navigate command history |
| `Esc` | Cancel current input |
| `/` + typing | Filter slash commands |

---

## 🔧 Setup Commands (Terminal)

```bash
# Initialize CLAUDE.md in your project
claude --init

# Setup for Amazon Bedrock
claude setup-bedrock

# Setup for Google Vertex AI
claude setup-vertex

# Generate long-lived auth token
claude setup-token

# Configure MCP servers
claude mcp

# Manage plugins
claude plugin install code-review@claude-plugins-official

# Configure auto-mode defaults
claude auto-mode defaults
```

---

## 📋 Common Workflows

### Start a New Feature
```bash
# 1. Create worktree branch
claude -w feature-login

# 2. Or start named session
claude -n "login-feature"

# 3. Inside session
/plan build a login form with email and password validation
```

### Debug a Bug
```bash
# Start with the error
claude "I'm getting this error: [paste error]"

# Or use the debug skill inside a session
/debug users can't log in after password reset
```

### Review a PR
```bash
# Quick review
claude --from-pr 123

# Inside session — deep review
/ultrareview 123
```

### Resume Previous Work
```bash
# Continue last session
claude -c

# Resume a specific named session
claude -r "login-feature"

# Inside session — recap what happened
/recap
```

### Save Context When Running Low
```
# Inside session — compress history
/compact keep the auth implementation details

# Check how much context you're using
/context
```

---

## 💡 Tips

1. **Name your sessions** — `claude -n "feature-name"` makes it easy to resume later
2. **Use `/compact` before running out of context** — don't wait for the warning
3. **Use `/btw` for quick side questions** — it won't derail your current task
4. **Use `--effort high`** for complex problems — better reasoning, more tokens
5. **Use `-p` for quick one-offs** — don't start a full session for a simple question
6. **Use `/plan` before big changes** — structured plans lead to better code
7. **Check `/cost`** periodically — stay aware of your token usage
8. **Use `/diff` before committing** — review what Claude changed

---

*Local copy. When online, check [docs.anthropic.com/en/docs/claude-code/cli-usage](https://docs.anthropic.com/en/docs/claude-code/cli-usage) for updates.*
