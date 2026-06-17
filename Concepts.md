# Concepts

## Core

Recollectium Core is the memory engine. It owns storage, embeddings, migrations, search, APIs, MCP tools, service discovery, logging, and lifecycle behavior.

Adapters and plugins should stay thin. They provide host context, choose workspace UID candidates, and call Core.

## User memory

User memory is global to the person using the agent. It is good for durable preferences, personal facts, communication style, goals, and other information that should follow the user across projects.

User buckets:

- `fact`
- `preference`
- `personal_fact`
- `social_context`
- `goal`
- `communication_style`
- `note`

## Workspace memory

Workspace memory is scoped to a project, repo, task area, or other durable work context. It is good for project facts, design decisions, task context, configuration, and bug findings.

Workspace buckets:

- `fact`
- `decision`
- `task_context`
- `configuration`
- `bug_finding`
- `note`

## Recording vs recall

Choose a bucket when recording memory. Search by scope first when recalling memory.

In practice:

- Use `search-user` when the question is about the user.
- Use `search-workspace` when the question is about a project or workspace.
- Do not over-filter by type unless the intent is narrow.

## Workspace UIDs

Workspace memories require `--workspace-uid`.

Core receives a workspace UID candidate, normalizes it according to config, resolves aliases, and stores or searches against the canonical UID.

Adapters should choose the UID from where the work is actually happening. In a git repo, the repo name is usually the right candidate. Outside git, use the project or workspace folder name.

## Aliases and renames

Aliases let old workspace names point at a canonical workspace. Renames migrate workspace memories to a new UID.

```bash
recollectium workspace resolve recollectium-core
recollectium workspace alias add recollectium recollectium-core --migrate-existing
recollectium workspace rename old-project new-project
```

## Embeddings

Recollectium uses local FastEmbed embeddings with `BAAI/bge-base-en-v1.5` by default. The default BGE base profile has 768 dimensions, profile `builtin-fastembed-bge-base-en-v1-5-v1`, max tokens 512, chunk tokens 384, and overlap 64. The legacy supported alternative is `jinaai/jina-embeddings-v2-small-en` with 512 dimensions, profile `builtin-fastembed-jina-v2-small-en-v1`, max tokens 8192, chunk tokens 6144, and overlap 512.

Embeddings are what make semantic search work. When you add or update memory content, Recollectium turns that text into a local vector representation and stores it with the memory. Later, searches compare the query embedding to stored memory embeddings and return the closest matches by meaning.

First initialization downloads the model cache. Bootstrap installs and successful upgrades also run embedding maintenance, so stale or missing embeddings are refreshed inline when needed. Searches and memory writes use the local model after that.

### Embedding migration and re-embedding

Embedding profiles can change over time. When you switch embedding model or profile, Recollectium may need to re-embed existing memories. When Recollectium detects memories whose stored embeddings do not match the active embedding profile, it runs inline refresh work so old memories become searchable with the current profile before the triggering command, API request, or MCP tool call returns.

This is why embedding status and embedding jobs exist:

- `embedding-status` shows the active provider, model, dimensions, profile metadata, runtime status, and recent jobs.
- `embedding-jobs` lists job records for work that prepares or refreshes embeddings.
- `embedding-refresh` forces stale embeddings to refresh inline.
- `embedding-jobs-clear` deletes job audit records without deleting memories or embeddings.
- A job can be `pending`, `in_progress`, `completed`, or `failed`.
- If re-embedding is still running or failed, API calls may report structured embedding errors with a job ID and status path.

Inspect embedding state:

```bash
recollectium embedding-status
recollectium embedding-jobs
recollectium embedding-jobs --state failed
recollectium embedding-jobs --job-id JOB_ID
recollectium embedding-refresh
recollectium embedding-jobs-clear --yes
```

For normal users, this usually only matters during first install, after an upgrade, or when troubleshooting search quality. For adapter authors, these commands and the matching API endpoints are the compatibility and readiness checks for semantic memory.

## Database migrations

Schema migrations are applied lazily, the first time Core opens the database after an install, upgrade, or service start. That means normal service startup can trigger migration work automatically.

This is safe because migrations are versioned, applied in order, and recorded as they succeed. If a migration fails, the current step rolls back and the database stays on the last successful version.

If startup is waiting on migrations, let it finish before sending traffic. If startup fails, inspect the logs, stop the service, fix the problem, and rerun the same command. If the database is newer than the installed build, Core refuses to open it until you upgrade Recollectium or restore a backup from before that newer schema was written.