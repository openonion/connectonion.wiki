# CLI Reference: Complete Command Guide

The ConnectOnion CLI (`co`) is the open-source **agent CLI harness** — giving Claude Code, Codex, Cursor, and Python agents one progressive-disclosure command line for Gmail (`co gmail`), Outlook (`co outlook`), a persistent logged-in Chrome browser (`co browser`), local cross-session Markdown memory (`co rem`), coding-agent skill linking (`co skills link`), CLI legibility checks (`co audit`), and project scaffolding (`co init`, `co create`, `co auth`). This guide covers core commands, options, and workflows.

## Getting Help

The ConnectOnion CLI has a **three-level help system** that makes it easy to find what you need:

### Level 1: Quick Overview
```bash
co
```
Shows a brief, scannable overview with:
- Common commands and usage examples
- Quick links to documentation
- Guidance on how to get more detailed help

**When to use:** You need a quick refresher or want to see available commands.

### Level 2: Detailed Help
```bash
co --help
```
Shows complete help with:
- All available commands
- All command-line options
- Real usage examples
- Links to documentation

**When to use:** You want to see all available options or need examples.

### Level 3: Command-Specific Help
```bash
co <command> --help
```
Examples:
```bash
co init --help
co create --help
co auth --help
```

Shows detailed help for a specific command including:
- All options for that command
- Multiple usage examples
- List of files that will be created
- Direct link to command documentation

**When to use:** You're about to run a command and want to know all the options.

## Core Commands

### `co init` - Initialize Project in Current Directory

Initialize a ConnectOnion project in the current directory.

**Usage:**
```bash
co init [OPTIONS]
```

**Examples:**
```bash
# Interactive setup (recommended for first time)
co init

# Use a specific template without prompts
co init --template browser

# Skip all prompts, use defaults
co init --yes

# Provide API key directly
co init --ai --key sk-xxx

# Generate custom template from description
co init --template custom --description "An agent that monitors GitHub repos"
```

**Options:**
- `--template, -t NAME` - Template to use: minimal, coder, browser, web-research, custom
- `--yes, -y` - Skip prompts, use defaults
- `--ai / --no-ai` - Enable or disable AI features
- `--key KEY` - API key for AI provider (or use .env)
- `--description TEXT` - Description for custom template (requires --ai)
- `--force` - Overwrite existing files without confirmation

**Files Created:**
- `agent.py` - Main agent file
- `.env` - Environment variables
- `.co/config.toml` - Project configuration
- `.gitignore` - Git ignore rules

