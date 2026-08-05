---
name: strategic-compact
description: Suggest manual context compaction at logical task boundaries to preserve essential state across long or multi-phase Claude Code sessions.
---

# Strategic Compact

Suggest `/compact` at logical workflow boundaries instead of waiting for automatic compaction to interrupt active work.

The hook only recommends compaction. It must never run `/compact`, modify files, block tools, send telemetry, or make network requests.

## When to Activate

Use this skill when:

- A session is approaching its context limit
- Work has distinct phases, such as research, planning, implementation, and testing
- A major milestone is complete
- The next task is unrelated to the current one
- Debugging produced substantial logs or dead-end reasoning
- Responses become slower, repetitive, or less coherent

Do not suggest compaction solely because a threshold was crossed. Avoid interrupting active edits, unresolved debugging, or a tightly coupled sequence of tool calls.

## Best Compaction Points

| Transition | Compact? | Reason |
|---|---:|---|
| Research to planning | Usually | Preserve findings as a written summary, then discard bulky source context |
| Planning to implementation | Usually | Preserve the approved plan in TodoWrite or a file |
| Implementation to testing | Sometimes | Keep context when tests depend on recent code details |
| Debugging to a new feature | Yes | Remove logs and failed hypotheses that no longer matter |
| One unrelated task to another | Yes | Prevent irrelevant context from influencing new work |
| Mid-implementation | No | Current symbols, paths, constraints, and partial decisions are still important |
| After a failed approach | Usually | First record the failure, evidence, and next approach |

## How the Hook Works

`suggest-compact.js` runs before `Edit` and `Write` tool calls. It combines two independent signals.

### Context-size signal

The script reads the latest `usage` record from the session transcript identified by `transcript_path` in the hook payload.

It estimates the current context as:

```text
input_tokens + cache_read_input_tokens + cache_creation_input_tokens
```

Default suggestion thresholds:

- 200K context window: first suggestion at 160,000 tokens
- 1M context window: first suggestion at 250,000 tokens
- Later suggestions: after each additional 60,000 tokens of context growth

A 1M window is detected from a `[1m]` model marker or inferred after observed usage exceeds 200,000 tokens. Set an explicit window size when the model identifier and observed usage cannot identify the real window reliably.

### Tool-call signal

The script counts tool invocations in the current session.

Defaults:

- First suggestion after 50 tool calls
- Repeat after every additional 25 tool calls

Tool-call count is a fallback heuristic. A large number of calls does not necessarily mean compaction is appropriate.

### Missing or malformed data

The hook should fail open. If the payload, transcript path, transcript contents, or usage fields are missing or malformed, it should allow the tool call and use any remaining valid signal. If no signal can be calculated, it should exit without a suggestion.

## Hook Setup

Add the following entries to `~/.claude/settings.json`. If the file already contains hooks, merge these entries instead of replacing the existing configuration.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude/skills/strategic-compact/suggest-compact.js"
          }
        ]
      },
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude/skills/strategic-compact/suggest-compact.js"
          }
        ]
      }
    ]
  }
}
```

Confirm that:

- Node.js is available
- The script exists at the configured path
- Existing `PreToolUse` hooks remain intact
- The hook exits successfully when no transcript is available

## Configuration

| Environment variable | Purpose | Default |
|---|---|---|
| `COMPACT_THRESHOLD` | Tool calls before the first tool-count suggestion | `50` |
| `COMPACT_CONTEXT_THRESHOLD` | Tokens before the first context-size suggestion | `160000` for 200K, `250000` for 1M |
| `COMPACT_CONTEXT_INTERVAL` | Context growth before repeating a suggestion | `60000` |
| `ECC_CONTEXT_WINDOW_TOKENS` | Explicit context-window size; overrides detection | Unset |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Native window-size override used when `ECC_CONTEXT_WINDOW_TOKENS` is unset | Unset |

Set `COMPACT_CONTEXT_THRESHOLD=0` to disable the context-size signal.

Use positive integer token values. Treat invalid, negative, or nonnumeric values as configuration errors and fall back to safe defaults rather than blocking tool execution.

For large-window models without a `[1m]` marker, set `ECC_CONTEXT_WINDOW_TOKENS` explicitly. This prevents the hook from assuming a 200K window and suggesting compaction too early.

## Before Compacting

Save any state that must survive:

- Current objective and acceptance criteria
- Approved implementation plan
- Relevant file paths and symbols
- Decisions, constraints, and user preferences
- Commands already run and their important results
- Known failures and why they failed
- Remaining tasks and the exact next action
- Uncommitted or partially completed work that needs explanation

Prefer a project file or TodoWrite for task-specific state. Use persistent memory only for information that should apply across future sessions.

Do not compact while:

- An edit sequence is incomplete
- A command or test is still running
- You still need details from recently read files
- The user is deciding between alternatives
- A failure has not yet been summarized
- Important preferences exist only in conversation

## What Usually Survives

| Persists | May be lost or compressed |
|---|---|
| CLAUDE.md instructions | Intermediate reasoning |
| TodoWrite task list | Previously read file contents |
| Memory files | Detailed conversation history |
| Git state | Tool-call history |
| Files on disk | Unsaved plans or verbal preferences |
| Commits and branches | Exact debugging sequence |

Do not assume that every detail in the automatic summary will survive. Write critical state explicitly before compacting.

## Concrete Example

A session has completed repository exploration and produced an approved authentication plan. Context usage is 172,000 tokens, and implementation has not started.

First, save the distilled state:

```markdown
# Authentication implementation handoff

Goal: Add session-based authentication to the admin routes.

Files:
- src/auth/session.ts
- src/middleware/require-auth.ts
- src/routes/admin.ts
- test/auth/admin.test.ts

Constraints:
- Keep the existing cookie name.
- Do not change public routes.
- Return 401 JSON for API requests and redirect browser requests.

Next action:
Implement require-auth.ts, then add focused tests.
```

Then compact with an explicit focus:

```text
/compact Preserve the authentication handoff, approved constraints, relevant file paths, and current TodoWrite tasks. Next, implement require-auth.ts and its focused tests.
```

Do not compact if the middleware is already half-written and its unresolved details exist only in the current conversation.

## Operating Rules

1. Treat every suggestion as advisory.
2. Prefer logical task boundaries over numeric thresholds.
3. Write a handoff before discarding important context.
4. Include the next concrete action in the `/compact` instruction.
5. Suppress repeated advice until the configured growth interval or tool-call interval is reached.
6. Never expose transcript contents, secrets, or user data in the suggestion.
7. Never send transcript or usage data outside the local machine.
8. Never modify project files or invoke external services from the hook.

## Credit

Original concept and implementation by Affaan Mustafa. This revision preserves the original strategic-compaction approach and credits the author prominently.

## Related

- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352), token optimization section
- Memory persistence hooks for state that must survive compaction
- The `continuous-learning` skill for recording reusable patterns before a session ends