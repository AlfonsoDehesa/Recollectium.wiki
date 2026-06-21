# Verified Supported Plugins

## Current status

Recollectium Core is at v1.2.0. Core is supported through the CLI, Python API, local HTTP API, MCP stdio, and managed MCP service. The OpenCode adapter contract is documented, but there is still no in-repo plugin implementation.

## Verified today

| Integration | Status | Notes |
|---|---|---|
| CLI | Supported | Primary user and development interface. |
| Python API | Supported | Direct in-process Core usage. |
| Local HTTP API | Supported | For adapters and local tools. |
| MCP stdio | Supported | For MCP clients that spawn Recollectium. |
| Managed MCP service | Supported | Local HTTP/SSE service, localhost-first. |
| OpenCode plugin | Planned | Contract is documented. Implementation is not present in this repo yet. |

## Compatibility rule

Plugins and adapters should validate health, version, and capabilities before enabling tools.

## Want to add a plugin?

Start with [Adapter and Plugin Integration](Adapter-and-Plugin-Integration) and the canonical [OpenCode adapter contract](https://github.com/AlfonsoDehesa/Recollectium/blob/main/docs/opencode-adapter-contract.md).
