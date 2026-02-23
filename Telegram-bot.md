# Kilroy Telegram Bot — Codebase Analysis Report

**Branch:** `claude/telegram-bot-analysis-4VsoP`
**Date:** 2026-02-23
**Goal:** Evaluate what must be kept, modified, replaced, or added to run Kilroy pipeline execution through a Telegram bot instead of a CLI, while preserving the DOT graph engine, CXDB, agentic loop, and unified LLM client.

---

## 1. Entry Point and CLI Layer (`cmd/kilroy/`)

### What `main.go` does

`main.go` is a ~530-line manual arg-parser with a top-level `switch` on `os.Args[1]`:

```
kilroy attractor run|resume|status|stop|validate|ingest|serve
```

Each subcommand is a standalone function (`attractorRun`, `attractorResume`, …). There is **no CLI framework** — flags are parsed with a hand-rolled `for i := 0; i < len(args); i++` loop and `switch args[i]`. No Cobra, urfave/cli, or equivalent.

**Logic inside `main.go` that is more than wiring:**

| Function | Logic contained |
|---|---|
| `attractorRun()` | Detach path (fork child process via `launchDetached`), stale-build check (`ensureFreshKilroyBuild`), `confirmCLIHeadlessWarning()` — reads from `os.Stdin` to warn if using a CLI provider in detached mode |
| `confirmCLIHeadlessWarning()` | Reads a y/n from stdin; the only interactive prompt in the CLI layer itself |
| `attractorResume()` | Selects among three resume paths (logs-root, CXDB, branch) |
| `parseForceModelFlags()` | Validates and normalises `--force-model provider=model` strings |

**How thin is the layer?**

The call chain for a normal run is:
```
attractorRun() → engine.LoadRunConfigFile() → engine.RunWithConfig(ctx, dotSource, cfg, overrides) → *Result
```

All real work is delegated to `internal/attractor/engine`. The CLI layer is genuinely thin once you strip detach/stale-build boilerplate.

**Other files in `cmd/kilroy/`:**

| File | Purpose |
|---|---|
| `attractor_serve.go` | Starts the embedded HTTP server (`internal/server`) — one page, delegates immediately |
| `attractor_status.go / _follow.go / _cxdb.go` | Status display and polling — purely presentation, no engine logic |
| `attractor_stop.go` | Sends SIGTERM to a running process via PID file |
| `ingest.go` | Calls `internal/attractor/ingest` to convert English requirements → DOT graph via LLM |
| `run_detach*.go` | OS-level fork/setsid for detached mode |
| `stale_build.go` | Binary freshness check — compares binary mtime to source mtime |

### What to keep, modify, replace

| Item | Decision |
|---|---|
| All of `cmd/kilroy/` | **Replace** — the Telegram bot needs its own entrypoint; none of this CLI code is reused |
| `main.go` signal/context wiring (`signalCancelContext`) | **Copy pattern** — the bot's `main.go` will need the same graceful-shutdown setup |
| `confirmCLIHeadlessWarning()` | **Drop** — not relevant for a headless service |
| Detach / stale-build logic | **Drop** — a service manages its own lifecycle via systemd/launchd |

---

## 2. Human-in-the-Loop Interaction

### Where the engine pauses for human input

The engine pauses at **`wait.human` nodes** — DOT hexagon shapes (`shape=hexagon`) or nodes with `type=wait.human`. The handler is `WaitHumanHandler.Execute()` in `internal/attractor/engine/handlers.go:419`.

Execution flow:
1. The engine calls `interviewer.Ask(Question{...})` — **this call blocks** until an answer arrives or timeout fires.
2. `Question` carries the question text, type (`SINGLE_SELECT`, `MULTI_SELECT`, `FREE_TEXT`, `YES_NO`, `CONFIRM`), options (each with a key, label, and destination node ID), and an optional timeout.
3. The answer drives edge selection — `SuggestedNextIDs` is set to the chosen option's destination node.

### Is interaction abstracted?

**Yes, fully.** There is a clean `Interviewer` interface at `internal/attractor/engine/handlers.go:725`:

```go
type Interviewer interface {
    Ask(question Question) Answer
    AskMultiple(questions []Question) []Answer
    Inform(message string, stage string)
}
```

`Interviewer` is injected via `RunOptions.Interviewer`. Five implementations already exist:

| Implementation | Location | Behaviour |
|---|---|---|
| `ConsoleInterviewer` | `engine/interviewer_impls.go` | Blocks on `os.Stdin`; supports timeout via goroutine |
| `AutoApproveInterviewer` | `engine/handlers.go` | Picks first option automatically — the default when `Interviewer` is nil |
| `QueueInterviewer` | `engine/interviewer_impls.go` | Pre-seeded answers; used in tests |
| `CallbackInterviewer` | `engine/interviewer_impls.go` | Delegates to a `func(Question) Answer`; useful for embedding |
| `WebInterviewer` | `internal/server/interviewer.go` | **Async channel-based** — parks `Ask()` until HTTP client posts an answer |

`WebInterviewer` is the critical precedent: it proves the interface is designed for async use. The engine goroutine blocks on a `select` over a channel; answers arrive from a separate goroutine (HTTP handler). The exact same pattern works for Telegram.

### What needs to change

| Item | Decision |
|---|---|
| `Interviewer` interface | **Keep as-is** — already async-ready |
| `ConsoleInterviewer` | **Not used** in the bot |
| `WebInterviewer` | **Reuse as-is or adapt** — replace the HTTP-answer path with a Telegram-message path |
| New `TelegramInterviewer` | **Add** — implement `Interviewer`; on `Ask()`, send a Telegram message with inline keyboard buttons and block on a channel; the Telegram update handler delivers the answer to that channel |

**Concrete change needed:**

```go
// TelegramInterviewer: implements engine.Interviewer
// Ask() → send Telegram message → block on channel
// Bot update handler → call Answer(qid, ans) → unblocks engine goroutine
```

The `Question.TimeoutSeconds` field and `Answer.TimedOut` path are already wired in `WaitHumanHandler`, so timeout handling is free.

---

## 3. Pipeline Execution and Event Stream

### How the engine emits progress events

All progress is emitted through `Engine.appendProgress(map[string]any)` in `internal/attractor/engine/progress.go:19`. Every call:

1. Timestamps the event and adds `run_id`.
2. Appends a JSON line to `{logs_root}/progress.ndjson` (file opened/closed per write for crash safety).
3. Overwrites `{logs_root}/live.json` with the latest event.
4. **Calls `progressSink(deepCopy(event))`** if the sink is set.

The sink is wired from `RunOptions.ProgressSink func(map[string]any)`.

### Event vocabulary (representative sample)

| `event` value | When emitted |
|---|---|
| `stage_attempt_start` | Before each node attempt |
| `stage_attempt_end` | After each node attempt (includes `status`, `failure_reason`) |
| `stage_retry_sleep` | When retrying with delay |
| `stage_retry_blocked` | Retry denied by failure class |
| `edge_selected` | After edge is chosen |
| `implicit_fan_out` | Parallel branches dispatched |
| `loop_restart` | Loop restart triggered |
| `escalation_model_switch` | Model escalated after failures |
| `stall_watchdog_timeout` | No progress for stall_timeout duration |
| `warning` | Non-fatal warning |
| `status_contract` | Before codergen node (includes status.json path) |
| `deterministic_failure_cycle_breaker` | Circuit breaker tripped |

CXDB events (stage started/finished/failed, interview started/completed/timeout) are emitted separately via `e.cxdbStageStarted()` etc., which call `e.CXDB.Append()`.

### Is there an event emitter interface?

There is no formal `EventEmitter` interface — the sink is a bare `func(map[string]any)`. This is actually ideal: the Telegram bot just needs to pass a function.

### How a Telegram bot consumes events

```go
engine.RunWithConfig(ctx, dotSource, cfg, engine.RunOptions{
    ProgressSink: func(ev map[string]any) {
        eventType, _ := ev["event"].(string)
        switch eventType {
        case "stage_attempt_start":
            bot.SendMessage(chatID, fmt.Sprintf("▶ Starting stage: %v", ev["node_id"]))
        case "stage_attempt_end":
            if ev["status"] == "success" {
                bot.SendMessage(chatID, fmt.Sprintf("✓ Stage %v done", ev["node_id"]))
            } else {
                bot.SendMessage(chatID, fmt.Sprintf("✗ Stage %v failed: %v", ev["node_id"], ev["failure_reason"]))
            }
        case "edge_selected":
            // optionally send progress
        }
    },
    Interviewer: telegramInterviewer,
})
```

The sink runs on the engine goroutine, so Telegram sends should be non-blocking (enqueue to a worker channel).

### What to keep, modify, replace

| Item | Decision |
|---|---|
| `appendProgress` / `progress.go` | **Keep as-is** |
| `ProgressSink func(map[string]any)` in `RunOptions` | **Keep as-is** — wire a Telegram sender here |
| `progress.ndjson` / `live.json` files | **Keep as-is** — dual-write; the bot reads the sink, files serve as audit log |
| Event schema | **Keep as-is** — add a Telegram formatting layer on top |

---

## 4. Run Lifecycle

