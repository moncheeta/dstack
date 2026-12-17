---
name: cli-for-agent
description: Design or review a command-line tool or terminal UI so coding agents and scripts can drive it, with flags for every input, no prompts without a flag, layered help, JSON output, stable exit codes, idempotent commands, dry runs and keys that work on any layout. Use when building a CLI or TUI, adding a command or writing its help.
disable-model-invocation: true
---

# CLI for agent

An agent drives a tool without a person at the keyboard, retries often, and reads only what it asks for. Design for that.

## Commands

- **Flags for every input.** Nothing needs arrow keys, menus or timed prompts. Prompt only when a flag is missing and stdin is a terminal; otherwise fail. `tool deploy --env staging`, not `? Which environment?`.
- **Layered help.** `tool` lists commands; `tool <command> --help` documents one. Never print the whole manual on every run.
- **Examples in every help.** Each `--help` ends with real, copyable invocations.
- **Pipelines.** Read stdin where it fits (`--stdin` or `-`). A terse output mode lets one command feed another: `tool deploy --tag "$(tool build --output tag)"`.
- **Fast, actionable errors.** A missing or bad input exits at once with the reason, a correct example invocation, and the command that lists valid values.
- **Idempotent.** Running a successful command twice is safe: a no-op or an explicit "already done".
- **Destructive actions.** `--dry-run` prints the plan. `--yes` skips confirmation, while the default stays safe for people.
- **One structure.** One pattern everywhere, such as `<resource> <verb>`. If `tool service list` exists, so do `tool config list` and `tool job list`.

## Output

- **Machine-readable.** Results go to stdout as plain `key: value` lines; `--json` prints one JSON document with a stable schema. Progress, colour and decoration go to stderr and switch off when stderr is not a terminal.
- **Useful on success.** Print IDs, URLs, paths and durations, not only "done".
- **Stable exit codes.** `0` success; distinct, documented codes for usage errors, failures worth retrying and everything else. A code keeps its meaning across versions.

## Terminal UIs

- **Every action also has a command or flag,** so scripts never drive the UI.
- **Keys work on any layout.** Lead with arrows, Enter, Escape, Tab, Page Up and Down, and modifier chords. Letter keys like `hjkl` are optional extras, never the only way.
- **Readable without a terminal.** A `--print` or `--json` mode renders the same state once and exits.
- **Scriptable.** Honour `NO_COLOR` and `TERM=dumb`; fall back to plain output when stdout is not a terminal.

## Reviewing an existing tool

Run each command with no input, with `--help`, with a bad value, with stdout piped, and twice in a row. Report each rule above as met or broken, with the command and output that show it, then the fixes in order of how often an agent hits them.
