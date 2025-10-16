# Claude Code Plugins Marketplace

A curated collection of Claude Code plugins to enhance your development workflow.

## 📦 What is this?

This repository serves as a **plugin marketplace** for Claude Code, making it easy to discover, install, and manage custom Claude Code extensions.

## 🚀 Getting Started

### Option 1: Add from GitHub (Recommended)

Add this marketplace directly from GitHub:

```bash
/plugin marketplace add hwinckler/cc-plugins
```

### Option 2: Clone Locally

Clone this repository and add as local marketplace:

```bash
# Clone the repository
git clone https://github.com/hwinckler/cc-plugins.git ~/claude-plugins/cc-plugins

# Add to Claude Code
/plugin marketplace add ~/claude-plugins/cc-plugins
```

### Install Plugins

Once the marketplace is added, install plugins:

```bash
# Browse available plugins
/plugin

# Install specific plugin
/plugin install hello-world@cc-plugins
/plugin install lecom-git-commit@cc-plugins
```

### Update Plugins

When new plugins or updates are available:

```bash
# If using local clone
cd ~/claude-plugins/cc-plugins
git pull

# Update marketplace in Claude Code
/plugin marketplace update cc-plugins
```

## 📋 Available Plugins

### hello-world
**Version:** 1.0.0
**Category:** Examples
**Commands:** `/hello`

Simple Hello World plugin demonstrating Claude Code plugin structure.

---

### lecom-git-commit
**Version:** 1.0.0
**Category:** Productivity
**Commands:** `/commit [CARD-ID]`
**Agents:** `commit-agent`

Automates git commits following LECOM company standard format: `[CARD-ID] Description`

**Features:**
- Automatic CARD-ID extraction from branch names (topic/PLT-8042, feature/PLT-8042, etc.)
- Manual CARD-ID override support
- Follows LECOM commit message guidelines
- Portuguese descriptions with standard action words
- Smart change analysis and commit message generation

**Usage:**
```bash
# Using slash command
/commit                    # Extract CARD-ID from current branch
/commit PLT-1234          # Use provided CARD-ID

# Or speak naturally (agent mode)
"pode commitar"
"faz o commit"
"commit with PLT-1234"
```

## 🛠️ For Plugin Developers

### Adding New Plugins

1. Fork this repository
2. Create a new directory under `plugins/your-plugin-name/`
3. Add a `plugin.json` manifest file
4. Add your commands, agents, or hooks
5. Update `.claude-plugin/marketplace.json` to include your plugin
6. Submit a pull request

### Plugin Structure

```
plugins/
├── your-plugin-name/
│   ├── plugin.json          # Plugin manifest
│   ├── commands/            # Slash commands (optional)
│   ├── agents/              # Agent definitions (optional)
│   └── hooks/               # Hook configurations (optional)
```

### Example Plugin Entry in Marketplace

```json
{
  "name": "your-plugin-name",
  "source": "./plugins/your-plugin-name",
  "description": "Brief description of what your plugin does",
  "version": "1.0.0",
  "author": {
    "name": "Your Name"
  },
  "keywords": ["tag1", "tag2"],
  "category": "productivity"
}
```

## ⚙️ Team Configuration

For automatic marketplace setup in your projects, add to `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "cc-plugins": {
      "source": {
        "source": "github",
        "repo": "hwinckler/cc-plugins"
      }
    }
  },
  "enabledPlugins": ["hello-world", "lecom-git-commit"]
}
```

## 📚 Resources

- [Claude Code Plugin Documentation](https://docs.claude.com/en/docs/claude-code/plugins)
- [Plugin Marketplaces Guide](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces)
- [Plugins Reference](https://docs.claude.com/en/docs/claude-code/plugins-reference)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT License - see individual plugins for their specific licenses.

## 👤 Maintainer

Henrique Winckler - [@hwinckler](https://github.com/hwinckler)
