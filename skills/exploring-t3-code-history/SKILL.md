---
name: exploring-t3-code-history
description: Finds and explores T3 Code thread and conversation history (main threads, forks, side chats, delegated subagents, and legacy v1 threads). Use native read-only T3 MCP tools and the t3 CLI first when available; use local SQLite databases (~/.t3/userdata/statev2.sqlite and state.sqlite) when native tools cannot reach the target (side chats, archived or offline threads, full exports), return incomplete results, or raw storage is requested. Use when the user asks to find, search, read, export, or inspect a past T3 Code or T3 thread, side chat, subagent, or session.
compatibility: Recipes require Bash or Zsh and sqlite3; jq is used for JSON CLI output. Storage lives under $T3CODE_HOME (default ~/.t3 on macOS and Linux, %USERPROFILE%\.t3 on Windows).
allowed-tools: Bash(t3 *) Bash(~/.t3/bin/t3 *) Bash(~/.local/bin/t3 *) Bash(sqlite3 *) Bash(jq *) Bash(grep *) Bash(printf *)
metadata:
  author: jlreyes
---

# Exploring T3 Code History

T3 Code stores its own provider-agnostic thread history in SQLite—covering main threads, forks, side chats, delegated subagents, plans, checkpoints, and linked pull requests—separate from each underlying coding agent's transcript store.

Use the narrowest read-only interface that answers the request:

- **Inside a T3 Code agent session (T3 MCP tools)**: call `t3_thread_list`, `t3_thread_search`, `t3_thread_read`, `t3_project_list`, `list_thread_pull_requests`, and `list_thread_issues` first for live threads and status. `t3_environment_links` is registered only when Linked environments is enabled in Settings → Labs; when enabled, pass a peer's `environmentId` to query linked remote machines.
- **Local shell with a running T3 server (`t3` CLI)**: run `t3 thread list [--project <id-or-path>] [--json]` and `t3 thread show <thread-id> [--messages <N>] [--json]` (binary on `PATH`, `~/.t3/bin/t3`, or `~/.local/bin/t3`).

Neither native interface reaches every record:

- **Side chats** (`lineage.sideChat = true`) are hidden from `t3_thread_list`, `t3_thread_search`, and `t3 thread list`, though `t3_thread_read` and `t3 thread show` can read one once you have its ID.
- **Subagents** (`lineage.relationshipToParent = 'subagent'`) are hidden from `t3_thread_search` and `t3 thread list`. By contrast, `t3_thread_list` **includes** subagents and workflow-step threads by default; pass `includeSubagents: false` to omit them. Calling `t3_thread_read` on a delegated child thread from its parent thread's MCP session also marks the child's final result as delivered (`t3 thread show` does not).
- **`t3 thread list`** lists one project at a time (default: current directory) and requires a running server.
- **`t3_thread_search`** searches only active, non-archived, non-deleted threads (defaulting to the current project inside a thread) and is not exhaustive.

Read local SQLite storage when the server is stopped, when searching across all projects, side chats, subagents, archived threads, or legacy v1 threads, when exporting a full transcript, or when raw storage is requested. Do not run `t3 thread start`, `t3 thread send`, `t3_thread_send`, `t3_thread_organize`, `t3_thread_interrupt`, or `t3 doctor --fix` to inspect history—they mutate server state.

## Storage locations

T3 Code's data root defaults to `~/.t3` on macOS and Linux (`%USERPROFILE%\.t3` on Windows), overridden by `T3CODE_HOME` or `--base-dir`.

