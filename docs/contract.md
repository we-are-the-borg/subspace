# Contract: subspace ↔ consumer apps

Version 1. Payload facts are backed by real captures in `fixtures/<source>/<version>/`. One `$ROOT` per source, with the same layout and envelope everywhere. Mapping documents (§12) let apps read target fields out of the raw payloads instead of depending on each agent's format. Claude Code's session status file (§13) and Codex's writer lock files (§14) are read-only side sources.

subspace **only observes** coding agents. For each supported agent (a *source*, §4) an adapter in `adapters/<source>/` writes every hook event as a file into that source's shared folder `$ROOT` (§2). Local apps read those folders; all interpretation happens in the apps. Sources: Claude Code, Codex and Antigravity. Codex payload facts come from user-started macOS captures of CLI 0.159.3 in `fixtures/codex/0.159.3/` and driven captures of CLI 0.167.0 (permission review, reasoning effort) in `fixtures/codex/0.167.0/`; installed-plugin checks are described in `tools/e2e/codex.md`. Antigravity payload facts come from macOS captures of CLI 1.5.16 / 1.5.17 and Desktop App 2.35.1 in `fixtures/antigravity/1.5.17/`.

Consumers today: **The Collective** and **Unimatrix Zero**, both native macOS apps (Swift). More can read the same folders without changes to subspace.

## 1. Principles

- **Observe, never steer.** All hooks are `command` hooks, with `async: true` wherever the agent supports it (Claude Code and Codex; Antigravity runs hooks synchronously). The script always exits 0 and writes nothing to stdout or stderr. On some events the agent would feed stdout to the model as context, and a nonzero exit shows a hook error (see `docs/events/<source>.md`). An event whose registration alone changes the agent's behavior is never subscribed.
- **Sync must stay possible.** `async: true` is the default where supported, but Antigravity runs hooks synchronously and a later release may drop `async` elsewhere if it misbehaves. Every invocation must therefore be fast enough to run synchronously.
- **No runtime dependencies.** The hook script is POSIX `sh` with standard utilities. No `node`, `jq` or `python`.
- **Payload unchanged.** The agent's hook JSON is wrapped in an envelope (§4), never rebuilt or truncated.
- **User scope only** (Claude Code: `/plugin install … --scope user`; Codex: `codex plugin add subspace@subspace`; Antigravity: `agy plugin install …`). Installation may register the marketplace/plugin in the agent configuration; the hook itself never writes there.
- **The plugin writes only inside `$ROOT`** (§2). Never into repos or the agent's configuration.

## 2. Location

**One `$ROOT` per source**: each adapter writes into its own plugin data directory, so uninstalling one agent's adapter never touches another's events. Layout (§3) and event files (§4) are the same in every root, and `source` in each envelope names the agent. Apps resolve the root of every source they support and watch each of them; a missing root means that adapter isn't installed or hasn't run yet.

### Claude Code (`claude-code`)

`$ROOT` is the plugin's data directory, which Claude Code passes to hooks as `CLAUDE_PLUGIN_DATA`:

```
~/.claude/plugins/data/subspace-subspace/
```

The name is `<plugin>-<marketplace>`; both are `subspace` and must never change, because apps rely on the path.

| Case | Path apps must use |
|---|---|
| Default | `~/.claude/plugins/data/subspace-subspace/` |
| `CLAUDE_CONFIG_DIR` set | `$CLAUDE_CONFIG_DIR/plugins/data/subspace-subspace/` |
| `SUBSPACE_DIR` set | `$SUBSPACE_DIR` (tests, and development with `claude --plugin-dir`, where Claude Code uses `subspace-inline` instead) |

The plugin itself uses `$SUBSPACE_DIR` if set, otherwise `$CLAUDE_PLUGIN_DATA`.

Claude Code deletes the directory when the plugin is uninstalled, including all events.

### Codex (`codex`)

The adapter uses `.codex-plugin/plugin.json` and the `.agents/plugins/marketplace.json` of its distribution repository `we-are-the-borg/subspace-codex`. The plugin and marketplace names are both frozen at `subspace`, independently of Claude Code's identically named marketplace in `we-are-the-borg/subspace-claude-code`. Codex 0.159.3 supplies `PLUGIN_DATA` and its equal compatibility alias `CLAUDE_PLUGIN_DATA`; the shared writer consumes the latter, avoiding an agent-specific branch in the core.

| Case | Path apps must use |
|---|---|
| Default | `~/.codex/plugins/data/subspace-subspace/` |
| `CODEX_HOME` set | `$CODEX_HOME/plugins/data/subspace-subspace/` |
| `SUBSPACE_DIR` set | `$SUBSPACE_DIR` (tests/development) |

