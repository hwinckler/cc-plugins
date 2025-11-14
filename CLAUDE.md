# CLAUDE.md - AI Assistant Development Guide

This file provides comprehensive guidance for AI assistants working on the cc-plugins repository.

## Repository Overview

**Project:** Claude Code Plugins Marketplace
**Maintainer:** Henrique Winckler (@hwinckler)
**Purpose:** A curated collection of Claude Code plugins to enhance development workflows
**License:** MIT

This repository serves as a **plugin marketplace** for Claude Code, enabling users to discover, install, and manage custom Claude Code extensions.

## Repository Structure

```
cc-plugins/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace configuration and plugin registry
├── plugins/
│   ├── hello-world/              # Example plugin demonstrating basic structure
│   │   ├── plugin.json           # Plugin manifest
│   │   └── commands/
│   │       └── hello.md          # Slash command implementation
│   └── lecom-git-commit/         # LECOM git commit automation plugin
│       ├── plugin.json           # Plugin manifest
│       ├── commands/
│       │   └── commit.md         # Slash command implementation
│       └── agents/
│           └── commit-agent.md   # Agent implementation
├── README.md                     # User-facing documentation
└── CLAUDE.md                     # This file - AI assistant guide
```

## Key Files and Their Purposes

### `.claude-plugin/marketplace.json`
- **Purpose:** Central marketplace configuration file
- **Contains:** Marketplace metadata and plugin registry
- **Structure:**
  ```json
  {
    "name": "cc-plugins",
    "owner": { "name": "...", "email": "..." },
    "metadata": {
      "description": "...",
      "version": "1.0.0",
      "pluginRoot": "./plugins"
    },
    "plugins": [
      {
        "name": "plugin-name",
        "source": "./plugins/plugin-name",
        "description": "...",
        "version": "1.0.0",
        "author": { "name": "..." },
        "keywords": [...],
        "category": "examples|productivity|..."
      }
    ]
  }
  ```
- **When to modify:** When adding/removing plugins or updating marketplace metadata

### `plugins/*/plugin.json`
- **Purpose:** Individual plugin manifest
- **Required fields:** name, version, description, author, keywords, license
- **Optional fields:** commands, agents, hooks
- **Structure:**
  ```json
  {
    "name": "plugin-name",
    "version": "1.0.0",
    "description": "Brief description",
    "author": {
      "name": "Author Name",
      "email": "[email protected]"
    },
    "keywords": ["tag1", "tag2"],
    "license": "MIT",
    "commands": "./commands/",
    "agents": "./agents/"
  }
  ```

### `plugins/*/commands/*.md`
- **Purpose:** Slash command implementations
- **Format:** Markdown files containing command prompts
- **Naming:** File name becomes the command name (e.g., `hello.md` → `/hello`)
- **Content:** Instructions for Claude on how to execute the command

### `plugins/*/agents/*.md`
- **Purpose:** Agent implementations for natural language triggers
- **Format:** Markdown files containing agent prompts and behavior specs
- **Naming:** File name becomes the agent name (e.g., `commit-agent.md`)
- **Content:** Detailed agent behavior, rules, and examples

## Development Workflows

### Adding a New Plugin

1. **Create plugin directory structure:**
   ```bash
   mkdir -p plugins/your-plugin-name/{commands,agents,hooks}
   ```

2. **Create `plugin.json` manifest:**
   - Use existing plugins as templates
   - Include all required fields
   - Set appropriate version (1.0.0 for new plugins)
   - Choose appropriate category

3. **Implement functionality:**
   - Add commands in `commands/*.md` (slash command prompts)
   - Add agents in `agents/*.md` (agent behavior definitions)
   - Add hooks in `hooks/*` (if needed)

4. **Register in marketplace:**
   - Edit `.claude-plugin/marketplace.json`
   - Add plugin entry to `plugins` array
   - Ensure source path is correct

5. **Update documentation:**
   - Add plugin description to README.md
   - Include usage examples
   - Document any special requirements

6. **Test the plugin:**
   - Test locally by adding marketplace
   - Install and test all commands/agents
   - Verify behavior matches documentation

### Updating an Existing Plugin

1. **Modify plugin files** as needed
2. **Update version** in `plugin.json` (follow semantic versioning)
3. **Update version** in `.claude-plugin/marketplace.json`
4. **Update README.md** if behavior or usage changed
5. **Test changes** thoroughly
6. **Commit and push** changes

