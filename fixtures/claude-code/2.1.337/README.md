# Fixtures: Claude Code 2.1.337

Recorded on macOS on 2026-12-06 with `tools/hook-capture/claude-code/drive-session-runs.py S21`, then `… S22`, both in the same Rex 1.0.1 pane. There are no payloads and no golden files: this capture only checks the environment the hooks run in (contract §4, "Terminal identifiers"). `REX_SERVER`'s home path is anonymized as described in [`../../README.md`](../../README.md#anonymization); `REX_BLOCK` is random per pane and kept as is.

## Runs

| Run | What happened |
|---|---|
| `21-terminal-env` | Haiku, interactive, started from a shell in a Rex pane. One prompt without tools, `/exit`. `log.sh` recorded the allowlisted variables of every hook (`SessionStart`, two `InstructionsLoaded`, `UserPromptSubmit`, `Stop`, `SessionEnd`). `terminal.json` is the `terminal` field that the shipped `scripts/spool.sh` writes for that environment. |
| `22-background-terminal-env` | Haiku, `claude --bg --model haiku "Reply with the single word ok."` from the same pane; after its `Stop` the driver ran `claude stop` and `claude rm`. Every hook (`SessionStart`, two `InstructionsLoaded`, `UserPromptSubmit`, `Stop`, `SessionEnd`) had the same allowlisted variables, so there is one `terminal.json`, written as for S21. Payloads and status files are not curated. |

## Findings

- Claude Code passes the terminal variables to the hooks of an interactive session **unchanged** (S21). All six hooks saw exactly the values of the shell `claude` was started from, `REX_BLOCK` and `REX_SERVER` included: no name was added, dropped or rewritten.
- Rex sets `TERM_PROGRAM` (`rex`), `TERM_PROGRAM_VERSION` (`1.0.1`), `REX_BLOCK` (`block:<uuid>`) and `REX_SERVER` (`unix://` and the percent-encoded path of the Rex server's socket). It sets no `__CFBundleIdentifier`.
- `TERM_SESSION_ID`, `ITERM_SESSION_ID`, `WARP_FOCUS_URL`, `WARP_TERMINAL_SESSION_UUID`, `WEZTERM_PANE`, `KITTY_WINDOW_ID`, `KITTY_LISTEN_ON`, `TMUX` and `TMUX_PANE` are not set in the Rex pane.
- **The hooks of the background session (S22) had `REX_BLOCK` and `REX_SERVER` of the driver's pane, but neither `TERM_PROGRAM` nor `TERM_PROGRAM_VERSION`**, nor any other allowlisted variable. `claude --bg` printed `Starting background service…` on stderr, and every hook's process chain (`log.sh`) was `claude bg-spare` 78599 → `claude bg-pty-host` 78587 → `claude` 78551 → `launchd`: the daemon had been started by this run, from the pane under test, so the Rex IDs are the daemon's and happen to name that pane. As in [`../2.1.318/`](../2.1.318/README.md) (Warp), the hooks lack `TERM_PROGRAM` and `TERM_PROGRAM_VERSION`; the daemon's own environment is not recorded here. `CLAUDE_CODE_SESSION_KIND` and `CLAUDE_BG_BACKEND` were not in the hooks' environment, as in 2.1.318.
- Checked by hand after the run (`claude agents --json`, `pgrep`): the job was gone, and no `claude bg-pty-host`, `claude bg-spare` or daemon process was left.