### How to start a run programmatically

The primary entry point is:

```go
// internal/attractor/engine/run_with_config.go
func RunWithConfig(ctx context.Context, dotSource []byte, cfg *RunConfigFile, overrides RunOptions) (*Result, error)
```

`RunOptions` (defined in `engine.go:25`) carries everything the caller needs to inject:

```go
type RunOptions struct {
    RunID          string                  // auto-generated ULID if empty
    LogsRoot       string                  // defaults to ~/.local/state/kilroy/attractor/runs/<id>
    ProgressSink   func(map[string]any)    // event hook
    Interviewer    Interviewer             // human-gate handler
    OnCXDBStartup  func(*CXDBStartupInfo) // CXDB bootstrap notification
    OnEngineReady  func(*Engine)           // called after engine init, before loop
    DisableCXDB    bool                    // skip CXDB startup
    AllowTestShim  bool
    ForceModels    map[string]string
    StageTimeout   time.Duration
    StallTimeout   time.Duration
    // ...
}
```

`RunWithConfig` performs:
1. Graph parse + transform + validate
2. Provider preflight (model catalog fetch, capability probe)
3. CXDB bootstrap (`ensureCXDBReady`)
4. Worktree creation (git branch + `git worktree add`)
5. `eng.run(ctx)` — the main execution loop

### Resume paths

```go
engine.Resume(ctx, logsRoot)                          // from filesystem checkpoint
engine.ResumeFromCXDB(ctx, cxdbBaseURL, contextID)   // from CXDB context
engine.ResumeFromBranch(ctx, repoPath, runBranch)     // from git branch
```

All three return `(*Result, error)` and accept the same `context.Context` for cancellation.

### Run tracking (CXDB)

CXDB is an external key-value store with a socket binary interface (`internal/cxdb/`). Per run:
- A "context" is created — a ULID-keyed ledger of turns (events).
- Each node execution appends turns: `StageStarted`, `StageFinished`, `StageFailed`, `InterviewStarted`, `InterviewCompleted`, `PromptSent`, `ToolCall`, `ToolResult`, `RunCompleted`, `RunFailed`.
- The context ID + last turn ID are checkpointed in `checkpoint.json` and `manifest.json`, enabling CXDB-based resume.

Filesystem state under `{logs_root}/`:

```
manifest.json       — run metadata (goal, graph, repo, base SHA, CXDB IDs)
checkpoint.json     — last completed node, retry counts, context snapshot
live.json           — most recent progress event
progress.ndjson     — append-only event stream
final.json          — terminal outcome (success or fail); written once
run.pid             — PID of running process
graph.dot           — DOT source snapshot
run_config.json     — config snapshot
run.tgz             — archive of the run directory (on completion)
{node_id}/
  status.json       — node outcome
  prompt.md         — LLM prompt sent
  response.md       — LLM response received
  stdout.log        — tool stdout
  stderr.log        — tool stderr
```

### Clean API surface

**Yes.** The Telegram bot needs only:

```go
// Start
res, err := engine.RunWithConfig(ctx, dotSource, cfg, engine.RunOptions{
    ProgressSink: ...,
    Interviewer:  telegramInterviewer,
    OnCXDBStartup: ...,
})

// Cancel
cancelFunc(fmt.Errorf("user canceled via Telegram"))
telegramInterviewer.Cancel()

// Resume
res, err = engine.ResumeFromCXDB(ctx, cxdbURL, contextID)
// or
res, err = engine.Resume(ctx, logsRoot)
```

No CLI invocation needed. The `internal/server` package already does exactly this for the HTTP API.

### What to keep, modify, replace

| Item | Decision |
|---|---|
| `engine.RunWithConfig()` | **Keep as-is** |
| `engine.Resume*()` | **Keep as-is** |
| `RunOptions` struct | **Keep as-is** — already designed for programmatic use |
| `engine.Result` struct | **Keep as-is** |
| CXDB integration | **Keep as-is** — needed for resume and turn history |
| `internal/server/registry.go` | **Reuse or adapt** — `PipelineRegistry` manages concurrent runs; the bot needs the same |

---

## 5. Configuration

### `RunConfigFile` schema (`internal/attractor/engine/config.go:59`)