| Path | What it holds |
|------|---------------|
| `~/.t3/userdata/statev2.sqlite` | Canonical v2 SQLite store (`orchestration_v2_*` projections, projects, FTS5 message index, workflow tables) |
| `~/.t3/userdata/state.sqlite` | Legacy v1 SQLite store (`projection_threads`, `projection_thread_messages`, `projection_thread_activities`); retains pre-v2 threads even if later deleted in v2 |
| `~/.t3/userdata/attachments/<thread-id>-*` | Uploaded images and rendered HTML artifacts referenced by messages |
| `~/.t3/userdata/providers/antigravity/<sha256>/antigravity-acp/` | Isolated Antigravity ACP conversation store (same schema as `~/.gemini/antigravity*`) |
| `~/.t3/userdata/providers/codex/<instance-id>/shadow/` | Shadow Codex home for non-default Codex instances (default Codex uses `~/.codex`; Claude uses `~/.claude`) |
| `~/.t3/userdata/logs/provider/events.<sanitized-id>.log` | Per-thread provider RPC event logs (non-UUID IDs are sanitized and hash-suffixed; summarized events, not full transcripts) |
| `~/.t3/worktrees/<repo>/<worktree>/` | Git worktrees managed by T3 Code |

On macOS, `~/Library/Application Support/t3code-v2/` (and legacy `t3code/`) hold Electron and Chromium state (`Cookies`, `Local Storage`, caches), not thread history.

## Schema (quick reference)

In `statev2.sqlite`, read the projection tables rather than the append-only `orchestration_events` log, which T3 Code periodically prunes after projections advance:

- `orchestration_v2_projection_threads`: one row per thread (`thread_id`, `project_id`, `title`, `default_provider`, `provider_instance_id`, `runtime_mode`, `interaction_mode`, `created_at`, `updated_at`, `archived_at`, `deleted_at`, `payload_json`). `payload_json` holds `modelSelection`, `branch`, `worktreePath`, `pullRequests[]`, `historyOrigin`, `forkedFrom`, and `lineage` (`parentThreadId`, `rootThreadId`, `relationshipToParent` ∈ `'fork'|'subagent'|null`, `sideChat`, `workflowStep`).
- `orchestration_v2_projection_messages`: user and assistant messages (`message_id`, `thread_id`, `run_id`, `role`, `streaming`, `created_at`, `updated_at`, `payload_json`), with body text at `json_extract(payload_json, '$.text')`. Includes server-injected turns (`createdBy = 'agent'`, `creationSource = 'server'`, such as delegated task completion deliveries) that have no `user_message` turn item. Standalone forks store only post-fork messages under their own `thread_id`; pre-fork history stays on `$.forkedFrom.threadId` through `$.forkedFrom.runId`.
- `orchestration_v2_message_search`: contentless trigram FTS5 index (`content=''`, `tokenize='trigram remove_diacritics 1'`) keyed by `orchestration_v2_projection_messages.rowid`. Requires queries of **3+ characters** and cannot use `snippet()`/`highlight()` (join `orchestration_v2_projection_messages` on `rowid`). Indexes side chats, but excludes subagent threads and agent-authored user messages.
- `orchestration_v2_projection_turn_items` + `orchestration_v2_turn_item_positions`: ordered timeline items per thread (`user_message`, `assistant_message`, `reasoning`, `dynamic_tool`, `command_execution`, `file_change`, `file_search`, `web_search`, `todo_list`, `proposed_plan`, `subagent`, `approval_request`, `secret_request`, `checkpoint`, `handoff`, `error`, `system_notice`, …). Join on `(thread_id, turn_item_id)` and `ORDER BY p.ordinal`.
- `orchestration_v2_projection_subagents`: parent-to-child delegation records (`thread_id`, `origin` ∈ `'app_owned'|'provider_native'`, `provider`, `status`, `child_thread_id`, `payload_json`).
- `orchestration_v2_projection_provider_threads`: maps each T3 `thread_id` to one or more underlying provider session IDs in `json_extract(payload_json, '$.nativeThreadRef.nativeId')`.
- `projection_projects`: maps `project_id` to `title` and `workspace_root`.

