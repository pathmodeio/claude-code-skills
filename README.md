# Pathmode Skills for Claude Code

**This repository is archived.** The skills moved into the Pathmode plugin for Claude Code, which
installs them together with the MCP server they call and keeps the two on matching versions.

The copies that lived here stopped updating in June 2026 and drifted from the published skill pack,
so they have been removed rather than left for anyone to copy out of date. They remain in this
repository's history.

## Install the current skills

In Claude Code:

```
/plugin marketplace add pathmodeio/claude-plugin
/plugin install pathmode@pathmode
```

Without the plugin, the same skills ship in the npm package:

```bash
npx @pathmode/mcp-server install-skills            # project-local (.claude/skills/)
npx @pathmode/mcp-server install-skills --global   # global (~/.claude/skills/)
```

## Links

- Plugin: [pathmodeio/claude-plugin](https://github.com/pathmodeio/claude-plugin)
- MCP server: [@pathmode/mcp-server on npm](https://www.npmjs.com/package/@pathmode/mcp-server)
- Issues: [pathmodeio/claude-plugin/issues](https://github.com/pathmodeio/claude-plugin/issues)
