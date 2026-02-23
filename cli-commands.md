# OpenClaw CLI Commands

## Installation
```bash
npm install -g openclaw
```

## Basic Commands
```bash
# Initialize new project
openclaw init my-project

# Run an agent
openclaw run agent-name

# List available agents
openclaw agents list

# View logs
openclaw logs

# Check status
openclaw status
```

## Configuration
```bash
# Set API key
openclaw config set api_key YOUR_KEY

# View config
openclaw config list
```

## Agent Management
```bash
# Create new agent
openclaw agent create my-agent

# Edit agent
openclaw agent edit my-agent

# Delete agent
openclaw agent delete my-agent
```

## Debugging
```bash
# Verbose mode
openclaw run agent-name --verbose

# Dry run (no actual actions)
openclaw run agent-name --dry-run
```
