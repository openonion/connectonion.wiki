# ConnectOnion Wiki - Agent CLI Harness & Python AI Agent Framework

**The agent CLI harness. CLI is all you need — plus a lightweight Python SDK for custom AI agents.**

ConnectOnion (`pip install connectonion`, CLI command `co`, Apache-2.0, Python 3.11+) is an open-source Agent CLI harness and Python AI agent framework. One `co` command line connects Claude Code, Codex, Cursor, or your own Python agent to Gmail, Outlook, Google Calendar, a persistent logged-in Chrome browser (`co browser`), chat apps, files, and local cross-session Markdown memory (`co rem`) — with zero MCP schema bloat.

## 🚀 Quick Links

### Getting Started
- **[Quick Start Guide](Quick-Start)** - Install `co` and run your first agent in 2 minutes
- **[CLI Reference](CLI-Reference)** - Complete `co` CLI command guide (`co browser`, `co outlook`, `co init`, `co auth`)
- **[Agent Core Concepts](Tutorials-Agent-Core-Concepts)** - How AI agents really work (complete tutorial)
- **[Building Your First Agent](Tutorials-Building-Your-First-Agent)** - Complete step-by-step tutorial
- **[Creating Custom Tools](Tutorials-Creating-Custom-Tools)** - Add capabilities to your agents

### Features & Guides
- **[Use Plugins](How-To-Use-Plugins)** - Reusable capabilities (`re_act`, `eval`, `image_result_formatter`, `auto_compact`)
- **[Use Managed Keys](How-To-Use-Managed-Keys)** - Use AI models with `$5` starter credit (`co auth`, default `co/gemini-3.7-flash`)
- **[Interactive Debugging Guide](Tutorials-Interactive-Debugging-Guide)** - Debug agents with `agent.auto_debug()`
- **[How to Use Auto-Debug](How-To-Use-Auto-Debug)** - Feature guide and examples
- **[Debug Agent Errors](How-To-Debug-Agent-Errors)** - Troubleshooting common issues
- **[Deploy to Production](How-To-Deploy-To-Production)** - Production deployment best practices

### Examples
- **[Email Agent Example](Examples-Email-Agent-Example)** - Search and send emails with AI
- **[Web Scraping Agent](Examples-Web-Scraping-Agent)** - Extract data from websites

### Reference
- **[FAQ](FAQ)** - Frequently asked questions
- **[Troubleshooting](Troubleshooting)** - Common errors and solutions

## 📖 What is ConnectOnion?

ConnectOnion helps you build AI agents that can:
- **Use tools** - Search, send emails, browse the web, run code
- **Make decisions** - Plan multi-step tasks and adapt to results
- **Debug easily** - Interactive debugging with `auto_debug()`
- **Scale simply** - From prototypes to production

### Get Started in 2 Minutes

```bash
# Install
pip install connectonion

# Create your agent
co create my-agent
cd my-agent

# Run it!
python agent.py
```

That's it! The CLI handles API key setup automatically.

## 🎯 Why ConnectOnion?

Most frameworks give you a way to call LLMs. ConnectOnion gives you everything around it — so you only write prompt and tools.

**Keep Simple Things Simple**
- 2-line agent creation: `Agent("name").input("task")`
- Functions become tools automatically — no schema writing, no interface wiring
- No complex configuration files

**Make Complicated Things Possible**
- Interactive debugging with `auto_debug()`
- Behavior tracking and automatic logging
- Trust policies for multi-agent security
- Plugin system with Claude Code-equivalent capabilities

### What Other Frameworks Don't Have

**Built-in AI Programmer** — Run `co ai` to get an AI coding assistant that deeply understands ConnectOnion. It's built *with* ConnectOnion and fully open-source.

**Built-in Frontend & Backend** — Other frameworks: write agent → build FastAPI → build React frontend → wire APIs → deploy. ConnectOnion: write prompt and tools → deploy. Frontend at [chat.openonion.ai](https://chat.openonion.ai), all open-source.

**Ready-to-Use Tool Ecosystem** — `bash`, `Shell`, `FileTools`, `BrowserAutomation`, `Gmail`, `Outlook`, `GoogleCalendar`, `Memory`, `TodoList` — import and use. Need to customize? `co copy Gmail` copies the source into your project.

**Built-in Approval System** — Dangerous operations automatically trigger approval. Plugin-based: turn it off, customize it, or replace it.

**Skills System & CLI Harness** — Connect Claude Code, Codex, and Cursor with `co skills link`, audit CLI help legibility with `co audit`, drive a persistent logged-in Chrome browser with `co browser`, manage mail with `co gmail` / `co outlook`, and maintain local source-linked Markdown memory across sessions with `co rem`. Auto-discovers `.claude/skills/` with zero conversion needed.

**Claude Code-Equivalent Plugins** — `auto_compact` (context compression), `subagents` (sub-agent spawning), `ulw` (autonomous work mode), `tool_approval` (web approval UI) — these mirror Claude Code's internal capabilities, open to any agent.

**Multi-Agent Trust System** — Trust decisions happen before LLM involvement — zero token cost for 90% of cases. Three presets: `open` (dev), `careful` (staging), `strict` (production).

## 📚 Learning Path

**1. Beginner** (Start here!)
1. [Quick Start Guide](Quick-Start) - 5 minutes
2. [Building Your First Agent](Tutorials-Building-Your-First-Agent) - 15 minutes
3. [Email Agent Example](Examples-Email-Agent-Example) - Working code to study

**2. Intermediate**
1. [Creating Custom Tools](Tutorials-Creating-Custom-Tools)
2. [Interactive Debugging Guide](Tutorials-Interactive-Debugging-Guide)
3. [Debug Agent Errors](How-To-Debug-Agent-Errors)

**3. Advanced**
1. [Deploy to Production](How-To-Deploy-To-Production)
2. [Web Scraping Agent](Examples-Web-Scraping-Agent)
3. [Official Documentation](https://docs.connectonion.com) - Full API reference

## 🔗 Official Resources

- **Documentation**: [docs.connectonion.com](https://docs.connectonion.com)
- **GitHub**: [github.com/openonion/connectonion](https://github.com/openonion/connectonion)
- **PyPI**: [pypi.org/project/connectonion](https://pypi.org/project/connectonion)
- **Discord**: [Join our community](https://discord.gg/4xfD9k8AUF)

## 🆘 Need Help?

- Check the [FAQ](FAQ) for common questions
- Browse [Troubleshooting](Troubleshooting) for error solutions
- Ask in [GitHub Discussions](https://github.com/openonion/connectonion/discussions)
- Join our [Discord community](https://discord.gg/4xfD9k8AUF)

## 📝 Contributing

Found an error? Want to add a tutorial?
- View and browse pages on the [GitHub Wiki](https://github.com/openonion/connectonion/wiki)
- Open an [issue](https://github.com/openonion/connectonion/issues)
- Join the discussion on [Discord](https://discord.gg/4xfD9k8AUF)

---

**Ready to build your first AI agent?** → Start with the [Quick Start Guide](Quick-Start)
