# Claude Code

We will use the following NextJS project to highlight some of the capabilities that Claude Code can use. This is mainly for my own reference in case I need a refresher on how to use Claude Code. It may be of use to you as well, snooping developer.

## MCP Servers

Allow models to easily interact with external sources.

[Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)

### Add a Remote HTTP Server

```bash
claude mcp add --transport http <name> <url>
```

### Removing a MCP Server
```bash
claude mcp remove <name>
```

### Manage MCP Servers

To see the list of connected MCP servers, simply run the following:

```bash
/mcp
```

Try out the following MCP servers:

- [Context 7](https://github.com/upstash/context7): Used for pulling up-to-date version-specific documentation and code examples straight from the source, and places them directly into your prompt.
- [Playwright](https://github.com/microsoft/playwright-mcp): Enables LLMs to interact with web pages through structured accessibility snapshots, essentially web scraping directly for context. - `claude mcp add playwright npx @playwright/mcp@latest`