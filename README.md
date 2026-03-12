# opencode-agents

Create and configure custom OpenCode agents for specialized tasks.

## Overview

`opencode-agents` is an OpenCode skill that helps you understand built-in agents and create custom agents for specific workflows. Agents are specialized AI assistants that can be configured with custom prompts, models, and tool access.

## Installation

### Global Installation (Recommended)

The skill is automatically available globally when symlinked to your OpenCode configuration:

```bash
# The skill should be symlinked to:
~/.config/opencode/skills/opencode-agents -> ~/dev/opencode-agents/
```

### Manual Installation

```bash
# Clone the repository
git clone https://github.com/NjengaFelix/opencode-agents.git

# Create symlink for global access
ln -s $(pwd)/opencode-agents ~/.config/opencode/skills/opencode-agents
```

## Usage

Simply ask OpenCode to load the skill:

```
Load opencode-agents
```

Or reference it when asking for help:

```
Create a code review agent for this project
```

## What This Skill Covers

### 🤖 Built-in Agents
- **build** - Primary agent with full access (default)
- **plan** - Read-only agent for analysis
- **general** - Subagent for complex tasks
- **explore** - Fast read-only exploration

### 🛠️ Custom Agent Creation
- Agent modes (primary vs subagent)
- Tool configuration
- Permission setup
- Custom prompts
- Temperature control

### 📋 Common Agent Patterns
- Code reviewer
- Documentation writer
- Security auditor
- Testing specialist

## Quick Examples

### Create a Code Review Agent

Create `.opencode/agents/review.md`:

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
- Security vulnerabilities
- Performance bottlenecks
- Maintainability issues
- Test coverage gaps

Provide specific, actionable feedback.
```

### Built-in Agent Overview

| Agent | Mode | Tools | Best For |
|-------|------|-------|----------|
| **build** | primary | All | Full development work |
| **plan** | primary | Read-only | Analysis without changes |
| **general** | subagent | Full | Complex multi-step tasks |
| **explore** | subagent | Read-only | Quick codebase exploration |

## Directory Structure

```
opencode-agents/
├── SKILL.md          # Main skill definition
├── README.md         # This file
└── .git/            # Git repository
```

## Development

The skill is developed in `~/dev/opencode-agents/` and symlinked to `~/.config/opencode/skills/` for global availability.

### Making Changes

1. Edit `SKILL.md` in `~/dev/opencode-agents/`
2. Changes are immediately available (symlink is live)
3. Commit your changes:
   ```bash
   cd ~/dev/opencode-agents
   git add .
   git commit -m "Your commit message"
   git push origin main
   ```

## Use Cases

- **Code Review** - Create agents that review without editing
- **Documentation** - Agents focused on writing and maintaining docs
- **Security Auditing** - Specialized security review agents
- **Testing** - Agents that create and review test cases
- **Analysis** - Read-only agents for code exploration
- **Custom Workflows** - Task-specific agents for your team

## Switching Between Agents

### Primary Agents (Tab Key)
Press **Tab** to cycle between primary agents (build, plan, etc.)

### Subagents (@mention)
Type `@agent-name` to invoke a subagent:

```
@review "Check this function for security issues"
@explore "Find all API endpoints in this project"
```

## Best Practices

1. **Clear Descriptions** - Make agent descriptions specific
2. **Appropriate Permissions** - Start restrictive
3. **Specific Instructions** - Tell agents exactly what to do
4. **Test Your Agents** - Verify they work as expected
5. **Document Purpose** - Explain when to use each agent

## Agent Configuration Options

```markdown
---
description: What this agent does
mode: subagent | primary
model: anthropic/claude-sonnet-4
temperature: 0.1 - 1.0
tools:
  write: true | false
  edit: true | false
  bash: true | false
permission:
  bash:
    "pattern": "allow" | "ask" | "deny"
color: "#FF6B6B" | "primary" | "accent"
hidden: true | false
---
```

## Related Skills

- **opencode-init** - Main initialization skill
- **opencode-permissions** - Security and permissions
- **opencode-mcp** - MCP server configuration
- **opencode-models** - Model selection and optimization

## Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Support

- **OpenCode Docs**: https://opencode.ai/docs
- **Discord**: https://opencode.ai/discord
- **Issues**: https://github.com/NjengaFelix/opencode-agents/issues

## License

MIT License - See [SKILL.md](SKILL.md) for details

---

**Built with ❤️ for the OpenCode community**