**SQLite WAL and TTY truncation pitfall**: `statev2.sqlite` and `state.sqlite` use WAL mode. Open with `file:<db>?mode=ro` first so uncheckpointed `.sqlite-wal` writes stay visible. Inside a read-only filesystem sandbox, opening a checkpointed WAL DB without `-shm` fails with `unable to open database file (14)`. Fall back to `file:<db>?immutable=1` only on that error, because `immutable=1` ignores any uncheckpointed `-wal` tail. Always pass `-batch -init /dev/null -list -noheader` so `~/.sqliterc` cannot reformat output and macOS `sqlite3` will not silently truncate long columns on interactive TTYs.

All SQLite recipes below use:

```bash
DB="${T3CODE_HOME:-$HOME/.t3}/userdata/statev2.sqlite"
query_ro() {
  local out
  if out=$(sqlite3 -batch -init /dev/null -list -noheader -separator ' | ' "file:${1}?mode=ro" "$2" 2>&1); then
    [ -n "$out" ] && printf '%s\n' "$out" || true
  elif printf '%s' "$out" | grep -q 'unable to open database file'; then
    sqlite3 -batch -init /dev/null -list -noheader -separator ' | ' "file:${1}?immutable=1" "$2"
  else
    printf '%s\n' "$out" >&2; return 1
  fi
}
```

## Recipes

### Read threads via the `t3` CLI (live server)

```bash
T3="${T3CODE_CLI_PATH:-$(command -v t3 || { [ -x "$HOME/.t3/bin/t3" ] && printf '%s' "$HOME/.t3/bin/t3"; } || printf '%s' "$HOME/.local/bin/t3")}"

# List active top-level threads for the current directory's project (or pass --project <id-or-path>)
"$T3" thread list
"$T3" thread list --project /abs/path/to/repo --json | jq -r '.[] | "\(.updatedAt[:19])  \(.threadId)  \(.status)  \(.title)"'

# Read a thread's state and latest messages (works on side chats, subagents, and splices inherited fork history)
"$T3" thread show <thread-id> --messages 20
"$T3" thread show <thread-id> --messages 20 --json | jq '{thread: .thread.title, messages: (.messages | length)}'

# List linked remote T3 environments (and durable workflow runs — exits 1 with plain text if Workflows is off in Settings > Labs)
"$T3" environment list --json
"$T3" workflow list --json
```

When Workflows is disabled in Settings → Labs, `t3 workflow list --json` exits `1` with plain text instead of JSON.

### List recent threads across all projects (SQLite)

Lists main threads, forks, side chats, subagents, workflow steps, and archived threads while excluding deleted tombstones (`deleted_at IS NULL`):

```bash
query_ro "$DB" "
SELECT substr(t.updated_at,1,19),
       t.thread_id,
       CASE
         WHEN json_extract(t.payload_json,'\$.lineage.sideChat') = 1 THEN 'side-chat'
         WHEN json_extract(t.payload_json,'\$.lineage.workflowStep') = 1 THEN 'workflow-step'
         WHEN json_extract(t.payload_json,'\$.lineage.relationshipToParent') = 'subagent' THEN 'subagent'
         WHEN json_extract(t.payload_json,'\$.lineage.relationshipToParent') = 'fork' THEN 'fork'
         ELSE 'main'
       END,
       t.default_provider || '/' || coalesce(json_extract(t.payload_json,'\$.modelSelection.model'), '?'),
       coalesce(p.title, t.project_id),
       replace(replace(replace(t.title, char(10), ' '), char(13), ' '), '|', '/')
FROM orchestration_v2_projection_threads t
LEFT JOIN projection_projects p ON p.project_id = t.project_id
WHERE t.deleted_at IS NULL
ORDER BY t.updated_at DESC
LIMIT 30;"
```

Add `AND t.archived_at IS NULL` to hide archived threads, or filter `json_extract(t.payload_json, '$.lineage.relationshipToParent') IS NULL` for top-level threads only.

### List side chats and forks

Because `t3_thread_list`, `t3_thread_search`, and `t3 thread list` hide side chats, query `statev2.sqlite` directly:

```bash
query_ro "$DB" "
SELECT substr(t.updated_at,1,19),
       t.thread_id,
       CASE WHEN json_extract(t.payload_json,'\$.lineage.sideChat') = 1 THEN 'side-chat' ELSE 'fork' END,
       json_extract(t.payload_json,'\$.lineage.parentThreadId'),
       replace(replace(replace(t.title, char(10), ' '), char(13), ' '), '|', '/')
FROM orchestration_v2_projection_threads t
WHERE t.deleted_at IS NULL
  AND json_extract(t.payload_json,'\$.lineage.relationshipToParent') = 'fork'
ORDER BY t.updated_at DESC;"
```

### Search messages by keyword

Fast path—trigram FTS5 (`orchestration_v2_message_search`). Queries must be **3 or more characters**; wrap literal phrases in double quotes so FTS5 does not parse punctuation as query syntax:

```bash
query_ro "$DB" "
SELECT substr(m.created_at,1,19),
       m.thread_id,
       m.role,
       replace(replace(replace(t.title, char(10), ' '), char(13), ' '), '|', '/'),
       substr(replace(replace(replace(json_extract(m.payload_json,'\$.text'), char(10), ' '), char(13), ' '), '|', '/'), 1, 100)
FROM orchestration_v2_message_search f
JOIN orchestration_v2_projection_messages m ON m.rowid = f.rowid
JOIN orchestration_v2_projection_threads t ON t.thread_id = m.thread_id
WHERE orchestration_v2_message_search MATCH '\"SEARCH_TERM\"'
  AND t.deleted_at IS NULL
ORDER BY m.created_at DESC
LIMIT 20;"
```

`orchestration_v2_message_search` indexes main threads, forks, and side chats, but excludes subagent threads, agent-authored user messages, tool outputs, and queries under 3 characters. For exhaustive search across all messages (including subagents and short strings):

```bash
query_ro "$DB" "
SELECT substr(m.created_at,1,19),
       m.thread_id,
       m.role,
       replace(replace(replace(t.title, char(10), ' '), char(13), ' '), '|', '/'),
       substr(replace(replace(replace(json_extract(m.payload_json,'\$.text'), char(10), ' '), char(13), ' '), '|', '/'), 1, 100)
FROM orchestration_v2_projection_messages m
JOIN orchestration_v2_projection_threads t ON t.thread_id = m.thread_id
WHERE t.deleted_at IS NULL
  AND instr(lower(json_extract(m.payload_json,'\$.text')), lower('SEARCH_TERM')) > 0
ORDER BY m.created_at DESC
LIMIT 20;"
```

### Resolve a partial thread ID

Uses `instr(thread_id, …) = 1` instead of `LIKE` so literal `%` and `_` characters in delegated-task IDs are not treated as wildcards:

```bash
TID_PREFIX="91ed5722"
case "$TID_PREFIX" in (*[!a-zA-Z0-9:_%.+-]*|'') echo 'Invalid thread ID prefix' >&2; exit 2;; esac
query_ro "$DB" "
SELECT thread_id, title
FROM orchestration_v2_projection_threads
WHERE instr(thread_id, '${TID_PREFIX}') = 1 AND deleted_at IS NULL;"
```

### Dump a thread transcript as safe readable markdown

Messages-only export from `orchestration_v2_projection_messages` (omits raw tool inputs/outputs, diffs, and secret requests). For a standalone fork, SQLite stores only post-fork messages under the fork's `thread_id`; read `$.forkedFrom` (`{type: "run", threadId, runId}`) for inherited parent history, or call `t3_thread_read` / `t3 thread show` for the spliced view:

```bash
TID="<full-thread-id>"
case "$TID" in (*[!a-zA-Z0-9:_%.+-]*|'') echo 'Invalid thread ID' >&2; exit 2;; esac
query_ro "$DB" "
SELECT CASE role WHEN 'user' THEN '## USER' ELSE '### ASSISTANT' END
       || ' (' || substr(created_at,1,19) || ')'
       || CASE WHEN role = 'user'
                AND json_extract(payload_json,'\$.createdBy') IS NOT NULL
                AND json_extract(payload_json,'\$.createdBy') <> 'user'
               THEN ' [' || json_extract(payload_json,'\$.createdBy') || '/' || coalesce(json_extract(payload_json,'\$.creationSource'),'?') || ']'
               ELSE '' END
       || char(10) || char(10)
       || coalesce(json_extract(payload_json,'\$.text'), '')
       || char(10)
FROM orchestration_v2_projection_messages
WHERE thread_id = '${TID}'
ORDER BY created_at, rowid;"
```

Activity-aware safe export (walks `orchestration_v2_turn_item_positions` in display order, printing tool names, file names, exit codes, and subagent links without dumping raw command output, file diffs, or reasoning):

```bash
TID="<full-thread-id>"
case "$TID" in (*[!a-zA-Z0-9:_%.+-]*|'') echo 'Invalid thread ID' >&2; exit 2;; esac
query_ro "$DB" "
SELECT CASE ti.type
         WHEN 'user_message' THEN
           '## USER (' || substr(ti.updated_at,1,19) || ')' || char(10) || char(10)
           || coalesce(json_extract(ti.payload_json,'\$.text'), '') || char(10)
         WHEN 'assistant_message' THEN
           '### ASSISTANT (' || substr(ti.updated_at,1,19) || ')' || char(10) || char(10)
           || coalesce(json_extract(ti.payload_json,'\$.text'), '') || char(10)
         WHEN 'dynamic_tool' THEN
           '  [tool:' || coalesce(json_extract(ti.payload_json,'\$.toolName'),'?') || ' ' || ti.status || ']'
         WHEN 'command_execution' THEN
           '  [command ' || ti.status || coalesce(' exit=' || json_extract(ti.payload_json,'\$.exitCode'), '') || ']'
         WHEN 'file_change' THEN
           '  [file_change:' || coalesce(json_extract(ti.payload_json,'\$.fileName'),'?') || ' ' || ti.status || ']'
         WHEN 'subagent' THEN
           '  [subagent:' || coalesce(json_extract(ti.payload_json,'\$.title'), ti.turn_item_id)
           || ' ' || ti.status || coalesce(' -> ' || json_extract(ti.payload_json,'\$.childThreadId'), '') || ']'
         ELSE NULL
       END
FROM orchestration_v2_turn_item_positions p
JOIN orchestration_v2_projection_turn_items ti
  ON ti.thread_id = p.thread_id AND ti.turn_item_id = p.turn_item_id
WHERE p.thread_id = '${TID}'
  AND ti.type IN ('user_message','assistant_message','dynamic_tool','command_execution','file_change','subagent')
ORDER BY p.ordinal;"
```

Inspect `ti.type = 'reasoning'` or `ti.payload_json` fields (`input`, `output`, `diffStr`) only when explicitly asked.

### Inspect subagents, linked pull requests, and underlying provider sessions

