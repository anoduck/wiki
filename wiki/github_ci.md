```text
  ___ _ _   _        _
 / __(_) |_| |_ _  _| |__
| (_ | |  _| ' \ || | '_ \
 \___|_|\__|_||_\_,_|_.__/
  ___ ___
 / __|_ _|
| (__ | |
 \___|___|
                _    __ _
__ __ _____ _ _| |__/ _| |_____ __ __
\ V  V / _ \ '_| / /  _| / _ \ V  V /
 \_/\_/\___/_| |_\_\_| |_\___/\_/\_/
```

## GitHub Actions CI Workflows

GitHub Actions is GitHub's built-in CI/CD system. A **workflow** is a YAML file in `.github/workflows/` that describes when it should run, what it should do, and which machine should do it. Workflows can lint, test, build, package, publish, or release code in response to repository events.

A run flows roughly like this: a GitHub event fires → every matching workflow starts a *run* → the run starts its *jobs*, normally in parallel → each job is picked up by a fresh *runner* VM → each job runs its *steps* in order, one failing step aborting the rest of the job unless told otherwise → results appear as status checks on the commit or PR.

---

### Core Concepts

| Term | Meaning |
|---|---|
| **Workflow** | A YAML file in `.github/workflows/*.yml` or `.yaml`. One repo can have many. Lives on a branch and only triggers once it is on the branch the event happens on. |
| **Event / trigger** | What starts a workflow — `push`, `pull_request`, `schedule`, `workflow_dispatch`, `release`, `workflow_run`, etc. Declared under `on:`. |
| **Run** | One execution of a workflow, with a run number, an actor, and a status (`queued`, `in_progress`, `completed`). |
| **Job** | A group of steps that run on the same runner. Jobs run **in parallel** by default; `needs:` makes them sequential. |
| **Step** | A single task inside a job — either a shell command (`run:`) or a reusable action (`uses:`). Steps run in order on the same filesystem. |
| **Runner** | The machine that executes a job (`ubuntu-latest`, `windows-latest`, `macos-latest`, or a self-hosted label). Each job gets a fresh VM; nothing is shared between jobs. |
| **Action** | A reusable unit of code fetched from the marketplace or a repo, referenced as `owner/repo@ref`. |
| **Artifact** | Files saved from a run (test reports, binaries, coverage) and downloadable later or passed to another job. |
| **Context** | Read-only structured data available in expressions — `github`, `env`, `job`, `steps`, `needs`, `matrix`, `runner`, `secrets`, `vars`, `inputs`. |
| **Expression** | `${{ ... }}` interpolation inside `if:`, `name:`, `env:`, `with:`, or `run:`. |
| **Environment** | A named deployment target (e.g. `production`) configured in repo settings with protection rules and its own secrets. |

---

### Workflow File Anatomy

The top-level keys you will actually use:

| Key | Purpose |
|---|---|
| `name` | Workflow name shown in the Actions tab. Defaults to the file path. |
| `run-name` | Dynamically generated title for each run (e.g. `Deploy by ${{ github.actor }}`). |
| `on` | Triggers. A string, a list of strings, or a map of events with filters. |
| `permissions` | `GITHUB_TOKEN` scopes. Set at workflow level and override per job. |
| `env` | Environment variables for the whole workflow; override at job/step level. |
| `defaults.run` | Shell and working directory defaults applied to all `run:` steps. |
| `concurrency` | Group and cancel/queue policy for overlapping runs. |
| `jobs` | The job definitions — the only required structural key besides `on`. |

Inside a job: `name`, `runs-on`, `needs`, `if`, `strategy` (matrix), `env`, `permissions`, `timeout-minutes`, `environment`, `services`, `container`, `outputs`, `concurrency`, and `steps`.

Inside a step: `name`, `uses` *or* `run`, `with`, `env`, `if`, `id`, `shell`, `working-directory`, `continue-on-error`, `timeout-minutes`.

---

### Minimal Working Example

`.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm test
```

What each line buys you:

- `on:` — runs on every push to `main` and on every PR that targets `main`.
- `runs-on: ubuntu-latest` — the job gets a fresh Ubuntu VM, with Node and a handful of tools preinstalled.
- `actions/checkout@v4` — clones the repo into `$GITHUB_WORKSPACE`. Without this step the runner is an empty directory and the rest of the job will fail.
- `actions/setup-node@v4` — installs the requested Node version and, with `cache: npm`, automatically caches the npm cache directory keyed on `package-lock.json`.
- `npm ci` — clean install from the lockfile; fails if the lockfile and `package.json` disagree.
- `npm test` — the actual check. Its exit code decides whether the job passes.

