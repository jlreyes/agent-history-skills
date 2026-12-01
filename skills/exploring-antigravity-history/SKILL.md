---
name: exploring-antigravity-history
description: Finds and explores Google Antigravity (App, IDE, and agy CLI) conversation history. Use native read-only conversation APIs and CLI listing first when available; use local SQLite indexes and JSONL transcripts when native retrieval cannot reach the target, is incomplete, or raw storage is explicitly requested. Use when the user asks to find, search, read, export, or resume a past Antigravity or agy conversation, session, or transcript.
compatibility: Recipes require Bash or Zsh, sqlite3, and jq; ripgrep (rg) and curl are used when available. Storage lives under ~/.gemini/ on macOS and Linux (%USERPROFILE%\.gemini\ on Windows).
allowed-tools: Bash(agy *) Bash(sqlite3 *) Bash(jq *) Bash(rg *) Bash(grep *) Bash(curl *) Bash(find *) Bash(sort *) Bash(awk *) Bash(head *) Bash(basename *) Bash(dirname *) Bash(printf *) Bash(tr *)
metadata:
  author: jlreyes
---

# Exploring Antigravity History

Use the narrowest read-only interface that answers the request:

- **App or IDE agent shell** (`ANTIGRAVITY_LS_ADDRESS` and `ANTIGRAVITY_CSRF_TOKEN` set): call Connect `ConversationService` (`ListConversations`, `GetConversation`) first for live metadata, titles, project IDs, run state, and subagent lineage (`parentConversationId`).
- **CLI sessions**: run `agy conversations list --limit 0` (read-only) for saved CLI conversation IDs, sizes, activity status, and titles.

Neither native interface returns turn-by-turn transcripts, and each covers only its own surface: `ListConversations` omits CLI sessions, archived sessions unless `"includeArchived": true`, and subagents unless `"parentConversationId"` is set; `agy conversations list` omits App/IDE sessions and subagents. Read local storage when native interfaces are unavailable, when searching across surfaces or message bodies, when reading transcripts or subagent runs, or when the user asks for raw storage detail. Do not run `agy -r` / `--continue`, `UpdateConversation`, `agy conversations clean`, or `agy conversations compact` merely to inspect history, as they resume, mutate, or delete sessions.

## Storage locations

