# ai-factory-extension-playwright-mcp

An [ai-factory](https://github.com/lee-to/ai-factory) extension that adds the [Playwright MCP](https://github.com/microsoft/playwright-mcp) server to all your agents. Once installed, your AI agents (Claude Code, Cline, etc.) can control a browser — navigate pages, click elements, fill forms, take screenshots, and more.

## Installation

```bash
# from a git repo
ai-factory extension add https://github.com/dealenx/ai-factory-extension-playwright-mcp.git

# or from a local directory
ai-factory extension add ./ai-factory-extension-playwright-mcp
```

ai-factory will merge the Playwright MCP server config into every agent that supports MCP.

## What's Inside

```
ai-factory-extension-playwright-mcp/
├── extension.json       # Extension manifest
├── mcp/
│   └── playwright.json  # Playwright MCP server config
├── package.json
├── LICENSE
└── README.md
```

### extension.json

```json
{
  "name": "ai-factory-extension-playwright-mcp",
  "version": "1.0.0",
  "description": "Playwright MCP server as an ai-factory extension",
  "mcpServers": [
    {
      "key": "playwright",
      "template": "./mcp/playwright.json",
      "instruction": "Playwright MCP: Install Chrome to use a web browser"
    }
  ]
}
```

### mcp/playwright.json

```json
{
  "command": "npx",
  "args": ["@playwright/mcp@latest"]
}
```

## Managing the Extension

```bash
# List installed extensions
ai-factory extension list

# Remove the extension
ai-factory extension remove ai-factory-extension-playwright-mcp
```

## Documentation

- [ai-factory Extensions Guide](https://github.com/lee-to/ai-factory/blob/2.x/docs/extensions.md) — full reference for extension manifest fields, MCP servers, injections, commands, skills, and agents.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) — documentation for the Playwright MCP server.

## License

[MIT](LICENSE)
