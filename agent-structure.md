# Agent Structure

## File Structure
```
agents/
└── my-agent/
    ├── config.yaml      # Agent configuration
    ├── system.md       # System prompt
    ├── inputs.md       # Input schema
    └── outputs.md      # Output schema
```

## config.yaml Example
```yaml
name: my-agent
description: What this agent does

model: minimax/MiniMax-M2.5

system_prompt: |
  You are... (see system.md)

inputs:
  query: string
  limit: number

tools:
  - web_search
  - web_fetch

output:
  format: json
  path: ./output.json
```

## System Prompt Best Practices

### Do
- Be specific about role
- Include examples
- Define output format clearly
- List tools available

### Don't
- Be too long (lose focus)
- Use conflicting instructions
- Forget edge cases

## Input Variables
Reference in prompts with: `{{variable_name}}`

## Output Format
```yaml
output:
  format: json    # json, csv, markdown
  path: ./file.json
  append: false   # append or overwrite
```
