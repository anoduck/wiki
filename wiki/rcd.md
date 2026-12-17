```text
#  ____   ____   ____
# |  _ \ / ___| |  _ \
# | |_) | |     | | | |
# |  _ <| |___ _| |_| |
# |_| \_\\____(_)____/
#
```

# RC.D: The original Service Manager

Rc.d refers to the traditional service-management system for Unix/BSD systems. For Linux, there is also
OpenRC, which attempts to replicate the same traditional model as rc.d, but with additional conveniences. This wiki page
is intended to focus on the OpenBSD implementation, so we will not cover the differences between the two
implementations. Just be aware there are differences.

`/etc/rc.d` is the directory containing daemon control scripts (also called "services") on OpenBSD. Each script is a small `ksh(1)` script built on the shared framework in `/etc/rc.d/rc.subr`. Together, they let you start, stop, reload, and check daemons uniformly:

```console
# /etc/rc.d/nginx start
# rcctl stop nginx
# rcctl check nginx
```

The `/etc/rc.d` directory and the `rc.subr` framework first appeared in **OpenBSD 4.9** (2011). The framework itself is deliberately tiny — a couple hundred lines of shell — but handles process matching, privilege dropping, timeouts, logging, and boot integration for you.

There are two kinds of services:

- **Base system services** (e.g. `sshd`, `ntpd`, `smtpd`) are started by `rc(8)` during boot according to `rc.conf(8)` / `rc.conf.local(8)`.
- **Package and custom services** are started at boot in the order listed in the `pkg_scripts` variable from `rc.conf.local(8)` — and stopped in reverse order at shutdown.

Any script you drop into `/etc/rc.d` can join the second group. That is how packages do it, and how you add services that don't ship with a script.

---

### How the framework works

Every `rc.d` script follows the same five-part pattern, documented in `rc.subr(8)`:

1. Define the `daemon` variable (path to the executable).
2. Define service-specific defaults for one or more `daemon_*` variables (optional).
3. **Source `rc.subr`** (`. /etc/rc.d/rc.subr`), which fills in default shell functions and variable values.
4. Override the `pexp` variable or any of the `rc_*` functions, and set `rc_bg` or `rc_reload` if needed (optional).
5. Call `rc_cmd $1`.

When you run a script with an action, `rc_cmd` dispatches it:

| Action | Behavior |
|---|---|
| `start` | Run `rc_configtest` (if defined), then `rc_pre` (if defined), then `rc_start`. The default `rc_start` executes the daemon via `su(1)` using `daemon_class` / `daemon_user`, with `daemon_flags` as arguments. |
| `stop` | Check the daemon is running (`rc_check`), send `rc_stop_signal` (default `TERM`) via `pkill` on `pexp`, wait up to `daemon_timeout` (default 30 s), then run `rc_post` (if defined). |
| `reload` | Check the daemon is running, then call `rc_reload` (default: `SIGHUP` via `pkill` on `pexp`). |
| `restart` | Run `stop`, then `start`. |
| `check` | Exit 0 if the daemon is running (found via `pgrep` on `pexp`), 1 if not. |
| `configtest` | Run the script's `rc_configtest` function, if one is defined. |

For any action, if you define a function `rc_<action>` in your script it replaces the default; setting the *variable* `rc_<action>=NO` disables the action outright (most commonly `rc_reload=NO`).

#### Name policy

Script naming matters, because the script's name determines its configuration variable names and its login class:

- Use the same name as the daemon where possible (e.g. `/etc/rc.d/sshd` controls `sshd`).
- The name must be a valid shell variable name: letters, digits, underscores. **Dashes become underscores** — a daemon called `my-app` gets a script named `/etc/rc.d/my_app`, and its site overrides are `my_app_flags=...`, `my_app_user=...`, etc. The prefix `daemon_` in all variable names is literally replaced by the script name.

To run a second copy of a daemon, symlink to a new name and configure the new name; `rcctl(8)` gives this exact recipe:

```console
# ln -s /etc/rc.d/snmpd /etc/rc.d/snmpd6
# rcctl set snmpd6 status on
# rcctl set snmpd6 flags -D addr=2001:db8::1234
# rcctl start snmpd6
```

---

### Anatomy of an rc.d script

#### Minimal script

For a classic daemon that forks into the background by itself:

```sh
#!/bin/ksh

daemon="/usr/local/sbin/mydaemon"

. /etc/rc.d/rc.subr

rc_cmd $1
```

That's it — four lines. Sourcing `rc.subr` gives you working `start`, `stop`, `reload`, `restart`, and `check`.