The equivalent Python job is the same shape: `actions/setup-python@v5` with `python-version` and `cache: pip`, then `pip install -r requirements.txt`, then `pytest`.

---

### Triggers (`on:`)

Common events for CI:

```yaml
on:
  push:
    branches: [main, 'release/**']
    tags: ['v*']
    paths-ignore: ['docs/**', '**.md']
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
    branches: [main]
    paths: ['src/**', 'tests/**', 'pyproject.toml', '.github/workflows/**']
  schedule:
    - cron: '0 3 * * 1'          # every Monday 03:00 UTC
  workflow_dispatch:              # manual "Run workflow" button
    inputs:
      debug:
        type: boolean
        default: false
      suite:
        type: choice
        options: [smoke, full]
        default: smoke
  workflow_call:                  # callable from another workflow
    inputs:
      python-version:
        type: string
        default: '3.12'
```

Notes:

- `push` and `pull_request` are the workhorses of CI. `pull_request` builds a merge commit of the PR into the base branch by default — what would land, not what the branch currently is.
- **Branch patterns** support wildcards: `*` matches a segment, `**` matches across `/`. `branches-ignore` and `paths-ignore` are the negation forms; you cannot use `branches` and `branches-ignore` for the same event.
- **Path filters** are useful to skip CI for docs-only changes, but a skipped workflow never reports a status check — see *Required Checks and Branch Protection* for why that matters.
- `schedule` uses POSIX cron in **UTC**. Scheduled workflows only run on the default branch, use the latest commit there, and are disabled by GitHub after 60 days of repository inactivity. The minimum interval is 5 minutes. Add `workflow_dispatch` alongside `schedule` so you can run the job on demand.
- `workflow_dispatch` inputs are typed (`string`, `boolean`, `number`, `choice`, `environment`) and arrive as `inputs.<name>`.
- `workflow_run` triggers on another workflow's completion (`workflow_run: workflows: [CI], types: [completed]`) — useful for privileged follow-up jobs like publishing, but be careful which branch/commit it checks out.
- `repository_dispatch` accepts external HTTP triggers; `release` and `issue_comment` are common for publishing and bot commands.

---

### Jobs, Steps, and Dependencies

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    needs: lint                  # wait for lint to succeed
    outputs:
      version: ${{ steps.meta.outputs.version }}
    steps:
      - uses: actions/checkout@v4
      - id: meta
        run: echo "version=$(node -p 'require(\"./package.json\").version')" >> "$GITHUB_OUTPUT"
      - run: npm ci
      - run: npm test
        continue-on-error: true  # don't fail the job on this step alone
        env:
          CI: 'true'

  build:
    runs-on: ubuntu-latest
    needs: [lint, test]          # wait for both
    if: github.event_name != 'pull_request'
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
```

- `needs:` creates a DAG. Jobs with no dependency between them run concurrently; nothing enforces order unless you declare it.
- A failing step fails the job and skips the remaining steps. `if: always()` runs a step regardless of earlier failures (the standard trick for uploading reports); `if: failure()` runs only when something failed; `if: cancelled()` on cancellation.
- `continue-on-error: true` marks a step as allowed to fail — the job stays green but the step shows a warning. On a job it means the job result doesn't fail the workflow.
- `outputs:` at job level re-exports a step output (`steps.<id>.outputs.<name>`) so other jobs can read it as `needs.<job>.outputs.<name>`.
- `env:` can be set at workflow, job, and step level; step overrides job overrides workflow. `env` is not available in `runs-on:` or in the workflow-level `concurrency:` — those are evaluated before jobs start.
- `defaults.run.shell` and `defaults.run.working-directory` set the shell and cwd for every `run:` step in scope. On Windows, `shell: bash` uses Git Bash; `pwsh` is the default.
- `timeout-minutes` at job level caps a hung job (default 360 minutes on GitHub-hosted runners). For Python, wrap pytest with `pytest-timeout` or `timeout` for a per-test limit.

---

### Matrix Builds

Test across versions/OSes with one job definition:

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false          # don't cancel siblings on first failure
      max-parallel: 4           # limit concurrent legs
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        python: ['3.10', '3.11', '3.12']
        exclude:
          - os: windows-latest
            python: '3.10'
        include:
          - os: ubuntu-latest
            python: '3.12'
            coverage: true
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python }}
          cache: pip
      - run: pip install -r requirements.txt
      - run: pytest
      - if: matrix.coverage
        run: coverage run -m pytest && coverage xml
```

