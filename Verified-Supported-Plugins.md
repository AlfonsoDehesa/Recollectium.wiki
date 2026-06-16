# Verified Supported Plugins

## Current status

Recollectium Core is at v1.1.0. Core is supported through the CLI, Python API, local HTTP API, MCP stdio, and managed MCP service. OpenCode plugin implementation is an adapter target planned after v1.1.0.

## Verified today

| Integration | Status | Notes |
|---|---|---|
| CLI | Supported | Primary user and development interface. |
| Python API | Supported | Direct in-process Core usage. |
| Local HTTP API | Supported | For adapters and local tools. |
| MCP stdio | Supported | For MCP clients that spawn Recollectium. |
| Managed MCP service | Supported | Local HTTP/SSE service, localhost-first. |
| OpenCode plugin | Planned | Contract is documented, implementation planned after v1.1.0. |

## Compatibility rule

Plugins and adapters should validate health, version, and capabilities before enabling tools.

## Want to add a plugin?

Start with [Adapter and Plugin Integration](Adapter-and-Plugin-Integration) and the canonical [OpenCode adapter contract](https://github.com/AlfonsoDehesa/Recollectium/blob/main/docs/opencode-adapter-contract.md).
