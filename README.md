# Shamela MCP Research

An independent, lightweight agent skill for reliable Arabic and Islamic source research using the **official hosted Maktabah Shamela MCP**. It helps an assistant formulate useful searches, distinguish previews from opened evidence, resolve editions, read continuations and produce traceable citations.

This is **not** the Shamela MCP server, an official Shamela product, a browser scraper, a local book database, or a connector installer. It neither requires nor accepts API keys and makes no configuration changes.

## Use

1. Connect the official read-only service at `https://mcp.shamela.ws` through your assistant's supported connector workflow, following the [official connection guide](https://shamela.ws/mcp-guide/).
2. Install the `shamela-mcp-research/` skill folder in your assistant's skill directory or open it as agent instructions. In Codex, it can be invoked as `$shamela-mcp-research`.
3. Ask a source-oriented question in any language. The skill formulates intact Arabic search phrases, checks original passages and returns linked page citations.

The skill uses the four hosted tools `shamela_find`, `shamela_find_scoped`, `shamela_open` and `shamela_open_many`. Names may have a host-specific namespace. Read the current tool schemas rather than assuming this skill overrides the host or service.

See [query examples](shamela-mcp-research/references/query-examples.md) for brief tested requests, including the differences between naming a preferred book and searching a particular edition. Tests demonstrate search mechanics, not a guarantee of coverage, indexing or availability.

The original skill instructions are MIT-licensed. They do not license Shamela's books, software, service, or any third-party content. The [official Shamela project](https://shamela.ws/) and its [MCP guide](https://shamela.ws/mcp-guide/) are the sources for the service and setup information.