- `exclude:` removes specific combinations. `include:` adds an entry — and if it doesn't match an existing combination, it adds a whole new leg; keys it defines become available to the job only on matching legs (hence the `if: matrix.coverage` guard).
- `fail-fast: false` keeps other legs running so you see every failure in one run instead of chasing them one at a time. `fail-fast: true` (the default) cancels siblings on first failure — faster feedback on big matrices.
- A matrix is capped at 256 jobs per workflow run. For bigger fan-outs, generate the matrix dynamically in a preparatory job and feed it via `fromJSON`:

```yaml
  gen:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.gen.outputs.matrix }}
    steps:
      - id: gen
        run: echo "matrix=$(jq -c '{os:[\"ubuntu-latest\"], version:["3.10","3.11","3.12"]}' <<< '{}')" >> "$GITHUB_OUTPUT"

  test:
    needs: gen
    strategy:
      matrix: ${{ fromJSON(needs.gen.outputs.matrix) }}
    runs-on: ${{ matrix.os }}
    steps: [...]
```

- Job names in the PR checks are `job-id (value1, value2)` unless the job has a `name:` — set `name: test (${{ matrix.os }}, ${{ matrix.python }})` so the check names stay readable and stable.

---

### Environment Variables, Contexts, and Passing Data

Default variables every runner exposes (a subset):

| Variable | Value |
|---|---|
| `GITHUB_SHA` | Commit being built |
| `GITHUB_REF` | `refs/heads/main`, `refs/pull/42/merge`, `refs/tags/v1.0` |
| `GITHUB_REF_NAME` | `main`, `42/merge`, `v1.0` |
| `GITHUB_WORKSPACE` | Checkout directory, readable via `${{ github.workspace }}` |
| `GITHUB_TOKEN` | Short-lived token for the API; never echo it |
| `RUNNER_OS` / `RUNNER_TEMP` / `RUNNER_TOOL_CACHE` | Runner details |
| `CI` | Always `true` |
| `GITHUB_ACTOR`, `GITHUB_EVENT_NAME`, `GITHUB_REPOSITORY` | Who, what, where |

Passing values between steps and jobs:

```yaml
- id: bump
  run: echo "version=$(cat version.txt)" >> "$GITHUB_OUTPUT"   # -> steps.bump.outputs.version
- run: echo "PATH=/opt/tools/bin:$PATH" >> "$GITHUB_ENV"        # -> available to later steps
- run: echo "/opt/tools/bin" >> "$GITHUB_PATH"                 # -> prepended to PATH
- run: echo "### Test summary" >> "$GITHUB_STEP_SUMMARY"       # -> Markdown job summary page
```

- `$GITHUB_OUTPUT` (step outputs), `$GITHUB_ENV` (later steps, not earlier), `$GITHUB_PATH`, and `$GITHUB_STEP_SUMMARY` are appended files; use `>>` and check for newlines in values.
- `$GITHUB_OUTPUT` values are per-step; `$GITHUB_ENV` values persist for the rest of the job only. Neither crosses into another job — use `outputs:`/`needs` or artifacts for that.
- Contexts in expressions: `github.*`, `env.*`, `vars.*` (repo/org/environment configuration variables set in settings), `matrix.*`, `needs.<job>.outputs/results`, `steps.<id>.outcome` (`success`, `failure`, `skipped`, `cancelled`) or `.conclusion`, `runner.os/arch`, `inputs.*`, `secrets.*`.

---

### Caching

`actions/setup-*` actions have built-in caching (`cache: npm` / `pip` / `gradle` / `maven` / `cargo` etc.). For anything else, use `actions/cache`:

```yaml
- uses: actions/cache@v4
  with:
    path: |
      ~/.cargo/registry
      ~/.cargo/git
      target/
    key: ${{ runner.os }}-cargo-${{ hashFiles('**/Cargo.lock') }}
    restore-keys: |
      ${{ runner.os }}-cargo-
```

