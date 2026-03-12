---
name: opencode-agents
description: Create and configure custom OpenCode agents for specialized tasks
license: MIT
compatibility: opencode
metadata:
  category: agents
  type: community
---

## What I do

I help you create and manage custom OpenCode agents:

- **Create custom agents** - Specialized agents for specific tasks
- **Configure agent modes** - Primary vs subagent setup
- **Set permissions** - Control what each agent can do
- **Define prompts** - Custom instructions and behavior
- **Built-in agents** - Understand build, plan, explore, general
- **Agent workflows** - When to use which agent

## When to use me

Load this skill when:

- **Creating custom agent** - "I need an agent for code review"
- **Understanding built-ins** - "What's the difference between build and plan?"
- **Switching agents** - "When should I use the explore agent?"
- **Agent permissions** - "Make a read-only agent for analysis"
- **Custom workflows** - "Create an agent that only handles documentation"

## Built-in Agents

### Primary Agents (Tab to switch)

| Agent | Mode | Tools | Best For |
|-------|------|-------|----------|
| **build** | primary | All | Full development work |
| **plan** | primary | Read-only | Analysis without changes |

### Subagents (@mention to invoke)

| Agent | Mode | Tools | Best For |
|-------|------|-------|----------|
| **general** | subagent | Full | Complex multi-step tasks |
| **explore** | subagent | Read-only | Quick codebase exploration |

### System Agents (Auto-invoked)

| Agent | Purpose |
|-------|---------|
| **compaction** | Summarizes long context |
| **title** | Generates session titles |
| **summary** | Creates session summaries |

## Creating Custom Agents

### Agent File Location

Create markdown files in:
- Project: `.opencode/agents/my-agent.md`
- Global: `~/.config/opencode/agents/my-agent.md`

### Basic Agent Template

```markdown
---
description: Short description for agent selection
mode: subagent
tools:
  write: false
  edit: false
  bash: false
---

Your instructions here. Be specific about:
- What this agent should do
- How it should behave
- What to avoid
- Expected output format
```

### Agent Configuration Options

```markdown
---
description: Code reviewer focused on security and best practices
mode: subagent
model: anthropic/claude-sonnet-4
temperature: 0.1
tools:
  write: false
  edit: false
  bash: true
permission:
  bash:
    "git *": "allow"
    "*": "deny"
color: "#FF6B6B"
---

You are a code reviewer. Focus on:
- Security vulnerabilities
- Performance issues
- Best practices
- Potential bugs

Provide constructive feedback without making changes.
```

## Common Agent Patterns

### Code Review Agent

`.opencode/agents/review.md`:
```markdown
---
description: Reviews code for security and best practices
mode: subagent
tools:
  write: false
  edit: false
  bash: true
permission:
  bash:
    "git *": "allow"
    "*": "deny"
---

Review code for:
- Security vulnerabilities (SQL injection, XSS, etc.)
- Performance bottlenecks
- Maintainability issues
- Test coverage gaps

Provide specific, actionable feedback.
```

### Documentation Agent

`.opencode/agents/docs.md`:
```markdown
---
description: Writes and maintains project documentation
mode: subagent
tools:
  bash: false
---

Create clear, comprehensive documentation:
- Explain what code does and why
- Include code examples
- Use proper markdown formatting
- Update existing docs when code changes
```

### Security Auditor

`.opencode/agents/security.md`:
```markdown
---
description: Performs security audits and finds vulnerabilities
mode: subagent
tools:
  write: false
  edit: false
---

Audit for security issues:
- Input validation
- Authentication flaws
- Data exposure
- Dependency vulnerabilities
- Configuration security

Report findings with severity levels.
```

### Testing Agent

`.opencode/agents/test.md`:
```markdown
---
description: Creates and reviews test cases
mode: subagent
tools:
  bash: true
---

Focus on testing:
- Edge cases and boundary conditions
- Error handling paths
- Integration scenarios
- Test coverage gaps

Use `npm test` or appropriate test command.
```

## Agent Modes

### Primary Agent
Main agents you interact with directly. Switch with Tab key.

```markdown
---
description: Main development agent with full access
mode: primary
tools:
  write: true
  edit: true
  bash: true
---
```

### Subagent
Specialized agents invoked via @mention.

```markdown
---
description: Specialized agent for specific tasks
mode: subagent
tools:
  write: false
---
```

### Hidden Agent
Not shown in UI, used programmatically.

```markdown
---
description: Internal processing agent
mode: subagent
hidden: true
---
```

## Advanced Configuration

### JSON Configuration (opencode.json)

```json
{
  "agent": {
    "review": {
      "mode": "subagent",
      "description": "Code reviewer",
      "model": "anthropic/claude-sonnet-4",
      "temperature": 0.1,
      "tools": {
        "write": false,
        "edit": false
      },
      "prompt": "You are a code reviewer..."
    },
    "docs": {
      "mode": "subagent",
      "description": "Documentation writer",
      "prompt": "{file:./prompts/docs.txt}"
    }
  }
}
```

### Temperature Control

Control creativity vs determinism:

```markdown
---
description: Creative brainstorming agent
mode: subagent
temperature: 0.8
---
```

- **0.0-0.2**: Very focused (analysis, planning)
- **0.3-0.5**: Balanced (general tasks)
- **0.6-1.0**: Creative (brainstorming)

### Model Selection

```markdown
---
description: Agent description
mode: subagent
model: anthropic/claude-opus-4
---
```

## Agent Workflows

### Switching Agents

**Keyboard:** Tab key cycles primary agents
**Mention:** Type @agent-name to invoke subagent
**Command:** `/switch` to change agent

### Common Workflows

**1. Plan → Build**
```
@plan "Analyze this codebase structure"
(Tab to switch to build)
"Implement the changes we discussed"
```

**2. Explore → General**
```
@explore "Find all API endpoints in this project"
@general "Create tests for these endpoints"
```

**3. Review → Build**
```
@review "Check this PR for security issues"
(Tab to build)
"Fix the security issues found"
```

## Best Practices

### 1. Clear Descriptions
Make descriptions specific so agents know when to use it:
```markdown
---
description: Reviews React components for accessibility issues
---
```

### 2. Appropriate Permissions
Start restrictive, open up as needed:
```markdown
---
tools:
  write: false  # Safe default
---
```

### 3. Specific Instructions
Tell the agent exactly what to do:
```markdown
Focus on:
1. Security first
2. Performance second
3. Maintainability third
```

### 4. Test Your Agents
```
@my-agent "Test this functionality"
```

## Troubleshooting

### Agent not showing up
1. Check file location: `.opencode/agents/` or `~/.config/opencode/agents/`
2. Verify frontmatter has `description`
3. Ensure file ends with `.md`
4. Check mode is valid: `primary`, `subagent`, or `all`

### Agent not switching
- Primary agents only: Must have `mode: primary`
- Use Tab key, not @mention
- Check if agent is disabled in config

### Subagent not responding to @mention
1. Verify `mode: subagent` (not `primary`)
2. Check description is clear
3. Ensure not set to `hidden: true`

### Wrong model being used
- Subagents inherit from invoking agent by default
- Explicitly set `model` in agent config
- Check global model settings

## Quick Reference

**Create agent:**
```bash
opencode agent create
```

**Basic template:**
```markdown
---
description: What this agent does
mode: subagent
tools:
  write: false
---

Your instructions
```

**Switch agent:** Tab key (primary) or @mention (subagent)

**List agents:** OpenCode shows available agents automatically
