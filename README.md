# Claude Code Skills

A collection of reusable skills for [Claude Code](https://claude.ai/claude-code).

## What are Skills?

Skills are reusable instruction sets that Claude Code can invoke to perform specific tasks. Each skill lives in its own directory with a `SKILL.md` file that defines:

- **Purpose**: What the skill does
- **Inputs**: What information it needs
- **Process**: Step-by-step instructions
- **Outputs**: What it produces

## Usage

### Option 1: Copy to your project

Copy any skill directory into your project's `skills/` folder, then reference it in your `CLAUDE.md`:

```markdown
## Skills
- **[Skill Name]**: Use skill at `./skills/[skill-name]/SKILL.md` for [description].
```

### Option 2: Reference directly

Point Claude Code to this repo or a local clone:

```markdown
## Skills
- **[Skill Name]**: Use skill at `~/path/to/public-skills/[skill-name]/SKILL.md`
```

## Available Skills

| Skill | Description |
|-------|-------------|
| *Coming soon* | Skills will be added here |

## Skill Template

To create a new skill, use this structure:

```
skill-name/
├── SKILL.md      # Main skill instructions
├── examples/     # Example inputs/outputs (optional)
└── templates/    # Templates used by the skill (optional)
```

## Contributing

Feel free to submit PRs with new skills or improvements to existing ones.

## License

MIT
