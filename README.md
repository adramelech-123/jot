# jot

A fast, visually appealing CLI todo/notes app written in [Blood](https://blood-lang.org).

## Build & run

From the repo root, with [Blood](https://github.com/anomalyco/blood) installed:

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood run -- --help          # built-in command reference
blood build -o ./jot         # standalone native binary (ignored by git)
```

To install the binary for daily use from any directory:

```sh
blood build --release -o "$HOME/.local/bin/jot"
```

Or add an alias to your shell rc to run straight from a checkout:

```sh
alias jot='blood run /path/to/jot --'
```

## Command reference

Run `jot --help`, `jot --docs`, `jot docs`, or `jot -h` for the full reference.

| Command | Description |
|---|---|
| `jot add <text...>` | Add a todo (`--note`, `--prio`, `--tag`, `--due`) |
| `jot ls` | List open todos (`--all`, `--done`, `--open`, `--tag`, `--prio`, `--overdue`, `--due-before`, `--due-after`, `--sort`, `--desc`, `--limit`, `--json`) |
| `jot show <id>` | Full details, including body note and metadata |
| `jot search <query>` | Search title, body, and tags (case-insensitive) |
| `jot done <id...>` / `jot undo <id...>` | Complete or reopen items |
| `jot edit <id> <text...>` | Edit title and/or fields (`--note`, `--prio`, `--tag`, `--due`, `--clear-*`) |
| `jot note <id> <text...>` | Set body note (`--append` to add a line) |
| `jot tag <id> <tag...>` / `jot untag <id> <tag...>` | Manage tags |
| `jot prio <id> <low\|med\|high>` | Set priority |
| `jot due <id> <YYYY-MM-DD\|none>` | Set or clear due date |
| `jot rm <id...> --yes` | Remove items (requires `--yes`) |
| `jot clear --done` / `jot clear --all --yes` | Bulk remove |
| `jot stats` | Counts by status, overdue, and priority (`--json`) |
| `jot export` / `jot import <file> [--merge]` | JSON backup and restore |
| `jot version` | Print version |

Global options: `--store <path>`, `--no-color`, `--json`, `--quiet`, `-h`/`--help`/`--docs`.

## Examples

```sh
jot add "Ship Blood app" --prio high --tag work --due 2026-12-31 --note "With ANSI colors"
jot add "Buy milk" --tag home
jot ls --overdue
jot ls --tag work --sort prio
jot note 1 "Remember to run blood test" --append
jot done 2
jot search milk
jot stats
jot export > backup.json
jot import backup.json --merge
```

## Storage & appearance

- Notes are stored as pretty JSON at `$XDG_DATA_HOME/jot/notes.json` (fallback `~/.local/share/jot/notes.json`); override with `--store <path>` or `$JOT_STORE`.
- ANSI colors are on by default and disabled via `--no-color` or `$NO_COLOR`.
- Priority badges (`!!!`, `!!`, `·`), status icons (`[ ]`, `[✔]`), due-date highlighting for today/overdue, tags (`#tag`), and a summary footer make lists easy to scan.
- Destructive commands (`rm`, `clear --all`) require `--yes`.

## Layout

- `main.blood` — CLI argument parsing, dispatch, exit codes
- `model.blood` — `Note`/`Store` types and pure operations
- `store.blood` — path resolution, JSON load/save, merge
- `timefmt.blood` — date validation and formatting
- `ui.blood` — ANSI palette, list/detail/stats/help renderers
- `*_tests.blood` — model, store, and CLI tests
