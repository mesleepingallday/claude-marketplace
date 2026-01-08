# Claude Plugin Marketplace

A collection of Claude Code plugins for SEO and web auditing.

## Installation

### Step 1: Add the Marketplace

```bash
/plugin marketplace add mesleepingallday/claude-marketplace
```

### Step 2: Install a Plugin

```bash
/plugin install seo-audit@mesleepingallday-marketplace
```

### Step 3: Use the Plugin

```bash
# Using explicit command
/seo-audit:audit https://example.com

# Or just ask naturally - the skill auto-invokes
"Run an SEO audit on example.com"
```

## Available Plugins

### seo-audit

Comprehensive SEO audits with Google Sheets, Ahrefs, and MCP integrations.

**Version:** 1.0.0

**Commands:**
- `/seo-audit:audit <url>` - Run a full SEO audit on any website

**Features:**
- Auto-invokes when discussing SEO topics
- Integrates with Google Sheets for reporting
- Supports Ahrefs metrics (DR, UR, Backlinks)
- Playwright browser automation for testing
- 9 comprehensive audit areas

**Audit Coverage:**
1. SEO History Check (DR, UR, Backlinks, Traffic)
2. Security & Site Info (SSL, CMS, Site basics)
3. Business Trust Pages (Privacy, Terms, About, Contact)
4. Site Crawling (Sitemaps, Indexation, Noindex)
5. Page Structure & Metadata (Titles, Descriptions, Schema)
6. Link Structure (Internal links, Broken links)
7. User Experience (Core Web Vitals, Mobile)
8. Image Optimization (Alt text, File size)
9. Online Reputation (GBP, Social profiles)

## Requirements

### Required MCP Servers

The plugin bundles configurations for these MCP servers:

| Server | Purpose | Setup |
|--------|---------|-------|
| google-sheets | Export audit results | Configure credentials at `~/.config/google-sheets/credentials.json` |
| playwright | Browser automation | Auto-installed via npx |
| pulse-fetch | URL fetching | Auto-installed via npx |

### Optional MCP Servers

For full functionality, you may also configure:

| Server | Purpose | Setup |
|--------|---------|-------|
| ahrefs | Domain metrics | Set `AHREFS_API_KEY` environment variable |
| gsc | Google Search Console | Configure GSC API credentials |
| zoho-projects | Client lookups | Configure Zoho API credentials |

### External Tools

- **Screaming Frog SEO Spider** (optional) - For comprehensive crawling
  - [Download](https://www.screamingfrog.co.uk/seo-spider/)
  - Ensure CLI is in system PATH

## Plugin Structure

```
plugins/
└── seo-audit/
    ├── .claude-plugin/
    │   └── plugin.json
    ├── skills/
    │   └── seo-audit/
    │       ├── SKILL.md
    │       ├── cookbook/
    │       └── prompts/
    ├── commands/
    │   └── audit.md
    └── .mcp.json
```

## Adding Your Own Plugins

Want to contribute a plugin?

1. Fork this repository
2. Create your plugin in `plugins/your-plugin-name/`
3. Add entry to `.claude-plugin/marketplace.json`
4. Submit a pull request

### Plugin Structure Requirements

```
your-plugin/
├── .claude-plugin/
│   └── plugin.json          # Required
├── skills/                  # Optional - auto-invoked skills
├── commands/                # Optional - explicit slash commands
├── agents/                  # Optional - specialized agents
├── hooks/                   # Optional - event handlers
└── .mcp.json               # Optional - bundled MCP configs
```

## Updating Plugins

### Check for Updates

```bash
# Refresh marketplace to see latest versions
/plugin marketplace update
```

### Install Updates

```bash
# Reinstall to get the latest version
/plugin install seo-audit@mesleepingallday-marketplace
```

### Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-01 | Initial release |

### Update Notifications

Currently, Claude Code doesn't auto-notify plugin updates. We recommend:
- Run `/plugin marketplace update` periodically
- Watch the [GitHub releases](https://github.com/mesleepingallday/claude-marketplace/releases)
- Star the repo to get notified of new releases

## Support

- Issues: [GitHub Issues](https://github.com/mesleepingallday/claude-marketplace/issues)
- Discussions: [GitHub Discussions](https://github.com/mesleepingallday/claude-marketplace/discussions)

## License

MIT License - See individual plugin licenses for details.
