# MCP Server for Directory

![GitHub Release (latest by date)](https://img.shields.io/github/v/release/agntcy/dir-mcp)
[![CI](https://github.com/agntcy/dir-mcp/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/agntcy/dir-mcp/actions/workflows/ci.yml)
[![Coverage](https://codecov.io/gh/agntcy/dir-mcp/branch/main/graph/badge.svg)](https://codecov.io/gh/agntcy/dir-mcp)
[![License](https://img.shields.io/github/license/agntcy/dir-mcp)](./LICENSE.md)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/agntcy/dir-mcp/badge)](https://scorecard.dev/viewer/?uri=github.com/agntcy/dir-mcp)

[Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for working with OASF agent records in the [AGNTCY Agent Directory](https://github.com/agntcy/dir).

The server runs via the `dirctl` CLI and connects AI assistants and IDEs to Directory infrastructure. Use it to validate and publish agent metadata, search and discover records, navigate OASF skill and domain taxonomies, and generate records from a codebase.

**Capabilities:**

- Work with OASF schemas and validate agent records
- Search, push, and pull records from Directory servers
- Verify record signatures and domain name ownership
- Import from and export to MCP, A2A, Agent Skills, and GitHub Copilot formats
- Start an embedded local Directory daemon automatically when the configured server is local (disable with `DIR_MCP_DAEMON=false`)
- Run guided workflows via MCP prompts (create, validate, search, and more)

## Getting Started

Requires Node.js 18+. The first start downloads the `dir-mcp` and `dirctl` binaries.

**Claude Code** (plugin with MCP server and skills):

```bash
claude plugin marketplace add https://github.com/agntcy/dir-mcp
claude plugin install agntcy-dir@agntcy-dir-mcp
```

**Cursor:** open the Plugins panel, add `github.com/agntcy/dir-mcp` as a marketplace, and install `agntcy-dir`.

**MCP server only** (no plugin):

```bash
claude mcp add agntcy-dir -- npx -y @agntcy/dir-mcp   # Claude Code
codex mcp add agntcy-dir -- npx -y @agntcy/dir-mcp    # Codex CLI
```

or add this to the client's MCP config (`mcp.json`; VS Code uses `servers` instead of `mcpServers`):

```json
{ "mcpServers": { "agntcy-dir": { "command": "npx", "args": ["-y", "@agntcy/dir-mcp"] } } }
```

By default, a local Directory daemon starts automatically, with no setup. For a remote Directory, ask your assistant to "configure dir-mcp", or see [Environment Variables](docs/directory-mcp.md#environment-variables).

See [docs/directory-mcp.md](docs/directory-mcp.md) for tools, prompts, and configuration.

## Contributing

Contributions are what make the open source community such an amazing place to
learn, inspire, and create. Any contributions you make are **greatly
appreciated**. For detailed contributing guidelines, please see
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

Distributed under the Apache-2.0 License. See [LICENSE.md](LICENSE.md) for more
information.
