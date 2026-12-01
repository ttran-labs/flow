# flow

My Claude Code setup: the working flow in `CLAUDE.md`, the rules in `rules/`,
and the skills they use. It leaves out settings, permissions and anything
tied to one machine.

## What's here

- `CLAUDE.md`: the Flow graph. Every task goes from questions to design,
  tickets, build, review and QA.
- `rules/`: short rules loaded into every session. Each one names the skill
  that explains how.
- `bundled-skills/`: skills written for this setup that no plugin provides.
  `/flow:sync` copies them into `~/.claude/skills/`.
- `commands/`: the `/flow:sync` and `/flow:setup-hooks` commands.
- `mise/flow/`: flow's mise setup. It says which files `/flow:sync` copies
  into `~/.claude` and which tools flow installs, each at the newest release
  inside a major. It also holds flow's tasks, the commit guards among them,
  and the lefthook job file for each language.
- Next to `mise/flow/`, a folder for each tool but gitleaks, with its tool
  line and its module: `flow:sync:<tool>` for a machine tool,
  `flow:setup:<tool>` for a lint or coverage tool, whose line loads only
  under `mise -E flow-<language>`. `/flow:sync` links each folder into
  `~/.config/mise/conf.d/`, where mise loads it as its own config. gitleaks'
  tool line sits in `mise/flow/` itself.
- `hooks/`: one hook adds `flow-reminder.md` to every prompt. One sets up the
  project each session starts in, in the background (see Projects below).
  The others start the guards, `mise -C ~ run flow:guard-commit` and
  `flow:guard-neurons`, on each Bash command Claude runs. They check each
  `git commit`: no AI attribution in the message, no ticket work on `main`,
  and a thinking graph written in the last two hours. They start from the
  home folder, so mise never trusts the project Claude works in. Without
  mise or flow's tasks they block nothing and print one line: run
  `/flow:sync`.
- `flow-reminder.md`: the short reminder that hook adds.

## Install