- The key must include a hash of the lockfile so dependencies invalidate when they change. If the path is wrong the save step fails silently in the post-job phase — check the log.
- `restore-keys` are prefix fallbacks: a partial key match restores an older cache instead of none, at the cost of a stale-but-usable hit. Verify the hit/miss message in the step log; a cache that never hits just wastes upload time.
- Caches are scoped per branch (a branch can restore caches from its base branch), evicted after 7 days without access, and capped at 10 GB per repository. When the cap is hit, the least recently used entries are deleted.
- Avoid caching `node_modules`/`venv` directly where a package-manager cache is available — they embed absolute paths and behave badly across runner images.

---

### Artifacts and Sharing Between Jobs

Each job runs on a fresh VM, so files do not persist across jobs unless uploaded as artifacts:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make dist
      - uses: actions/upload-artifact@v4
        with:
          name: dist-${{ matrix.os }}
          path: |
            dist/
            !dist/**/*.map
          retention-days: 14
          if-no-files-found: error

  publish:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist-ubuntu-latest
          path: dist/
      - run: ./scripts/publish.sh dist/
```

- Artifact names must be unique per workflow run — v4 enforces this, so include the matrix value in `name:`. `download-artifact` with no `name:` downloads all artifacts into separate directories.
- Upload unconditionally with `if: always()` when the artifact is a test/coverage report; otherwise a failing test means you never see the report that would explain it.
- `if-no-files-found` (`warn` default, `error`, `ignore`) catches silent path typos — `error` is usually what you want.
- Artifacts persist across jobs but not across accounts; treat their contents as untrusted in the consuming job unless you produced them in the same run.
- Job summaries (`$GITHUB_STEP_SUMMARY`) are often a better place for a short test result than a file artifact — they render Markdown on the run page.

---

### Service Containers (Databases etc.)

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: app_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7
        ports:
          - 6379:6379
    steps:
      - uses: actions/checkout@v4
      - run: pytest
        env:
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/app_test
          REDIS_URL: redis://localhost:6379
```

Service containers run alongside the job on the runner; the `options` health check ensures the DB is ready before steps run — without it, early steps race the container's startup and flake. On non-Linux runners, map the container port to a random host port with `ports: ['5432']` and read it via `${{ job.services.postgres.ports['5432'] }}`. Timeout and retry logic in your tests is still worthwhile, because health checks are best-effort.

Docker-based test stacks do not need services at all: run `docker compose up -d` in a step if the repo already has a compose file.

---

### Secrets, Permissions, and OIDC

```yaml
permissions:
  contents: read               # default-deny everything else

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production    # requires env approval configured in repo settings
    steps:
      - run: ./deploy.sh
        env:
          API_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

- Repo/org secrets are referenced as `${{ secrets.NAME }}`. They are masked in logs but still visible to any workflow in the repo that uses them — anyone who can push a branch with a workflow can read them.
- **Default to minimal permissions.** The repo-wide default for the `GITHUB_TOKEN` lives in Settings → Actions → General; workflows that don't need write access should declare `permissions: contents: read`. Common scopes: `contents`, `pull-requests`, `checks`, `issues`, `packages`, `action`, `deployments`, `id-token`, `security-events`, `statuses`. `permissions: {}` denies everything.
- Secrets are not passed to workflows triggered from forks (except `GITHUB_TOKEN`, which is read-only there). Use `pull_request_target` with caution — it runs in the context of the base repo with secrets available, and is a common supply-chain footgun if it checks out untrusted PR code.
- Environment secrets (`environment: production`) are only released after the environment's protection rules (required reviewers, branch restrictions, wait timers) pass. Use them for anything that can deploy or spend money.
- For cloud deploys, prefer **OIDC** over long-lived keys: grant `id-token: write` and let the cloud provider's action exchange a short-lived token.

```yaml
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gh-actions-deploy
          aws-region: eu-central-1
```

- Configuration that is not secret belongs in repo/org/environment **variables** (`vars.NAME`), which show up unencrypted in logs.
- Dependabot-triggered runs do not see Actions secrets; they use a separate secrets store in the repo settings.

---

### Concurrency Control

Cancel superseded runs on the same branch/PR to save minutes:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

For deploys you usually want the opposite — never cancel mid-deployment:

```yaml
concurrency:
  group: deploy-production
  cancel-in-progress: false      # queue instead of cancelling