```yaml
version: 1
repo:
  path: /path/to/repo          # REQUIRED

cxdb:
  binary_addr: ...             # REQUIRED — Unix socket address
  http_base_url: http://...    # REQUIRED
  autostart:
    enabled: true
    command: [...]
    ui:
      enabled: false

llm:
  cli_profile: real            # real | test_shim
  providers:
    anthropic:
      backend: api
      api:
        protocol: anthropic
        api_key_env: ANTHROPIC_API_KEY
    openrouter:
      backend: api
      api:
        protocol: openai_compat
        base_url: https://openrouter.ai/api/v1
        api_key_env: OPENROUTER_API_KEY

modeldb:
  openrouter_model_info_path: /path/to/openrouter_models.json  # REQUIRED
  openrouter_model_info_update_policy: on_run_start

git:
  require_clean: true
  run_branch_prefix: attractor/run
  push_remote: origin          # optional: push run branch after each checkpoint

runtime_policy:
  stage_timeout_ms: 0          # 0 = no limit
  stall_timeout_ms: 600000     # 10 minutes
  max_llm_retries: 6

setup:
  commands: []                 # shell commands run in worktree before pipeline
```

### CLI-specific vs service-reusable fields

| Field | CLI-specific? | Notes |
|---|---|---|
| `repo.path` | No — service-reusable | Bot passes this per-request or from bot config |
| `cxdb.*` | No — service-reusable | CXDB is always needed |
| `llm.*` | No — service-reusable | Provider config lives in the run config |
| `git.require_clean` | Borderline | In a service, the bot's job queue must ensure the repo is clean before launching; could relax to `false` for concurrent runs in separate worktrees |
| `git.push_remote` | No — service-reusable | Useful for audit trail |
| `runtime_policy.*` | No — service-reusable | Timeouts make more sense in a service than a CLI |

**Nothing in `RunConfigFile` is CLI-only.** The entire schema is reusable in a service context.

### What changes for a service

The bot will need to construct or load a `RunConfigFile` per pipeline invocation. Options:

1. **Static service config** — bot loads one `run.yaml` at startup; all runs use the same provider/CXDB/git config; the DOT source and `repo.path` vary per request.
2. **Per-request config** — user sends a config blob along with the pipeline description; useful if the bot serves multiple repos.

The `repo.path` field is the main per-request variable when serving multiple repos.

---

## 6. Dependency Summary

### `go.mod` — all external dependencies

```
github.com/oklog/ulid/v2 v2.1.1
gopkg.in/yaml.v3 v3.0.1
github.com/santhosh-tekuri/jsonschema/v5 v5.3.1
github.com/bmatcuk/doublestar/v4 v4.8.1
github.com/zeebo/blake3 v0.2.4
github.com/klauspost/cpuid/v2 v2.0.12      (indirect, blake3 dep)
github.com/vmihailenco/msgpack/v5 v5.4.1   (indirect, CXDB serialisation)
github.com/vmihailenco/tagparser/v2 v2.0.0 (indirect, msgpack dep)
```

**Classification:**

| Dependency | CLI-specific? | Notes |
|---|---|---|
| `oklog/ulid/v2` | No | Run ID generation — essential in service |
| `yaml.v3` | No | Config parsing — essential in service |
| `santhosh-tekuri/jsonschema/v5` | No | Graph/schema validation |
| `bmatcuk/doublestar/v4` | No | Glob matching for checkpoint excludes |
| `zeebo/blake3` | No | File hashing for artifact store and model catalog |
| `klauspost/cpuid/v2` | No | Indirect — blake3 SIMD detection |
| `vmihailenco/msgpack/v5` | No | CXDB binary protocol |
| `vmihailenco/tagparser/v2` | No | Indirect — msgpack dep |

**There are zero CLI-specific dependencies.** No readline, no terminal UI, no Cobra, no survey. The entire dependency graph is useful in a service context.

**Telegram library (to add):**

The bot will need a Telegram Bot API client. Recommended options:
- `github.com/go-telegram-bot-api/telegram-bot-api/v5` — thin, idiomatic, widely used
- `github.com/PaulSonOfLars/gotgbot/v2` — more structured, middleware support

Either is a simple addition to `go.mod`.

---

## Summary Table

| Area | Keep as-is | Modify | Replace / Add |
|---|---|---|---|
| `cmd/kilroy/` | Nothing | — | Replace with `cmd/kilroy-bot/main.go` |
| `engine.RunWithConfig()` | ✓ | — | — |
| `engine.Resume*()` | ✓ | — | — |
| `engine.RunOptions` | ✓ | — | — |
| `Interviewer` interface | ✓ | — | — |
| `ConsoleInterviewer` | ✓ (tests) | — | Not used in bot |
| `WebInterviewer` | ✓ | — | Add `TelegramInterviewer` |
| `ProgressSink` callback | ✓ | — | Wire Telegram sender |
| `appendProgress` / event files | ✓ | — | — |
| `RunConfigFile` schema | ✓ | — | Load from service config |
| `internal/server/` | ✓ | Optional: reuse `PipelineRegistry` | Not the primary transport |
| CXDB (`internal/cxdb/`) | ✓ | — | — |
| LLM client (`internal/llm/`) | ✓ | — | — |
| Agent loop (`internal/agent/`) | ✓ | — | — |
| DOT parser/engine | ✓ | — | — |
| go.mod dependencies | ✓ | Add Telegram library | — |
| Stale-build check | — | — | Drop |
| Detach / fork logic | — | — | Drop (systemd/launchd manages the service) |
| CLI headless warning | — | — | Drop |

