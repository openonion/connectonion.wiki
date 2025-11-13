# How To Use Plugins

Learn how to package reusable capabilities with plugins and use them across multiple agents.

## What You'll Learn

- What plugins are and when to use them
- How to create simple plugins
- How to use plugins across multiple agents
- Real examples: reflection and todo tracking

## Prerequisites

- Basic understanding of ConnectOnion agents
- Familiarity with the [event system](How-To-Use-Events.md)

## What is a Plugin?

**A plugin is a list of event handlers that you can reuse across multiple agents.**

Think of it like this:
- **on_events**: Custom one-off hooks for this specific agent
- **plugins**: Reusable capabilities you use across many agents

```python
# on_events - one event list (custom for this agent)
on_events=[after_llm(handler1), after_tool(handler2)]

# plugins - list of event lists (reusable)
plugins=[reflection, logger]
```

## Built-in Plugins

ConnectOnion provides ready-to-use plugins in `useful_plugins`:

### Reflection Plugin

Generates insights after each tool execution:

```python
from connectonion import Agent
from connectonion.useful_plugins import reflection

agent = Agent("assistant", tools=[search], plugins=[reflection])

agent.input("Search for Python")
# 💭 We learned that Python is a popular high-level programming language...
```

### ReAct Plugin

Uses ReAct-style reasoning to plan next steps:

```python
from connectonion import Agent
from connectonion.useful_plugins import react

agent = Agent("assistant", tools=[search], plugins=[react])

agent.input("Search for Python and explain it")
# 🤔 We learned Python is widely used. We should next explain its key features...
```

### Image Result Formatter Plugin

Converts base64 image results to proper image messages for vision models:

```python
from connectonion import Agent
from connectonion.useful_plugins import image_result_formatter

agent = Agent("assistant", tools=[take_screenshot], plugins=[image_result_formatter])

agent.input("Take a screenshot and describe what you see")
# 🖼️  Formatted tool result as image (image/png)
# Now the LLM can see the actual image, not just base64 text!
```

**When to use:** Tools that return screenshots, generated images, or any visual data as base64.

**Supported formats:** PNG, JPEG, WebP, GIF

### Using Multiple Built-in Plugins

```python
from connectonion import Agent
from connectonion.useful_plugins import reflection, react, image_result_formatter

agent = Agent(
    name="visual_researcher",
    tools=[take_screenshot, search, analyze],
    plugins=[image_result_formatter, reflection, react]
)

# Get image formatting + reflection + reasoning!
```

## Step 1: Create Your First Plugin

A plugin is just a list of event handlers:

```python
from connectonion import Agent, after_llm

def log_llm(agent):
    trace = agent.current_session['trace'][-1]
    if trace['type'] == 'llm_call':
        print(f"💬 {trace['model']}: {trace['duration_ms']:.0f}ms")

# This is a plugin - just a list!
simple_logger = [after_llm(log_llm)]

# Use it
agent = Agent("assistant", tools=[search], plugins=[simple_logger])

agent.input("Search for Python")
# Output: 💬 gpt-4o-mini: 234ms
```

**That's it!** Your first plugin.

## Step 2: Reuse Plugins Across Agents

The power of plugins is reusability:

```python
# Define once
logger = [after_llm(log_llm)]

# Use in multiple agents
researcher = Agent("researcher", tools=[search], plugins=[logger])
writer = Agent("writer", tools=[generate], plugins=[logger])
analyst = Agent("analyst", tools=[calculate], plugins=[logger])

# All three agents now have logging!
```

## Step 3: Combine Multiple Plugins

Use multiple plugins together:

```python
from connectonion import after_llm, after_tool

# Plugin 1: Log LLM calls
def log_llm(agent):
    trace = agent.current_session['trace'][-1]
    if trace['type'] == 'llm_call':
        print(f"💬 LLM: {trace['duration_ms']:.0f}ms")

logger = [after_llm(log_llm)]

# Plugin 2: Log tool calls
def log_tool(agent):
    trace = agent.current_session['trace'][-1]
    if trace['type'] == 'tool_execution':
        print(f"🔧 Tool: {trace['tool_name']}")

tool_logger = [after_tool(log_tool)]

# Use both plugins
agent = Agent(
    "assistant",
    tools=[search, calculate],
    plugins=[logger, tool_logger]  # List of plugins
)
```

## Real Example: Reflection Plugin

Add thinking after each tool use:

