```text
#                              _           _    _                  _
#  _ __  _   _ _ __  _ __ ___ (_) ___  ___| |_ | |_ ___  _ __ ___ | |
# | '_ \| | | | '_ \| '__/ _ \| |/ _ \/ __| __|| __/ _ \| '_ ` _ \| |
# | |_) | |_| | |_) | | | (_) | |  __/ (__| |_ | || (_) | | | | | | |
# | .__/ \__, | .__/|_|  \___// |\___|\___|\__(_)__\___/|_| |_| |_|_|
# |_|    |___/|_|           |__/
```

Pyproject.toml: One file to configure them all
===============================================

It might be benefitial to be authoratative on stuff like this, but it would appear there is a push to use
`pyproject.toml` as a standardized configuration file for all Python projects, much like `package.json` is for
Node.Js. The project manager "Poetry" has been using it for years, and provides a smooth means to do most of
the heavy lifting of creating and formatting it for you. The package manager [UV](py-uv) does this autogeneration
as well, but not 100%. If uv is not used to generate `pyproject.toml`, then uv will not make any changes to
it. This was done to prevent pre-existing settings from being overwritten, but does this at the expense of
providing a seamless means to automate it's project integration. 


## pyproject.toml

`pyproject.toml` is a TOML-format file at the root of a Python project that declares how the project is built and described. It was introduced by [PEP 518](https://peps.python.org/pep-0518) (2016) and progressively extended by PEP 517, PEP 621, PEP 660, and PEP 735. It is the modern replacement for `setup.py`/`setup.cfg` and is also widely used as the single home for tool configuration (pytest, ruff, mypy, coverage, etc.).

Because the metadata is declarative, any tool can read a project's name and requirements by simply parsing the file — without executing the arbitrary Python that a `setup.py` would run.

All standard top-level tables are technically optional; most real projects use at least two.

### Top-level overview

| Table | Purpose | Defined by |
|---|---|---|
| `[build-system]` | Build backend and its dependencies | PEP 517 / PEP 518 |
| `[project]` | Package metadata: name, version, dependencies, etc. | PEP 621 |
| `[dependency-groups]` | Named development dependency groups | PEP 735 |
| `[tool.<name>]` | Tool-specific configuration (reserved namespace) | PEP 518 |

---

### `[build-system]`

Tells installers (pip, uv, build) which build backend to use when producing a wheel or sdist from source, and which packages must be installed first. Installers install `requires` into an isolated build environment before invoking the backend, so a project that needs an older setuptools can still build cleanly on systems with a newer one.

Keys:

- `requires` — list of build-time dependencies (PEP 508 requirement strings). The build backend itself goes here.
- `build-backend` — dotted module path of the object implementing the PEP 517 build interface.
- `backend-path` — optional; paths to in-tree backends shipped inside the project.

```toml
[build-system]
requires = ["setuptools>=64"]
build-backend = "setuptools.build_meta"
```

Common backend examples:

```toml
# Hatchling
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

# Flit
[build-system]
requires = ["flit_core>=3.9"]
build-backend = "flit_core.buildapi"

# Poetry
[build-system]
requires = ["poetry-core>=1.9"]
build-backend = "poetry.core.masonry.api"
```

If the `[build-system]` table is missing entirely, tools fall back to legacy setuptools behaviour (building with `setuptools` and `wheel`), per PEP 518. If the table *is* present but malformed (e.g. missing required fields), tools treat that as an error. Build-time dependencies are installed into a temporary isolated environment before building (see [pip's build-process reference](https://pip.pypa.io/en/stable/reference/build-system/pyproject-toml.html)); this can be disabled with `pip install --no-build-isolation`.

---

### `[project]`

Standardized, declarative package metadata ([PEP 621](https://peps.python.org/pep-0621)). Replaces the old `setup()` keyword arguments.

```toml
[project]
name = "example-package"
version = "1.0.0"
description = "A short description of the package"
readme = "README.md"
requires-python = ">=3.9"
license = { text = "MIT" }
authors = [
    { name = "Jane Developer", email = "jane@example.com" },
]
keywords = ["example", "demo"]
classifiers = [
    "Programming Language :: Python :: 3",
    "License :: OSI Approved :: MIT License",
]

dependencies = [
    "httpx>=0.27",
    "rich",
]

[project.optional-dependencies]
test = ["pytest>=8"]

[project.scripts]
example-cli = "example_package.cli:main"
```

Key fields:

| Field | Meaning |
|---|---|
| `name` | Distribution name on PyPI (required) |
| `version` | Package version (required unless listed in `dynamic`) |
| `description` | One-line summary |
| `readme` | Path to README (or table with `file`/`content-type`) |
| `requires-python` | Supported Python version specifier |
| `license` | License (SPDX string in newer setuptools versions) |
| `authors` / `maintainers` | Lists of name/email tables |
| `keywords`, `classifiers` | Discovery/taxonomy |
| `urls` | Table of labeled URLs (Homepage, Repository, Changelog...) |
| `dependencies` | Runtime dependencies, PEP 508 strings |
| `optional-dependencies` | Extras: named groups a user can opt into (`pkg[test]`) |
| `scripts` / `gui-scripts` | Console / GUI entry points |
| `entry-points` | Other entry-point groups (e.g. plugins) |
| `dynamic` | Fields the backend computes at build time (e.g. `version` from VCS or `__version__`) |

---

### `[dependency-groups]` (PEP 735)

Extras (`[project.optional-dependencies]`) ship *with the package* and are visible to users installing it from PyPI. Dependency groups, added by PEP 735, are a *top-level* table for dependencies you only want during development — such as linting or test tooling — which never appear in published package metadata:

```toml
[dependency-groups]
lint = ["ruff", "mypy"]
test = ["pytest>=8"]
docs = ["mkdocs", "mkdocs-material"]
```

They are installed explicitly, e.g. `pip sync --group test` or `uv sync --group test`, rather than via the package name.

---

### `[tool.<name>]`

PEP 518 reserves the `[tool]` table as a namespace for third-party tools. Each tool claims a sub-table and defines its own schema; the spec deliberately puts no constraints on the contents beyond TOML syntax:

```toml
[tool.pytest.ini_options]
addopts = "-ra"

[tool.ruff]
line-length = 88

[tool.mypy]
strict = true

[tool.coverage.run]
branch = true
```

Note that Poetry historically used `[tool.poetry]` for its own metadata format rather than the standardized `[project]` table — newer Poetry versions support `[project]` as well.

---

### Related specifications

- **PEP 518** — introduced the file, the `[build-system]` and `[tool]` tables
- **PEP 517** — defined the build-backend interface and the `build-backend` key
- **PEP 621** — standardized `[project]` metadata
- **PEP 660** — editable installs (`pip install -e`) via the build-backend interface
- **PEP 735** — `[dependency-groups]`

### References

- [Writing pyproject.toml — Python Packaging User Guide](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)
- [PEP 518](https://peps.python.org/pep-0518) · [PEP 517](https://peps.python.org/pep-0517) · [PEP 621](https://peps.python.org/pep-0621) · [PEP 660](https://peps.python.org/pep-0660) · [PEP 735](https://peps.python.org/pep-0735)
- [pip: Build system interface / pyproject.toml](https://pip.pypa.io/en/stable/reference/build-system/pyproject-toml.html)