```

- The `group` is a string key: only one run per group is active at a time; a new run either cancels the old one or waits for it. A group shared across workflows (e.g. `deploy-production`) serialises all of them.
- `cancel-in-progress: true` on PR workflows is the single biggest minute saver — a push to a PR branch cancels the previous run of that branch.
- Concurrency is evaluated per workflow run, not per job; job-level `concurrency:` also exists but is easy to misuse (cancelling the job you are in).

---

### Conditions and Expressions

```yaml
- if: github.event_name == 'pull_request'
  run: echo "PR #${{ github.event.number }}"

- if: startsWith(github.ref, 'refs/tags/v')
  run: echo "release tag"

- if: github.ref == 'refs/heads/main' && github.event_name == 'push'
  run: ./deploy.sh

- if: needs.test.result == 'failure'
  run: echo "tests failed"

- if: contains(github.event.pull_request.labels.*.name, 'skip-ci')
  run: echo "skipped"
```

- Operators: `==`, `!=`, `<`, `>`, `<=`, `>=`, `&&`, `||`, `!`, plus parentheses. String comparisons are case-insensitive by default; `==` between a string and a boolean is not (`'true' == true` is false).
- Functions: `contains(search, item)`, `startsWith(s, prefix)`, `endsWith(s, suffix)`, `format('{0}-{1}', a, b)`, `join(array, sep)`, `toJSON(value)`, `fromJSON(json)`, `hashFiles(pattern)`.
- Status functions: `success()` (default when no `if:` is given), `failure()`, `always()`, `cancelled()`. A custom `if:` replaces the implicit `success()` — add it explicitly if you want both: `if: success() && github.event_name == 'push'`.
- `if:` on a job gates the whole job; `needs.job.result` is only set when the job has a `needs:` entry. A skipped dependency does not fail the downstream job unless you require it.

---

### Reusable Workflows and Composite Actions

When several repos or workflows run the same CI, extract it.

**Reusable workflow** — a whole job graph invoked with `uses:`:

```yaml
# .github/workflows/pytest.yml
on:
  workflow_call:
    inputs:
      python-version:
        type: string
        default: '3.12'
    secrets:
      codecov-token:
        required: false

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ inputs.python-version }}
      - run: pip install -e '.[test]' && pytest
```

```yaml
# .github/workflows/ci.yml
jobs:
  test:
    uses: ./.github/workflows/pytest.yml
    with:
      python-version: '3.11'
    secrets: inherit          # or pass secrets explicitly
```

A caller passes `inputs`, `secrets`, and can set `permissions`; reusable workflows in other repos are referenced with `owner/repo/.github/workflows/file.yml@ref`. Reusable workflows can be nested up to 4 levels deep and a run can use at most 20 unique ones. The callee cannot use the caller's `env:` — pass values as inputs.

**Composite action** — reusable *steps* inside a job:

```yaml
# .github/actions/setup/action.yml
name: Project setup
inputs:
  node-version:
    default: '20'
runs:
  using: composite
  steps:
    - uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
        cache: npm
    - run: npm ci
      shell: bash
```

```yaml
- uses: ./.github/actions/setup
  with:
    node-version: '20'
