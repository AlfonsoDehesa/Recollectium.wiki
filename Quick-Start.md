# Quick Start

This page gets Recollectium installed, initialized, and doing useful work quickly.

## 1. Install

Linux and macOS:

```bash
curl -LsSf https://raw.githubusercontent.com/AlfonsoDehesa/recollectium/main/install.sh | sh
```

Windows PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/AlfonsoDehesa/recollectium/main/install.ps1 | iex"
```

The bootstrap installer installs uv if needed, installs Recollectium as an isolated tool, prepares the configured embedding model, refreshes stale embeddings when needed, and installs shell completion where safe.

## 2. Verify

```bash
recollectium --version
recollectium --help
```

If you installed with `pip`, `pipx`, or `uv tool`, run initialization once. Bootstrap installs run embedding maintenance automatically, but it is safe to run init again if you want to verify setup:

```bash
recollectium init
```

The first initialization downloads or prepares the configured local FastEmbed model cache. It also refreshes stale embeddings when existing memories need it. Time and size depend on the selected model, memory count, and network speed.

## 3. Add a user memory

```bash
recollectium add   --space user   --type preference   --content "I prefer concise technical answers."
```

## 4. Search user memory

```bash
recollectium search-user "concise answers"
```

Searches default to all user buckets. Add `--type preference` only when you deliberately want to narrow recall.

## 5. Add a workspace memory

```bash
recollectium add   --space workspace   --workspace-uid recollectium   --type decision   --content "Use SQLite for local memory persistence."
```

## 6. Search workspace memory

```bash
recollectium search-workspace   "local persistence"   --workspace-uid recollectium
```

## 7. Start the local API service

```bash
recollectium service start api
recollectium service status
recollectium service discover
```

The default endpoint is `http://127.0.0.1:8765`.

## 8. Stop the service

```bash
recollectium service stop
```

## Where to go next

- Learn the model: [Concepts](Concepts)
- Configure paths and service settings: [Configuration](Configuration)
- Use every command: [CLI Reference](CLI-Reference)
- Run API or MCP services: [Service Management](Service-Management)
- Open the browser control plane: [WebUI](WebUI)
- Connect an MCP client: [MCP Server](MCP-Server)
- Call the local HTTP API: [API Reference](API-Reference)