```python
from connectonion import Agent, after_tool, llm_do

def add_reflection(agent):
    """Add reflection after each tool execution"""
    trace = agent.current_session['trace'][-1]

    if trace['type'] == 'tool_execution' and trace['status'] == 'success':
        result = trace['result']

        # Generate reflection with llm_do
        reflection = llm_do(
            f"Result: {result[:200]}\n\nWhat did we learn?",
            system_prompt="Be concise.",
            temperature=0.3
        )

        # Add to conversation
        agent.current_session['messages'].append({
            'role': 'assistant',
            'content': f"🤔 {reflection}"
        })

        print(f"💭 {reflection}")

# Create the plugin
reflection = [after_tool(add_reflection)]

# Use it
agent = Agent("researcher", tools=[search, analyze], plugins=[reflection])

agent.input("Search for AI trends")
# Output:
# 💭 We learned that AI is growing rapidly. We should analyze the data next.
```

## Real Example: Todo Tracking Plugin

Track what the agent needs to do:

```python
from connectonion import Agent, after_user_input, after_tool, llm_do
from pydantic import BaseModel
from typing import List

class TodoList(BaseModel):
    tasks: List[str]

# Store todos
todos = []

def create_todos(agent):
    """Break user input into todos"""
    prompt = agent.current_session['user_prompt']

    todo_list = llm_do(
        f"Break this into 3-5 steps:\n{prompt}",
        output=TodoList,
        temperature=0.2
    )

    todos.clear()
    todos.extend(todo_list.tasks)

    print("📝 Todos:")
    for i, task in enumerate(todos, 1):
        print(f"  {i}. {task}")

def check_todos(agent):
    """Check if tool result completes any todo"""
    trace = agent.current_session['trace'][-1]

    if trace['type'] == 'tool_execution' and trace['status'] == 'success':
        result = trace['result']

        for task in todos:
            check = llm_do(
                f"Todo: {task}\nResult: {result[:200]}\n\nDone? (yes/no)",
                temperature=0
            )

            if 'yes' in check.lower():
                print(f"✅ {task}")

# Create the plugin
todo = [after_user_input(create_todos), after_tool(check_todos)]

# Use it
agent = Agent("assistant", tools=[search, analyze], plugins=[todo])

agent.input("Research Python and summarize findings")
# Output:
# 📝 Todos:
#   1. Search for Python
#   2. Analyze results
#   3. Summarize findings
# ✅ Search for Python
```

## Combining Plugins with on_events

You can use both together:

```python
from datetime import datetime

# Reusable plugin
reflection = [after_tool(add_reflection)]

# Custom event for this agent only
def add_timestamp(agent):
    agent.current_session['messages'].append({
        'role': 'system',
        'content': f'Time: {datetime.now()}'
    })

# Use both
agent = Agent(
    "assistant",
    tools=[search],
    plugins=[reflection],                  # Reusable
    on_events=[after_llm(add_timestamp)]   # Custom
)
```

## Common Patterns

### Pattern 1: Simple Plugin (Just a List)

```python
# Define it
logger = [after_llm(log_llm)]

# Use it
agent = Agent("assistant", plugins=[logger])
```

### Pattern 2: Multi-Event Plugin

```python
# Plugin with multiple event handlers
comprehensive_logger = [
    after_llm(log_llm),
    after_tool(log_tool),
    on_error(log_error)
]

agent = Agent("assistant", plugins=[comprehensive_logger])
```

### Pattern 3: Plugin Collection

```python
# Group related plugins
monitoring_plugins = [logger, performance_tracker]
reasoning_plugins = [reflection, todo]

# Use based on agent type
researcher = Agent("researcher", plugins=reasoning_plugins)
monitor = Agent("monitor", plugins=monitoring_plugins)
```

## Troubleshooting

### Plugin Not Firing

**Problem**: Plugin events don't run

**Solution**: Check that you're passing a list of plugins:
```python
# ❌ Wrong - passing the plugin directly
agent = Agent("assistant", plugins=reflection)

# ✅ Correct - plugins is a list of plugins
agent = Agent("assistant", plugins=[reflection])
```

### Events Fire Too Many Times

**Problem**: Events fire more than expected

**Solution**: Remember the event lifecycle:
- `after_user_input`: Once per turn
- `after_llm`: Multiple times per turn (every LLM call)
- `after_tool`: Multiple times per turn (every tool call)

## When to Use Plugins

**Use plugins when:**
- ✅ You want to reuse capabilities across agents
- ✅ You're packaging related event handlers together
- ✅ You want to share functionality with others

**Use on_events when:**
- ✅ You need custom logic for this specific agent
- ✅ It's a one-off requirement
- ✅ It doesn't need to be reused

## Next Steps

- Learn more about the [Event System](How-To-Use-Events.md)
- Use `llm_do` in plugins for [one-shot LLM calls](How-To-Use-llm_do.md)
- Build complex agents with [tools](How-To-Create-Tools.md)
- Debug plugins with [@xray](How-To-Use-Auto-Debug.md)

## See Also

- [Event System Documentation](How-To-Use-Events.md)
- [Building Your First Agent Tutorial](Tutorials-Building-Your-First-Agent.md)
- [Tools Guide](How-To-Create-Tools.md)