These paths and data survival after uninstall are established by the pinned implementation ([store](https://github.com/openai/codex/blob/rust-v0.159.3/codex-rs/core-plugins/src/store.rs), [hook environment](https://github.com/openai/codex/blob/rust-v0.159.3/codex-rs/hooks/src/engine/discovery.rs#L238-L290)); installed-plugin delivery at both the default and custom home was verified on macOS (§11). Uninstall tests in both homes confirmed cache/registration removal and preservation of marker, schema and events. The writer uses `$SUBSPACE_DIR` if set, otherwise the supplied data directory; it never reconstructs a home path.

Codex **keeps the data directory after uninstall**. A stale root or `plugin.json` does not establish that the plugin is installed. Cleanup runs only while hooks run (§5); after uninstall events remain until explicitly removed by the user. Stop sessions using the plugin before uninstalling or purging data.

### Antigravity (`antigravity`)

The adapter uses `.antigravity-plugin/plugin.json` and root `hooks.json` (`hooks/hooks.json` is never loaded for native plugins) in its distribution repository `we-are-the-borg/subspace-antigravity`. The plugin name is frozen at `subspace`. Antigravity exports `PLUGIN_DATA` (and does not export `CLAUDE_PLUGIN_DATA`); the shared writer uses `$SUBSPACE_DIR` if set, else `$CLAUDE_PLUGIN_DATA`, else `$PLUGIN_DATA`.

| Case | Path apps must use |
|---|---|
| Antigravity CLI (`agy`, verified) | `~/.gemini/antigravity-cli/plugin_data/subspace/` |
| Antigravity App (`Antigravity.app`, verified; `--app_data_dir antigravity`) | `~/.gemini/antigravity/plugin_data/subspace/` |
| `SUBSPACE_DIR` set | `$SUBSPACE_DIR` (tests/development) |

Installed-plugin runs of CLI 1.5.16 on macOS verified `~/.gemini/config/plugins/<name>` as `PLUGIN_ROOT` and `~/.gemini/antigravity-cli/plugin_data/<name>` (created `0755`) as `PLUGIN_DATA`; an installed-plugin run of App 2.35.1 verified `~/.gemini/antigravity/plugin_data/<name>`. A plain `git clone` of the distribution repository into `~/.gemini/config/plugins/subspace` is a complete install too (verified with App 2.35.1 and CLI 1.5.17): it needs no entry in `config.json` or `import_manifest.json`, and `agy plugin install` itself leaves such a clone, `.git` included. On uninstall, CLI 1.5.16 removed the plugin under `~/.gemini/config/plugins/` but **kept `plugin_data/`**; CLI 1.5.17 deletes both data directories (`antigravity-cli` and `antigravity`) as well. Removing the plugin folder by hand keeps them. A stale root or `plugin.json` therefore does not prove the plugin is installed.

## 3. Layout

```
$ROOT/
├── plugin.json                      # refreshed on SessionStart (§11)
├── schema/                          # refreshed on SessionStart
│   ├── envelope.v1.json             # JSON Schema of event files (§4)
│   ├── mapping.v1.json              # JSON Schema of mapping documents (§12)
│   ├── result.v1.json               # JSON Schema of a mapping's result for this source (§12)
│   └── session-status.v1.json       # Claude Code only: JSON Schema of a session-status mapping's result (§13)
├── model/
│   ├── <source>.json                # mapping document of this source, refreshed on SessionStart (§12)
│   └── claude-code-session.json     # Claude Code only: mapping for its session status files (§13)
└── events/
    ├── 2026-09-29/                  # one folder per UTC day
    └── 2026-09-30/
        ├── .1790000000-4711-a8f3.tmp   # being written, ignore
        └── 1790000000-4711-a8f3.json   # one event
```

**Everything in `$ROOT` belongs to the plugin.** It writes every delivered subscribed event once its hooks are enabled and trusted, whether an app is running or not. Claude Code creates `$ROOT` itself (mode `0755`) when the first session starts after installation (Codex: the observed default data root was `0700`; its initial creation was not independently recorded, and the writer creates it if absent); the plugin creates `schema/`, `model/`, `events/` and the day folders. Until then `$ROOT` may not exist.

**Apps only read.** They never create, modify or delete anything in `$ROOT` and keep their own state in their own data directory. There is no registration: the files are readable by every process of the user, so the plugin can't know who reads them anyway. Disk use is bounded by retention (§5).

## 4. Event files

**Envelope**, one JSON document per file:

```json
{"v":1,"source":"claude-code","ts":1790000000,"pid":12345,"terminal":{"TERM_PROGRAM":"WarpTerminal","WARP_FOCUS_URL":"warp://session/…"},"payload":{…hook JSON unchanged…}}
```

| Field | Meaning |
|---|---|
| `v` | Format version. Apps skip files with an unknown version. |
| `source` | Agent that produced the event, one of the registry below. Apps ignore sources they don't know. |
| `ts` | Unix seconds when the plugin saw the event. With async hooks this is not the exact moment of the event. |
| `pid` | The process that starts the hook (`$PPID` of the script), described per source in §6. It is the hook's parent when the script starts: if the agent has already exited by then, it is the process that adopted the hook, not the agent (1 on macOS; on Linux 1 or a subreaper, not observed); §6 says what that means per source. Claude Code: the session's `claude` process. Codex without the daemon: the session's `codex` process; with it: a shared `app-server`, unsuitable for session liveness. Antigravity CLI: the `agy` process (shared with its subagents); Antigravity App: a shared `language_server` process across all conversations, unsuitable for session liveness. |
| `terminal` | Optional. Terminal identifiers from the hook's environment (below), so apps can bring the agent's terminal tab or pane to the front; §6 says when apps may use it. Absent when none is set. |
| `payload` | The hook's stdin JSON, byte for byte. Apps parse the file as one JSON document, not line by line. |

Apps ignore envelope fields they don't know (§9).

**Terminal identifiers.** The hook copies the environment variables on this closed list into `terminal`, keyed by their name, and nothing else from the environment, because the environment can hold secrets. Adding a name is a contract change. A variable is copied only if it is set to a non-empty value of printable ASCII (`0x20`–`0x7e`); others are left out. Values are unchanged (JSON-escaped, so the decoded string is the variable's value). Apps ignore names inside `terminal` they don't know. The hook inherits the environment of the agent process that starts it, which is not always the session's terminal, neither for Claude Code nor for Codex (§6 says when apps may use it).

| Variable | Set by | Focus from outside (for apps) |
|---|---|---|
| `TERM_PROGRAM`, `TERM_PROGRAM_VERSION` | most terminals and IDEs | identifies the app (`WarpTerminal`, `iTerm.app`, `Apple_Terminal`, `WezTerm`, `ghostty`, `vscode`, `tmux` …) |
| `__CFBundleIdentifier` | macOS, for the app that started the shell | bring that app to the front; the fallback for terminals without a per-tab ID |
| `WARP_FOCUS_URL`, `WARP_TERMINAL_SESSION_UUID` | Warp | open the URL (`warp://session/<id>`, the session ID, 32 hex digits); this route is not in Warp's documented URI scheme |
| `ITERM_SESSION_ID` | iTerm2 | AppleScript or the Python API, by session ID |
| `TERM_SESSION_ID` | Terminal.app (and iTerm2) | AppleScript |
| `WEZTERM_PANE` | WezTerm | `wezterm cli activate-pane --pane-id` |
| `KITTY_WINDOW_ID`, `KITTY_LISTEN_ON` | kitty | `kitty @ --to <listen_on> focus-window --match id:<id>` |
| `TMUX`, `TMUX_PANE` | tmux (inside any terminal) | `tmux select-pane -t <pane>` on the server in `TMUX`; the outer terminal's variables are usually inherited as well |
| `REX_BLOCK`, `REX_SERVER` | Rex | Rex.app's client action `session.select` shows the session and tab that hold the block (`block:<uuid>`); needs Rex.app's Remote Control setting (steps below). The server is `unix://` and the percent-encoded socket path, or a remote server's address |

Ghostty and VS Code-family editors set no per-tab ID in the environment (Ghostty's terminal `id` exists only in its AppleScript dictionary); apps can only bring the app to the front. Rex sets no `__CFBundleIdentifier` (its shells are children of the Rex server, not of `Rex.app`): apps bring Rex (`com.superlogical.rex`) to the front from `TERM_PROGRAM=rex`. §6 limits some sessions to that app-level use, whatever the variables, Rex's included (Claude Code background sessions, for now every Codex session): bring the app to the front, never open a focus URL or select a session, tab, pane or window. Captured so far: Warp with Claude Code, interactive (`fixtures/claude-code/2.1.317/21-terminal-env/`), in a background session (`fixtures/claude-code/2.1.318/22-background-terminal-env/`) and in a background session while attached (`fixtures/claude-code/2.1.318/24-background-attach/`); Rex 1.0.1 on macOS with Claude Code, interactive (`fixtures/claude-code/2.1.337/21-terminal-env/`) and in a background session whose daemon was started from that pane (`fixtures/claude-code/2.1.337/22-background-terminal-env/`: `REX_BLOCK` and `REX_SERVER` only). The other rows come from the terminals' documentation.

**Rex.** Observed by hand on macOS with Rex 1.0.1 (server, API revision 31) and Rex.app 1.0.0; Rex documents the commands and methods, not this route. Apps take it only for a local server (`REX_SERVER` starts with `unix://`); for a remote server's address they only bring Rex.app to the front. Every call goes to `REX_SERVER` with `rex -S <server> --autostart=false` (without `--autostart=false` a missing local server is started; exit 4: server unreachable):

1. `rex api call target.resolve` with `scope.session` and its one query both set to the block, `kinds: ["block"]`, gives the block's `session_id` and `window_id`; `status: not_found` once the block is closed. A detached block (running, but in no window) has no `window_id`. In both cases apps only bring Rex.app to the front.
2. Rex.app's client is the entry of `client.list` (`rex client ls --json`) with `info.kind` `app` and the Rex.app process's ID as `principal.pid`. Without such an entry (Rex.app not running, or not connected to that server), apps only bring Rex.app to the front.
3. `rex -C <client> do session.select session_id=<session> window_id=<window>` (`client.perform`) makes Rex.app show that session and tab. It needs Rex.app › Settings › General › Remote Control; while that is off, the call fails with exit 1 (`Rex.app is not accepting actions. Turn on Remote Control in its Settings under General.`) and apps only bring Rex.app to the front.

`rex block focus` (`session.focus_block`) is not enough: it moves only the server's focus, and Rex.app showed no change, neither for a block in another session nor for another tab of the session it showed. The `rex` binary is not inside `Rex.app`: it is `Contents/MacOS/rex` of the bundle `com.superlogical.rex.server` (under `~/Library/Application Support/com.superlogical.rex/`), which LaunchServices finds by that bundle ID (observed, not documented by Rex).

Events with empty stdin are dropped.

**Sources:**

| `source` | Agent | Adapter | Root |
|---|---|---|---|
| `claude-code` | Claude Code | `adapters/claude-code/` | §2 |
| `codex` | Codex | `adapters/codex/` | §2 |
| `antigravity` | Antigravity | `adapters/antigravity/` | §2 |

**Schema:** `$ROOT/schema/envelope.v<v>.json` is the JSON Schema (draft 2020-12, `$id` `urn:subspace:envelope:v1`) of an event file with that `v`. The plugin copies it from its own `schema/` on every `SessionStart`, so it always matches the installed version; the source is `schema/` in this repo (each adapter ships a copy), and CI validates the fixtures' envelopes against it. `v` is the reference: event files carry no `$schema` field. The schema pins the envelope; for the payload it only requires the **event name**: `hook_event_name` (Claude Code, Codex) or `hookEventName` (Antigravity, camelCase), because the payload's format belongs to the agent (its hooks reference, and the fixtures in `fixtures/<source>/<version>/`).

**Path:** `events/<UTC date YYYY-MM-DD>/<ts>-<pid>-<random>.json`. The name only serves uniqueness.

**Atomic write:** the plugin writes `.<name>.tmp` in the same folder and renames it to `<name>.json`. Apps never see a partial file if they ignore names starting with a dot.

**Permissions:** folders the plugin creates `0700`, files `0600`. The content is the agent's own hook payload; transcripts may contain additional data (§8).

## 5. Retention

- Claude Code: the user sets `retention_days` as a plugin option (`userConfig`, default 3, range 1–30: `/plugin` → Configure options, `claude plugin configure`, or `--config` at install). The hook script reads it as `CLAUDE_PLUGIN_OPTION_RETENTION_DAYS`. Codex and Antigravity have no corresponding plugin setting and keep the default of 3; their adapters declare no `userConfig`.
- On every invocation the plugin deletes whole day folders older than `retention_days`: it keeps the current UTC day and the `retention_days` days before it, so at least `retention_days` × 24 hours of history remain. No per-file scanning, no size measuring.
- Apps must tolerate files and folders vanishing at any time, including while they read them.
- Apps don't delete anything. Longer history belongs in an app's own cache.

## 6. Consumer duties

- Resolve `$ROOT` as in §2. It may not exist yet (§3); wait for it to appear.
- Watch `events/` **recursively**; new day folders appear at UTC midnight and a session can span several of them.
- Read only `*.json`; ignore names starting with a dot.
- Never modify or delete event files. Track seen files yourself (on start, all existing files are the backlog of the last `retention_days` days).
- Skip unknown `v`, ignore unknown event names (§4: `hook_event_name`; Antigravity: `hookEventName`), skip and log unreadable files.
- Read payload values through the mapping document (§12) wherever a target field exists, instead of the agent's keys. The source-specific sections below name raw keys; their target fields are in `docs/model.md` §3–§4.
- **Don't trust arrival order.** Async hooks run in parallel, so e.g. a `PostToolUse` can arrive before its `PreToolUse`. Sort by file mtime (nanoseconds), then name, as a hint only, and correlate via IDs. IDs and lifecycle semantics are source-specific; use the sections below.

### Claude Code

- Correlate using:
  - `session_id`: the session, i.e. the orchestrator
  - `agent_id` / `agent_type`: present only inside a subagent, including on its tool calls; builds the tree
  - `tool_use_id`: pairs `PreToolUse` ↔ `PostToolUse` / `PostToolUseFailure`
  - `prompt_id`: the user prompt being processed
  - `PermissionRequest` has no `tool_use_id`; match it to the preceding `PreToolUse` via `session_id`/`agent_id` plus `tool_name`/`tool_input`
- **Subagent ↔ its `Agent` call:** `PreToolUse(Agent)` has `tool_use_id`, `tool_input.description` and `tool_input.prompt` but no `agent_id`; `SubagentStart` has `agent_id` but, in 2.1.285, no `tool_use_id`. Two subagents of the same type started in parallel can't be told apart by order (see above). Link them by the `Agent` call's `tool_use_id`, trying in this order:
  1. `parent_tool_use_id` on `SubagentStart`/`SubagentStop`. The hooks reference documents it (together with `description` on `SubagentStart`), but 2.1.285 doesn't send it yet. Use it when present.
  2. `toolUseId` in `<session>/subagents/agent-<agent_id>.meta.json`, where `<session>` is `transcript_path` without `.jsonl` (§8). Internal format: it may not exist yet when `SubagentStart` arrives, so retry briefly, and tolerate it missing.
  3. `tool_response.agentId` on `PostToolUse(Agent)`. Always there, but for foreground subagents only once they have finished; for background subagents right after the launch.

  The parent of a nested subagent is the `agent_id` on the `PreToolUse(Agent)` that spawned it (absent: the orchestrator). Until one of the three matches, show the subagent as unassigned.
- **Terminal states are sticky:** after `SubagentStop(A)` agent A is done, even if later events of A arrive; the same holds for `Stop` per turn and `SessionEnd` per session.
- **Background subagents:** in interactive sessions subagents may run in the background. Then `PostToolUse` for `Agent` arrives right after the launch, the orchestrator's `Stop` fires while they still run, and each result comes back as a `UserPromptSubmit` whose `prompt` starts with `<task-notification>` or, since 2.1.287, `<agent-message ` (after the subagent called the tool `SubagentHandback`); the user didn't type it. In 2.1.287 interactive `Agent` calls without `run_in_background` were launched in the background too. A subagent is done at its `SubagentStop`, never at `PostToolUse(Agent)`.
- **`background_tasks`** on `Stop` and `SubagentStop` is a snapshot of all running background agents (`id` = `agent_id`, `status`, `description`, `agent_type`) and background shells (`type: shell`, with `description` and `command`). The target field `background_agents` (`docs/model.md` §3.2) lists the agent IDs, `background_shells` the shell entries; `spawned_shell` on the `PostToolUse` of a `Bash` call with `run_in_background` is the new shell's `id`. Apps can use them to correct their state and to show which shells keep a session busy (session status `shell`, §13). A shell's end sends no hook event; it only disappears from the next snapshot.
- **Stopped background agents:** a background agent stopped by the user (Ctrl+X Ctrl+K, observed in 2.1.288) sends no `SubagentStop`, and its running tool no `PostToolUse`. It only disappears from the next snapshot. Apps end it there; the rules are in `docs/model.md` §3.3 ("Stopped background agents"). The turn that follows has the `prompt` `Background agent "<description>" was stopped by the user.`, which names no agent ID.
- **Session model:** `model` is in `SessionStart` only on a `startup` of an interactive or background session (not headless) and on `compact` (background: `claude --bg` in 2.1.318, `fixtures/claude-code/2.1.318/22-background-terminal-env/events/004-SessionStart.json`); `/model` (and automatic switches) send `PostModelSwitch` with `to_model`. After `/clear`, on `--resume`/`--continue` and in `claude -p` sessions no hook names the session's model, and subspace has no other source for it: the session status file (§13) has no model field, nor does the hooks' environment (observed in 2.1.289). The model belongs to the process, not to the session:
  - **On `/clear` apps carry the model over.** The process keeps running with its current model (including an earlier `/model`) and sends `SessionEnd` (`reason: clear`) for the old and `SessionStart` (`source: clear`) for the new session, with the same envelope `pid`, within milliseconds and in either order. Apps assign the last known model of that `pid` (`SessionStart.model` or the latest `PostModelSwitch.to_model`) to the new session.
  - **On resume they don't.** A resumed session runs in a new process with that process's model, not the one the session had before. It stays unknown until a `PostModelSwitch` of the new process.
  - Rules and evidence: `docs/model.md` §3.3 ("Session model"). The transcript's `message.model` (§8) names the model of every response, for apps that read it.
- **Internal agents:** Claude Code runs agents of its own, e.g. for `/compact`. They send a `SubagentStop` with an empty `agent_type` and no `SubagentStart`, and their `agent_transcript_path` may not exist. Apps don't show them as subagents.
- **Liveness:** in the capture `SessionEnd` arrived async after `/exit` and after Ctrl-C (`reason: prompt_input_exit`) and at the end of `claude -p` (`reason: other`). It can still be missing after a crash or a killed terminal, so apps check the session's process and fall back to a timeout on the last event. **A session's process is the `pid` of its latest event other than `SessionEnd`, and never a `pid` of 1** (an event with `pid` 1 is skipped when finding the session's process). A hook that starts after `claude` has exited carries the process that adopted it (§4): observed on macOS, Claude Code 2.1.31x, not in the fixtures, in 1 of 45 `SessionEnd` envelopes of a real spool (`pid` 1, `reason: prompt_input_exit`, after `/exit`); every other event of that session had the `claude` pid, and no other event type had `pid` 1. Run S23 of `tools/hook-capture/claude-code/drive-session-runs.py` (2.1.318, 20 sessions ended with `/exit` and 20 `claude -p` runs) didn't reproduce it: every event, including the 40 `SessionEnd` and the 20 headless `Stop`, had the `claude` pid. Presumably any async hook that starts after `claude` has exited can carry `pid` 1, such as a `Stop` at the end of `claude -p`; not observed. Skipping the `pid` of `SessionEnd` loses nothing: it is final (sticky, above), and on `/clear` its `pid` is the same as the new session's ("Session model").
- **Terminal:** how apps may use `terminal` (§4) depends on the `process_kind` of the session's owning status file (§13, "Owner"):
  - `interactive`: apps may use it to focus the session. It is the environment of the session's `claude` process, i.e. of the shell it was started from. It stays the same for every event of that process, so presumably also across `/clear`, and a session resumed in another tab gets that tab's identifiers (both inferred from the process model, not captured yet). Sessions started without a terminal (an IDE extension, a script) may carry none or only the app's.
  - `bg` (a background session, `claude --bg`, run by a `claude bg-spare` process of Claude Code's daemon): it comes from the daemon's environment, not the session's: in 2.1.318 its hooks saw only `WARP_FOCUS_URL` and `WARP_TERMINAL_SESSION_UUID` with the IDs of another Warp tab than the one `claude --bg` ran in, and no `TERM_PROGRAM`, `TERM_PROGRAM_VERSION` or `__CFBundleIdentifier`; the payloads carry no background marker (`fixtures/claude-code/2.1.318/22-background-terminal-env/`). The daemon itself had the same Warp IDs plus `TERM_PROGRAM`, `TERM_PROGRAM_VERSION` and `__CFBundleIdentifier`, the daemon's fresh spare only the Warp IDs (checked by hand, outside the fixtures; what started the daemon is not recorded). In 2.1.337, with a daemon started by `claude --bg` from a Rex pane, its hooks saw only that pane's `REX_BLOCK` and `REX_SERVER`, again without `TERM_PROGRAM`, `TERM_PROGRAM_VERSION` or `__CFBundleIdentifier` (`fixtures/claude-code/2.1.337/22-background-terminal-env/`). Apps may use it **only to tell which app to bring to the front**: the app named by `__CFBundleIdentifier` or `TERM_PROGRAM` if present, else Warp when only `WARP_*` names are present (as in 2.1.318), else Rex (`com.superlogical.rex`) when only `REX_*` names are present (as in 2.1.337). Since it comes from the daemon's environment, that is presumably the terminal app the daemon was started from (inferred, not recorded), not necessarily the one the user works or attaches in. Apps **must never open its focus URL or select a session, tab, pane or window by any identifier in it**, the same limit as for every Codex `terminal`. A background session has no tab of its own: it runs in the daemon and is shown only through `claude attach <job_id>`. Apps offer that command (copy, or run it in a terminal) instead of a focus action, with `job_id` from the session status file (§13; `docs/model.md` §12.1).
  - **While attached** the hooks still carry the daemon's identifiers, also on a turn typed through the attach client, and nothing in the payloads, the status file, `claude agents --json`, `sessions/` or the socket folders' entry names identifies the client or its tab (2.1.318, `fixtures/claude-code/2.1.318/24-background-attach/`: identifiers in `terminal.json` and the [findings](../fixtures/claude-code/2.1.318/README.md#findings-s24); `events/012-UserPromptSubmit.json` and `events/013-Stop.json` are the attached turn, with no attach marker). The client is a `claude attach <job>` process without a status file; its argv carries the job id it was given (per `--help` it may also take part of a session name; not tested), and only its environment holds its tab's identifiers (all five Warp variables in S24). Claude Code's attach journal `~/.claude/daemon/attach-journal/` holds an entry `<uuid>.json` for the attach only while attached (older entries of other surfaces stayed); it names the client's `pid` but no job, session or terminal (observed with the default config dir; whether it follows `CLAUDE_CONFIG_DIR` is untested). subspace provides no attach signal. Reading another process's environment (`ps -E` on macOS; it shows nothing for Apple platform binaries but did for Claude Code's processes, checked by hand outside the fixtures except for S24's attach client) is outside the contract and its data: the only route observed, undocumented and not guaranteed; apps that take it read only the §4 names.
  - Without an owning status file (not read, not written yet, pending, or already deleted; a background session's file was deleted during `claude stop`, before its `SessionEnd`) apps don't use it at all.
- **Working, waiting, interrupted:** a user interrupt (Esc, Ctrl-C) sends no hook event. The session status file (§13) shows it, and whether the session waits for the user; prefer it where present.
- **Questions to the user (`AskUserQuestion`):** `PreToolUse` and `PermissionRequest` carry the questions, the `PostToolUse` the answers, keyed by the question text; the target fields are `questions`, `answers` and `annotations` (`docs/model.md` §3.2). Every answer is one string, also for `multiSelect` (labels joined by `", "`) and free text. A question dismissed with Esc sends no hook event at all (observed in 2.1.316); only the session status file (§13) leaves `waiting`. Rules: `docs/model.md` §3.3 ("Questions").
- **Effort:** only `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PostToolBatch`, `PermissionRequest`, `Stop` and `SubagentStop` carry `effort.level` (`low`, `medium`, `high`, `xhigh`, `max`), the effort level of **the agent that fired the event**: a subagent started with its own `effort` carries that, one without it the orchestrator's current level, also when that is the session-only `max` and another level is saved as the default (observed in 2.1.319). It is absent on every other hook, also on `UserPromptSubmit` and `SessionEnd` after model calls, and for models without effort support (haiku), and `/effort` sends no hook event, so a change shows only on the next event that carries it. The target field is `effort` (`docs/model.md` §3.2); rules: `docs/model.md` §3.3 ("Effort").
- **Shell commands (`Bash`):** `PreToolUse`, `PermissionRequest`, `PostToolUse` and `PostToolUseFailure` carry the whole command in `tool_input.command`, multi-line commands (heredocs) with their line breaks (observed in 2.1.316), and usually a one-line `tool_input.description` written by the model. The target fields are `command`, with the same name and shape as Codex's, and `command_description` (`docs/model.md` §3.2). `command_description` is absent when a call has no description.

### Codex (CLI 0.159.3, 0.167.0)

- **Session and turn identity:** child events retain the root `session_id`; `agent_id` identifies the child thread. Root events have no child identity. `turn_id` distinguishes turns; key a child turn by `session_id` + `agent_id` + `turn_id`, and a root turn by `session_id` + `turn_id`. Resume keeps the root `session_id` and `transcript_path`, with `SessionStart.source: resume`; compaction can yield `SessionStart.source: compact`.
- **Tool correlation:** pair `PreToolUse` and `PostToolUse` by `session_id`, optional `agent_id`, `turn_id` and `tool_use_id`. Captured tool names include `Bash` and `collaborationspawn_agent`. `PostToolUse.tool_response` for shell calls can contain stdout or be empty. The captured `exit 7` call has an empty response with no exit-code field; a post event alone does not prove success. Read its exit code from the rollout (§8).
- **Permission requests:** no `tool_use_id`. Match conservatively by session, child, turn, tool name and stable command fields. `PermissionRequest.tool_input` can add `description`, so whole-object equality is unsuitable. File arrival order is not request order. Concurrent identical requests can remain ambiguous. Remembered approvals can produce pre/post hooks with no permission event.
- **Who answers a permission request:** with automatic review (`approvals_reviewer = "auto_review"`, e.g. `codex --approve-for-me`) Codex still sends `PermissionRequest` for every request, but its reviewer decides, not the user. No hook payload tells the two apart (`permission_mode` is `default` under both), and no hook marks the decision. The rollout does: the `turn_context` record of the event's `turn_id` in `transcript_path` has `approvals_reviewer` (`auto_review` or `user`, observed in 0.167.0; `fixtures/codex/0.167.0/*/rollouts/excerpt.jsonl`). Apps read it there (§8): `auto_review` → the request is being reviewed, **don't show it as waiting for the user and don't notify**; anything else, or no readable rollout (ephemeral: `transcript_path` null) → waiting for the user, as before. An approved call ends with its `PostToolUse` once the command has run. A call **rejected by the automatic reviewer gets no `PostToolUse` and no `Interrupt`**: the turn goes on and ends with `Stop`, which closes the request at the latest (`fixtures/codex/0.167.0/2-auto-review-rejection/`, events 003–005). The rejection is visible only as the call's output text in the rollout. A hand-over from the reviewer to the user is unobserved. Rules: `docs/model.md` §4.3.
- **Effort:** no hook payload carries the reasoning effort; `model` is in every payload. The rollout has both: the `turn_context` record of the event's `turn_id` has `effort` and `model`, as strings, in every record of every 0.167.0 capture (`fixtures/codex/0.167.0/*/rollouts/excerpt.jsonl`). Apps read it there (§8), with the same lookup as `approvals_reviewer` (above), in the event's own rollout: `transcript_path`, which on a child's events is the child's rollout, except on `SubagentStop`, where it is the parent's and `agent_transcript_path` the child's. A child's record carries its own values, which can differ from its parent's: in `fixtures/codex/0.167.0/4-effort-levels/` the parent turn ran at `high` on `gpt-6.1-sol`, its child at `medium` on `gpt-5.6-luna`, the capture machine's defaults for subagents (`[agents] default_subagent_model`, `default_subagent_reasoning_effort`; the spawn call set neither). A change with `/model` sends no hook event and shows from the next turn's record on (same run: turn 1 at `low`, `/model` to High for the session, turn 2 at `high`). `SessionStart` has no `turn_id`, so the effort is known from the first turn on. No such record, no readable rollout, or ephemeral (`transcript_path` null) → unknown. Captured values: `low`, `medium`, `high`. Not captured: the others Codex offers depending on the model (its documentation names `none`, `minimal` and `xhigh`; the `/model` picker for `gpt-6.1-sol` also offered Extra high, Max and Ultra, whose stored values are unknown). Apps accept any string and show an unknown value as it is. Rules: `docs/model.md` §4.3 ("Effort").
- **Child ↔ spawn correlation:** captured spawn responses are JSON encoded in `tool_response` strings and return task paths such as `/root/alpha`, not child UUIDs. The child's rollout `session_meta` supplies `id`, root `session_id`, `parent_thread_id`, and `source.subagent.thread_spawn.agent_path`. Link the returned task path to that metadata; never assign parallel children by arrival order. The [scenario 1 metadata excerpt](../fixtures/codex/0.159.3/1-headless-parallel-reused-child-failure/rollouts/session_meta.jsonl) and its unchanged hook payloads exercise this link (§8). Keep a child unassigned while its metadata is unavailable. Nested spawning and child reuse across resume were not observed.
- **Turn completion:** `SubagentStop` fires per child turn. A reused child has one start and multiple stops; a stop does not destroy the child thread. Completion is sticky for that particular turn, and a later turn can become active. `Stop` likewise completes a root turn, not the session.
- **Interrupt:** the user's confirmed permission action “Reject and tell Codex what to do instead” produced `Interrupt` with no post or `Stop` for that turn (0.159.3; Esc on the dialog likewise in 0.167.0). This observation applies to the user's denial; a rejection by the automatic reviewer sends no `Interrupt` (above). Interrupting a wait on a running shell call can leave the command running: a late `PostToolUse` arrived for the interrupted turn after the following turn's `Stop`. Do not reopen the interrupted turn on a late post, or infer process termination from `Interrupt`.
- **Session liveness:** there is no subscribed `SessionEnd`. Async work can be cancelled during teardown; final events may be lost, and a late one's `pid` can be the process that adopted the hook (§4; not captured). With the daemon, multiple sessions share the hook's `pid` (`app-server`); apps **must not use Codex `pid` to establish session liveness**. Use a timeout since the last event, tolerate missing terminal events, and label this as inferred inactivity. No timeout duration is imposed by this contract. Codex's writer lock files (§14) confirm a session's end, with a delay of up to Codex's thread unload delay (30 minutes by default) when the TUI runs on the shared daemon.
- **Terminal:** without the daemon `terminal` (§4) comes from the session's `codex` process. With the shared daemon (`codex app-server`) it is the daemon's environment, i.e. of whichever terminal started it, not the session's, and apps can't yet tell a session on the daemon from one in its own `codex` process (no documented signal; to be established, see [issue #30](https://github.com/we-are-the-borg/subspace/issues/30)). So apps treat **every** Codex `terminal` as app only: they may bring the app to the front, as for a Claude Code background session, but **never open its focus URL or select a session, tab, pane or window by any identifier in it**. Observed by hand on macOS with Codex 0.166.0, not captured: sessions from the ChatGPT app carry no `terminal`; two TUIs in two Warp tabs on one daemon: the hooks of both sessions carried the first tab's `TERM_PROGRAM`, `__CFBundleIdentifier` and `WARP_FOCUS_URL`.

### Antigravity (CLI 1.5.16 / 1.5.17, App 2.35.1)

- **Payload format & identity:** keys are **camelCase** (`hookEventName`, `conversationId`, `transcriptPath`, `modelName`, `lastUserInput`, `toolCall`, `stepIdx`). `conversationId` identifies one conversation — **including each subagent**, which runs as its own conversation with its own `conversationId` and `transcriptPath` and no parent ID in the payload. Read target fields through `model/antigravity.json` (`docs/model.md` §13).
- **Session start and resume:** `SessionStart` fires once when a new conversation starts (in interactive CLI on the first prompt, not on TUI launch). It does **not** fire on `--conversation` resume (`fixtures/antigravity/1.5.17/5-resume/`); apps must create or re-open session state on any event, not only `SessionStart`. On resume or a new turn, `invocationNum` and `executionNum` reset to `0`, while `stepIdx` and `initialNumSteps` continue increasing.
- **Tool correlation & outcomes:** pair `PreToolUse` and `PostToolUse` by `conversationId` and `toolCall.id` (`tool_call`). `PostToolUse` carries no tool output and sets `error: ""` both on normal completion and on nonzero shell exits (`sh -c "exit 7"` in Run 1); read shell exit codes from the transcript (§8).
- **Permissions and interruption:** Antigravity has no `PermissionRequest` or `Interrupt` hook. `PreToolUse` fires **before** an interactive permission dialog. Approving proceeds to `PostToolUse` → `PostInvocation` → `Stop`. Denying (`4. No, cancel` or `Esc`) or interrupting a running tool (`sleep 30` + `Esc`) emits **no `PostToolUse`, no `PostInvocation` and no `Stop`** (`fixtures/antigravity/1.5.17/3-interactive-permission-approve-deny/`, `4-interactive-interrupt-mid-tool/`). Apps must close open calls/turns on the next turn's `PreInvocation` or after an inactivity timeout.
- **Subagents & `fullyIdle`:** `invoke_subagent` launches a child conversation that fires all six hooks with `lastUserInput: ""`. When the parent finishes launching subagents, its `Stop` carries `fullyIdle: false`; when subagent messages arrive, the parent wakes up (`PreInvocation`, `invocationNum: 0`) and finishes with `Stop` (`fullyIdle: true`). Link a subagent to its parent via:
  1. The subagent's `send_message` hook (`toolCall.args.Recipient`, target field `message_recipient`), which equals the parent's `conversationId`.
  2. The parent transcript's `invoke_subagent` `GENERIC` step (`conversationId`) or the child transcript's step 0 `SYSTEM_MESSAGE` (`sender=<parent>`), for earlier linking before `send_message` (§8).
- **Model:** `modelName` is present on every hook payload as a concrete ID that includes the reasoning effort suffix where applicable (observed `gemini-3.8-flash-low`, `gemini-4-neon-high`).
- **Session liveness:** there is no `SessionEnd` hook. In `Antigravity.app`, multiple conversations share a single `language_server` `$PPID` (`fixtures/antigravity/1.5.17/7-desktop-app-shared-host/`); in CLI, a parent and its subagents share one `agy` `$PPID`. Apps **must not** use `pid` for per-session liveness; use a timeout since the last event.
- **Terminal:** CLI sessions inherit the terminal's identifiers (all five Warp variables observed in Run 3); `Antigravity.app` sessions carry `__CFBundleIdentifier: "com.google.antigravity"` (Run 7), which apps can use to bring `Antigravity.app` to the front.

## 7. Subscribed events

The plugin subscribes to every event that provably only observes; the full list with reasons per source is in `docs/events/<source>.md` ([Claude Code](events/claude-code.md), [Codex](events/codex.md), [Antigravity](events/antigravity.md)). New observing events may be added at any time (§9).

**Never subscribed** for Claude Code, because registering them changes its behavior: `WorktreeCreate`, `WorktreeRemove`, `PreModelSwitch`. **Skipped** for now: `MessageDisplay`, `FileChanged`.

Codex subscribes to the eleven events listed in `docs/events/codex.md`, with `async: true` and no matcher. `SessionEnd` is never subscribed because Codex forces it to run synchronously; legacy `notify` is skipped and never modified.

Antigravity subscribes to all six lifecycle events listed in `docs/events/antigravity.md` (`SessionStart`, `PreInvocation`, `PostInvocation`, `PreToolUse`, `PostToolUse`, `Stop`), synchronously (Antigravity has no `async` mode), with `"matcher": "*"` on `PreToolUse`/`PostToolUse` and silent exit 0.

## 8. Transcripts

### Claude Code

For Claude Code: token usage, model, timestamps and full responses are not in the hook payloads. They are in the transcript:

- `transcript_path` (every payload): the session's JSONL
- `agent_transcript_path` (`SubagentStop`): the subagent's JSONL under `<session>/subagents/`, next to an `agent-<id>.meta.json`. In the 2.1.285 capture every subagent had a meta file with `agentType`, `description`, `toolUseId`, `spawnDepth`, `requestShape` (`foreground`/`background`) and `requestNonInteractive` (see §6 for its use)

### Codex

- `transcript_path` references the current rollout, but is **null in ephemeral sessions**. Consumers must tolerate null, missing files, and lagging writes rather than constructing a substitute path.
- Captured child starts and tool events point to the child rollout. On `SubagentStop`, `transcript_path` points to the root rollout and `agent_transcript_path` to the child rollout. Prefer `agent_transcript_path` for the child's history.
- The captured rollout `session_meta` contains the child identity and parent/task-path link (§6). Token counts, full tool output and shell exit codes are in the rollouts, not guaranteed in hook responses. The internal JSONL contains session metadata, turn context, response items and event messages; use captured paths rather than assuming one filename format.
- Scenario 1 distributes an [edited `session_meta` excerpt](../fixtures/codex/0.159.3/1-headless-parallel-reused-child-failure/rollouts/session_meta.jsonl) from the root and both child rollouts for child-to-spawn correlation (§6). Only `payload.creator_user_id`, `payload.creator_account_id` and `payload.base_instructions.text` are replaced; all other bytes in those first lines remain as captured. The [fixture README](../fixtures/codex/0.159.3/README.md#edited-rollout-metadata-excerpt) documents the replacements. Every run in `fixtures/codex/0.167.0/` has an [edited excerpt](../fixtures/codex/0.167.0/README.md#rollout-excerpts) with its `turn_context` records reduced to the reviewer fields (who answers a permission request, §6) plus `model` and `effort` (effort, §6), and the unchanged output of a rejected or denied call; run 4's excerpt also holds the `turn_context` record of its child, from the child's rollout. Full Codex rollouts are not shipped. The user's local rollout copies establish the additional findings documented in the fixture READMEs and `docs/events/codex.md`; hook payload fixtures remain unchanged.

### Antigravity

- `transcriptPath` (every payload) points to `~/.gemini/<app_data_dir>/brain/<conversationId>/.system_generated/logs/transcript_full.jsonl` (`antigravity-cli` for CLI, `antigravity` for desktop App). Each subagent has its own `conversationId` and transcript file.
- The JSONL records `USER_INPUT`, `SYSTEM_MESSAGE` (including subagent hand-off messages with `sender=<conversationId>`), `PLANNER_RESPONSE` (`model`, `input_tokens`, `output_tokens`, `cache_read_tokens`, optional `thinking`, `tool_calls`), and `GENERIC` (shell stdout and exit codes, `invoke_subagent` child `conversationId`, and `status: "ERROR"` on user-denied tool calls).
- Runs 1, 2, 3 and 7 of [`fixtures/antigravity/1.5.17/`](../fixtures/antigravity/1.5.17/README.md#edited-transcript-excerpts) include minimal edited `transcripts/excerpt.jsonl` files for exit codes, parent ↔ child links, permission denial errors and token usage. Full transcripts are not shipped.

Apps may read transcripts, read-only. Each agent's transcript format is internal and can change without notice; apps must degrade gracefully. The transcript is written asynchronously and may lag the hook events. subspace never touches transcripts.

## 9. Versioning

- Removing, renaming or redefining an envelope field, or changing the layout, increases `v` and comes with a new `schema/envelope.v<v>.json`. The plugin writes one version only.
- New **optional** envelope fields (such as `terminal`) may be added within a `v`; the schema of that `v` is extended with them. Apps ignore envelope fields they don't know and must not reject a file for having one.
- Subscribing to new events is backwards compatible; apps ignore unknown event names (§4).
- Mapping documents have their own `format` version and compatibility rules (§12). A new mapping arrives with a plugin release; it never changes `v`.

## 10. Platforms

Claude Code: macOS and Linux. On Windows, Claude Code runs hook scripts through Git Bash; without Git Bash it falls back to PowerShell and subspace does nothing.

Codex: observed on macOS 27.0 arm64 with CLI 0.159.3, including a project cwd containing spaces, and 0.167.0. Linux, WSL and native Windows are **unverified**. The adapter requires POSIX `sh` and standard utilities; Codex does not universally select Git Bash on native Windows. No native Windows support is claimed. A native binary replacing the script is planned for later; it would keep this contract unchanged.

Antigravity: observed on macOS arm64 with CLI 1.5.16 / 1.5.17 (including a workspace cwd containing spaces) and Desktop App 2.35.1. Linux, WSL and native Windows are **unverified**. Antigravity runs Unix hooks via `sh -c` and Windows hooks via `cmd /c`; native Windows is unsupported while the adapter uses POSIX `sh`.

## 11. Detecting subspace

Per source, apps distinguish installed/enabled from actual event delivery.

### Claude Code

**Is subspace installed and enabled?** Run `claude plugin list --json` and look for the entry with `"id": "subspace@subspace"`; it carries `enabled`, `version` and `scope`. The same CLI can offer the installation (`claude plugin marketplace add …`, `claude plugin install subspace@subspace --scope user`). Apps started from Finder or Dock don't inherit the shell's `PATH`, so they look for `claude` in the usual places (e.g. `~/.local/bin/claude`) or start it through a login shell. Only if `claude` can't be found, apps may fall back to reading `~/.claude/plugins/installed_plugins.json` and `enabledPlugins` in `~/.claude/settings.json`; both are internal to Claude Code and can change.

### Codex

Run `codex plugin list --json` and find the `installed` entry with `pluginId: "subspace@subspace"`, `marketplaceName: "subspace"`, `installed: true`, and `enabled: true`. Use the selected `CODEX_HOME` consistently with §2. Apps connected to the app-server can use `plugin/installed`. CLI discovery through a login shell may be needed for apps started from Finder/Dock, as with Claude Code.

Installation and enablement alone do not establish delivery: non-managed plugin hooks must be reviewed/trusted in `/hooks`, hooks may be disabled by effective configuration or policy, and changed hook definitions require another review. Installed-plugin tests on macOS confirmed retained trust for a version-only upgrade (0.0.0 → 0.0.1) and renewed trust for a changed SessionStart definition (0.0.2). These were disposable local packages, not published releases; see `tools/e2e/codex.md`.

Codex leaves data behind on uninstall, so the marker below can survive removal. Confirm CLI state separately.

**Updating needs the marketplace refreshed first:** `codex plugin marketplace upgrade subspace`, then `codex plugin add subspace@subspace`. Without the upgrade `add` reinstalls the version of the cached marketplace snapshot.

**After an update, restart Codex.** `codex plugin add` replaces the cached plugin version and deletes the previous one, so a session that keeps running across an update silently loses its hooks: no events, no fresh `plugin.json`, until Codex is restarted and a new session (not a resumed one) starts. Apps showing a stale `plugin.json` while `codex plugin list` reports a newer version can suggest a restart. Claude Code keeps older versions in its cache; an update takes effect with the next session.

### Antigravity

Run `agy plugin list --json` and look for the entry with `"name": "subspace"` and `"enabled": true` (it also carries `version`, `path` and `hooks`, and `source` unless the plugin was installed by a plain `git clone`, §2). CLI discovery through a login shell may be needed for apps started from Finder/Dock, as with Claude Code. Without `agy` (App only), the plugin is installed if `~/.gemini/config/plugins/subspace/.antigravity-plugin/plugin.json` exists; whether it is enabled only the App shows (Customizations › Installed). Because `$PLUGIN_DATA` can outlive the plugin (§2), never take `plugin.json` in the root alone as proof of an install.

### Actual delivery (all sources)

On every `SessionStart`, the plugin writes `$ROOT/plugin.json` (atomically, like event files):

```json
{"v":1,"version":"0.1.0"}
```

`version` is the plugin version from its `plugin.json`. The file's mtime is the last time subspace saw a session start. A disabled plugin leaves a stale file; an installed plugin that never ran leaves none.

## 12. Mapping documents

The payload is the agent's own format (§4) and changes with the agent. So that apps don't have to follow every change, subspace publishes one **mapping document** per source: where in the raw payload each **target field** is. Apps apply it when reading. Event files stay as they are; the mapping is a view on them.

- **Location:** `$ROOT/model/<source>.json`; Claude Code also ships `$ROOT/model/claude-code-session.json` for its session status files (§13), handled by the same rules. The plugin copies it from its own `model/` on every `SessionStart` (atomically, `0600`), so it always matches the installed release. It is missing until the first session start after installing a release that ships it, and it is older than the installed plugin until then. Apps therefore bundle a copy (the one their tests ran against) and use whichever of the two has the higher `revision`, among those whose `format` they know; on a tie, `$ROOT`'s.
- **Format and target fields:** [`docs/model.md`](model.md): the core fields (§2), the fields per source (§3, §4, §13) and the rules (§5). Schemas: `$ROOT/schema/mapping.v1.json` (`$id` `urn:subspace:mapping:v1`) for the document, `$ROOT/schema/result.v1.json` for the result of applying it. Each root holds only its own source's result schema (`urn:subspace:result:claude-code:v1`, `urn:subspace:result:codex:v1`, `urn:subspace:result:antigravity:v1`, since `claude-code-0.9.0`/`codex-0.4.0`; before that one shared `urn:subspace:result:v1` with both blocks), so a change for one source doesn't release the other's adapter. A `session-status.v1.json` left in a Codex root by `codex-0.3.0` is stale; ignore it.
- **Interpreter duties** (`docs/model.md` §5.1): an unknown `format` applies nothing; a rule or condition with an unknown key leaves that field absent; values are never guessed and copied unchanged; the interpreter never fails on a payload. Apps ignore unknown target fields, treat an unknown block `kind` like `unknown` and an unknown core `tool` like `other`.
- **Tests:** an app's interpreter must reproduce every golden file in `fixtures/<source>/<version>/<run>/expected/` from the raw payload next to it (`docs/model.md` §7). The reference interpreter is `tools/model/apply.py` (test tooling, never part of the hook).
- **A newer mapping applies to old events too.** A drift is absorbed by fallback paths, so older event files keep resolving. Results are derived data: an app that keeps them should expect a newer mapping to fill fields that were absent before.
- **Limits:** the mapping says where a value is, not what it means. New semantics (a new link field, an event that fires differently) still need app changes, announced here. The raw payload stays authoritative; anything without a target field is still read from it, at the cost of coupling to the agent's format.
- **Compatibility** (`docs/model.md` §6): new target fields, block kinds, table entries and core tool categories are compatible. Changing a target field's meaning or type is breaking and uses a new name. `format` increases only when the meaning of an existing rule key changes.

## 13. Side sources: Claude Code session status

Hooks don't say reliably whether a session is working: a user interrupt (Esc, Ctrl-C) sends no event (§6). Claude Code keeps this state itself, in one **session status file** per running process. Apps read it as a supplement to the event files. subspace never reads or writes it; this section and the mapping document are what subspace provides. The format is internal to Claude Code and undocumented: everything here comes from the captures in `fixtures/claude-code/` (first 2.1.287, later versions where named; macOS), see their READMEs for the runs, and from the observations marked as outside the fixtures.

- **Path:** `<config dir>/sessions/<pid>.json`, where `<config dir>` is `$CLAUDE_CONFIG_DIR` if set, else `~/.claude`, and `<pid>` is the `claude` process (the hooks' envelope `pid`, with the exception in "Owner"). With `CLAUDE_CONFIG_DIR` set, `claude` created `sessions/` in that dir and nothing in `~/.claude/sessions/` (key file only: the capture had no login, so no `<pid>.json` yet). Read only `*.json`; the `<pid>.<hash>.key` files next to them are secrets and none of the apps' business.
- **Read only.** Never create, modify or delete anything in `sessions/`, also not stale files.
- **Reading:** through `$ROOT/model/claude-code-session.json` (§12; `docs/model.md` §12), which yields `session`, `cwd`, `state` (`working`, `waiting`, `idle`) and a block `claude_code_session` with `status`, `status_at`, `waiting_for`, `pid`, `job_id` for background sessions and more; the result schema is `$ROOT/schema/session-status.v1.json`. Apps bundle a copy, as for §12.
- **Identity:** match it to the event files by `session` (`sessionId` = the hooks' `session_id`), **never by the file name**: one process can carry another session over time (`--continue`, `/clear`, `claude bg-spare`). On `/clear` the file switches to the new `sessionId` before the hooks' `SessionEnd`/`SessionStart` arrive (2.1.289).
- **Owner:** a file is a session's state only if its `pid` is the session's process: the envelope `pid` of the session's latest event other than `SessionEnd`, never a `pid` of 1 (§6, "Liveness"; see "Path"). A file whose `pid` has no event of that session yet is **pending**: keep it, but let it neither rename the session nor set its `state` until an event of that session with this `pid` arrives. A new process writes its file before its `SessionStart` (a new session, a resume in a new process); on `/clear` the file names the new session before that session has any event. Until then the session's earlier file, if any, stays in charge. A pending file that is deleted before any event carries its `pid` was never the session's state. The owning file's `process_kind` also decides whether and how apps may use the session's `terminal` (§6).
- **Short-lived files of `claude bg-spare`:** Claude Code's background daemon keeps `claude bg-spare` processes (`kind: bg`) ready to take on sessions (background jobs, `claude attach <job>`). Such a process can write its own file and delete it again soon after. During a `claude attach` one appeared for about 1.5 s with its own `sessionId`, a `name` equal to the short id and `status: idle`. On an earlier attach a file like this apparently carried the attached session's `sessionId`, with an automatic `name` (`<folder>-<hex>`), while the session's real process kept its own file with the user's name; an app keying by `session` alone took that name and the `idle` as the session's. Observed on macOS, Claude Code 2.1.31x, not in the fixtures (the second case only by its effect). S24 (2.1.318, a `claude attach` by `jobId`, `fixtures/claude-code/2.1.318/24-background-attach/`) did not reproduce the short-lived file: no new file appeared in `sessions/` during the attach, and the attach client wrote none. The owner rule above keeps both out.
- **Spare processes:** a `claude bg-spare` process that no job has claimed yet already runs a session of its own: its file has `spare: true` (target field `spare`), `kind: bg`, `jobId` and `name` both equal to the short session id, `status: idle`; its hooks are a `SessionStart` (`source: startup`, with `model`) and two `InstructionsLoaded`, then nothing until a claim, or a `SessionEnd` (observed on macOS, Claude Code 2.1.316, not in the fixtures). In 2.1.318 an unclaimed spare had no status file at all (checked by hand on macOS on 2026-11-04, outside the fixtures; `fixtures/claude-code/2.1.318/README.md` says how; S24 shows it too: the fresh spare 62868 has no `.json` in any `sessions` list of `fixtures/claude-code/2.1.318/24-background-attach/timeline.jsonl`). The hook payloads have no spare marker (its events carry `agent_type: "claude"`, an agent name, not a spare flag). Apps hide a session while its own file (see "Owner") has `spare: true`. On a claim the process takes on the job's session: its hooks carry the job's `session_id`, and its file that `sessionId`, the job's `jobId`, a new `startedAt` and no `spare`. The `source` of the claim's `SessionStart` differed between the two claims observed, both on macOS:
  - Claude Code 2.1.316, not in the fixtures: one claim, of a process that had sent no hooks as a spare; how the job had been started was not recorded. A `SessionStart` with `source: resume`; the file had the job's `name`. The spare's own session was not continued.
  - Claude Code 2.1.318, a fresh job started with `claude --bg` (`fixtures/claude-code/2.1.318/22-background-terminal-env/`): the first `SessionStart` had `source: startup` (`events/004-SessionStart.json`); the file had `jobId` equal to the short id `claude --bg` printed, the prompt as `name` until an automatic name replaced it (`nameSource: auto`, `status/010-status.json`), and no `spare` key in any snapshot. Whether this spare had sent hooks or written a file of its own before the claim is not in the capture.
- **What `state` means:** `working` while a turn runs, including background subagents (across their orchestrator's `Stop`s) and background shells; `waiting` while a permission dialog, a question or a dialog waits for the user (`waiting_for`); `idle` otherwise, also right after an interrupt. Unknown `status` values leave `state` absent.
- **Combining with the hooks:** the hooks stay the source for the session's structure (turns, tools, subagents). For "is it working", the newer of `status_at` and the latest event wins: an `idle` after the last `UserPromptSubmit` ends that turn although no `Stop` came.
- **Lifetime:** the file appears just before `SessionStart` (its first version has no `status` yet) and is deleted when the process ends normally (`/exit`, end of `claude -p`); for a background session (`claude --bg`) it was deleted during `claude stop`, before `SessionEnd` (2.1.318, `fixtures/claude-code/2.1.318/22-background-terminal-env/`). After a crash it stays until the next `claude` process starts, so check that `pid` is alive before trusting a file.
- **Writes** are mostly in place, sometimes by rename. Watch the folder (FSEvents), re-read the changed file, and on unparseable content retry shortly instead of treating it as a change.
- **Fallback:** no file, an unreadable one or an absent `state` (older or newer Claude Code) → hooks and a timeout as before (§6).
- **Codex** has no equivalent file: its live state is held only in its app-server's memory, and connecting to it would change that server's behavior (CLI 0.160.0). Codex keeps hooks, `Interrupt` and a timeout (§6); its writer lock files (§14) only tell that a session ended.

## 14. Side sources: Codex writer locks

Codex has no subscribed `SessionEnd`, and its envelope `pid` says nothing about a single session (§6). One file does tell that a session ended: the **writer lock** Codex keeps for every thread it has loaded. Apps read it as a supplement to the event files. subspace never reads or writes it; this section is what subspace provides. The file is empty and only its existence carries meaning, so unlike §13 there is no mapping document. The format is internal to Codex and undocumented: everything here comes from the capture in `fixtures/codex/0.164.0/1-writer-locks/` (CLI and daemon 0.164.0, ChatGPT app, macOS) and the Codex source named there.

- **Path:** `<codex home>/thread-writer-locks/<thread-id>.lock`, where `<codex home>` is `$CODEX_HOME` if set, else `~/.codex` (as in §2). Read only names ending in `.lock` that don't start with a dot; `.coordination.lock` is Codex's own.
- **Read only.** Never create, open for writing, lock or delete anything in `thread-writer-locks/`, also not stale files. Never probe a lock with `flock`: Codex uses the same lock to decide whether a thread has a live writer, so a probe can make Codex fail to open a session. Listing the folder, `stat` and watching it are all an app does.
- **Identity:** the file name without `.lock`. For a root session it is the hooks' `session_id` (observed for the TUI with and without the daemon, `codex exec` and the ChatGPT app). A child thread's lock is named by its `agent_id`. Every root and child thread also had a helper thread with its own lock, created right after it, without hook events or a rollout. Apps act only on names they have seen as a `session_id`.
- **What it means:** the lock of a root session existed and is now gone → no Codex process has that session loaded any more: it has ended. It is no busy/idle status: the lock is held across turns and while the session waits for the user. Its presence alone doesn't mean a frontend is open (next point).
- **When it goes:**
  - **TUI with `--no-daemon`, `codex exec`:** on `/exit` or at the end of `exec`, within milliseconds.
  - **TUI with the shared daemon** (the default) and other app-server clients: the daemon unloads a thread once it has had no client and no running turn for `thread_unload_delay_secs` (Codex config; **default 1800 s since Codex 0.163.0**, 60 s before, not observed). The lock goes then: observed exactly 30 minutes after `/exit` and after closing the terminal. Until then the session looks like one waiting for the user; apps keep the timeout of §6 for that, and the lock confirms the end at the latest after the unload delay.
  - **ChatGPT app:** its own app-server keeps a chat loaded while the app runs (observed for days). Archiving a chat removed its lock within seconds; quitting the app removed all of them.
- **Resume** creates the lock again at the start, before any prompt. A resume while the thread is still loaded deletes the lock and re-creates it within about 50 ms. So wait about a second after a removal and check again before ending a session. A lock that reappears after a session ended means it was resumed; the hooks follow with `SessionStart` (`source: resume`).
- **Crash:** after a crash (observed with `SIGKILL`) the file stays, held by nobody, until the next Codex process with the same `<codex home>` takes its first lock and removes stale ones. A lingering file proves nothing, hence the timeout (§6) stays.
- **Not covered:** ephemeral sessions (`--ephemeral`, `transcript_path: null`) have no lock file. A child thread's lock outlived its root session's unload by more than 25 minutes, so it says nothing about the child's end; use `SubagentStop` per turn as before (§6).
- **Watching:** FSEvents (file-level events) reported every creation and removal. Flags accumulate within one event (a removal came as `created` and `removed` together), so after each event check whether the file exists instead of reading the flags. On start, list the folder: existing files are the baseline. A session without a lock may have ended earlier, be ephemeral or come from a Codex version without locks.
- **Fallback:** no folder, no lock for a session, or behavior that doesn't match → hooks and a timeout as before (§6). The lock file code is identical in the Codex source from 0.158.0 to 0.164.0; observed in 0.164.0 only.