flow needs plugins from three other marketplaces, so add those first. In
Claude Code:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin marketplace add blader/humanizer
/plugin marketplace add DietrichGebert/ponytail
/plugin marketplace add ttran-labs/flow
/plugin install flow@flow
```

This also installs mattpocock-skills, context7, humanizer and ponytail.

Two skills don't come with any plugin. Install them yourself:

```sh
npx ctx7 setup --claude --cli        # find-docs
uv tool install graphifyy            # graphify; the package name has two y's
graphify install --platform claude
```

Sync needs [mise](https://mise.jdx.dev). Without it, `/flow:sync` stops and
prints the install command, pinned to the mise release flow is tested on:

```sh
curl -fsSL https://mise.run | MISE_VERSION=v2026.11.5 sh
```

Then run `/flow:sync` once. It links flow's mise folder as
`~/.config/mise/conf.d/flow`, and mise copies `CLAUDE.md`, `rules/` and the
bundled skills into `~/.claude`, removing a rule or skill flow dropped and
keeping your own. Don't skip it: plugin hooks only reach the main session,
and subagents only see the rules through those copied files. Your own
`~/.config/mise/config.toml` is never edited. If you pick dotfile groups with
mise's `[bootstrap] dotfile_groups`, list `flow-rules`, `flow-skills` and
`flow-tools` there too, or the next sync removes flow's rules and skills from
`~/.claude` and its tool folders from `~/.config/mise/conf.d`.

After that, a new flow version syncs itself: the first session that starts,
resumes or clears on it points mise at it, copies its files, moves its tools
and tells you once. Run `/flow:sync` by hand only to check your Claude Code
settings, or to see why a sync failed.

The plugin carries flow-cli, the one binary that holds flow's scripts, in its
`bin/` folder, built for Apple Silicon macOS and x86_64 Linux; flow's mise
config puts this machine's on PATH for flow's tasks, so nothing installs it.

flow's checks run through `mise run flow:sandbox -- <task>`. flow-cli makes a
fresh folder and runs the check's task under mise's own sandbox, so the task
reads the repo and can write only that folder, named in `FLOW_SANDBOX_DIR`
and deleted when the task ends. A check cannot change a file of the repo it
checks. A repo under `/tmp` is not protected: mise's sandbox leaves `/tmp`
writable.

Every commit in a Rust, JS/TS or Java repo is checked against flow's shared
rules, the ones that hold in any language: no emoji and no em or en dash in a
comment or a string, and no ticket id in a comment. ast-grep checks all three
on the files a commit stages, through the sandbox. A Java
repo is also checked by Java's own tools at their defaults, on flow's own
Java: PMD's quickstart rules block, and Checkstyle's Google style reports
without blocking. A Rust repo is checked by clippy, with warnings as errors, and
by a rustfmt check, both from the project's own toolchain; clippy's build
output goes to a folder flow keeps outside the repo. Two size hints print
and never block: a function over 40 lines, or over a cognitive complexity
of 15. A function with 5 parameters or more blocks, and so do four things
clippy leaves off by default: a `dbg!` or a `todo!` left in, an `unsafe`
block with no SAFETY comment, and a lint silenced with no reason given. So
does a file whose items are out of kind order, clippy's
`arbitrary_source_item_ordering`: modules and imports, then constants, then
types with their impl blocks, then functions. And `flow-cli item-order`
refuses a staged `.rs` file whose functions do not read from the top: the
public ones first, each function below every function that calls it. It
names each function to move. A project that tracks a clippy.toml of its own
keeps its own clippy settings: its own numbers, and no kind-order lint from
flow. It turns that lint on in its own config if it wants it.

A JS or TS repo is also linted and format-checked by Biome at its defaults:
the recommended rules, and the formatter with spaces. A project with its own
ESLint, Prettier or Biome config keeps its own tools, and flow's Biome check
is skipped there.

mise also installs the tools flow uses: lefthook, gitleaks, and neurons, the
MCP server behind the thinking graph the rules ask for, from its public
release. Releases ship for Apple Silicon macOS and x86_64 Linux. Each tool
names a major in flow's mise folders; the exact versions are in mise's global
lock, which `mise run flow:sync` writes. Each tool but gitleaks has a module
that reruns only when its own files changed, and then moves that tool to the
newest release inside its major; a sync with nothing changed skips them all.
gitleaks has no module yet and moves on every sync. `mise run --force
flow:sync` moves every machine tool now; the lint tools move at session
start, in a project of their language. Every session runs the neurons mise
installed: sync registers its MCP server at mise's global link, switches a
user-scope registration that runs another build, removes the local-scope ones
that do, and deletes the `neuron` and `neuron-mcp` that flow's old installer
put in `~/.cargo/bin`. The lint tools load only
in flow's own hook tasks, so your shell and your builds keep their own
versions.

## Projects

Every session sets up the project it starts in, with nothing typed: the
folder the session starts in, also when that is a folder below a repo's
root. The SessionStart hook runs `mise -C ~ run flow:session-start`, which runs `flow:setup` with
`FLOW_PROJECT_DIR` naming the project, from the home folder, so mise never
loads the project's own config. Each module skips what is already done:

- each lint and coverage tool's module runs only in a project of its
  language, one with `pom.xml`, `build.gradle` or `build.gradle.kts` for
  Java, `Cargo.toml` for Rust, and moves that tool to the newest release
  inside its major. mise keeps its exact version in the global lock of that
  language's env, `~/.config/mise/mise.flow-java.lock` or
  `mise.flow-rust.lock`. Java 21, which flow's Java tools run on, comes
  from the flow-java override file, so it beats the project's own Java;
- the hooks module runs `flow:setup-hooks` in a git repo, once per project
  folder and per worktree;
- the neurons module seeds the neurons db of the folder the session starts
  in, the one its MCP server opens, and lands each neurons release on it.

A module that ran prints `sources up-to-date, skipping` on the next session,
and reruns only when its own files changed or, for the neurons module, when
neurons moved. The hook runs in the background, so a session never waits for
it, also not on a first setup that downloads tools. A commit made before that
first setup ends runs without flow's hooks. A module that fails prints one
line, which Claude passes on, and so does a machine without mise: run
`/flow:sync`.

Sync keeps every machine on the Claude Code version flow pins. When yours
differs, it prints the install command for that version; it never runs the
installer itself. It also turns off Claude Code's background updates, or shows
the setting to add.

To use graphify in a project, add it to the project's `.mcp.json` and build
the graph once with `/graphify`:

```json
{"mcpServers": {"graphify": {"command": "graphify-mcp", "args": ["graphify-out/graph.json"]}}}
```

## Checks in a repo

Run `/flow:setup-hooks` once in each repo, after `/flow:sync`. A repo's
project folders are its root, the folder the session is in and each folder
named after the command, as in `/flow:setup-hooks ases ases-services-quarkus`;
a later run remembers them. It finds each project folder's languages from
the build files in it (Java, Python, Rust, TypeScript), writes
`.config/lefthook-local.yml` at the repo root extending flow's job files for
only those languages, and installs the git hooks. Every commit then runs
those checks, also from a GUI git client like IntelliJ. A project folder
below the root gets jobs that run inside it, for the staged files under it,
so a repo with no build file at its root still gets its projects' checks.
It adds the files it writes to git's global ignore file, so `git status`
stays clean.

A lefthook-local config you wrote yourself is never changed. The command
prints the settings that file still needs, in its format, as keys to add and
keys to put in place of its own; once it holds them, running the command
again installs the hooks. When the command refuses, it prints one line,
`flow setup-hooks [<case>]: <what is wrong and the fix>`.

A new worktree needs nothing typed: the local config is ignored, so `git
worktree add` leaves it out, and the worktree's first commit copies it in
from the repo's `.git/flow/` folder, where the task keeps a copy of it and
the rc the hooks load first.

## Update

```sh
claude plugin marketplace update flow
claude plugin update flow@flow
```

Then restart Claude Code and run `/flow:sync`.

## Without the plugin

Clone this repo and copy the files by hand:

```sh
mkdir -p ~/.claude/rules
cp CLAUDE.md flow-reminder.md ~/.claude/
cp rules/*.md ~/.claude/rules/
```

You then wire the reminder yourself: in `~/.claude/settings.json`, add a
`UserPromptSubmit` hook that runs
`cat ~/.claude/flow-reminder.md 2>/dev/null || true`.

## License

MIT, see `LICENSE`.