```bash
# Subagent delegation tree (both T3 app_owned delegates and provider_native subagents)
query_ro "$DB" "
SELECT substr(coalesce(s.completed_at, s.started_at, s.updated_at),1,19),
       s.thread_id, s.origin, s.provider, s.status,
       coalesce(s.child_thread_id, '-'),
       replace(replace(coalesce(json_extract(s.payload_json,'\$.title'), '(untitled)'), char(10), ' '), '|', '/')
FROM orchestration_v2_projection_subagents s
ORDER BY s.updated_at DESC
LIMIT 20;"

# Linked pull requests (stored in threads.payload_json $.pullRequests in v2)
query_ro "$DB" "
SELECT substr(t.updated_at,1,19),
       t.thread_id,
       json_extract(pr.value,'\$.repository') || '#' || json_extract(pr.value,'\$.number'),
       coalesce(json_extract(pr.value,'\$.snapshot.state'), '?'),
       json_extract(pr.value,'\$.url')
FROM orchestration_v2_projection_threads t, json_each(t.payload_json,'\$.pullRequests') pr
WHERE t.deleted_at IS NULL
  AND json_type(t.payload_json,'\$.pullRequests') = 'array'
ORDER BY t.updated_at DESC
LIMIT 20;"

# Map T3 threads to underlying provider session IDs (Claude / Codex / Antigravity)
query_ro "$DB" "
SELECT max(substr(pt.updated_at,1,19)),
       pt.thread_id,
       pt.provider,
       coalesce(pt.driver, pt.provider),
       coalesce(json_extract(pt.payload_json,'\$.nativeThreadRef.nativeId'), pt.provider_thread_id)
FROM orchestration_v2_projection_provider_threads pt
WHERE pt.thread_id IS NOT NULL
GROUP BY pt.thread_id, pt.provider, coalesce(pt.driver, pt.provider),
         coalesce(json_extract(pt.payload_json,'\$.nativeThreadRef.nativeId'), pt.provider_thread_id)
ORDER BY 1 DESC
LIMIT 20;"
```

One T3 thread can map to multiple provider session IDs after a model or provider handoff. For Antigravity runs launched by T3 Code, look up `nativeId` under `~/.t3/userdata/providers/antigravity/<sha256>/antigravity-acp/brain/<nativeId>/` rather than `~/.gemini/antigravity/`.

### Read legacy v1 threads (`state.sqlite`)

Pre-v2 threads were imported into `statev2.sqlite` (`orchestration_v2_legacy_imports`). Deleting a thread in v2 scrubs its v2 title to `"Deleted thread"` and removes its v2 messages, but leaves `~/.t3/userdata/state.sqlite` intact:

```bash
DB1="${T3CODE_HOME:-$HOME/.t3}/userdata/state.sqlite"
query_ro "$DB1" "
SELECT substr(t.updated_at,1,19),
       t.thread_id,
       coalesce(s.provider_name, '?'),
       (SELECT count(*) FROM projection_thread_messages m WHERE m.thread_id = t.thread_id),
       replace(replace(replace(t.title, char(10), ' '), char(13), ' '), '|', '/')
FROM projection_threads t
LEFT JOIN projection_thread_sessions s ON s.thread_id = t.thread_id
ORDER BY t.updated_at DESC;"
```

## Tips

- Thread IDs are not always UUIDs: delegated tasks use `thread:delegated-task:…`, provider-native subagents use `thread:subagent:<hex>`, MCP-launched threads can use `mcp:launch:…` or `mcp:<uuid>`, and imported provider threads can use `import:<instance>:<session>`. Keep full `thread_id` values instead of truncating to 12 characters.
- In `statev2.sqlite`, the legacy `projection_threads`, `projection_thread_messages`, and `projection_thread_pull_requests` tables remain only for migration compatibility and are empty or stale for v2 threads; query `orchestration_v2_projection_*` instead.
- Inside a T3 Code shell, `T3CODE_THREAD_ID` names the active thread and `T3CODE_CLI_PATH` points to the active `t3` wrapper. `T3CODE_HOME` is not injected in agent child shells by default, though setting it or passing `--base-dir` overrides the `~/.t3` data root.
- On macOS, desktop-app installs place the `t3` CLI wrapper at `~/.t3/bin/t3`, which delegates to `/Applications/T3 Code (Beta).app/Contents/Resources/app.asar/apps/server/dist/bin.mjs`. Standalone CLI installs live at `~/.local/bin/t3` with versioned runtimes under `~/.t3/runtime/versions/<version>/`.

Verified against T3 Code **0.1.13** (`t3 v0.1.13` and `T3 Code (Beta).app 0.1.13`) on macOS on **2026-12-11** (current official stable release is 0.1.15). Full schema details: [data-model.md](data-model.md).