`daemon` **must contain the path to the executable**, because the default `pexp` (the `pgrep` expression that identifies the running process) is built from `daemon` plus `daemon_flags`. A bare command name will fail to match the process.

#### Typical script for a foreground daemon

Most modern software (Go binaries, node apps, Python services) runs in the foreground. For those, set `rc_bg` and a logger:

```sh
#!/bin/ksh

daemon="/usr/local/bin/mywebapp"
daemon_flags="-config /etc/mywebapp.toml"

. /etc/rc.d/rc.subr

rc_bg=YES                # fork it into the background for us
daemon_logger="daemon.info"   # send stdout/stderr to syslog

rc_reload=NO             # it doesn't understand SIGHUP

rc_cmd $1
```

With `rc_bg=YES`, the framework starts the daemon with `&` and returns only when it can confirm the process is alive. With `daemon_logger` set, stdout and stderr are piped to `logger(1)` with the given syslog priority, so you can see the daemon's console output in `/var/log/daemon`.

---

### Variables reference

#### Configuration you set before sourcing `rc.subr`

These are "service-specific defaults" — a site administrator can override them in `/etc/rc.conf.local` using the prefixed versions (e.g. `mydaemon_flags=`, `mydaemon_user=`).

| Variable | Default | Purpose |
|---|---|---|
| `daemon` | *(required)* | Full path to the daemon executable. |
| `daemon_flags` | empty | Command-line arguments. Setting the site override to `NO` prevents the daemon from starting even if listed in `pkg_scripts`. |
| `daemon_user` | `root` | User to run the daemon as, via `su(1)`. |
| `daemon_timeout` | `30` | Max seconds to wait for `start`, `stop`, and `reload` to return (guaranteed only with the default functions). |
| `daemon_logger` | empty | e.g. `daemon.info` — redirect stdout/stderr to `logger(1)`. |
| `daemon_execdir` | empty | Working directory to run `rc_exec` from. |
| `daemon_rtable` | `0` | Routing table (rdomain) to run the daemon under, via `route(8)`. |

#### Read-only variables set by `rc.subr`

| Variable | Meaning |
|---|---|
| `daemon_class` | Login class used with `su(1)`. `rc.subr` looks up `login.conf(5)` for a class **named after the script**; if none exists it falls back to `daemon`. This is the idiomatic OpenBSD way to give a service its own resource limits: define a login class with the same name as the script. |
| `pexp` | The regular expression passed to `pgrep`/`pkill` to identify the daemon's process. Defaults to `${daemon} ${daemon_flags}`. Redefine **after** sourcing `rc.subr` if that default doesn't match. |

#### Framework switches (set after sourcing `rc.subr`)

