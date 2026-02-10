# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is the `model_b` lane of an A/B testing experiment for Claude Code sessions. The repository itself is the working directory where Claude Code operates during the experiment. The actual experiment infrastructure lives in `.claude/hooks/` and `.claude/settings.local.json`.

## Experiment Structure

The parent directory (`Task_7/`) contains the full A/B experiment layout:

```
Task_7/
├── manifest.json          # Assigns task_id and model names to each lane
├── model_a/               # Model A working directory (separate Claude Code session)
├── model_b/               # This repository
└── logs/
    ├── model_a/           # Session logs for model_a (JSONL files)
    └── model_b/           # Session logs for model_b (JSONL files)
```

Lane detection is based on the path: `claude_code_capture_utils.detect_model_lane()` checks whether `model_a` or `model_b` appears in the working directory path parts.

## Hook Pipeline

Three lifecycle hooks fire automatically via `.claude/settings.local.json`:

| Event | Script | Mode | Purpose |
|-------|--------|------|---------|
| `SessionStart` | `capture_session_event.py start` | — | Records git commit hash + branch at session start |
| `Stop` | `process_transcript.py incremental` | incremental | Appends only new messages to the session log (fault tolerance) |
| `SessionEnd` | `process_transcript.py final` | final | Rebuilds entire log chronologically, generates `session_summary` |
| `SessionEnd` | `capture_session_event.py end` | — | Appends `session_end` event to log |

All hooks receive session context via stdin as JSON (`session_id`, `transcript_path`, `cwd`).

## Session Log Format

Processed logs are written to `../logs/model_b/session_<session_id>.jsonl`. Each line is a JSON event of one of these types:

- `session_start` — git metadata (base commit, branch), A/B metadata
- `user` — user messages, categorized into user prompts / tool results / system/meta messages
- `assistant_thinking` — extracted thinking blocks (inserted before parent assistant message)
- `assistant` — assistant messages with full `usage` stats (input/output/cache tokens)
- `session_summary` — aggregated metrics at session end (see below)
- `session_end` — termination reason

The raw Claude transcript is also copied to `../logs/model_b/session_<session_id>_raw.jsonl`.

## Key Behaviors to Understand

**Streaming deduplication**: The raw Claude transcript contains multiple versions of each assistant message (streaming updates). `process_transcript.py` deduplicates by `message.id`, keeping only the last occurrence (final state). User messages deduplicate by `uuid`.

**Thinking block handling**: Thinking blocks are extracted from assistant message content and stored as `assistant_thinking` entries. Token counts for thinking are already included in the parent `assistant` message's `output_tokens`—`assistant_thinking` entries are explicitly excluded from `aggregate_token_usage()` to avoid double-counting.

**Token accounting fields**: `usage_totals` in `session_summary` includes:
- `total_input_tokens`, `total_output_tokens`
- `total_cache_creation_tokens`, `total_cache_read_tokens`
- `total_ephemeral_5m_tokens`, `total_ephemeral_1h_tokens`
- `total_actual_input_tokens` = input + cache_creation + cache_read

**Git metrics**: Calculated by diffing from `base_commit` (captured at `SessionStart`) to current state. Untracked files are temporarily staged with `git add -N`. Excludes `.claude/`, `__pycache__/`, `node_modules/`, and IDE directories.

**Atomic log writes**: Final log rebuild writes to a `.tmp` file then uses `os.replace()` for atomic rename.

## API / Model Configuration

- **Model**: `Elephant` (custom name via LiteLLM proxy)
- **Proxy**: `https://mercor-rl--litellm-proxy-serve.modal.run`
- **Auth**: `ANTHROPIC_AUTH_TOKEN` set in `settings.local.json`
- **Session metadata**: Passed via `X-Session-Meta` header (`task_id`, `expert_name`)

## Running Hooks Manually

The hooks expect JSON on stdin matching the Claude Code hook payload format:

```bash
echo '{"session_id":"test","transcript_path":"/path/to/transcript.jsonl","cwd":"/Users/apple/Documents/Task_7/model_b"}' \
  | python .claude/hooks/capture_session_event.py start

echo '{"session_id":"test","transcript_path":"/path/to/transcript.jsonl","cwd":"/Users/apple/Documents/Task_7/model_b"}' \
  | python .claude/hooks/process_transcript.py incremental
```

The hooks must be invoked from a directory where `claude_code_capture_utils.py` is importable (i.e., with `.claude/hooks/` as the working directory, or from the hooks directory itself since no `PYTHONPATH` configuration exists—Claude Code sets this up automatically when invoking hooks).