---

## Recommended Approach: Fork and Adapt

**Recommendation: Fork the repository and add a new `cmd/kilroy-bot/` entrypoint. Keep all of `internal/` unchanged.**

### Rationale

1. **The hard problem is already solved.** `WebInterviewer` in `internal/server/interviewer.go` is a production-quality async interviewer that parks `Ask()` on a channel and delivers answers asynchronously. The only difference for Telegram is that the "HTTP client posting an answer" becomes "Telegram update handler delivering a message". This is a ~100-line adaptation, not a redesign.

2. **`ProgressSink` is ready.** The engine already supports an arbitrary callback for every progress event. Plugging in a Telegram sender is trivial.

3. **Zero CLI coupling in the engine.** The `internal/` packages have no dependency on stdin, stdout, or any terminal concept. The CLI layer in `cmd/kilroy/` is the only part that touches I/O directly, and it is entirely replaceable.

4. **The HTTP server is a reference implementation.** `internal/server/` already demonstrates the exact pattern the bot needs: submit pipeline via API, stream events via SSE (analogous to Telegram messages), block on human questions via `WebInterviewer`, answer via API (analogous to Telegram inline keyboard callback). The bot can either wrap the HTTP server or replicate its pattern natively.

5. **No dependency pain.** There are zero CLI-specific Go libraries. Adding a Telegram client library is the only `go.mod` change needed.

### Implementation sketch

```
cmd/kilroy-bot/
  main.go            — bot startup, signal handling, Telegram client init
  bot.go             — Telegram update loop, command handlers (/run, /status, /cancel)
  telegram_interviewer.go  — implements engine.Interviewer via Telegram inline keyboards
  pipeline_manager.go      — wraps internal/server.PipelineRegistry (or reimplements it)
  ingest.go          — calls internal/attractor/ingest to convert natural language → DOT
  config.go          — loads bot config (Telegram token, default run.yaml path, etc.)
```

**User flow:**

1. User sends `/run <pipeline description>` to the Telegram bot.
2. Bot calls `ingest.Ingest()` (already exists in `internal/attractor/ingest/`) to convert the description to a DOT graph via LLM.
3. Bot calls `engine.RunWithConfig(ctx, dotSource, cfg, engine.RunOptions{ProgressSink: ..., Interviewer: telegramInterviewer})`.
4. Progress events arrive via `ProgressSink` → bot formats and sends Telegram messages.
5. When a `wait.human` node is reached, `telegramInterviewer.Ask()` sends an inline keyboard to the user and blocks.
6. User taps a button → Telegram callback update → `telegramInterviewer.Answer(qid, ans)` → engine goroutine unblocks.
7. On completion, bot sends a summary message with `final_commit` and `run_branch`.

**Concurrency:** Each `/run` invocation gets its own goroutine and `context.Context`. Multiple simultaneous runs are supported natively because `RunOptions.Interviewer` is per-run, not global.

**Resume:** The bot stores `run_id` → `logs_root` (or CXDB `context_id`) in a local map or SQLite. The `/resume <run_id>` command calls `engine.ResumeFromCXDB()`.

### What NOT to do

- Do not build fresh from scratch. The DOT engine, CXDB integration, LLM client, retry/backoff, fidelity management, and parallel branch handling are all production-quality and already tested. Reimplementing them would take months.
- Do not wrap the CLI binary. Spawning `kilroy attractor run` as a subprocess and parsing its stdout is fragile. The Go API is the right integration surface.
- Do not modify `internal/` packages. They are clean and well-tested. All Telegram-specific code belongs in `cmd/kilroy-bot/`.

### Estimated scope of new code

| Component | Lines (approx.) |
|---|---|
| `TelegramInterviewer` | ~120 |
| `pipeline_manager.go` (adapted from `internal/server/registry.go`) | ~80 |
| `bot.go` (update loop + command handlers) | ~200 |
| `ingest.go` wrapper | ~50 |
| `config.go` | ~60 |
| `main.go` | ~60 |
| **Total new code** | **~570 lines** |

The existing codebase (`internal/`) is ~15,000 lines and does not need to change.