```

Use a composite action when the shared piece is a sequence of steps; use a reusable workflow when it's a whole job (or jobs) with its own runner and matrix. Composite steps must declare `shell:` on `run:` — a common first-run error.

---

### Required Checks and Branch Protection

CI results become merge gates via **branch protection rules** or **rulesets**:

1. Settings → Branches → add a rule for `main`.
2. Enable "Require status checks to pass before merging" and select the job names your CI workflow reports (e.g. `test (ubuntu-latest, 3.12)`).
3. Optionally enable "Require a pull request before merging" and "Require branches to be up to date before merging".

- Status check names are the job's `name:` if set, otherwise the job ID plus matrix variables. If you rename a job or matrix, update the required checks or PRs will be blocked waiting for a check that never reports.
- A workflow skipped by `paths-ignore` leaves its check pending — pair it with a no-op job that always reports, or use rulesets' required-check handling, otherwise docs-only PRs can never merge.
- **Merge queue** (`on: merge_group`) lets GitHub batch and re-test PRs against the latest `main` before merging, which avoids the "green PR merges and breaks main" class of failure. Add `merge_group` to your `on:` block if you enable it.
- Required *workflows* (rulesets) and required *status checks* (branch rules) coexist; rulesets are the newer, org-level-capable mechanism.

---

### Debugging Failed Runs

- The run log shows each step's output; expand a failing step to see the command, its stdout/stderr, and the exit code. The `Set up job` and `Post job cleanup` sections are easy to miss and often where cache/artifact errors surface.
- Re-run with debug logging: Settings → Secrets → Actions → set `ACTIONS_STEP_DEBUG=true` (repo or org level) and `ACTIONS_RUNNER_DEBUG=true` for runner-level logs; or use "Re-run jobs → Enable debug logging" on the run.
- `actions/upload-artifact` with `if: failure()` (or `if: always()`) on a test-report directory is the easiest way to get logs/screenshots out of a failed test run.
- Annotations: `echo "::error file=app.js,line=10::message"` produces a red error annotation on the PR; `::warning::` and `::notice::` are the softer variants.
- The **Annotations** section of the run summary carries permission errors, deprecation warnings (Node runtime versions, deprecated action inputs), and "Invalid workflow file" messages — check it before reading a 2,000-line log.
- `gh` CLI: `gh run list`, `gh run view <id> --log-failed`, `gh run rerun <id> --failed`, `gh run watch`.
- To reproduce locally, read the workflow's exact commands and run them in the same shell; `act` (nektos/act) can run workflows in Docker but lags behind runner images and has limited macOS/Windows support.
- A step that fails only on CI usually means a missing env var, a path that is case-sensitive on Linux, or a network call that assumes localhost.

---

### Security Hardening

CI is an attack surface: it runs untrusted code with repo credentials.

- **Pin third-party actions to a full commit SHA** for security-sensitive workflows (`uses: owner/action@<40-char-sha> # v4.1.2`), or at minimum a major version tag. Tags are mutable; SHAs are not. Dependabot can bump both (`package-ecosystem: github-actions`).
- **Never interpolate untrusted input into `run:`** — `${{ github.event.issue.title }}` inside a shell command is remote code execution. Bind it to an env var instead and quote it:

```yaml
- run: echo "$TITLE"
  env:
    TITLE: ${{ github.event.issue.title }}   # data, not code
```

- **Never use `pull_request_target` to check out PR head code** unless you fully understand the risk — it exposes repo secrets to untrusted code. `pull_request` is the safe default: no secrets, read-only token.
- **Least-privilege `GITHUB_TOKEN`**: `permissions: contents: read` at the top, widen only on the job that needs it.
- **Treat artifacts from other jobs or runs as untrusted** — a malicious artifact can be unpacked into a privileged job (the "artifact poisoning" pattern). Validate the run it came from before using it.
- **Cloud access via OIDC** (`id-token: write`) removes long-lived cloud keys from secrets.
- **Don't print secrets**: masking is best-effort for exact values, not for transformations (`base64`, splitting). Use `add-mask` (`echo "::add-mask::$VALUE"`) for derived values.
- **Self-hosted runners are not isolated**: a job on a persistent self-hosted runner can leave files behind for the next job. Do not run public-repo PRs there.
- **Review workflow file changes** like any other code — `CODEOWNERS` on `.github/workflows/` blocks unreviewed edits.

---

### Common Actions You'll Use

| Action | What it does |
|---|---|
| `actions/checkout@v4` | Clone the repo; needed by almost every job. `fetch-depth: 0` for full history. |
| `actions/setup-node@v4` / `setup-python@v5` / `setup-java@v4` / `setup-go@v5` | Install a toolchain version, with optional dependency caching. |
| `actions/cache@v4` | Generic cache save/restore keyed by a hash. |
| `actions/upload-artifact@v4` / `download-artifact@v4` | Persist files from a run; move them between jobs. |
| `actions/github-script@v7` | Run JS against the GitHub API using `GITHUB_TOKEN` (comments, labels, checks). |
| `actions/dependency-review-action@v4` | Fail a PR that introduces a vulnerable or disallowed dependency. |
| `actions/attest-build-provenance@v1` | Attach a signed build-provenance attestation (supply chain). |
| `docker/build-push-action@v6` + `setup-buildx-action` | Build and push container images with layer caching. |

