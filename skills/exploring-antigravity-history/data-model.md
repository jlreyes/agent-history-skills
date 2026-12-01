# Google Antigravity Conversation Storage — Data Model

Verified on **macOS** on **2026-12-01** against **Antigravity CLI (`agy`) 1.5.21** and **Antigravity App 2.36.0** (`ANTIGRAVITY_LS_VERSION=hub-2.36.0`; current public App download is 2.37.0). Evidence comes from live Connect `ConversationService` calls, a live headless `agy -p` probe, binary and protobuf inspection of `agy` and `language_server`, official documentation (`antigravity.google/llms.txt`), and all 7 local conversation databases and 6 JSONL transcript pairs (741 step records across App, CLI, and subagent runs; 0 malformed lines).

## Contents

- [Directory layout](#directory-layout)
- [Native read interfaces](#native-read-interfaces)
- [conversation_summaries.db (index and FTS5)](#conversation_summariesdb-index-and-fts5)
- [JSONL transcripts (transcript.jsonl and transcript_full.jsonl)](#jsonl-transcripts-transcriptjsonl-and-transcript_fulljsonl)
- [Brain sidecars, subagents, and artifacts](#brain-sidecars-subagents-and-artifacts)
- [Per-conversation trajectory database (conversations/\<id\>.db)](#per-conversation-trajectory-database-conversationsiddb)
- [CLI caches, history.jsonl, and project configs](#cli-caches-historyjsonl-and-project-configs)
- [Retention, compaction, and caveats](#retention-compaction-and-caveats)

## Directory layout

Every Antigravity surface stores its data under `$HOME/.gemini/` on macOS and Linux (`%USERPROFILE%\.gemini\` on Windows), with one subdirectory per surface and a shared `~/.gemini/config/` tree:

```
~/.gemini/
├── antigravity/                                      # Antigravity App (2.0 desktop / hub)
│   ├── conversation_summaries.db (+ -wal, -shm)      # summary table + FTS5 index
│   ├── conversations/<id>.db (+ -wal, -shm)          # canonical protobuf step store
│   ├── conversations_precompact/<id>.db              # backups from `agy conversations compact`
│   ├── annotations/<id>.pbtxt                        # user annotations (title, pinned, preset)
│   ├── presence/<id>.lock                            # active-session lock files
│   ├── daemon/hub_<port>.json                        # running Hub / language_server endpoint
│   └── brain/<id>/                                   # artifacts + readable JSONL logs
│       ├── <artifact>.md (+ .metadata.json)          # user-facing plans, reports, walkthroughs
│       ├── .user_uploaded/                           # attached images/files
│       ├── scratch/                                  # agent scratch files
│       ├── browser_sandbox/{uploads,references}/     # browser subagent staging
│       └── .system_generated/
│           ├── logs/
│           │   ├── transcript.jsonl                  # compact JSONL transcript (~4 KB field cap)
│           │   ├── transcript_full.jsonl             # full model-visible JSONL transcript
│           │   └── chunks/{transcript,transcript_full}/00000000.jsonl
│           ├── steps/<step-index>/output.txt         # raw tool output spilled past model cap
│           ├── subagents/<subagent-id>.json          # spawned subagent metadata
│           ├── messages/{<msg-id>.json,read.json,undelivered/}
│           └── tasks/task-<N>.log                    # background command logs
├── antigravity-cli/                                  # Antigravity CLI (`agy`)
│   ├── conversation_summaries.db (+ -wal, -shm)      # same schema as App
│   ├── conversations/<id>.db                         # same schema as App
│   ├── brain/<id>/…                                  # same layout as App (once steps > 0)
│   ├── presence/<id>.lock
│   ├── history.jsonl                                 # interactive TUI prompt/slash-command log
│   ├── settings.json                                 # CLI settings (`pickerGrouping`, `modelProvider`, …)
│   └── cache/
│       ├── last_conversations.json                   # cwd path → most recent conversation ID
│       ├── conversation_metadata.json                # cached picker summaries across CLI + App
│       └── default_project_id.txt                    # "default-cli-project"
├── antigravity-ide/                                  # standalone Antigravity IDE (same layout)
└── config/
    ├── config.json                                   # shared user settings
    ├── AGENTS.md / skills.json / hooks.json / mcp_config.json
    ├── plugins/
    └── projects/<project-id>.json                    # project definitions (id, name, folder URIs)
```

On macOS, `~/Library/Application Support/Antigravity/` holds only Electron window and Chromium state (`window_state.json`, `app_storage.json`, caches), not conversation history. Inside `~/.gemini/antigravity*/`, runtime siblings—`agyhub_summaries_proto.pb`, `jetbox_summaries_proto.pb`, `antigravity_state.pbtxt`, `jetski_state.pbtxt`, `cli.log`, `log/`, `implicit/`, `persistent_terminals/`, `plugin_data/`, and `sidecar_data/`—likewise contain no transcripts.

In child shells spawned by Antigravity, the harness exports `ANTIGRAVITY_APP_DATA_DIR` (active `<appDataDir>`), `ANTIGRAVITY_CONVERSATION_ID`, `ANTIGRAVITY_TRAJECTORY_ID`, `ANTIGRAVITY_PROJECT_ID`, `ANTIGRAVITY_LS_ADDRESS`, and `ANTIGRAVITY_CSRF_TOKEN`. Setting `ANTIGRAVITY_APP_DATA_DIR` or `ANTIGRAVITY_GEMINI_DIR` in the caller's environment does **not** move `agy`'s `~/.gemini/antigravity-cli` storage root.

## Native read interfaces

### 1. Connect `ConversationService` (Antigravity App / IDE)

When `ANTIGRAVITY_LS_ADDRESS` (`host:port`) and `ANTIGRAVITY_CSRF_TOKEN` are set, send `POST` requests to `http://$ANTIGRAVITY_LS_ADDRESS/product.v1.ConversationService/<Method>` with headers `Content-Type: application/json`, `Connect-Protocol-Version: 1`, and `x-antigravity-csrf-token: $ANTIGRAVITY_CSRF_TOKEN`:

- `ListConversations`: accepts `{pageSize (default 20, max 100), pageToken, projectId, parentConversationId, tags[], includeArchived}` and returns `{conversations: [<Conversation>], nextPageToken}`. Excludes archived conversations and child subagents by default; pass `"includeArchived": true` or `"parentConversationId": "<id>"` (`""` for top-level only) to include them. Queries only the running server's `<appDataDir>` and omits CLI conversations in `~/.gemini/antigravity-cli`.
- `GetConversation`: accepts `{conversationId}` and returns `{id, metadata: {createTime, projectId, environmentId, parentConversationId, rootConversationId, tags}, annotations: {title, tags, archived, pinned, starred, conversationGroupId}, state: {summary, runState, updateTime}}`. `runState` is `RUN_STATE_IDLE`, `RUN_STATE_RUNNING`, or `RUN_STATE_CANCELLING`.

`CreateConversation`, `UpdateConversation`, and `DeleteConversation` mutate state; never call them for history inspection. No `ConversationService` RPC returns step-level messages—read `transcript.jsonl` or `transcript_full.jsonl` for message bodies.

### 2. `agy conversations list` (CLI)

`agy conversations list [--sort size|age] [--limit <N|0>]` is read-only. It prints `ID`, `SIZE` (including `.db-wal`), `MODIFIED`, `STATUS` (`active` when locked in `presence/`, otherwise `idle`), and `TITLE` (title, first-prompt preview, or `(untitled)`), plus pre-compact backup totals when `conversations_precompact/` is non-empty. It lists only top-level conversations in `~/.gemini/antigravity-cli/conversations/`; subagents appear only in `agy conversations clean … --dry-run` subtree previews.

## conversation_summaries.db (index and FTS5)

Each `<appDataDir>` contains a WAL-mode SQLite index (`search_schema_version.version = 3`).

### `conversation_summaries` (21 columns)

```sql
CREATE TABLE `conversation_summaries` (
  `conversation_id` text PRIMARY KEY,
  `title` text NOT NULL DEFAULT "",
  `preview` text NOT NULL DEFAULT "",
  `step_count` integer NOT NULL DEFAULT 0,
  `last_modified_time` datetime NOT NULL,
  `workspace_uris` text NOT NULL,              -- JSON string array, e.g. '["file:///Users/me/repo"]'
  `status` text NOT NULL DEFAULT "",          -- CASCADE_RUN_STATUS_IDLE | _RUNNING | _BUSY | _UNSPECIFIED
  `source` text NOT NULL DEFAULT "",          -- e.g. CORTEX_TRAJECTORY_SOURCE_CLI, or "" on App runs
  `project_id` text NOT NULL DEFAULT "",      -- matches ~/.gemini/config/projects/<id>.json
  `agent_name` text NOT NULL DEFAULT "",      -- subagent type (e.g. "self", "research", "browser"), "" on main
  `parent_conversation_id` text NOT NULL DEFAULT "",
  `nesting_depth` integer NOT NULL DEFAULT 0, -- 0 = top-level, 1+ = subagent
  `battle_id` text NOT NULL DEFAULT "",
  `winning_conversation_id` text NOT NULL DEFAULT "",
  `not_fully_idle` numeric NOT NULL DEFAULT false,
  `killed` numeric NOT NULL DEFAULT false,    -- 1 on killed subagents
  `last_user_input_time` datetime NOT NULL,
  `last_user_input_step_index` integer NOT NULL DEFAULT -1,
  `app_data_dir` text NOT NULL DEFAULT "",    -- e.g. "antigravity" or "antigravity-cli"
  `raw_summary` blob,                         -- serialized protobuf summary
  `group_id` text NOT NULL DEFAULT ""
);
```

- **Cross-surface syncing**: the running App watches `~/.gemini/antigravity-cli/conversations` and copies CLI summary rows into `~/.gemini/antigravity/conversation_summaries.db` with `source = "CORTEX_TRAJECTORY_SOURCE_CLI"`. On synced rows in the observed corpus, `app_data_dir` was `"antigravity"`, so check `source LIKE '%CLI%'` alongside `app_data_dir` when attributing a conversation's surface.
- **Zero-step sentinel timestamps**: conversations with `step_count = 0` store `0001-01-01 00:00:00+00:00` in both `last_modified_time` and `last_user_input_time`. Subagents also store `0001-01-01 00:00:00+00:00` in `last_user_input_time`, `-1` in `last_user_input_step_index`, and empty strings in `title` and `preview`.
- `conversation_parents(conversation_id TEXT PRIMARY KEY, parent_id TEXT NOT NULL) WITHOUT ROWID` exists in the schema but held 0 rows in the observed corpus. Read `conversation_summaries.parent_conversation_id` or `.system_generated/subagents/*.json` for subagent lineage instead.

### `conversations_fts` (FTS5 virtual table)

```sql
CREATE VIRTUAL TABLE conversations_fts USING fts5(
  conversation_id UNINDEXED, chunk_index UNINDEXED,
  chunk_first_step UNINDEXED, chunk_last_step UNINDEXED,
  last_modified_time UNINDEXED, step_count UNINDEXED,
  last_step_created_at UNINDEXED, archived UNINDEXED,
  user_step_byte_offsets UNINDEXED, agent_step_byte_offsets UNINDEXED,
  title, workspace, project, user_body, agent_body,
  tokenize = 'unicode61 remove_diacritics 2', prefix = '1 2 3'
);
```

- **Split metadata and body rows**: each indexed conversation writes one metadata row at `chunk_index = -1`—populating `title`, `workspace`, `project`, `step_count`, `last_step_created_at` (epoch nanoseconds), and `archived` while leaving `user_body` and `agent_body` empty—plus one or more body rows at `chunk_index >= 0` that populate `user_body`, `agent_body`, `chunk_first_step`, `chunk_last_step`, and JSON `[[step_idx, byte_offset], …]` offset maps while leaving `title`, `workspace`, and `project` empty. Always `JOIN conversation_summaries USING (conversation_id)` when querying `conversations_fts` so body matches carry titles and timestamps.
- **Coverage boundary**: each surface's `conversations_fts` indexes titles, workspace and project names, user prompts, and model replies for interactive top-level conversations in that surface's `<appDataDir>`. CLI rows mirrored into the App's `conversation_summaries` table are summary-only and do not enter the App's `conversations_fts`. Subagents (`nesting_depth > 0`), thinking blocks, tool calls and outputs, artifacts, and headless `agy -p` runs (unindexed in `antigravity-cli/conversation_summaries.db` in the observed corpus) are excluded; scan `transcript_full.jsonl` for exhaustive search.

### Read-only WAL access in sandboxes

Opening a WAL-mode SQLite file with `?mode=ro` reads uncheckpointed `.db-wal` frames whenever `.db-shm` is accessible or can be created. By contrast, `?immutable=1` skips lock and `-shm` handling completely and ignores `.db-wal`: on an active conversation database, `mode=ro` returned all 109 steps while `immutable=1` returned only the 91 checkpointed steps (`PRAGMA journal_mode` also reports `delete` under `?immutable=1` even though header bytes `18..19` are `02 02` for WAL). However, if a database has been checkpointed and no `-shm` file is on disk, `?mode=ro` fails inside a read-only sandbox with `SQLITE_CANTOPEN (14)` (`unable to open database file`) because SQLite cannot create `-shm`. Try `?mode=ro` first and fall back to `?immutable=1` only on `unable to open database file`.

## JSONL transcripts (transcript.jsonl and transcript_full.jsonl)

`chatconverters.StepToSummaryJSON` writes `<appDataDir>/brain/<id>/.system_generated/logs/transcript.jsonl` (compact) and `transcript_full.jsonl` (untruncated model-visible fields). Each pair has matching line counts and 1:1 line numbers (6 pairs, 741 lines each in the observed corpus). `.system_generated/logs/chunks/transcript/*.jsonl` and `chunks/transcript_full/*.jsonl` hold ~100 KB (102,400-byte) slices that concatenate byte-for-byte to the top-level JSONL files.

### Step fields

| Field | Types | Notes |
|-------|-------|-------|
| `step_index` | all | 0-based integer step index within the trajectory; internal non-rendered trajectory steps can leave gaps between consecutive JSONL `step_index` values |
| `source` | all | `CortexStepSource` without prefix: `USER_EXPLICIT` (10), `MODEL` (712), `SYSTEM` (15), `SYSTEM_SDK` (4); enum also defines `USER_IMPLICIT`, `UNSPECIFIED` |
| `type` | all | `CortexStepType` without prefix — observed: `GENERIC` (518), `PLANNER_RESPONSE` (194), `SYSTEM_MESSAGE` (18), `USER_INPUT` (10), `ERROR_MESSAGE` (1) |
| `status` | all | `CortexStepStatus` without prefix — observed: `DONE` (726), `RUNNING` (8), `ERROR` (7); enum also defines `CLEARED`, `CANCELED`, `GENERATING`, `HALTED`, `INTERRUPTED`, `INVALID`, `PENDING`, `QUEUED`, `WAITING`, `UNSPECIFIED` |
| `created_at` | all | UTC RFC 3339 timestamp (`YYYY-MM-DDTHH:MM:SSZ`) |
| `content` | `USER_INPUT`, `SYSTEM_MESSAGE`, `GENERIC`, `PLANNER_RESPONSE` | Text payload; omitted on `PLANNER_RESPONSE` turns that only think or call tools (present on 15 of 194 planner steps) |
| `thinking` | `PLANNER_RESPONSE` | Model reasoning text (136 of 194 planner steps; omitted when empty) |
| `tool_calls` | `PLANNER_RESPONSE` | Array of `{name, args}` (166 of 194 planner steps). `args` is a string-valued map whose string arguments are JSON-quoted (e.g. `{"Path": "\"/abs/file\""}`) |
| `model` | `PLANNER_RESPONSE` | Resolved model ID (e.g. `gemini-4-carbon-high`, `gemini-4-neon-high`) |
| `input_tokens`, `cache_read_tokens`, `output_tokens` | `PLANNER_RESPONSE` | Per-step token usage integers |
| `media` | `USER_INPUT` | Optional array of `{mime_type, uri}` for attached images/files (3 observed) |
| `error` | `ERROR_MESSAGE`, `GENERIC` | Error string on failed tool executions (`GENERIC` with `status: "ERROR"`) or API/model errors (`ERROR_MESSAGE`) |
| `truncated_fields` | compact `transcript.jsonl` only | Array of field names truncated in `transcript.jsonl` — observed on `GENERIC.content` (236), `PLANNER_RESPONSE.tool_calls` (13), `SYSTEM_MESSAGE.content` (3), `PLANNER_RESPONSE.content` (1). Never present in `transcript_full.jsonl` |

The binary also defines converters for specialized Cortex step types (`ASK_QUESTION`, `INVOKE_SUBAGENT`, `FILE_CHANGE`, `EXECUTE_NOTEBOOK`, `FINISH`, `WAIT`, `DIRECTORY_RULES`, `EPHEMERAL_MESSAGE`, `PLAN_INPUT`), though current agent tool loops serialize most tool executions as `PLANNER_RESPONSE` (`tool_calls`) followed by `GENERIC` results.

### Prompt, comment, and message wrappers

- **Human prompts (`USER_INPUT`)**: `.content` wraps typed input in `<USER_REQUEST>\n…\n</USER_REQUEST>`, followed by harness-injected `<ADDITIONAL_METADATA>…</ADDITIONAL_METADATA>` (timestamp and uploaded media notes) and optional `<USER_SETTINGS_CHANGE>…</USER_SETTINGS_CHANGE>`. When the user submits inline review comments on an artifact, `Comments on artifact URI: file://…\n\nSelection:…\nComment: "…"` appears *before* `<USER_REQUEST>` in the same `.content` string. Strip the trailing metadata blocks and unwrap `</?USER_REQUEST>` rather than extracting only the `<USER_REQUEST>` body, or you will drop those review comments.
- **System and inter-agent messages (`SYSTEM_MESSAGE`)**:
  - `source: "SYSTEM_SDK"`: `SessionStart` and other harness hook injections (`<SYSTEM_MESSAGE>\nThe following system message was injected by a SessionStart hook:…`).
  - `source: "SYSTEM"`: runtime notifications wrapped in `<SYSTEM_MESSAGE>\n[Message] timestamp=… sender=<sender> priority=… content=…\n</SYSTEM_MESSAGE>`. A `sender` of `<uuid>/task-<N>` marks a background shell or task notification. A `sender` without a `/task-` suffix (a conversation UUID or swarm roster name) marks either a subagent/peer `send_message` reply or a subagent's delegated prompt, which is always the first `source: "SYSTEM"` step in a subagent transcript (step `0`, or step `1+` when `SessionStart` `SYSTEM_SDK` hook messages run first).
- **Three-tier output truncation**:
  1. `transcript.jsonl` truncates individual fields around ~4 KB and records their names in `truncated_fields`.
  2. `transcript_full.jsonl` stores the full model-visible step JSON.
  3. When a tool output exceeds the model-visible cap (~46 KB / 800 lines), *both* JSONL files store a preview header linking to `file://<appDataDir>/brain/<id>/.system_generated/steps/<step_index>/output.txt`, which holds the complete raw output on disk.

## Brain sidecars, subagents, and artifacts

Under `<appDataDir>/brain/<id>/`:

- `.system_generated/subagents/<sub-id>.json`:
  ```json
  {
    "conversationId": "2a0738cc-…",
    "subagentDescriptor": { "typeName": "self", "role": "Mac Studio & Fable/hm Researcher" },
    "state": "SUBAGENT_STATE_ALIVE",
    "spawnStepIndex": 11,
    "workspaceUris": ["file:///Users/me/Documents"]
  }
  ```
  `state` ∈ `SUBAGENT_STATE_ALIVE` | `SUBAGENT_STATE_KILLED` | `SUBAGENT_STATE_UNSPECIFIED`. Each subagent is a full conversation (`conversations/<sub-id>.db` + `brain/<sub-id>/`) under the same `<appDataDir>`.
- `.system_generated/messages/`: `<msg-id>.json` (`{id, recipient, sender, priority, timestamp, renderDetails|content|stepPayload}` — user messages store base64 protobuf `stepPayload`), `read.json` (`{<msg-id>: true}`), and `undelivered/`.
- `.system_generated/tasks/task-<N>.log`: raw stdout/stderr of background commands.
- `<artifact>.md` + `<artifact>.md.metadata.json`: `{summary, updatedAt, requestFeedback, userFacing}`.
- `annotations/<id>.pbtxt` (under `<appDataDir>/annotations/`): textproto storing `title`, `last_user_view_time`, `pinned`, `starred`, `archived`, `permission_preset`.

## Per-conversation trajectory database (conversations/\<id\>.db)

SQLite 3 (`PRAGMA user_version = 1`, page size 32,768, WAL mode). Tables:

- `trajectory_meta(trajectory_id TEXT PRIMARY KEY, cascade_id TEXT, trajectory_type INTEGER, source INTEGER)` — `cascade_id` equals the conversation ID (`<id>`).
- `steps(idx INTEGER PRIMARY KEY, step_type INTEGER, status INTEGER, has_subtrajectory NUMERIC, metadata BLOB, error_details BLOB, permissions BLOB, task_details BLOB, render_info BLOB, step_payload BLOB, step_format INTEGER)` — `step_payload` and sidecar columns store binary `exa.cortex_pb` protobuf messages (`step_format = 0`). `steps` includes internal bookkeeping entries (such as checkpoints) that are omitted from `transcript.jsonl`, so `conversation_summaries.step_count` and `max(idx)+1` can exceed the JSONL line count (for example, 233 DB steps vs 232 JSONL lines on `ee5b66ab`).
- `gen_metadata(idx, data BLOB, size)`, `executor_metadata(idx, data BLOB)`, `parent_references(idx, data BLOB)`, `trajectory_metadata_blob(id TEXT DEFAULT "main", data BLOB)`, `battle_mode_infos(idx, data BLOB)`.

Read `transcript.jsonl` or `transcript_full.jsonl` instead of decoding `steps.step_payload` protobufs.

## CLI caches, history.jsonl, and project configs

- `~/.gemini/antigravity-cli/cache/last_conversations.json`: `{ "/abs/workspace/path": "<conversation-id>" }`. Updated by both interactive `agy` and headless `agy -p`; read by `agy -c` / `--continue`.
- `~/.gemini/antigravity-cli/cache/conversation_metadata.json`: `{ "conversations": { "<id>": { "summary": {…}, "is_internal": bool, "last_modified_time": "…" } } }` — caches both `antigravity-cli` and `antigravity` summaries (`AppDataDir` field) for the CLI `/resume` picker (**CLI** and **Other** tabs) and marks subagents `is_internal: true`.
- `~/.gemini/antigravity-cli/history.jsonl`: `{ "display": "/model", "timestamp": 1796075592035, "workspace": "/Users/me", "type": "slash_command" }` (`timestamp` in epoch ms). Records interactive TUI prompt and command entries only; headless `agy -p` runs do not write here.
- `~/.gemini/config/projects/<project-id>.json`: `{ "id": "<uuid>", "name": "<repo-or-folder>", "projectResources": { "resources": [{ "gitFolder": { "folderUri": "file:///…", "defaultBranch": "main" } } | { "folderUri": "file:///…" }] } }`. CLI sessions without `--project` use `default-cli-project`.

## Retention, compaction, and caveats

- Saved conversations persist indefinitely by default; `v2.35.0` and `agy 1.5.x` removed the older App history limits and CLI 500-conversation startup cap.
- `agy conversations compact` deduplicates metadata and vacuums idle `conversations/<id>.db` files (≥10 MB by default, idle ≥10 min, not locked in `presence/`), moving the original DB to `<appDataDir>/conversations_precompact/<id>.db` (`--undo` restores it; `--delete-backups` removes backups). Both `clean` and `compact` preserve user-facing artifact files in `brain/<id>/`.
- Verified on macOS (`agy 1.5.21`, `Antigravity.app 2.36.0`). IDE extensions (VS Code, JetBrains, Android Studio, Visual Studio, Zed, Xcode, Eclipse) share the `agy` and `language_server` backend under `~/.gemini/`, while editor-specific UI caches live in each host editor's storage and were not inspected on this machine.