| Variable | Purpose |
|---|---|
| `rc_bg=YES` | Start the daemon in the background (for daemons that stay in the foreground). |
| `rc_reload=NO` | Disable the `reload` action (daemon can't reload via `SIGHUP`). |
| `rc_reload_signal` | Signal sent by default `rc_reload` (default `HUP`). |
| `rc_stop_signal` | Signal sent by default `rc_stop` (default `TERM`). |
| `rc_usercheck=NO` | Require the `check` action to run as root (needed if checking depends on root-only visibility). |

#### Configuration precedence

From weakest to strongest:

1. Global defaults in `rc.subr` (`daemon_class=daemon`, `daemon_flags=""`, `daemon_timeout=30`, `daemon_user=root`, …).
2. Service-specific defaults in the script itself (before sourcing `rc.subr`).
3. Site-specific values in `/etc/rc.conf.local` (prefix `daemon` with the script name: `mydaemon_flags`, `mydaemon_user`, `mydaemon_timeout`, `mydaemon_rtable`). `daemon_class` is read-only — you influence it by creating a matching login class, not by a variable.

---

### Overridable functions

Define any of these in your script to customize behavior. Otherwise `rc.subr` provides defaults.

| Function | Default behavior | When to override |
|---|---|---|
| `rc_start` | `rc_exec "${daemon} ${daemon_flags}"` (+ `&` if `rc_bg=YES`) | Daemons with odd start-up procedures; remember to end custom `rc_start` with `rc_exec ...`. |
| `rc_stop` | `pkill -${rc_stop_signal} -xf "${pexp}"` | Daemons that must be stopped another way (e.g. sending a signal to a control socket, removing a pid file). |
| `rc_reload` | `pkill -${rc_reload_signal} -xf "${pexp}"` | Daemons that reload through means other than `SIGHUP`. Or set `rc_reload=NO`. |
| `rc_check` | `pgrep -q -xf "${pexp}"` | When process existence isn't a good health check. |
| `rc_pre` | *(none)* | Setup before start: create runtime directories, generate config, mount filesystems. A non-zero exit aborts `start`. |
| `rc_post` | *(none)* | Cleanup after a successful `stop`. |
| `rc_configtest` | *(none)* | Syntax-check the daemon's configuration; if defined it is run before `start`, `reload`, and `restart`. Non-zero exit aborts the action. |
| `rc_exec` | Executes via `su -l -c ${daemon_class} -s /bin/sh ${daemon_user} -c ...` honoring `daemon_execdir`, `daemon_rtable`, `daemon_logger` | Rarely. |

Example with `rc_pre` and `rc_configtest`:

```sh
#!/bin/ksh

daemon="/usr/local/libexec/mydaemon"
daemon_flags="-c /etc/mydaemon.conf"
daemon_user="_mydaemon"

. /etc/rc.d/rc.subr

rc_bg=YES
rc_reload=NO

rc_configtest() {
	# Make sure the config parses before we try to start
	${daemon} ${daemon_flags} -t
}

rc_pre() {
	install -d -o _mydaemon /var/run/mydaemon
}

rc_cmd $1
```

---

### The `pexp` process-matching expression

The whole framework identifies your running daemon through one extended regex, `pexp`, used by `pgrep -xf` (start/check) and `pkill -xf` (stop/reload).

- **Default:** `${daemon} ${daemon_flags}` — that is, the full command line as started. This works because `pgrep -x -f` matches against the full argument list of a process.
- If your daemon rewrites its own argv (some Go programs do), spawns children with different arguments, or you pass flags that vary per run, redefine `pexp` **after** sourcing `rc.subr`:

```sh
. /etc/rc.d/rc.subr

pexp="mydaemon.*"
```

Choose something that uniquely matches only your daemon — too broad and `stop` will kill unrelated processes; too narrow and `check` will falsely report the daemon as dead. Once started, the runtime state is recorded in `/var/run/rc.d/<scriptname>` so `rc.d` can remember how the daemon was started.

---

### Writing a script, step by step

**1. Pick the script name.** Derive it from the daemon: `/usr/local/sbin/foo-appd` → `/etc/rc.d/foo_appd` (dash becomes underscore). The name drives the login-class lookup and the `foo_appd_*` variables in `rc.conf.local`.

**2. Create the script:**

```console
# vi /etc/rc.d/foo_appd
# chmod 555 /etc/rc.d/foo_appd
```

**3. Fill in the five-part pattern.** Decide:

- Does the daemon **fork itself**? No `rc_bg` needed. Does it **stay in the foreground**? `rc_bg=YES`.
- Does it handle **SIGHUP**? If not, `rc_reload=NO`.
- Should it log to **syslog**? `daemon_logger="daemon.info"`.
- Needs setup/cleanup? `rc_pre` / `rc_post`.
- Run as a dedicated user? `daemon_user=_foo`, preferably with `_foo` being an unblessed system account, and consider a matching login class for limits.

A complete, realistic example for a foreground web service:

```sh
#!/bin/ksh

daemon="/usr/local/bin/foo-appd"
daemon_flags="-listen :8080 -data /var/foo"
daemon_user="_foo"
daemon_logger="daemon.info"

. /etc/rc.d/rc.subr

rc_bg=YES
rc_reload=NO

rc_pre() {
	install -d -o _foo -m 750 /var/foo
}

rc_cmd $1
```

**4. Test manually before enabling:**

```console
# /etc/rc.d/foo_appd -d start      # -d: debug, don't swallow output
# rcctl check foo_appd
foo_appd(ok)
# rcctl stop foo_appd
```

**5. Enable at boot** — see the next section.

---

### Enabling your service at boot

Custom scripts are managed exactly like package daemons: through the `pkg_scripts` list in `/etc/rc.conf.local`. The supported way to edit that list is `rcctl(8)`:

```console
# rcctl enable foo_appd          # adds it to pkg_scripts
# rcctl set foo_appd flags "-listen :9090"   # optional flag override
# rcctl start foo_appd
# rcctl get foo_appd
foo_appd_class=daemon
foo_appd_execdir=
foo_appd_flags=-listen :9090
foo_appd_logger=daemon.info
foo_appd_rtable=0
foo_appd_status=on
foo_appd_timeout=30
foo_appd_user=_foo
```

Boot order follows the order of `pkg_scripts`, and shutdown is the reverse. If your new service must start **before** one already enabled (e.g. it provides a socket an existing daemon uses), reorder with:

```console
# rcctl order foo_appd       # move to front of pkg_scripts
```

Useful `rcctl` subcommands:

| Command | Effect |
|---|---|
| `rcctl enable <daemon>` | Set `<daemon>_status=on`, append to `pkg_scripts`. |
| `rcctl disable <daemon>` | Remove from `pkg_scripts` and clear its variables. |
| `rcctl start/stop/reload/restart/check <daemon>` | Invoke the script's action. |
| `rcctl get <daemon> [var]` | Show effective configuration (`getdef` shows defaults). |
| `rcctl set <daemon> flags/user/timeout/logger/rtable/class/execdir ...` | Persist a setting to `rc.conf.local`. |
| `rcctl ls on` / `rcctl ls started` | List enabled / currently running daemons. |

Setting `<daemon>_flags=NO` in `rc.conf.local` keeps the daemon from starting even though it is listed in `pkg_scripts`.

---

### Debugging

- **`-d` (debug):** prints the function names as they are called and stops `rc.subr` from redirecting stdin/stderr to `/dev/null`:

  ```console
  # /etc/rc.d/foo_appd -d start
  ```

- **`-f` (force):** forces the operation; if `daemon_flags` is `NO`, execution continues with the script's own defaults. Mainly useful while experimenting.

- **State file:** after a start, `/var/run/rc.d/<scriptname>` records the resolved variables (`pexp`, flags, signals, user, …) — helpful when you can't tell why `check` or `stop` isn't finding your process.

- **Process matching problems:** run `ps auxww | grep mydaemon` and compare the full command line to your `pexp`. If the daemon mangles its argv, override `pexp` after sourcing `rc.subr`.

- **Template:** the ports tree ships a commented template you can copy: `/usr/ports/infrastructure/templates/rc.template`. It is the canonical skeleton used by port maintainers.

---

### Common pitfalls

- **Forgetting the executable path.** `daemon="myapp"` (no path) breaks `pexp` matching and the start command. Always use the full path.
- **Foreground daemon without `rc_bg=YES`.** `start` hangs forever waiting for the process to detach, or the daemon dies when the shell exits.
- **`rc_reload` left enabled when the daemon ignores `SIGHUP`.** Reload silently does nothing; worse, some daemons exit on `SIGHUP`. Set `rc_reload=NO` unless you know `SIGHUP` re-reads the config.
- **Overriding `pexp` before sourcing `rc.subr`.** It gets clobbered by the defaults; redefine it *after* the dot-line.
- **Bad `pexp`.** Too broad (`pkill` kills bystanders), too narrow (`check` always fails), or failing to account for flags that appear in the command line. `-xf` matches the *entire* argument list, so every flag you pass must survive into `pexp` — one reason flags belong in `daemon_flags` where `rc.subr` accounts for them.
- **Naming mismatches.** `my-app` → `/etc/rc.d/my_app` → `rcctl` calls use `my_app`, and `rc.conf.local` variables are `my_app_*`. Mixing `my-app` and `my_app` is a frequent source of "it won't enable."
- **Editing `pkg_scripts` by hand.** Works, but `rcctl enable/disable/order` keeps the list and per-daemon variables consistent, including removal on disable.
- **Hardcoded users.** Prefer `daemon_user=_myservice` with a dedicated, non-login account (created with `useradd -m ...` or an underscore-prefixed UID below 1000 per `adduser(8)` conventions) over running as `root` or repurposing an interactive account.

---

### References

- `rc.d(8)` — daemon control scripts: <https://man.openbsd.org/rc.d.8>
- `rc.subr(8)` — the framework's functions and variables: <https://man.openbsd.org/rc.subr.8>
- `rcctl(8)` — enable/disable/control daemons: <https://man.openbsd.org/rcctl.8>
- `rc.conf(8)` — `pkg_scripts` and per-daemon variables: <https://man.openbsd.org/rc.conf.8>
- `login.conf(5)` — login classes per service: <https://man.openbsd.org/login.conf.5>
- Ports template: `/usr/ports/infrastructure/templates/rc.template`
- *The OpenBSD rc.d daemon control framework* (Nagy, Jacoutot, Schwarze — BSDCan 2016 paper): <https://www.bsdfrog.org/pub/events/openbsd-rcd-BSDCan2016.pdf>

*Written from the OpenBSD 7.7-era manual pages (`man.openbsd.org`, current as of December 2026). Details may drift between releases — the man pages remain the authoritative source.*

