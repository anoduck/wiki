```text
#      _           _
#     | |_   _ ___| |_
#  _  | | | | / __| __|
# | |_| | |_| \__ \ |_
#  \___/ \__,_|___/\__|
#
```


## just — the command runner and the justfile

**just** is a command runner, created by Casey Rodarmor, that saves and runs project-specific commands. Commands — called **recipes** — are stored in a file named `justfile` with syntax inspired by `make`, but focused on *running commands* rather than building targets: there are no file timestamps, no `.PHONY`, no implicit rules, and no tab-indentation requirement (spaces are fine). Because recipes are just commands, `just` pairs well with any language or build system — it is typically used to wrap the build tool, test suite, linting, Docker, deployment, and the assorted shell incantations every project accumulates.

`just` is a single static binary, installable via most package managers (`cargo install just`, `brew install just`, `apt`/`dnf`/`pacman` packages, pipx/npm wrappers, or prebuilt binaries). It searches for a file named `justfile` (case-insensitive, also `.justfile`) in the current directory *and its parents*, so you can invoke it from any subdirectory of a project.

Project home: [github.com/casey/just](https://github.com/casey/just) · Full manual: [just.systems](https://just.systems/man/en/)

---

### A first justfile

```just
# Build the project
build:
    cargo build --release

# Run all tests
test:
    cargo test

# Remove build artifacts
clean:
    cargo clean
```

Recipe syntax: a name, a colon, then indented command lines. A comment starting with `#` directly above a recipe becomes its documentation and appears in `just --list` output — replacing the ad-hoc `make help` target every Makefile reinvents.

```console
$ just --list
Available recipes:
    build # Build the project
    clean # Remove build artifacts
    test  # Run all tests
```

The first recipe in the file is the default: plain `just` runs it. A common convention is to make the default recipe print the list itself:

```just
default:
    @just --list --unsorted
```

### Variables and interpolation

Variables are declared with `:=` and interpolated with `{{name}}`:

```just
version  := "1.4.2"
registry := "ghcr.io/myorg"
image    := registry + "/myapp:" + version

push-image: build-image
    docker push {{image}}
```

- Variables can be overridden per-invocation: `just version=2.0.0 push-image`
- Command-line overrides can also be baked in via `set export` or `export variable := ...` to expose them as environment variables to recipes
- Built-in functions available in expressions include `env_var("NAME")`, `env_var_or_default("NAME", "fallback")`, `arch()`, `os()`, `invocation_directory()`, `justfile_directory()`, string functions, and more
- `set dotenv-load` makes just load a `.env` file automatically; `just --evaluate` prints computed variable values

### Parameters and dependencies

Recipes take parameters (with optional defaults), and dependencies are listed before the command body — dependencies run before the recipe:

```just
# Run tests, optionally filtered: just test filters
test filter="":
    cargo test {{filter}}

deploy env="staging": build test
    ./scripts/deploy.sh {{env}}
```

Parameters may be typed `recipe arg="default"`, variadic `recipe +args`, or optionally variadic `recipe *args`, and can be declared with `:` separators for named invocation. Recipes can also depend on each other with arguments: `deploy: (build "release")`.

### Recipe attributes

Attributes in square brackets modify a recipe's behavior. Common ones:

```just
# Quiet: don't echo the command line itself
quiet:
    @echo "neither the @ nor this comment is echoed with [quiet]"

[private]
_hidden-helper:
    echo "not shown in --list, not runnable directly as expected by users"

[no-cd]
runs-in-cwd:
    pwd   # runs in the directory just was invoked from

[linux]
linux-only:
    echo "runs only on Linux"

[macos]
[windows]
platform-specific:
    echo "one attribute per OS; wrong-OS recipes are skipped"

[no-exit-message]
silent-on-failure:
    false  # don't print "error: Recipe failed with exit code 1"

[working-directory: 'subdir']
in-subdir:
    pwd
```

Attribute variants also exist for shell selection, file watchers, `positional-arguments`, and parallelism (`[parallel]` with `--jobs N`). The classic line-level prefixes still apply: `@` suppresses echoing the line, `-` ignores its failure, and `@-` combines both.

### Shebang recipes

Prefix a recipe body with a shebang and just runs the whole body as a script in that interpreter — parameters become positional arguments (`$1`, `$2`, …) when `set positional-arguments` is on, and script-level error handling like `set -euxo pipefail` works as expected:

```just
# Count TODOs in the codebase
todos:
    #!/usr/bin/env bash
    set -euo pipefail
    grep -rn "TODO" src/ | wc -l

# Anything with a shebang works — any language
report:
    #!/usr/bin/env python3
    print("recipes can be written in any language")
```

### Modules and imports

Large projects can split recipes across files.

**Imports** (`import`) splice another file's recipes, aliases, and variables into the current namespace. **Modules** (`mod`, stabilized in just 1.31.0) keep a file as a namespaced submodule, invoked as a subcommand:

```just
mod deploy 'ops/deploy.just'

mod bar           # looks for bar.just or bar/justfile
```

```console
$ just bar b
B
```

Each module is self-contained: it has its own variables, settings, and aliases, and cannot see other modules' definitions. Recipes, aliases, and settings do not leak across module boundaries.

### Frequently used CLI options

| Option | Effect |
|---|---|
| `just` | Run the default (first) recipe |
| `just <recipe> [args…]` | Run a recipe |
| `just --list` / `-l` | List recipes with doc comments |
| `just --choose` | Pick a recipe interactively (via fzf if installed) |
| `just --show <recipe>` | Print a recipe's source |
| `just --dry-run` | Print commands without running them |
| `just --evaluate` | Print evaluated variables |
| `just --fmt` | Format the justfile in place |
| `just --init` | Scaffold a new justfile |
| `just --script <recipe>` | Print a recipe's script form (shebang recipes) |
| `just --edit` | Open the justfile in `$VISUAL`/`$EDITOR` |
| `just -f <file>` | Use an alternate file (`-` reads stdin) |
| `just -g` | Use the global (`~/.justfile`) justfile |
| `just --summary` | Recipe names, one line |
| `just --variables` | List variable names |

### Settings

File-level settings adjust behavior globally:

```just
set dotenv-load          # load .env
set positional-arguments # pass recipe args as $1..$n
set shell := ["bash", "-cu"]  # choose the shell and flags
set windows-shell := ["powershell.exe", "-NoLogo", "-Command"]
set tempdir := "/tmp"
set fallback             # also look in parent directories for recipes
```

### Conventions and tips

- Name private/helper recipes with a leading underscore (`_helper`) — they are excluded from `just --list`
- Put doc comments on every recipe; `--list` then doubles as your task documentation
- Because just is not a build system, wrap your actual builder (cargo, cmake, npm) rather than reimsembling dependency tracking — that division of labor is the point
- A `~/.justfile` global justfile is handy for personal shortcuts across projects (`just -g`)
- just error messages distinguish *parse* errors (syntax) from *runtime* errors (a recipe's command failing); `--dry-run` catches the former cheaply

### Comparison with make

| | make | just |
|---|---|---|
| Purpose | Build system with command-running bolted on | Command runner only |
| Tab requirement | Required | Spaces fine |
| Phony targets | Needed | Not applicable |
| Parameters with defaults | Awkward | Native |
| Cross-platform recipes | Painful | `[linux]`/`[macos]`/`[windows]` attributes |
| Doc comments → task list | Reinvented per project | Built in |
| Implicit variables/rules | Many | None |
| Modules/namespacing | Recursive make (notoriously awkward) | `mod` statements |

### Justfile template example

Below is an example justfile template which includes just about everything you could want to use in a
justfile.

```just
# =============================================================================
# General-Purpose Justfile Template
# =============================================================================
# A clean, modern starting point for project-specific justfiles.
# Copy this file to your project root as `justfile` (or `Justfile`) and customize.
#
# Quick start:
#   just              → list all available recipes
#   just <recipe>     → run a recipe
#   just --list       → same as default
#   just --groups     → list recipe groups
#
# Docs: https://just.systems
# =============================================================================

# -----------------------------------------------------------------------------
# Settings
# -----------------------------------------------------------------------------
# Use bash for consistent behavior across platforms.
set shell := ["bash", "-euo", "pipefail", "-c"]

# Load .env file automatically (if present).
set dotenv-load := true

# Allow later recipes/variables to override earlier ones (useful with imports).
# set allow-duplicate-recipes := true
# set allow-duplicate-variables := true

# Pass recipe arguments as positional arguments to the shell.
# set positional-arguments := true

# Enable unstable features if needed (user-defined functions, etc.).
# set unstable := true

# -----------------------------------------------------------------------------
# Variables
# -----------------------------------------------------------------------------
# Override any of these from the command line, e.g.:
#   just build PROFILE=release
#   just run ARGS="--verbose"

project_name := `basename $(pwd)`
# Or hardcode: project_name := "my-project"

# Common paths
src_dir     := "src"
build_dir   := "build"
dist_dir    := "dist"
scripts_dir := "scripts"

# Tooling / environment (prefer env() so they can be overridden)
export PATH := env("PATH")
# Example of a tool wrapper (uncomment & adapt as needed):
# mise_exec := "mise exec --"

# -----------------------------------------------------------------------------
# Default / Help
# -----------------------------------------------------------------------------

# List available recipes (this is the default when you just run `just`)
[group('meta')]
default:
    @just --list --unsorted

# Show help / list recipes with descriptions
[group('meta')]
help:
    @just --list --unsorted

# -----------------------------------------------------------------------------
# Setup & Installation
# -----------------------------------------------------------------------------

# Install project dependencies / bootstrap the environment
[group('setup')]
install:
    @echo "→ Installing dependencies..."
    # Example (replace with your package manager):
    # {{mise_exec}} npm install
    # {{mise_exec}} uv sync
    # {{mise_exec}} cargo fetch
    @echo "✓ Done. Customize the 'install' recipe for your project."

# One-time project setup (hooks, tools, etc.)
[group('setup')]
setup: install
    @echo "→ Running one-time setup..."
    # Example:
    # pre-commit install
    # {{mise_exec}} just install-tools
    @echo "✓ Setup complete."

# -----------------------------------------------------------------------------
# Development
# -----------------------------------------------------------------------------

# Start development server / watch mode
[group('dev')]
dev *args:
    @echo "→ Starting development mode..."
    # Example:
    # {{mise_exec}} npm run dev -- {{args}}
    # {{mise_exec}} cargo watch -x run
    # {{mise_exec}} uv run uvicorn app:app --reload
    @echo "(Customize the 'dev' recipe)"

# Run the application (production-like)
[group('dev')]
run *args:
    @echo "→ Running {{project_name}}..."
    # Example:
    # ./{{build_dir}}/{{project_name}} {{args}}
    @echo "(Customize the 'run' recipe)"

# -----------------------------------------------------------------------------
# Quality: Format, Lint, Test
# -----------------------------------------------------------------------------

# Format source code
[group('quality')]
fmt:
    @echo "→ Formatting..."
    # Example:
    # {{mise_exec}} cargo fmt
    # {{mise_exec}} ruff format .
    # {{mise_exec}} prettier --write .
    @echo "✓ Formatted."

# Check formatting (CI-friendly, no writes)
[group('quality')]
fmt-check:
    @echo "→ Checking formatting..."
    # Example:
    # {{mise_exec}} cargo fmt -- --check
    # {{mise_exec}} ruff format --check .
    @echo "✓ Format check passed."

# Lint source code
[group('quality')]
lint:
    @echo "→ Linting..."
    # Example:
    # {{mise_exec}} cargo clippy -- -D warnings
    # {{mise_exec}} ruff check .
    # {{mise_exec}} eslint .
    @echo "✓ Lint passed."

# Run tests
[group('quality')]
test *args:
    @echo "→ Running tests..."
    # Example:
    # {{mise_exec}} cargo test {{args}}
    # {{mise_exec}} pytest {{args}}
    # {{mise_exec}} npm test -- {{args}}
    @echo "✓ Tests passed."

# Run all quality checks (great for CI / pre-commit)
[group('quality')]
check: fmt-check lint test
    @echo "✓ All checks passed."

# -----------------------------------------------------------------------------
# Build & Package
# -----------------------------------------------------------------------------

# Build the project
[group('build')]
build:
    @echo "→ Building {{project_name}}..."
    # Example:
    # {{mise_exec}} cargo build --release
    # {{mise_exec}} npm run build
    # mkdir -p {{build_dir}} && ...
    @echo "✓ Build complete → {{build_dir}}/"

# Create distribution artifacts
[group('build')]
dist: build
    @echo "→ Creating distribution..."
    # Example: package, generate checksums, etc.
    @echo "✓ Distribution ready → {{dist_dir}}/"

# -----------------------------------------------------------------------------
# Cleanup
# -----------------------------------------------------------------------------

# Remove build artifacts and temporary files
[group('util')]
clean:
    @echo "→ Cleaning..."
    rm -rf {{build_dir}} {{dist_dir}}
    # Add more as needed:
    # rm -rf target/ node_modules/ .pytest_cache/ __pycache__/ *.egg-info
    @echo "✓ Clean."

# Deep clean (including caches, lockfiles if desired — use with care)
[group('util')]
[confirm("This will remove more than just build artifacts. Continue?")]
clean-all: clean
    @echo "→ Deep cleaning..."
    # rm -rf .cache/ node_modules/ target/ vendor/ etc.
    @echo "✓ Deep clean complete."

# -----------------------------------------------------------------------------
# Utilities & Helpers
# -----------------------------------------------------------------------------

# Print useful project information
[group('util')]
info:
    @echo "Project : {{project_name}}"
    @echo "Justfile: {{justfile()}}"
    @echo "OS      : {{os()}} / {{os_family()}}"
    @echo "Arch    : {{arch()}}"
    @echo "CPUs    : {{num_cpus()}}"

# Open an interactive shell with the project environment
[group('util')]
shell:
    @echo "→ Opening project shell..."
    # Example: exec into a container, activate venv, etc.
    $SHELL

# -----------------------------------------------------------------------------
# Private helpers (not shown in `just --list`)
# -----------------------------------------------------------------------------

# Example private recipe (prefix with _ )
_banner message:
    @printf '\n\033[1;32m==> %s\033[0m\n' "{{message}}"

# -----------------------------------------------------------------------------
# Notes for customization
# -----------------------------------------------------------------------------
# 1. Replace the placeholder echo statements with real commands.
# 2. Prefer small, composable recipes + dependencies over long scripts.
# 3. Use [group('name')] to organize related recipes.
# 4. Use [confirm("message")] for destructive actions.
# 5. Use [private] or leading _ for internal helpers.
# 6. For complex logic, put scripts in {{scripts_dir}}/ and call them.
# 7. Modules: you can split into multiple files with `mod name 'path/to/file.just'`
# 8. Run `just --fmt --unstable` to auto-format this justfile.
#
# Happy building!
```


### References

- [just README (GitHub)](https://github.com/casey/just)
- [just Programmer's Manual](https://just.systems/man/en/) — full syntax reference (recipes, attributes, functions, modules)
- [just man page via ManKier](https://www.mankier.com/1/just) — complete CLI option list