**Learn more:** [docs.connectonion.com/cli/init](https://docs.connectonion.com/cli/init)

---

### `co create` - Create Project in New Directory

Create a new ConnectOnion project in a new directory.

**Usage:**
```bash
co create [NAME] [OPTIONS]
```

**Examples:**
```bash
# Interactive setup
co create my-agent

# With specific template
co create my-agent --template coder

# Skip prompts
co create my-agent --yes

# With API key
co create email-bot --ai --key sk-xxx
```

**Options:**
- `name` - Project name (positional argument)
- `--template, -t NAME` - Template: minimal, coder, browser, web-research, custom
- `--yes, -y` - Skip prompts, use defaults
- `--ai / --no-ai` - Enable or disable AI features
- `--key KEY` - API key for AI provider (or use .env)
- `--description TEXT` - Description for custom template (requires --ai)

**Files Created:**
```
my-agent/
├── agent.py           # Main agent file
├── .env               # Environment variables
├── .co/
│   └── config.toml    # Project configuration
└── .gitignore         # Git ignore rules
```

**Learn more:** [docs.connectonion.com/cli/create](https://docs.connectonion.com/cli/create)

---

### `co auth` - Authenticate with OpenOnion

Authenticate with OpenOnion for managed LLM keys (allows using `co/` models).

**Usage:**
```bash
co auth
```

**What it does:**
1. Loads your agent's keys from `.co/keys/`
2. Signs an authentication message
3. Authenticates directly with the backend
4. Saves the token for future use

**When to use:**
- You want to use managed LLM keys (includes `$5` starter credit — no need to provide your own API keys)
- You want to use `co/` models like `co/gemini-3.7-flash` (default), `co/gpt-4o-mini`, `co/claude-sonnet-4`

**Learn more:** [docs.connectonion.com/cli/auth](https://docs.connectonion.com/cli/auth)

---

### `co status` - Check Account Status

Check your account balance and usage.

**Usage:**
```bash
co status
```

**Shows:**
- Current balance
- Usage statistics
- Account information

**Note:** Does not require re-authentication. Uses saved token from `co auth`.

**Learn more:** [docs.connectonion.com/cli](https://docs.connectonion.com/cli)

---

### `co reset` - Reset Account (Destructive)

Reset your account and create a new one.

**Usage:**
```bash
co reset
```

**⚠️ WARNING:** This will delete all your data and create a new account. You will lose your balance and transaction history.

**When to use:**
- You want to start fresh with a new account
- You lost access to your keys and need a new identity

**Learn more:** [docs.connectonion.com/cli](https://docs.connectonion.com/cli)

---

### `co doctor` - Diagnose Installation Issues

Run comprehensive diagnostics on your ConnectOnion installation.

**Usage:**
```bash
co doctor
```

**What it checks:**
- **System Info:** ConnectOnion version, Python version, virtual environment status, command location
- **Configuration:** Config files, keys directory, API keys, agent identity
- **Connectivity:** Backend reachability, authentication status, network connectivity

**Example output:**
```bash
$ co doctor

🔍 ConnectOnion Diagnostics

┌─ System ─────────────────────────────────┐
│ Version        ✓ 1.9.6                   │
│ Python         ✓ 3.12.7                  │
│ Environment    ✓ Virtual environment     │
│ Command        ✓ /usr/local/bin/co       │
└──────────────────────────────────────────┘

┌─ Configuration ──────────────────────────┐
│ Config         ✓ .co/config.toml         │
│ Keys           ✓ .co/keys/agent.key      │
│ API Key        ✓ Found in environment    │
└──────────────────────────────────────────┘

┌─ Connectivity ───────────────────────────┐
│ Backend        ✓ https://oo.openonion.ai │
│ Authentication ✓ Valid credentials       │
└──────────────────────────────────────────┘

✅ Diagnostics complete!
```

**When to use:**
- `co` command not found
- API key problems
- Authentication failures
- Network connectivity issues
- File permission errors
- General troubleshooting

**Common issues it detects:**
- Missing `co` command in PATH
- Python version incompatibility
- Missing or invalid API keys
- Authentication failures
- Incorrect file permissions

**Learn more:** [docs.connectonion.com/cli](https://docs.connectonion.com/cli)

---

### `co browser` - Drive a Browser

Drive one persistent browser from the shell. Call a browser function directly, or use `do` for the AI agent. The browser stays open between commands (one shared session) until you `close`.

**Usage:**
```bash
co browser <function> [args]      # run a browser function directly (deterministic)
co browser do "<instruction>"     # let the AI agent do it (natural language)
co browser close                  # close the browser, stop the session
co browser help                   # list every browser function
```

**Examples:**
```bash
# Direct function calls
co browser go_to news.ycombinator.com
co browser get_current_url
co browser take_screenshot /tmp/shot.png
co browser get_links_from_page          # one link per line (pipeable)

# Natural language (AI agent on the same browser)
co browser do "click the login button and open the dashboard"

# Scripting: clean stdout, exit codes, --headless for CI
url=$(co browser get_current_url)
co browser --headless go_to "$DEPLOY_URL"
```

**Discover functions:** `co browser help` lists every callable function with its arguments.

**Learn more:** [docs.connectonion.com/cli/browser-command](https://docs.connectonion.com/cli/browser-command)

---

### `co outlook` - Email from the Terminal

Send, read, and search your Outlook mailbox from the shell. Requires connecting your Microsoft account once with `co auth microsoft`.

**Usage:**
```bash
co outlook                              # show inbox as a numbered table
co outlook inbox --last 25 --unread     # more emails / only unread
co outlook read <#>                     # read email by its inbox number (marks it read)
co outlook send <to> <subject> <body>   # send an email
co outlook sent                         # recently sent emails
co outlook search "<query>"             # search subject and body
```

**Examples:**
```bash
# Inbox, then read email #3 from the listing
co outlook
co outlook read 3

# Send with CC and attachments (repeat --attach; Graph limit ~3MB total)
co outlook send alice@example.com "Screenshots" "See attached" \
  --cc bob@example.com --attach shot1.png --attach shot2.png

# Schedule delivery: +30m, +2h, or a UTC ISO time
# (Exchange deferred send - waits server-side, your machine can go offline)
co outlook send alice@example.com "Reminder" "Standup in 30" --at +30m
co outlook send alice@example.com "Launch" "We are live" --at 2026-07-06T15:30:00Z

# Pipe the body from stdin with '-'
git log --oneline -10 | co outlook send alice@example.com "This week" -
```

**Send options:**
- `--cc`, `--bcc` - CC/BCC recipients (comma-separated)
- `--attach, -a` - Attach a local file (repeat for multiple; ~3MB total limit)
- `--at` - Schedule delivery: `+30m`, `+2h`, or a UTC ISO time
- Body of `-` reads the message from stdin

**Learn more:** [docs.connectonion.com/outlook](https://docs.connectonion.com/outlook)

---

## Global Options

These options work with any command:

- `--help, -h` - Show help message
- `--version` - Show version number

## Templates

ConnectOnion includes pre-built templates for common use cases:

### `minimal` (Default)
Basic agent setup with essential tools.

**Best for:**
- First-time users
- Simple automation tasks
- Quick prototypes

**Example:**
```bash
co create my-agent --template minimal
```

### `coder`
Agent with filesystem and shell access for coding tasks.

**Best for:**
- Code generation and editing
- Refactoring existing codebases
- Running tests and shell commands
- File search and manipulation

**Example:**
```bash
co create my-coder --template coder
```

**Includes:**
- `bash`, `read_file`, `edit`, `write`, `glob`, `grep` tools
- Interactive REPL loop
- 50 max iterations for complex tasks

**Template code (`agent.py`):**
```python
from connectonion import Agent, bash, read_file, edit, glob, grep, write

agent = Agent(
    name="coder",
    system_prompt="prompt.md",
    tools=[bash, read_file, edit, glob, grep, write],
    model="co/gemini-3.7-flash",
    max_iterations=50,
)

if __name__ == "__main__":
    while True:
        user_input = input("You: ").strip()
        if user_input.lower() in ["quit", "exit", "q"]:
            break
        if not user_input:
            continue
        response = agent.input(user_input)
        print(f"Agent: {response}\n")
```

### `browser`
Agent with browser automation capabilities.

**Best for:**
- Web scraping
- Form automation
- UI testing
- Screenshot capture

**Example:**
```bash
co create scraper --template browser
```

**Includes:**
- `BrowserAutomation` class with full browser control
- Pre-configured browser context (headless=True)
- `image_result_formatter` and `ui_stream` plugins
- `max_iterations=200` for long-running automation

### `web-research`
Agent for web research and information gathering.

**Best for:**
- Research tasks
- Summarizing web content
- Multi-source fact checking

**Example:**
```bash
co create researcher --template web-research
```

### `custom`
AI-generated template from your description.

**Best for:**
- Specialized use cases
- Domain-specific agents
- Custom workflows

**Example:**
```bash
co init --template custom --description "An agent that monitors GitHub repos and sends Slack notifications"
```

**How it works:**
1. You provide a description of what you want to build
2. AI generates a custom template with appropriate tools
3. Template includes example code tailored to your use case

## Configuration Files

ConnectOnion creates several configuration files:

### `.env` (Project-Level)
Environment variables for your project:
```env
OPENAI_API_KEY=sk-xxx
ANTHROPIC_API_KEY=sk-xxx
# API keys for your agent
```

### `.co/config.toml` (Project-Level)
Project configuration:
```toml
[project]
name = "my-agent"
created = "2024-11-05T14:23:45"

[cli]
version = "1.9.6"
```

### `~/.co/` (Global)
Global configuration directory:
```
~/.co/
├── config.toml     # Global settings
├── keys.env        # Global API keys and agent address
├── keys/           # Ed25519 keypair for authentication
└── logs/           # Agent behavior logs
```

## Common Workflows

### First-Time Setup
```bash
# 1. Install ConnectOnion
pip install connectonion

# 2. Create your first project
co create my-first-agent

# 3. Follow interactive prompts
# The CLI will guide you through:
# - API key setup
# - Template selection
# - Configuration

# 4. Run your agent
cd my-first-agent
python agent.py
```

### Starting a New Project
```bash
# Quick start with defaults
co create my-project --yes

# Or with specific template
co create my-project --template coder
```

### Using Managed Keys
```bash
# 1. Authenticate once
co auth

# 2. Use co/ models in your agent (co/gemini-3.7-flash is the default)
# In agent.py:
agent = Agent(
    name="assistant",
    model="co/gemini-3.7-flash",  # Managed key
    tools=[...]
)

# 3. Check your usage
co status
```

### Browser Automation
```bash
# Drive a browser from the shell
co browser go_to example.com
co browser take_screenshot /tmp/shot.png
co browser do "find the cheapest plan and screenshot it"

# Or create a full browser automation project
co create scraper --template browser
```

## Tips & Best Practices

### Getting Help Quickly
```bash
# Quick overview - fastest way to remember commands
co

# Detailed help - see all options
co --help

# Command help - before running a command
co init --help
```

### Non-Interactive Mode
Use `--yes` for scripts and CI/CD:
```bash
# Skip all prompts
co init --yes --template minimal

# Provide everything via flags
co create bot --yes --template browser --ai --key $OPENAI_KEY
```

### Template Selection
- Start with `minimal` if you're new (includes file tools + browser)
- Use `coder` for coding tasks (bash, file editing, no browser)
- Use `browser` for dedicated browser automation workflows
- Use `web-research` for web research and data extraction
- Try `custom` for specialized needs (AI-generated)

### API Key Management
**Option 1: Interactive (Recommended)**
```bash
co create my-agent
# CLI will prompt for API key
```

**Option 2: Environment Variable**
```bash
export OPENAI_API_KEY=sk-xxx
co create my-agent --yes
```

**Option 3: Command Line**
```bash
co create my-agent --key sk-xxx
```

**Option 4: .env File**
```bash
# Create .env file manually
echo "OPENAI_API_KEY=sk-xxx" > .env
co init
```

## Troubleshooting

### Command Not Found
```bash
# Problem
bash: co: command not found

# Solution
pip install --upgrade connectonion
```

### Help Not Showing
```bash
# Try these variations
co --help
co -h
co help
co init --help
```

### Permission Errors
```bash
# Problem
Permission denied when creating files

# Solution
# Check directory permissions
ls -la

# Or use a different directory
mkdir ~/my-agents && cd ~/my-agents
co create my-agent
```

### Templates Not Working
```bash
# Get help for template options
co init --help

# Valid templates are:
co init --template minimal
co init --template coder
co init --template browser
co init --template web-research
co init --template custom --description "your description"
```

## Next Steps

- **Tutorials:** [Building Your First Agent](Tutorials-Building-Your-First-Agent)
- **Examples:** [Email Agent Example](Examples-Email-Agent-Example)
- **Guides:** [Deploy to Production](How-To-Deploy-To-Production)
- **Debugging:** [Interactive Debugging Guide](Tutorials-Interactive-Debugging-Guide)

## Resources

- **Docs:** [docs.connectonion.com](https://docs.connectonion.com)
- **GitHub:** [github.com/openonion/connectonion](https://github.com/openonion/connectonion)
- **Discord:** [Join community](https://discord.gg/4xfD9k8AUF)

---

**Pro tip:** Run `co` anytime you need a quick reminder of available commands!
