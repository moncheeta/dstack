# dstack

Agent skills for software engineering. Each skill is one folder holding a `SKILL.md` in the [Agent Skills](https://agentskills.io) format, and works in Claude Code, Codex, Cursor and Antigravity. Every skill but `verify-this`, `deslop` and `cli-for-agents` runs only when you call it by name, so it loads into a session's context only when used.

## Skills

| Skill                 | Does                                                                                  | Source                                                        | Changes                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `how`                 | Explains how a part of the codebase works now, through a read-only explorer           | [`pstack/how`][p-how]                                         | none                                                                                     |
| `why`                 | Explains why code is the way it is, from commits, reviews and issues                  | [`pstack/why`][p-why]                                         | none                                                                                     |
| `architect`           | Sketches types, signatures and module boundaries before code                          | [`pstack/architect`][p-architect]                             | none                                                                                     |
| `arena`               | Runs parallel candidates at one task, picks a base, grafts the rest in                | [`pstack/arena`][p-arena]                                     | path: `$CLAUDE_CONFIG_DIR/rules/pstack-models.md` for `~/.claude/rules/pstack-models.md` |
| `swarm`               | Fans out parallel workers over slices or races, one report                            | [`pstack/swarm`][p-swarm]                                     | path: `$CLAUDE_CONFIG_DIR/rules/pstack-models.md` for `~/.claude/rules/pstack-models.md` |
| `interrogate`         | Sends adversaries to break a change; keeps only findings a run proves                 | [`pstack/interrogate`][p-interrogate]                         | none                                                                                     |
| `verify-this`         | Proves or disproves one behaviour claim with before and after evidence                | [`cursor/verify-this`][c-verify-this]                         | none                                                                                     |
| `benchmark-checklist` | Vets a performance number before it is reported                                       | [`pstack/benchmark-checklist`][p-benchmark-checklist]         | none                                                                                     |
| `correct`             | Makes repeated agent mistakes impossible in the repository                            | [`pstack/correct`][p-correct]                                 | none                                                                                     |
| `reflect`             | Turns a session's lessons into approved edits of skills                               | [`pstack/reflect`][p-reflect]                                 | none                                                                                     |
| `unslop`              | Cuts AI tells from any writing                                                        | [`pstack/unslop`][p-unslop]                                   | none                                                                                     |
| `deslop`              | Removes AI code slop from the branch's diff                                           | [`cursor/deslop`][c-deslop]                                   | none                                                                                     |
| `bro`                 | Restates the agent's last answer plainly                                              | [`pstack/bro`][p-bro]                                         | none                                                                                     |
| `ketchup`             | Catches the user up on what changed since their last message                          | [`pstack/ketchup`][p-ketchup]                                 | none                                                                                     |
| `house-style`         | Conventions for comments, docs, compatibility, files and commits, with a comment pass | [`pstack/no-comments`][p-no-comments]                         | ours; comment pass adapted: one pass, flags code, fixes nothing                          |
| `cli-for-agents`      | Designs or reviews CLIs that agents can run reliably                                  | [`cursor/cli-for-agents`][c-cli-for-agents]                   | none                                                                                     |
| `design-review`       | Renders, stresses and compares a visual interface before proposing changes            | none                                                          | ours                                                                                     |
| `zig`                 | Reference for Zig master 0.18.0-dev, with `bin/zigdoc` to look up std                 | [langref][z-langref], [0.16][z-0.16] and [0.17][z-0.17] notes | ours, built on the Zig docs and std                                                      |

[p-how]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/how
[p-why]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/why
[p-architect]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/architect
[p-arena]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/arena
[p-swarm]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/swarm
[p-interrogate]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/interrogate
[p-benchmark-checklist]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/benchmark-checklist
[p-correct]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/correct
[p-reflect]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/reflect
[p-unslop]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/unslop
[p-bro]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/bro
[p-ketchup]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/ketchup
[p-no-comments]: https://github.com/backnotprop/pstack/tree/6bece8d512647b86e9767a82d5ce79814c8fcd32/skills/no-comments
[c-verify-this]: https://github.com/cursor/plugins/tree/21fd23b108e61ccfbc99f48a07a3168dbec8e052/cursor-team-kit/skills/verify-this
[c-deslop]: https://github.com/cursor/plugins/tree/21fd23b108e61ccfbc99f48a07a3168dbec8e052/cursor-team-kit/skills/deslop
[c-cli-for-agents]: https://github.com/cursor/plugins/tree/21fd23b108e61ccfbc99f48a07a3168dbec8e052/cli-for-agent/skills/cli-for-agents
[z-langref]: https://ziglang.org/documentation/master/
[z-0.16]: https://ziglang.org/download/0.16.0/release-notes.html
[z-0.17]: https://ziglang.org/download/0.17.0/release-notes.html

## Models

`how`, `arena`, `swarm` and `interrogate` spawn subagents. `arena`, `swarm` and `interrogate` read their models from pstack's settings file, `pstack-models.md`, and fall back to the defaults each names. Where a harness rejects a model, the skill takes the nearest one of its family and says so.

## Install

```sh
git clone <this repository> dstack
dstack/install
```

`install` links every skill folder into each harness's user skill directory, so a `git pull` updates them in place. Name harnesses to limit it (`./install claude codex`), leave skills out with `--skip NAME`, and remove the links with `./install -u`. A folder already in place under the same name is left alone and reported.

| Harness     | Skill directory                                                | Explicit-only                                            | Call a skill         |
| ----------- | -------------------------------------------------------------- | -------------------------------------------------------- | -------------------- |
| Claude Code | `$CLAUDE_CONFIG_DIR/skills`, else `~/.claude/skills`           | `disable-model-invocation: true`                         | `/how`               |
| Codex       | `~/.agents/skills`                                             | `agents/openai.yaml`: `allow_implicit_invocation: false` | `$how`, or `/skills` |
| Cursor      | `~/.agents/skills`                                             | `disable-model-invocation: true`                         | `/how`               |
| Antigravity | `~/.agents/skills` (app, CLI), `~/.gemini/config/skills` (IDE) | `disable-model-invocation: true`, per its plugin docs    | `/how`               |

Notes:

- Cursor also reads `~/.claude/skills`, so with both Claude Code and Cursor installed it finds each skill in two places under one name.
- Antigravity's skills page documents only `disable-slash-command`; `disable-model-invocation` is documented for plugin skills and honoured by its CLI. If a build ignores it, these skills are offered to the model by description.
- Antigravity has a built-in `/swarm` that takes precedence over this repository's `swarm`. There, have the agent read `~/.agents/skills/swarm/SKILL.md` and follow it.

## Credits

The Source column links each upstream skill at the commit compared, and Changes says what differs from it. pstack, cursor/plugins and Zig are MIT licensed; their notices are in `LICENSE`.