### Plugin Categories

Use consistent categories across the marketplace:
- `examples` - Demo and tutorial plugins
- `productivity` - Tools that enhance developer productivity
- `git` - Git workflow automation
- `testing` - Testing and quality assurance tools
- `documentation` - Documentation generation and maintenance

## Code Conventions and Standards

### General Guidelines

1. **File Organization:**
   - Keep each plugin self-contained in its directory
   - Use consistent naming: lowercase with hyphens
   - Group related functionality within plugins

2. **Documentation:**
   - All plugins must have clear descriptions
   - Commands must document usage and examples
   - Agents must specify their trigger patterns

3. **Versioning:**
   - Follow semantic versioning (MAJOR.MINOR.PATCH)
   - Update version in both `plugin.json` and `marketplace.json`
   - Start new plugins at 1.0.0

4. **Licensing:**
   - Default to MIT license
   - Individual plugins may specify different licenses
   - Document license in `plugin.json`

### LECOM-Specific Conventions

The `lecom-git-commit` plugin follows LECOM company standards:

1. **Commit Message Format:**
   - Pattern: `[CARD-ID] Description`
   - Description in Portuguese
   - Start with action words: "Implementação", "Correção", "Refatoração", "Adição", "Remoção", "Atualização"
   - Keep concise (1-2 sentences)
   - Focus on WHAT, not HOW

2. **CARD-ID Extraction:**
   - Supported branch patterns:
     - `topic/PLT-8042` → Extract `PLT-8042`
     - `feature/PLT-8042` → Extract `PLT-8042`
     - `bugfix/PLT-8042` → Extract `PLT-8042`
     - `hotfix/PLT-8042` → Extract `PLT-8042`
   - Manual override via command argument

3. **Important Rules:**
   - NEVER include Claude authorship or co-author tags
   - NEVER use emojis in commit messages
   - DO NOT commit sensitive files (.env, credentials.json, etc.)
   - Warn if trying to commit secrets
   - Don't create empty commits

### Command Implementation Best Practices

1. **Clear Instructions:**
   - Provide explicit step-by-step instructions
   - Include expected behavior and edge cases
   - Document all parameters and options

2. **Error Handling:**
   - Specify what to do when things fail
   - Define fallback behaviors
   - Include user-friendly error messages

3. **Examples:**
   - Include usage examples
   - Show expected output
   - Cover common scenarios

### Agent Implementation Best Practices

1. **Trigger Patterns:**
   - Document natural language triggers
   - Show multiple phrasings
   - Support both English and Portuguese (if applicable)

2. **Behavior Specification:**
   - Define clear steps for agent to follow
   - Include decision logic and conditions
   - Specify what to do in edge cases

3. **Context Awareness:**
   - Use git commands to gather context
   - Analyze current state before acting
   - Verify changes after completion

## Testing Guidelines

### Before Committing

1. **Local Testing:**
   - Add marketplace locally: `/plugin marketplace add ~/path/to/cc-plugins`
   - Install plugin: `/plugin install plugin-name@cc-plugins`
   - Test all commands and agents
   - Verify behavior matches documentation

2. **Edge Case Testing:**
   - Test with missing parameters
   - Test with invalid inputs
   - Test in various git states
   - Test branch name patterns (for git plugins)

3. **Documentation Review:**
   - Verify README.md is up-to-date
   - Check all examples work as documented
   - Ensure version numbers are consistent

### Quality Checklist

- [ ] Plugin directory structure is correct
- [ ] `plugin.json` has all required fields
- [ ] Plugin is registered in `.claude-plugin/marketplace.json`
- [ ] Version numbers match in both files
- [ ] README.md documents the plugin
- [ ] Commands work as expected
- [ ] Agents trigger correctly
- [ ] No sensitive data in files
- [ ] License is specified
- [ ] Keywords are relevant

## Common Tasks for AI Assistants

### Task: Add a New Plugin

1. Ask user for plugin requirements (name, purpose, functionality)
2. Create plugin directory structure
3. Write `plugin.json` with appropriate metadata
4. Implement commands/agents based on requirements
5. Register plugin in marketplace.json
6. Update README.md with plugin documentation
7. Test locally if possible
8. Commit with descriptive message

### Task: Update Plugin Version

1. Identify what changed
2. Determine version bump type (major/minor/patch)
3. Update version in `plugin.json`
4. Update version in `.claude-plugin/marketplace.json`
5. Update README.md if needed
6. Commit with version bump message