Pin any of these you use to a version or SHA, and check the action's README for the current major version — majors move and old ones get retired.

---

### Limits and Billing Notes

- Each GitHub-hosted job has a **6-hour** ceiling (`timeout-minutes` defaults to 360); a workflow run can last up to **35 days** with re-runs.
- A matrix supports at most **256 jobs** per run; workflow runs are queued, so a 200-leg matrix can sit queued for a while.
- Artifacts default to **90 days** retention (configurable per repo, 1–90 or up to 400 on some plans); caches are evicted after **7 days** unused and capped at **10 GB** per repo.
- Schedules: cron must be at least **5 minutes** apart, in UTC, on the default branch only, auto-disabled after **60 days** of repository inactivity.
- Public repositories get free standard runners; private repos consume included minutes, and Windows/macOS runners multiply the minutes charged relative to Linux. Larger runners are billed per-minute regardless.
- `GITHUB_TOKEN` gets a limited API rate (1,000 requests per hour per repository); high-volume automation should batch or use a GitHub App installation token.

---

### Best Practices

- **Pin third-party actions to a full commit SHA** in security-sensitive workflows, and at minimum to a major version tag elsewhere. Tags are mutable; SHAs are not.
- **Use `actions/checkout` with the default `fetch-depth: 1`** unless you need history (e.g. `git describe`, changelog generation) — full clones are slow on large repos.
- **Keep workflows fast:** cache dependencies, run independent jobs in parallel, and cancel superseded runs with `concurrency`.
- **One concern per workflow** (`ci.yml`, `release.yml`, `docs.yml`). Long workflows with mixed triggers are hard to reason about and harder to gate on.
- **Don't hard-code secrets** in YAML, including "public" tokens — use `secrets.*` and environment protection.
- **Set `timeout-minutes`** on jobs to avoid a hung runner burning the default 6-hour limit.
- **Pin runner images** (`ubuntu-22.04`) rather than `ubuntu-latest` when reproducibility matters; `-latest` can break builds without a commit.
- **Use `permissions: contents: read` at workflow top level** and grant write scopes only in the job that needs them.
- **Always give the workflow a `name:` and jobs a `name:`** — the check names in branch protection come from them, and `CI / test (ubuntu-latest, 3.12)` is far easier to scan than job IDs.
- **Validate YAML in the PR** — an invalid workflow file does not fail the PR; GitHub just reports "Invalid workflow file" and the check never appears. Run `actionlint` locally or in CI to catch this early.
- **Never use `pull_request_target` to check out PR head code** unless you fully understand the risk — it exposes repo secrets to untrusted code.
- **Make the test command and the CI command identical** (same flags, same env) so a green local run means something.

---

### Common Gotchas

| Symptom | Likely cause |
|---|---|
| Check never appears on the PR | Invalid YAML, workflow not on the base branch, or `on:` doesn't match the event/filters. |
| PR blocked on a check that never completes | Required status check name changed (job renamed or matrix changed), or the workflow was skipped by `paths-ignore`. |
| `Resource not accessible by integration` | `GITHUB_TOKEN` lacks the scope — add `permissions:` for the job (e.g. `pull-requests: write`). |
| Secrets are empty in a PR from a fork | By design — fork PRs don't receive repository secrets. |
| `exit code 127` / "command not found" | Tool not installed by a `setup-*` step, or a path that differs on Linux runners (case, `~` expansion, Windows line endings). |
| Step passes locally, fails in CI | Missing env var, missing service container, or a test that reads the developer's home directory. |
| Scheduled workflow stopped running | GitHub disables scheduled workflows after 60 days without repo activity. |
| Cache never hits | Key includes something that changes every run (e.g. timestamp) or the lockfile path in `hashFiles` doesn't match. |
| Two matrix legs upload the same artifact | Artifact names must be unique per run — include `${{ matrix.os }}` or similar in `name:`. |
| Workflow runs twice on PR to main | The workflow triggers on both `push` to main and `pull_request`; scope `push` with `branches:` or use `pull_request` only. |
| Workflow file edit didn't take effect | The edited workflow is on a branch, but the trigger event ran the version on the base branch — merge it or trigger `workflow_dispatch` on the branch. |
| Composite action step fails with "Required property `shell` is missing" | Add `shell: bash` (or `pwsh`/`sh`) to every `run:` in a composite action. |
