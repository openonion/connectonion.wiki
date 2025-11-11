# CLI Reference: Complete Command Guide

The ConnectOnion CLI (`co`) provides everything you need to create, manage, and deploy AI agents. This guide covers all commands, options, and help features.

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
co init --template playwright

# Skip all prompts, use defaults
co init --yes

# Provide API key directly
co init --ai --key sk-xxx

# Generate custom template from description
co init --template custom --description "An agent that monitors GitHub repos"
```

**Options:**
- `--template, -t NAME` - Template to use: minimal, playwright, custom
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
co create my-agent --template playwright

# Skip prompts
co create my-agent --yes

# With API key
co create email-bot --ai --key sk-xxx
```

**Options:**
- `name` - Project name (positional argument)
- `--template, -t NAME` - Template: minimal, playwright, custom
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
- You want to use managed LLM keys (no need to provide your own API keys)
- You want to use `co/` models like `co/gpt-4o-mini`, `co/claude-sonnet-4`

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

**Learn more:** [docs.connectonion.com/cli/status](https://docs.connectonion.com/cli/status)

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

**Learn more:** [docs.connectonion.com/cli/reset](https://docs.connectonion.com/cli/reset)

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
│ Version        ✓ 0.0.7                   │
│ Python         ✓ 3.11.5                  │
│ Environment    ✓ Virtual environment     │
│ Command        ✓ /Users/you/venv/bin/co  │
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

**Learn more:** [docs.connectonion.com/cli/doctor](https://docs.connectonion.com/cli/doctor)

---

### `co browser` - Execute Browser Automation

Execute browser automation commands using natural language.

**Usage:**
```bash
co browser "COMMAND"
co -b "COMMAND"        # Shortcut
```

**Examples:**
```bash
# Take a screenshot
co browser "screenshot localhost:3000"
co -b "screenshot localhost:3000"

# Click on elements
co browser "click on login button"

# Fill forms
co -b "fill form with test data"
```

**Learn more:** [docs.connectonion.com/cli/browser](https://docs.connectonion.com/cli/browser)

---

## Global Options

These options work with any command:

- `--help, -h` - Show help message
- `--version` - Show version number
- `--browser, -b CMD` - Quick browser command (shortcut for `co browser`)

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

### `playwright`
Agent with browser automation capabilities.

**Best for:**
- Web scraping
- Form automation
- UI testing
- Screenshot capture

**Example:**
```bash
co create scraper --template playwright
```

**Includes:**
- Playwright browser automation tools
- Pre-configured browser context
- Common web interaction patterns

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
version = "1.0.0"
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
co create my-project --template playwright
```

### Using Managed Keys
```bash
# 1. Authenticate once
co auth

# 2. Use co/ models in your agent
# In agent.py:
agent = Agent(
    name="assistant",
    model="co/gpt-4o-mini",  # Managed key
    tools=[...]
)

# 3. Check your usage
co status
```

### Browser Automation
```bash
# Quick screenshot
co -b "screenshot https://example.com"

# Or create a full browser automation project
co create scraper --template playwright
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
co create bot --yes --template playwright --ai --key $OPENAI_KEY
```

### Template Selection
- Start with `minimal` if you're new
- Use `playwright` for web automation
- Try `custom` for specialized needs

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
co init --template playwright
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