Surface roots live under `~/.gemini/` on macOS and Linux (`%USERPROFILE%\.gemini\` on Windows):

- `~/.gemini/antigravity` — Antigravity App (2.0 desktop)
- `~/.gemini/antigravity-cli` — Antigravity CLI (`agy`)
- `~/.gemini/antigravity-ide` — standalone Antigravity IDE

Inside an Antigravity agent shell, `ANTIGRAVITY_APP_DATA_DIR` gives the active surface's `<appDataDir>` and `ANTIGRAVITY_CONVERSATION_ID` gives the current conversation ID. Neither variable relocates `agy`'s own storage root (`~/.gemini/antigravity-cli`).

| Path | What it holds |
|------|---------------|
| `<appDataDir>/conversation_summaries.db` | SQLite metadata index (`conversation_summaries`) and FTS5 search table (`conversations_fts`) |
| `<appDataDir>/brain/<id>/.system_generated/logs/transcript.jsonl` | Compact JSONL step transcript (~4 KB per-field truncation; lists `truncated_fields`) |
| `<appDataDir>/brain/<id>/.system_generated/logs/transcript_full.jsonl` | Full model-visible JSONL step transcript (no `truncated_fields` cap) |
| `<appDataDir>/brain/<id>/.system_generated/steps/<idx>/output.txt` | Raw untruncated tool output when a step exceeds the model-visible token/byte cap |
| `<appDataDir>/brain/<id>/.system_generated/subagents/<sub-id>.json` | Subagent descriptors (`typeName`, `role`, `state`, `spawnStepIndex`, `workspaceUris`) |
| `<appDataDir>/brain/<id>/<name>.md` (+ `.metadata.json`) | User-facing conversation artifacts (plans, walkthroughs, reports) |
| `<appDataDir>/conversations/<id>.db` | Canonical per-conversation SQLite trajectory store (protobuf `steps` blobs); pre-compact backups live in `<appDataDir>/conversations_precompact/` |
| `~/.gemini/antigravity-cli/cache/last_conversations.json` | Workspace absolute path → most recent CLI conversation ID (`agy -c`) |
| `~/.gemini/antigravity-cli/history.jsonl` | Interactive CLI TUI input log (`{display, timestamp, workspace, type}`); headless `agy -p` does not append to it |
| `~/.gemini/config/projects/<project-id>.json` | Shared project definitions (`id`, `name`, `projectResources.resources[]` folder URIs) |

**Retention**: neither the App (since `v2.35.0`) nor the CLI auto-deletes saved conversations. Deletion (`agy conversations clean`, TUI `F4`, `DeleteConversation`) and offline database compaction (`agy conversations compact`) are manual.

## Schema (quick reference)

Read `transcript.jsonl` for fast step-level inspection (it truncates fields over ~4 KB, such as large `GENERIC` tool outputs, and lists them in `truncated_fields`), `transcript_full.jsonl` for untruncated prose and model-visible tool outputs, and `file://…/.system_generated/steps/<idx>/output.txt` when tool output exceeds the model-visible cap. Do not read `conversations/<id>.db` for prose; its `steps.step_payload` column stores binary protobuf (see [data-model.md](data-model.md)).

Each JSONL line is one step object (`step_index`, `source`, `type`, `status`, `created_at`):

- `USER_INPUT` (`source: "USER_EXPLICIT"`): `.content` wraps the user prompt in `<USER_REQUEST>…</USER_REQUEST>`, preceded by inline `Comments on artifact URI: …` blocks when the user comments on an artifact and followed by `<ADDITIONAL_METADATA>` and `<USER_SETTINGS_CHANGE>` blocks; optional `.media[]` (`{mime_type, uri}`).
- `PLANNER_RESPONSE` (`source: "MODEL"`): `.content` (user-visible reply, omitted on pure tool turns), `.thinking` (reasoning), `.tool_calls[]` (`{name, args}` where values inside `args` are JSON-encoded strings), `.model`, `.input_tokens`, `.cache_read_tokens`, `.output_tokens`.
- `GENERIC` (`source: "MODEL"`): tool execution output in `.content`, optional `.error`; `status` is `DONE`, `ERROR`, `RUNNING`, or `CLEARED`.
- `SYSTEM_MESSAGE` (`source: "SYSTEM"` or `"SYSTEM_SDK"`): delegated subagent prompts and inter-agent replies (`source: "SYSTEM"`, `[Message] timestamp=… sender=<sender> …`), background task notifications (`sender=<uuid>/task-<N>`), and hook injections (`source: "SYSTEM_SDK"`). Subagent conversations have no initial `USER_INPUT`; their delegated prompt is the first `SYSTEM_MESSAGE` with `source: "SYSTEM"` at step `0`, or step `1+` when `SessionStart` `SYSTEM_SDK` hook messages run first.
- `ERROR_MESSAGE` (`source: "SYSTEM"`): model or API transport failures in `.error`.

**SQLite WAL sandbox pitfall**: Antigravity databases use WAL mode. Open with `file:<db>?mode=ro` first so live `.db-wal` writes stay visible. In a read-only filesystem sandbox, opening a checkpointed WAL database without an existing `-shm` file fails with `unable to open database file (14)`. Fall back to `file:<db>?immutable=1` only on that error, because `immutable=1` ignores any uncheckpointed `.db-wal` tail. Pass `-list -noheader` to `sqlite3` so a user's `~/.sqliterc` does not change the output format.

**Duplicate log chunks pitfall**: `.system_generated/logs/chunks/transcript/*.jsonl` and `chunks/transcript_full/*.jsonl` hold 100 KB slices that concatenate to `transcript.jsonl` and `transcript_full.jsonl`. Read `transcript.jsonl` or `transcript_full.jsonl` directly instead of globbing `*.jsonl`.

## Recipes

### List conversations via native interfaces

```bash
# Antigravity CLI (read-only; lists ~/.gemini/antigravity-cli conversations)
agy conversations list --sort age --limit 0

# Antigravity App / IDE shell (when ANTIGRAVITY_LS_ADDRESS & ANTIGRAVITY_CSRF_TOKEN are set)
curl -sS -X POST \
  "http://$ANTIGRAVITY_LS_ADDRESS/product.v1.ConversationService/ListConversations" \
  -H "Content-Type: application/json" \
  -H "Connect-Protocol-Version: 1" \
  -H "x-antigravity-csrf-token: $ANTIGRAVITY_CSRF_TOKEN" \
  -d '{"pageSize": 50, "includeArchived": true}' |
  jq -r '(.conversations // [])[] | "\((.state.updateTime // "-")[:19])  \(.id[:12])  \(.state.runState // "-")  \([.annotations.title, ((.state.summary // "") | gsub("\\s+"; " ") | .[:60]), "(untitled)"] | map(select(. != null and . != "")) | first)"'
```

Pass `"parentConversationId": "<id>"` to `ListConversations` to list a conversation's subagents; the endpoint returns `{}` when none exist.

### List recent conversations across all surfaces (SQLite)

```bash
GEMINI_ROOT="$HOME/.gemini"
query_ro() {
  local out
  if out=$(sqlite3 -list -noheader -separator ' | ' "file:${1}?mode=ro" "$2" 2>&1); then
    [ -n "$out" ] && printf '%s\n' "$out" || true
  elif printf '%s' "$out" | grep -q 'unable to open database file'; then
    sqlite3 -list -noheader -separator ' | ' "file:${1}?immutable=1" "$2"
  else
    printf '%s\n' "$out" >&2; return 1
  fi
}
find "$GEMINI_ROOT" -maxdepth 2 -path '*/antigravity*/conversation_summaries.db' -type f 2>/dev/null |
  while IFS= read -r db; do
    surf=$(basename "$(dirname "$db")")
    query_ro "$db" "
      SELECT substr(last_modified_time,1,19),
             conversation_id,
             CASE
               WHEN source LIKE '%CLI%' OR app_data_dir = 'antigravity-cli' THEN 'cli'
               WHEN app_data_dir = 'antigravity-ide' OR '$surf' = 'antigravity-ide' THEN 'ide'
               ELSE 'app'
             END,
             CASE WHEN nesting_depth > 0 THEN 'sub:' || agent_name ELSE 'main' END,
             step_count,
             replace(coalesce(json_extract(workspace_uris,'\$[0]'), workspace_uris), '|', ' '),
             replace(replace(replace(coalesce(nullif(title,''), nullif(substr(preview,1,60),''), '(untitled)'), char(10), ' '), char(13), ' '), '|', '/')
      FROM conversation_summaries
      WHERE step_count > 0;"
  done | sort -t'|' -k2,2 -k1,1r | awk -F'|' '!seen[$2]++' | sort -r | head -30
```

The App's `conversation_summaries.db` can mirror CLI summary rows (`source = 'CORTEX_TRAJECTORY_SOURCE_CLI'`); deduplicating on `conversation_id` after sorting by `last_modified_time` keeps the freshest row. Add `AND nesting_depth = 0` to hide subagent conversations.

### Search conversations by keyword

Query `conversations_fts` in each surface's `conversation_summaries.db` first for interactive top-level conversations. Join `conversation_summaries` on `conversation_id` because body chunk rows (`chunk_index >= 0`) leave `title`, `workspace`, and `project` empty, and wrap literal terms in FTS5 double quotes (`"search-term"`) so FTS5 does not parse hyphens as column negations:

```bash
GEMINI_ROOT="$HOME/.gemini"
query_ro() {
  local out
  if out=$(sqlite3 -list -noheader -separator ' | ' "file:${1}?mode=ro" "$2" 2>&1); then
    [ -n "$out" ] && printf '%s\n' "$out" || true
  elif printf '%s' "$out" | grep -q 'unable to open database file'; then
    sqlite3 -list -noheader -separator ' | ' "file:${1}?immutable=1" "$2"
  else
    printf '%s\n' "$out" >&2; return 1
  fi
}
find "$GEMINI_ROOT" -maxdepth 2 -path '*/antigravity*/conversation_summaries.db' -type f 2>/dev/null |
  while IFS= read -r db; do
    query_ro "$db" "
      SELECT substr(s.last_modified_time,1,19),
             substr(s.conversation_id,1,12),
             replace(coalesce(nullif(s.title,''), '(untitled)'), '|', '/'),
             replace(replace(replace(snippet(conversations_fts, -1, '«', '»', '…', 12), char(10), ' '), char(13), ' '), '|', '/')
      FROM conversations_fts f
      JOIN conversation_summaries s ON s.conversation_id = f.conversation_id
      WHERE conversations_fts MATCH '\"SEARCH_TERM\"'
      ORDER BY s.last_modified_time DESC, f.chunk_index DESC;"
  done | awk -F'|' '!seen[$2]++' | sort -r | head -20
```

`MATCH` accepts standard FTS5 syntax (`"exact phrase"`, `title:foo`, `a OR b`, `pref*`). `conversations_fts` indexes titles, workspace and project names, user prompts, and agent replies for interactive top-level sessions; it omits subagents, headless `agy -p` runs, thinking, artifacts, and tool calls or outputs. To search every surface and subagent exhaustively:

```bash
find "$HOME/.gemini" -maxdepth 6 -path '*/antigravity*/brain/*/.system_generated/logs/transcript_full.jsonl' \
  -exec rg -l -- 'KEYWORD' {} + 2>/dev/null
```

### Resolve a partial conversation ID

```bash
ID="ee5b66ab"
case "$ID" in (*[!0-9a-fA-F-]*|'') echo 'Invalid ID prefix' >&2; exit 2;; esac
ID=$(printf '%s' "$ID" | tr '[:upper:]' '[:lower:]')
find "$HOME/.gemini" -maxdepth 3 -path "*/antigravity*/brain/${ID}*" -type d 2>/dev/null
```

### Dump a conversation transcript as readable markdown

This safe export reads `transcript_full.jsonl` so prompts, subagent reports, and replies over 4 KB are not cut off. It unwraps the outer `<USER_REQUEST>` envelope and strips trailing harness metadata while keeping inline artifact-review comments and literal tag text inside the prompt. It also renders subagent and peer `[Message]` turns, skips `/task-` background command outputs, and lists tool names without printing tool arguments or raw `GENERIC` outputs:

```bash
FILE=~/.gemini/antigravity/brain/<conversation-id>/.system_generated/logs/transcript_full.jsonl
jq -r '
  def clean_user:
    if test("<USER_REQUEST>\\n?[\\s\\S]*</USER_REQUEST>") then
      capture("^(?<pre>[\\s\\S]*?)<USER_REQUEST>\\n?(?<body>[\\s\\S]*)\\n?</USER_REQUEST>(?<post>[\\s\\S]*)$")
      | ((.pre | sub("\\s+$"; "")) as $p | if $p != "" then $p + "\n\n" + .body else .body end)
    else . end
    | sub("^\\s+"; "") | sub("\\s+$"; "");
  def clean_msg:
    sub("^The following is a <SYSTEM_MESSAGE>[\\s\\S]*?<SYSTEM_MESSAGE>\\n?"; "")
    | sub("\\n?</SYSTEM_MESSAGE>\\s*$"; "");
  def tools: [.tool_calls[]?.name] | join(", ");
  if .type == "USER_INPUT" then
    "## USER (\(.created_at)) [step \(.step_index)]\n\n\(.content | clean_user)\n"
  elif .type == "SYSTEM_MESSAGE" and .source == "SYSTEM" and (.content | test("<SYSTEM_MESSAGE>\\n\\[Message\\] timestamp=[^ ]+ sender=[^ /]+ ")) then
    "## MESSAGE (\(.created_at)) [step \(.step_index)]\n\n\(.content | clean_msg)\n"
  elif .type == "PLANNER_RESPONSE" then
    (tools) as $t |
    select((.content // "") != "" or $t != "") |
    "### AGENT (\(.created_at)) [\(.model // "?")]\n" +
    (if (.content // "") != "" then "\n\(.content)\n" else "" end) +
    (if $t != "" then "  [tools] \($t)\n" else "" end)
  elif .type == "ERROR_MESSAGE" then
    "### ERROR (\(.created_at)) [step \(.step_index)]\n\n\(.error // "")\n"
  else empty end
' "$FILE"
```

Include `.thinking` only when reasoning is explicitly requested.

### Find which conversation touched a file

```bash
find "$HOME/.gemini" -maxdepth 6 -path '*/antigravity*/brain/*/.system_generated/logs/transcript_full.jsonl' \
  -exec rg -l -- 'FILENAME' {} + 2>/dev/null
```

Verify matches against `PLANNER_RESPONSE.tool_calls` (`read_file`, `write_file`, `edit_file`, `run_command`). String values inside `tool_calls[].args` are JSON-quoted (for example, `"\"/abs/path/file.ts\""`).

### Inspect subagents and artifacts of a conversation

```bash
CONV_BRAIN=~/.gemini/antigravity/brain/<conversation-id>
find "$CONV_BRAIN/.system_generated/subagents" -maxdepth 1 -name '*.json' -type f 2>/dev/null |
  while IFS= read -r s; do
    jq -r '"\(.conversationId)  \(.state)  step=\(.spawnStepIndex)  \(.subagentDescriptor.typeName): \(.subagentDescriptor.role)"' "$s"
  done
find "$CONV_BRAIN" -maxdepth 1 -name '*.metadata.json' -type f 2>/dev/null |
  while IFS= read -r m; do
    jq -r --arg f "$(basename "${m%.metadata.json}")" '"\(.updatedAt[:19])  \($f)  userFacing=\(.userFacing)  \((.summary // "" | gsub("\\s+"; " "))[:80])"' "$m"
  done
```

Each subagent's `conversationId` has its own `brain/<subagent-id>/.system_generated/logs/transcript_full.jsonl` under the same `<appDataDir>`.

### Resume, fork, and manage a found conversation

```bash
agy --conversation <id>              # resume by full ID or unambiguous prefix (aliases: -r, --resume)
agy --continue                       # resume most recent CLI conversation for current cwd (alias: -c)
agy conversations compact --dry-run  # preview offline SQLite deduplication/vacuum (>=10 MB idle DBs)
agy conversations clean --older-than 30d --dry-run   # preview deletion (evaluates main + subagent trees)
```

Inside the `agy` TUI, `/resume [id-prefix]` opens the picker (press `Tab` → **Other** to import and clone an Antigravity App conversation into the CLI), `/fork [project_id]` branches into a new conversation ID, and `/compact` summarizes live context. `/rewind` rolls back both conversation history and workspace file edits, whereas the App's **Undo** dialog lets you uncheck **Revert file changes**.

## Tips

- Zero-step sessions (`step_count = 0`, such as opening `agy` and running `/model` without sending a prompt) create `conversations/<id>.db` and a `conversation_summaries` row with `last_modified_time = 0001-01-01 00:00:00+00:00`, but write no `.system_generated/logs/transcript*.jsonl`.
- Map `project_id` on a conversation to its human-readable name and folder URIs via `~/.gemini/config/projects/<project-id>.json`.
- Workflow agents (`/run-workflow`) run as hidden main conversations rather than subagents; inspect them via `brain/<id>/` on disk when `ListConversations` omits them.
- Remote-agent conversations (`agy --remote-agent`) execute on remote infrastructure; local `brain/` transcripts cover locally hosted runs.

Verified against `agy` **1.5.21** and Antigravity App **2.36.0** on macOS on **2026-12-01** (current official App release is 2.37.0). Full schema details: [data-model.md](data-model.md).
