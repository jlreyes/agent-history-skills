# T3 Code Thread and Session Storage — Data Model

Verified on **macOS** on **2026-12-11** against **T3 Code 0.1.13** (`T3 Code (Beta).app 0.1.13`, `t3 v0.1.13`, `statev2.sqlite` at migration `119` `WorkflowRunSubject`). The current official stable release is `0.1.15`; its migrations `120–133` add indexes and cleanup without changing the core projection tables documented here. Sources: live T3 MCP calls (`t3_thread_list`, `t3_thread_search`, `t3_project_list`, `t3_environment_read`), read-only `t3` CLI runs (`t3 thread list`, `t3 thread show`), bundled server code (`apps/server/dist/*.mjs`), and two local T3 Code databases totaling **41 v2 threads** (2 side chats, 1 standalone fork, 16 subagents, and 5 deleted v1-imported tombstones), **283 v2 messages**, **3,957 turn items**, **21 plans**, **17,938 orchestration events**, and **5 legacy v1 threads** (30 messages) in `state.sqlite`.

## Contents

- [Directory layout](#directory-layout)
- [Native read interfaces](#native-read-interfaces)
- [statev2.sqlite (orchestration v2 projections)](#statev2sqlite-orchestration-v2-projections)
- [FTS5 message search (orchestration_v2_message_search)](#fts5-message-search-orchestration_v2_message_search)
- [Turn items and timeline ordering](#turn-items-and-timeline-ordering)
- [Side chats, forks, subagents, and context transfers](#side-chats-forks-subagents-and-context-transfers)
- [Provider session mapping and isolated provider homes](#provider-session-mapping-and-isolated-provider-homes)
- [Legacy v1 storage (state.sqlite)](#legacy-v1-storage-statesqlite)
- [Compaction, deletion, and WAL sandbox caveats](#compaction-deletion-and-wal-sandbox-caveats)

## Directory layout

`resolveBaseDir` defaults T3 Code's data root to `$HOME/.t3` on macOS and Linux (`%USERPROFILE%\.t3` on Windows), overridden by `T3CODE_HOME` or `--base-dir`:

```
~/.t3/
├── bin/t3                                     # desktop-managed CLI wrapper (standalone installs use ~/.local/bin/t3)
├── runtime/versions/<version>/                # standalone CLI / background service runtime downloads
├── scratch/                                   # workspace root for the built-in "No project" bucket
├── worktrees/<repo>/<worktree>/               # T3-managed git worktrees
├── caches/                                    # provider capability caches, PR revision caches, icons
└── userdata/
    ├── statev2.sqlite (+ -wal, -shm)          # canonical v2 SQLite database (WAL mode, 4 KB pages)
    ├── state.sqlite (+ -wal, -shm)            # legacy v1 SQLite database (kept after v2 migration)
    ├── server-owner.sqlite                    # server instance ownership lock DB
    ├── environment-id                         # UUID identifying this T3 server environment
    ├── server-runtime.json                    # active local server URL/port metadata
    ├── settings.json / client-settings.json / desktop-settings.json / keybindings.json
    ├── compacted-at-v2                        # epoch-ms timestamp of last background event compaction
    ├── attachments/<thread-id>-*              # user-uploaded images/files and rendered HTML attachments
    ├── providers/
    │   ├── antigravity/<sha256(instanceId)>/  # isolated GEMINI_HOME for T3's Antigravity ACP provider
    │   │   ├── antigravity-acp/               # conversation_summaries.db, conversations/, brain/
    │   │   ├── antigravity-cli/
    │   │   └── config/
    │   └── codex/<instanceId>/shadow/         # optional shadow home for non-default Codex instances
    └── logs/
        ├── provider/events.<sanitized-id>.log # per-thread summarized provider RPC event logs
        ├── server.trace.ndjson*               # server traces
        ├── desktop.trace.ndjson*              # desktop app traces
        └── terminals/                         # terminal logs
```

On macOS, `~/Library/Application Support/t3code-v2/` (and legacy `t3code/`) hold only Electron and Chromium browser state (`Cookies`, `Local Storage`, caches), not thread history.

In spawned child processes, T3 Code exports `T3CODE_THREAD_ID`, `T3CODE_CLI_PATH`, `T3CODE_DESKTOP_HOST_SCOPE`, `T3_ACP_MCP_ENDPOINT`, `T3_ACP_MCP_AUTHORIZATION`, `T3_ACP_MCP_NODE`, and `T3_ACP_MCP_ENTRYPOINT`. For Antigravity ACP sessions, it also sets `GEMINI_HOME` and `ANTIGRAVITY_APP_DATA_DIR` inside `~/.t3/userdata/providers/antigravity/<sha256>/`. T3 Code does **not** inject `T3CODE_HOME` into agent child shells by default; the `~/.t3/bin/t3` wrapper sets it, or a shell inherits it when configured explicitly.

## Native read interfaces

### 1. T3 Code MCP tools (inside a T3 agent session)

- `t3_thread_list`: `{projectId?, allProjects?, includeSubagents?, titleContains?, statuses[], settled?, snoozed?, environmentId?, limit?, cursor?}` → returns newest-first threads with `threadId`, `projectId`, `title`, `link`, `status`, `providerInstanceId`, `model`, `pullRequests[]`, `parentThreadId`, `relationshipToParent`, and `itemCount`. Hides deleted threads, archived threads, and side chats (`lineage.sideChat = true`). **`includeSubagents` defaults to `true`** (`input.includeSubagents !== false`), so subagent and `workflowStep` threads are returned unless you pass `includeSubagents: false`.
- `t3_thread_search`: `{query, projectId?, environmentId?, limit?}` → searches active threads by title, branch, PR, project, then message text. Defaults `projectId` to the caller's project inside a thread (or all projects outside one). Hides subagents, side chats (`lineage.sideChat = true`), archived threads, and deleted threads, and caps FTS scans (`MESSAGE_CANDIDATE_LIMIT = 10,000`, `MESSAGE_SCAN_LIMIT = 20,000`, `MESSAGE_HIT_LIMIT = 2,000`).
- `t3_thread_read`: `{threadId, view?: "messages"|"activity", beforePosition?, afterPosition?, limit? (max 100), maxCharsPerItem? (max 20000), itemId?, textOffset?, runLimit?, environmentId?}` → reads any non-deleted thread by ID (including side chats and subagents) and splices inherited parent history on standalone forks. Returns newest items first by default; pass `afterPosition: -1` to read from the beginning. **Side effect**: when called from a parent thread's own MCP session on a delegated child thread, reading the child's final result marks its completion as delivered.
- `t3_project_list`, `t3_project_read`, `list_thread_pull_requests`, `list_thread_issues`, and `t3_environment_read`: read-only metadata tools. `t3_environment_links` is registered only when Linked environments is enabled in Settings → Labs; when enabled, passing a peer's `environmentId` forwards reads to that linked T3 server.

### 2. `t3` CLI (talking to the running local server)

All `t3 thread` and `t3 workflow` read commands call the running server's MCP/RPC endpoints and accept `--base-dir <dir>` (equivalent to `T3CODE_HOME`) and `--json`:

- `t3 thread list [--project <id-or-path>] [--json]`: lists threads for **one project** (defaults to cwd) by calling `t3_thread_list` with `includeSubagents: true` and filtering out `relationshipToParent === "subagent"` client-side. Also hides side chats, archived threads, and deleted threads.
- `t3 thread show <thread-id> [--messages <N>] [--json]`: shows thread metadata and latest messages, splicing inherited parent messages on standalone forks; `--json` emits `{thread, messages, error}`. Reads side chats and subagents by `threadId` without triggering the parent-session delivery side effect.
- `t3 environment list [--json]`: lists linked peer environments and their reachability.
- `t3 workflow list [--status …] [--tag …] [--subject <url-or-thread-id>] [--json]` and `t3 workflow show <run-id> [--json]`: inspect durable workflow runs. Exits `1` with plain text (not JSON) when Workflows is disabled in Settings → Labs.

Do not use mutating commands (`t3 thread start`, `t3 thread send`, `t3_thread_send`, `t3_thread_organize`, `t3_thread_interrupt`, `t3 doctor --fix`) to inspect history—they mutate server state.

## statev2.sqlite (orchestration v2 projections)

SQLite 3 (WAL mode, `PRAGMA page_size = 4096`, `PRAGMA user_version = 0`). Schema migrations are tracked in `effect_sql_migrations` (119 rows in `0.1.13`).

### `orchestration_v2_projection_threads`

```sql
CREATE TABLE orchestration_v2_projection_threads (
  thread_id TEXT PRIMARY KEY,
  project_id TEXT NOT NULL,
  title TEXT NOT NULL,
  default_provider TEXT NOT NULL,            -- e.g. 'antigravity', 'codex', 'claudeAgent', 'opencode'
  runtime_mode TEXT NOT NULL,                -- 'auto', 'full-access', etc.
  interaction_mode TEXT NOT NULL,            -- 'default', etc.
  active_provider_thread_id TEXT,
  created_at TEXT NOT NULL,                  -- UTC ISO-8601
  updated_at TEXT NOT NULL,                  -- UTC ISO-8601
  archived_at TEXT,
  deleted_at TEXT,
  payload_json TEXT NOT NULL,
  provider_instance_id TEXT,
  fork_run_ids_json TEXT
);
```

Key fields inside `payload_json`:

| Path | Type / values | Notes |
|------|---------------|-------|
| `$.modelSelection` | `{provider?, instanceId?, model, options?}` | Active model selection for the thread |
| `$.branch`, `$.worktreePath` | string \| null | Attached git branch and worktree checkout |
| `$.pullRequests[]` | `[{host, repository, number, url, source, linkedAt, snapshot: {state, title, headBranch, baseBranch, isDraft, mergedAt, …}, stack}]` | Canonical v2 PR links (`projection_thread_pull_requests` held 0 rows across both observed v2 DBs) |
| `$.lineage` | `{parentThreadId, rootThreadId, relationshipToParent, sideChat?, workflowStep?}` | `relationshipToParent` ∈ `'fork'` \| `'subagent'` \| `null`; `sideChat: true` marks hidden side chats; `workflowStep: true` marks workflow step threads |
| `$.forkedFrom` | `{type: "run", threadId, runId}` \| `{type: "node", nodeId}` \| `null` | Exact fork or delegation origin |
| `$.historyOrigin` | `"v1_import"` (when imported from `state.sqlite`) | Omitted on native v2 threads |
| `$.settledOverride`, `$.settledAt`, `$.snoozedUntil`, `$.pinnedAt`, `$.lastVisitedAt` | string \| null | Thread organization state |
| `$.createdBy`, `$.creationSource` | e.g. `"user"`/`"agent"`, `"web"`/`"mcp"` | How the thread was created |

### `orchestration_v2_projection_messages`

```sql
CREATE TABLE orchestration_v2_projection_messages (
  message_id TEXT PRIMARY KEY,
  thread_id TEXT NOT NULL,
  run_id TEXT,
  node_id TEXT,
  role TEXT NOT NULL,         -- 'user' | 'assistant'
  streaming INTEGER NOT NULL, -- 0 = finalized, 1 = streaming
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  payload_json TEXT NOT NULL,
  search_text TEXT            -- optional override for FTS indexing (NULL on all 283 observed rows)
);
```

`payload_json` keys observed across all 283 rows: `id`, `threadId`, `runId`, `nodeId`, `role`, `text`, `attachments` (array of attachment descriptors), `streaming`, `createdAt`, `updatedAt`, `createdBy` (`'user'` | `'agent'`), `creationSource` (`'web'` | `'provider'` | `'mcp'` | `'server'`), plus optional `senderThreadId`, `delegatedCompletion`, `context`, and `notification`.

In the observed databases, `orchestration_v2_projection_messages` contained 283 rows while `orchestration_v2_projection_turn_items` contained 278 `user_message` and `assistant_message` rows. Server-injected turns (`createdBy = 'agent'`, `creationSource = 'server'`, such as delegated task completion deliveries) are written to `orchestration_v2_projection_messages` without a matching `user_message` turn item; `creationSource = 'mcp'` and `'provider'` messages do appear in `orchestration_v2_projection_turn_items`.

### Other key projection tables

- `projection_projects(project_id, title, workspace_root, scripts_json, default_model_selection_json, tracked_folders_json, pinned_at, archived_at, deleted_at, …)`: project definitions shared between v1 and v2.
- `orchestration_v2_projection_runs(run_id, thread_id, ordinal, provider, provider_thread_id, status, requested_at, completed_at, payload_json, provider_instance_id)`: one row per turn/run (`status` observed: `completed`, `interrupted`, `running`); `payload_json` carries `modelSelection`, `userMessageId`, `rootNodeId`, `checkpointId`, `contextHandoffId`, and `delegatedCompletion`.
- `orchestration_v2_projection_nodes(node_id, thread_id, run_id, parent_node_id, root_node_id, kind, status, …)`: execution tree nodes (`root_turn`, `reasoning`, `tool_call`, `assistant_message`, `todo_list`, `approval_request`, `subagent`).
- `orchestration_v2_projection_plans(plan_id, thread_id, run_id, node_id, kind, status, payload_json)`: task checklists and plans (`kind = 'todo_list'`, `status` ∈ `'active'` | `'completed'`, `payload_json.steps[]`).
- `orchestration_v2_projection_checkpoints` and `orchestration_v2_projection_checkpoint_scopes`: git checkpoint metadata per run (`status` ∈ `'ready'` | `'missing'`).
- `orchestration_v2_projection_runtime_requests`: approval and user-input prompts (`kind`, `status`, `created_at`, `resolved_at`, `payload_json`).
- `peer_environment_links`: linked remote T3 environments (`environment_id`, `label`, `urls_json`, `access`, `expires_at`, `fenced`).
- `workflow_runs`, `workflow_steps`, `workflow_signals`, `workflow_waits`, `workflow_store`: durable workflow execution state.

## FTS5 message search (orchestration_v2_message_search)

```sql
CREATE VIRTUAL TABLE orchestration_v2_message_search USING fts5(
  text,
  content = '',
  contentless_delete = 1,
  tokenize = 'trigram remove_diacritics 1'
);
```

Maintained by `AFTER INSERT / UPDATE / DELETE` triggers on `orchestration_v2_projection_messages`:

- **Rowid mapping**: `orchestration_v2_message_search.rowid` equals `orchestration_v2_projection_messages.rowid`. Because `content = ''`, SQLite stores no text in the FTS table itself and `snippet()` or `highlight()` calls fail. Always `JOIN orchestration_v2_projection_messages m ON m.rowid = f.rowid` and read `json_extract(m.payload_json, '$.text')`.
- **Trigram minimum length**: `trigram` tokenization indexes 3-character sequences, so queries shorter than 3 characters return no hits. Fall back to `instr(lower(...), lower(...)) > 0` on `orchestration_v2_projection_messages` for 1–2 character terms.
- **Trigger inclusion filter**: indexes finalized (`streaming = 0`) messages where `role = 'assistant'` or (`role = 'user'` and `COALESCE(createdBy, 'user') = 'user'`), excluding threads with `lineage.relationshipToParent = 'subagent'` and messages whose text is the attachment-only placeholder (even with an `Ultrathink:` prefix). Triggers normalize curly apostrophes (`’`/`‘`) to `'`. Side chats (`lineage.sideChat = true`) **are** indexed in FTS5 even though `t3_thread_search` filters them out at query time.

## Turn items and timeline ordering

`orchestration_v2_projection_turn_items` stores every timeline item (`turn_item_id`, `thread_id`, `run_id`, `node_id`, `provider_thread_id`, `provider_turn_id`, `parent_item_id`, `ordinal`, `type`, `status`, `updated_at`, `payload_json`, `inline_work_output`). `orchestration_v2_turn_item_positions(thread_id, turn_item_id, ordinal)` maintains the dense per-thread display ordering (0 missing rows across all 3,957 observed turn items). `ordinal` uses `run_ordinal * 1_000_000 + item_index` (for example, `1000001`, `1000002`).

Observed `type` values across both databases (3,957 items total), plus schema-defined types from `OrchestrationV2TurnItem`:

| `type` | Observed count | Key `payload_json` fields |
|--------|----------------|---------------------------|
| `dynamic_tool` | 1,435 | `toolName`, `input`, `output`, `toolSource`, `viewedImagePath` |
| `command_execution` | 1,031 | `input`, `output`, `exitCode` |
| `reasoning` | 815 | reasoning text / summary |
| `file_change` | 171 | `fileName`, `diffStr` |
| `assistant_message` | 156 | `messageId`, `text`, `streaming` |
| `user_message` | 122 | `messageId`, `inputIntent`, `text`, `attachments`, `senderThreadId`, `modelSwitch`, `context` |
| `checkpoint` | 90 | `checkpointId`, `scopeId`, `files` |
| `web_search` | 46 | query/search payload |
| `file_search` | 24 | `pattern` |
| `todo_list` | 21 | `planId`, `steps[]` |
| `subagent` | 16 | `subagentId`, `origin`, `driver`, `providerInstanceId`, `childThreadId`, `prompt`, `result` |
| `approval_request` | 7 | `requestId`, `requestKind`, `prompt`, `options[]` |
| `system_notice` | 6 | `message`, `level`, `mcpSignIn` |
| `notification` | 5 | notification details |
| `run_interrupt_request` / `run_interrupt_result` | 4 / 4 | `message`, `unresponsiveAt` |
| `handoff` | 2 | `contextHandoffId`, `fromProviderThreadIds`, `toProviderThreadId`, `strategy`, `summary` |
| `secret_request` | 1 | `label`, `reason`, `delivery`, `secretStatus` (never stores the secret value) |
| `error` | 1 | `failure`, `retry` |

Additional `OrchestrationV2TurnItem` types defined in the schema (0 rows observed in the local corpus): `proposed_plan`, `user_input_request`, `compaction`, `fork`, `run`, `node`, `provider_thread`, `thread_created`, `link_request`, `feedback_request`.

Observed `status` values on turn items: `completed` (3,876), `failed` (56), `idle` (12), `running` (7), `interrupted` (6).

## Side chats, forks, subagents, and context transfers

- **Side chats**: stored in `orchestration_v2_projection_threads` with `lineage.relationshipToParent = "fork"`, `lineage.sideChat = true` (`json_extract(...) = 1`), `lineage.parentThreadId` and `lineage.rootThreadId` pointing to the parent thread, and `forkedFrom = {"type": "run", "threadId": …, "runId": …}`. Each side chat has its own messages, turn items, and underlying provider threads. Because `t3_thread_list`, `t3_thread_search`, and `t3 thread list` all exclude `lineage.sideChat = 1`, `statev2.sqlite` is the only way to discover them.
- **Standalone forks**: same `lineage.relationshipToParent = "fork"` without `sideChat: true`; these appear in normal thread lists. In SQLite, `orchestration_v2_projection_messages` and `orchestration_v2_projection_turn_items` store only **post-fork** turns under the fork's `thread_id`. When serving `t3_thread_read` and `t3 thread show`, T3 splices pre-fork history from `$.forkedFrom.threadId` through `$.forkedFrom.runId` (for example, fork `1827265a-…` stores 10 post-fork rows in SQLite, while `t3 thread show` returns 22 messages including 12 inherited parent messages).
- **Subagents**: tracked in `orchestration_v2_projection_subagents` and projected as full child threads in `orchestration_v2_projection_threads` with `lineage.relationshipToParent = "subagent"`.
  - `origin = "app_owned"`: T3 `delegate_task` runs (`child_thread_id` like `thread:delegated-task:…`, tracks `completion_delivery_state` such as `'delivered'` or `'acknowledged'`).
  - `origin = "provider_native"`: subagents spawned by the underlying provider (such as Antigravity `invoke_subagent`), projected under `thread:subagent:<hex>` with their own messages and turn items.
- **Workflow step threads**: marked `lineage.workflowStep = true`; hidden from UI thread lists and from `t3_thread_list` when `includeSubagents: false`, but included when `includeSubagents` is omitted or `true`.
- **Context transfers & handoffs**:
  - `orchestration_v2_projection_context_transfers`: records cross-thread or cross-provider transfers (`type` ∈ `'fork' | 'provider_handoff' | 'merge_back' | 'subagent_spawn' | 'subagent_result'`).
  - `orchestration_v2_projection_context_handoffs`: records summary and context packets built when switching providers or starting forks (`strategy` observed: `'full_thread_summary'`, `'manual_context'`).

## Provider session mapping and isolated provider homes

`orchestration_v2_projection_provider_threads` links T3 threads to underlying provider sessions:

- `provider` / `driver` / `provider_instance_id`: observed values `antigravity`, `codex`, `claudeAgent`, `opencode`.
- `json_extract(payload_json, '$.nativeThreadRef')`: `{ "driver": "antigravity"|"codex"|…, "nativeId": "<provider-session-id>", "strength": "strong"|"weak" }`.
- A single T3 `thread_id` can have multiple rows (for example, after a provider or model handoff, or when a pending row resolves to the native ID).
- **Antigravity isolation**: T3 Code runs Antigravity ACP with `GEMINI_HOME` set to `~/.t3/userdata/providers/antigravity/<sha256(instanceId)>/` and `ANTIGRAVITY_APP_DATA_DIR` set to `…/antigravity-acp/`. Those conversations do **not** appear under `~/.gemini/antigravity*`; inspect them under `~/.t3/userdata/providers/antigravity/<sha256>/antigravity-acp/` using the Antigravity schema.
- **Codex & Claude**: default `codex` and `claudeAgent` instances write to `~/.codex/` and `~/.claude/`; non-default Codex instances can use a shadow home at `~/.t3/userdata/providers/codex/<instanceId>/shadow/`.

## Legacy v1 storage (state.sqlite)

Before orchestration v2, T3 Code stored history in `~/.t3/userdata/state.sqlite` (54 migrations in the inspected database). Upgrading to v2 imports v1 threads into `statev2.sqlite` (recorded in `orchestration_v2_legacy_imports` with `historyOrigin = "v1_import"`) while leaving `state.sqlite` on disk.

Key v1 tables in `state.sqlite`:

- `projection_threads(thread_id, project_id, title, branch, worktree_path, latest_turn_id, created_at, updated_at, deleted_at, …)`
- `projection_thread_messages(message_id, thread_id, turn_id, role, text, is_streaming, created_at, updated_at, attachments_json, context_json)` — plain `text` column (not wrapped in `payload_json`)
- `projection_thread_activities(activity_id, thread_id, turn_id, tone, kind, summary, payload_json, created_at, sequence)`
- `projection_thread_proposed_plans(plan_id, thread_id, turn_id, plan_markdown, …)`
- `projection_thread_sessions(thread_id, status, provider_name, provider_session_id, provider_thread_id, …)`
- `projection_projects(project_id, title, workspace_root, …)`

`statev2.sqlite` still contains empty or legacy `projection_threads`, `projection_thread_messages`, `projection_thread_sessions`, and `projection_thread_pull_requests` tables from earlier migrations; ignore them for v2 threads and query `orchestration_v2_projection_*` instead.

## Compaction, deletion, and WAL sandbox caveats

- **Background compaction (`compacted-at-v2`)**: every 6 hours (`COMPACTION_INTERVAL = hours(6)`), `ProjectionMaintenance.pruneEventStore` prunes already-projected rows from `orchestration_events` and `orchestration_command_receipts` and reclaims SQLite pages. It does **not** delete active thread projections (`orchestration_v2_projection_*`), so thread history persists until manually deleted.
- **Thread deletion**: deleting a thread in v2 sets `deleted_at` on `orchestration_v2_projection_threads`, overwrites `title` with `"Deleted thread"`, and deletes its rows from `orchestration_v2_projection_messages` and `orchestration_v2_projection_turn_items`. For threads imported from v1 (`historyOrigin = "v1_import"`), the pre-migration titles and messages still survive in `~/.t3/userdata/state.sqlite` unless that file was removed.
- **Read-only WAL access and TTY truncation**: open `statev2.sqlite` and `state.sqlite` with `file:<db>?mode=ro` first so live `.sqlite-wal` writes remain visible. In a read-only sandbox where no `-shm` file exists, `?mode=ro` fails with `SQLITE_CANTOPEN (14)` (`unable to open database file`). Fall back to `file:<db>?immutable=1` only on that error, because `immutable=1` ignores any uncheckpointed `-wal` tail. Always pass `-batch -init /dev/null -list -noheader` so `~/.sqliterc` cannot switch output modes and macOS `/usr/bin/sqlite3` will not silently truncate long columns when writing directly to a TTY.