### Task: Debug Plugin Issue

1. Read the plugin's `plugin.json` and implementation files
2. Check marketplace registration in `.claude-plugin/marketplace.json`
3. Verify file paths and structure
4. Review command/agent implementation
5. Test locally if possible
6. Propose fixes based on findings

### Task: Improve Documentation

1. Read existing README.md and plugin files
2. Identify gaps or unclear sections
3. Add missing examples
4. Clarify usage instructions
5. Ensure consistency across all docs
6. Update this CLAUDE.md if development practices change

## Git Workflow

### Branch Strategy

- **Main branch:** `main` (or default branch)
- **Feature branches:** Use descriptive names like `add-plugin-name` or `fix-marketplace-config`
- **LECOM branches:** Follow pattern `topic/CARD-ID`, `feature/CARD-ID`, etc.

### Commit Messages

**For General Changes:**
- Use clear, descriptive messages
- Format: `<verb> <what>` (e.g., "Add hello-world plugin", "Update marketplace.json")
- Use present tense

**For LECOM Context:**
- Follow LECOM standards: `[CARD-ID] Description`
- Use Portuguese for description
- Follow action words convention

### Pull Request Guidelines

1. Ensure all tests pass
2. Update documentation
3. Reference related issues
4. Provide clear description of changes
5. Include testing steps

## Plugin Design Patterns

### Simple Command Pattern (hello-world)

**Use when:**
- Plugin provides single straightforward functionality
- No complex logic needed
- Direct command → action mapping

**Structure:**
```
plugin/
├── plugin.json
└── commands/
    └── command-name.md
```

### Command + Agent Pattern (lecom-git-commit)

**Use when:**
- Want both explicit command and natural language triggers
- Complex workflow with multiple steps
- Context-aware behavior needed

**Structure:**
```
plugin/
├── plugin.json
├── commands/
│   └── command-name.md
└── agents/
    └── agent-name.md
```

### Multi-Command Pattern

**Use when:**
- Plugin provides multiple related commands
- Shared context or configuration
- Suite of tools under one plugin

**Structure:**
```
plugin/
├── plugin.json
└── commands/
    ├── command1.md
    ├── command2.md
    └── command3.md
```

## Marketplace Configuration

### Adding Plugin to Marketplace

The marketplace.json entry must include:
```json
{
  "name": "unique-plugin-name",
  "source": "./plugins/unique-plugin-name",
  "description": "Brief, clear description",
  "version": "1.0.0",
  "author": {
    "name": "Author Name"
  },
  "keywords": ["relevant", "searchable", "tags"],
  "category": "appropriate-category"
}
```

### Marketplace Best Practices

1. **Naming:** Use lowercase with hyphens (kebab-case)
2. **Descriptions:** Keep under 100 characters, be specific
3. **Keywords:** Add 3-5 relevant, searchable terms
4. **Categories:** Use existing categories when possible
5. **Versions:** Keep synchronized with plugin.json

## External Resources

- [Claude Code Plugin Documentation](https://docs.claude.com/en/docs/claude-code/plugins)
- [Plugin Marketplaces Guide](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces)
- [Plugins Reference](https://docs.claude.com/en/docs/claude-code/plugins-reference)

## Troubleshooting

### Common Issues

**Plugin not appearing after installation:**
- Check marketplace.json registration
- Verify source path is correct
- Ensure plugin.json is valid JSON
- Update marketplace: `/plugin marketplace update cc-plugins`

**Command not working:**
- Verify command file exists in commands/ directory
- Check file naming matches command name
- Ensure plugin.json references commands directory
- Reinstall plugin

**Agent not triggering:**
- Check agent file exists in agents/ directory
- Verify plugin.json references agents directory
- Review trigger patterns in agent documentation
- Test with explicit command first

**Version mismatch:**
- Ensure version in plugin.json matches marketplace.json
- Update both files when bumping versions
- Clear cache and reinstall plugin

## Contributing

When contributing to this repository:

1. Fork the repository
2. Create a feature branch
3. Make your changes following conventions above
4. Test thoroughly
5. Update documentation
6. Submit pull request with clear description

For questions or issues, contact the maintainer or open a GitHub issue.

---

**Last Updated:** 2025-11-14
**CLAUDE.md Version:** 1.0.0
**Repository Version:** 1.0.0
