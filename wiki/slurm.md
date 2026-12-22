```text
#  ____  _
# / ___|| |_   _ _ __ _ __ ___
# \___ \| | | | | '__| '_ ` _ \
#  ___) | | |_| | |  | | | | | |
# |____/|_|\__,_|_|  |_| |_| |_|
```


## Slurm

**Slurm** (Simple Linux Utility for Resource Management) is an open-source, fault-tolerant job scheduler for Linux clusters. It is the most widely deployed HPC workload manager and is actively maintained by **SchedMD** (with roots at Lawrence Livermore National Laboratory). It allocates exclusive or shared access to compute nodes for a period of time, provides a framework for starting, executing and monitoring parallel jobs, and arbitrates contention through a configurable queue (priority) system. License: GPLv2.

**Current releases (as of Dec 2026):** Slurm uses a `YY.MM` version scheme and ships a major release every six months (May and November), with each major release supported for 18 months. Versions in support at the time of writing: **26.11** (released Nov 2026, latest), **26.05**, **25.11** and **25.05**. Maintenance releases appear roughly monthly; security fixes are issued for all supported majors.

### Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Installing Slurm](#3-installing-slurm)
4. [Configuring a Small Cluster](#4-configuring-a-small-cluster)
5. [GPU and GRES Configuration](#5-gpu-and-gres-configuration)
6. [Account Management and Accounting](#6-account-management-and-accounting)
7. [User Commands](#7-user-commands)
8. [Troubleshooting](#8-troubleshooting)
9. [Further Reading](#9-further-reading)

---

### 1. Overview

Slurm does four things:

- **Allocates resources** — grants a user a set of nodes/CPUs/memory/GPUs for a requested duration.
- **Runs work** — starts the job's tasks on the allocated resources (via `srun`, `sbatch`, or `salloc`).
- **Manages queues** — orders pending jobs by priority, with fair-share, backfill, limits, and reservations.
- **Accounts for usage** — optionally records every job for reporting and billing via `slurmdbd` and `sacctmgr`.

Key concepts:

| Term | Meaning |
|---|---|
| **Node** | A compute host managed by Slurm (`slurmd` running on it). |
| **Partition** | A named group of nodes with shared limits (e.g. `compute`, `gpu`, `debug`). Users submit to a partition. |
| **Job** | A resource allocation plus a script/command. Only one job step may be running at a time in a job unless steps are started explicitly. |
| **Job step** | A set of tasks launched inside a job, usually via `srun`. |
| **TRES** | Trackable Resources — CPUs, memory, GRES (GPUs), licences — used in limits and accounting. |
| **GRES** | Generic Resource — Slurm's mechanism for GPUs, MIG instances, NVMe, etc. |
| **QOS** | Quality of Service — a named bundle of limits and priority multipliers applied to jobs. |

### 2. Architecture

Slurm is a set of daemons, each running on its own host(s), that talk over the network via RPC:

| Daemon | Role | Runs on |
|---|---|---|
| `slurmctld` | Central controller: scheduling, node state, job state, queues. Single active instance; an optional backup controller can take over. | Controller host(s) |
| `slurmd` | Node daemon: launches tasks, monitors them, reports node health/state. One per compute node. | Every compute node |
| `slurmdbd` | Accounting daemon: fronts the accounting database (MySQL/MariaDB) and stores limits, accounts, users. Optional but recommended. | Accounting host |
| `slurmstepd` | Short-lived per-job-step helper spawned by `slurmd`. Not configured directly. | Compute nodes |
| `slurmrestd` | Optional REST API daemon. | Any host |
| `munge` | Authentication: every Slurm daemon authenticates RPCs with MUNGE credentials. **Required.** | All hosts |

Default network ports: `slurmctld` **6817**, `slurmd` **6818**, `slurmdbd` **6819**, `slurmrestd` **6820**.

Process containers: Slurm uses **cgroup v2** for `proctrack/cgroup`, `task/cgroup` and `jobacct_gather/cgroup`. A modern distro with unified cgroups (Debian 12+, Ubuntu 22.04+, RHEL 9+) needs no extra kernel boot options.

### 3. Installing Slurm

All nodes must run **the same Slurm version** (minor version mismatch between `slurmctld` and `slurmd` is tolerated only briefly during upgrades). Pick one source and use it everywhere.

**Option A — Distribution packages (Debian/Ubuntu, Fedora, openSUSE):**

```bash
# Debian/Ubuntu
sudo apt install slurm-wlm slurm-client munge
# Controller and accounting hosts additionally:
sudo apt install slurm-wlm-slurmctld slurmdbd
```

**Option B — SchedMD repositories (RHEL/Rocky/Alma, Ubuntu, Debian — recommended for newer versions):**

```bash
# RHEL family
sudo curl -fsSL -o /etc/yum.repos.d/schedmd.repo \
  https://download.schedmd.com/slurm/schedmd-slurm-26.05.repo
sudo dnf install slurm slurm-slurmctld slurm-slurmd slurm-slurmdbd slurm-contribs munge
```

**MUNGE setup on every host** (controller, compute nodes, accounting host):

```bash
sudo dd if=/dev/urandom bs=1 count=1024 of=/etc/munge/munge.key
sudo chown munge:munge /etc/munge/munge.key
sudo chmod 400 /etc/munge/munge.key
sudo systemctl enable --now munge
```

The key must be **identical on all hosts** — copy it from the controller (`scp`) rather than generating a new one per node. MUNGE also requires host clocks to agree (NTP); a clock skew of more than the default 300 s credential lifetime breaks authentication.

Create the Slurm service account and state directories on the relevant hosts:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin slurm
sudo install -d -o slurm -g slurm -m 0755 /var/spool/slurmctld /var/log/slurm
# on every compute node:
sudo install -d -o root -g root -m 0755 /var/spool/slurmd
```

Some packages create these for you; verify with `systemctl cat slurmctld | grep -E 'User=|StateDirectory|LogsDirectory'` and adjust if needed.

### 4. Configuring a Small Cluster

Everything is configured in **`/etc/slurm/slurm.conf`** (distro packages) or **`/etc/slurm.conf`** — check `slurmd -C` and the unit's `-f` path. The same file is deployed to every host.

A minimal working configuration for a controller `ctl01` and four compute nodes `node01`–`node04`:

```ini
ClusterName=cluster
SlurmctldHost=ctl01
SlurmUser=slurm
SlurmdUser=root

AuthType=auth/munge
CryptoType=crypto/munge

StateSaveLocation=/var/spool/slurmctld
SlurmdSpoolDir=/var/spool/slurmd
SlurmctldPidFile=/run/slurmctld.pid
SlurmdPidFile=/run/slurmd.pid
SlurmctldLogFile=/var/log/slurm/slurmctld.log
SlurmdLogFile=/var/log/slurm/slurmd.log

ProctrackType=proctrack/cgroup
TaskPlugin=task/cgroup
SchedulerType=sched/backfill
SelectType=select/cons_tres
SelectTypeParameters=CR_Core_Memory
ReturnToService=2

# Accounting (remove if slurmdbd is not used)
AccountingStorageType=accounting_storage/slurmdbd
AccountingStorageHost=ctl01
JobAcctGatherType=jobacct_gather/cgroup

# Nodes: get CPUs/RealMemory from `slurmd -C` on the node itself
NodeName=node[01-04] CPUs=32 RealMemory=128000 State=UNKNOWN

# Partitions
PartitionName=compute Nodes=node[01-04] Default=YES MaxTime=24:00:00 State=UP
PartitionName=debug   Nodes=node01        MaxTime=00:30:00 State=UP
```

**Step 1 — collect real node capacities.** Run on each compute node and copy the `NodeName=... CPUs=... RealMemory=...` line Slurm prints (it probes the hardware and reports in the units Slurm expects):

```bash
slurmd -C
# NodeName=node01 CPUs=32 Boards=1 SocketsPerBoard=2 CoresPerSocket=8 ThreadsPerCore=2 RealMemory=128000
```

`RealMemory` is in MB and should stay a few percent below physical RAM so Slurm does not schedule memory the kernel and daemons need. Leave `State=UNKNOWN`; nodes come up `IDLE` once `slurmd` registers.

**Step 2 — deploy and start.** Put the same `slurm.conf` on all hosts, then on the controller and every node:

```bash
sudo systemctl enable --now slurmctld     # controller only
sudo systemctl enable --now slurmd        # every compute node
```

**Step 3 — verify.**

```bash
sinfo                          # one line per partition; STATE column should show idle nodes
scontrol ping                  # Slurmctld ... is UP / Slurmd on node01 is UP
scontrol show config | grep -E 'ClusterName|SlurmctldHost'
scontrol show node node01      # State, RealMemory, CPUs, Reason
```

To change the config after startup, edit `/etc/slurm/slurm.conf` on all hosts and run `sudo scontrol reconfigure` on the controller — a restart is not required for most settings. Adding/removing nodes or partitions: `scontrol reconfigure` is enough. Restart `slurmctld` for `SlurmctldHost`, `StateSaveLocation`, or accounting changes.

> **Single-controller notes.** `slurmctld` holds all state in `StateSaveLocation`. Back that directory up; a controller restart recovers queued and running jobs from it. For high availability, list a second `SlurmctldHost=` line (the first is primary) and share `StateSaveLocation` between the two controllers.

### 5. GPU and GRES Configuration

GPUs are configured as **GRES**. On each node, first see what Slurm detects:

```bash
slurmd -C -G
# NodeName=node01 CPUs=32 RealMemory=128000 Gres=gpu:a100:4
```

Enable GRES globally and in the node lines, then restart `slurmd` on the nodes:

```ini
# in the general section
GresTypes=gpu
# node definitions
NodeName=node[05-06] CPUs=64 RealMemory=256000 Gres=gpu:a100:4 State=UNKNOWN
```

Users request GPUs at submit time:

```bash
#SBATCH --gres=gpu:a100:1        # 1 specific GPU
# or, on the command line:
srun --gres=gpu:1 --pty nvidia-smi
```

Check allocation with `scontrol show node node05 | grep -E 'GRES|Alloc'` or `squeue --format='%i %b %t %D'`. For MIG slicing, enable `AutoDetect=nvml` (NVIDIA) or use `gpu/amd` on recent releases, and see the `GresTypes`/`gres.conf` documentation for per-GPU indexes and types.

### 6. Account Management and Accounting

Without `slurmdbd`, Slurm runs fine but keeps no long-term history and has no fair-share or account-based limits. With it, `sacct` history, `sacctmgr` limits, QOS, and fair-share scheduling become available.

**Database and daemon:**

```ini
# /etc/slurm/slurmdbd.conf  (must be mode 600, owned by slurm)
AuthType=auth/munge
DbdHost=ctl01
SlurmUser=slurm
StorageType=accounting_storage/mysql
StorageHost=localhost
StorageLoc=slurm_acct_db
StorageUser=slurm
StoragePass=<password>
LogFile=/var/log/slurm/slurmdbd.log
PidFile=/run/slurmdbd.pid
```

On the database host:

```bash
sudo mysql -e "CREATE DATABASE slurm_acct_db;"
sudo mysql -e "CREATE USER 'slurm'@'localhost' IDENTIFIED BY '<password>';"
sudo mysql -e "GRANT ALL ON slurm_acct_db.* TO 'slurm'@'localhost';"
sudo systemctl enable --now slurmdbd
sudo systemctl restart slurmctld
```

**Initial setup** — one `sacctmgr` session against the controller creates the cluster, an account, and a user:

```bash
sudo sacctmgr -i add cluster cluster
sudo sacctmgr -i add account root description="root account"
sudo sacctmgr -i add user alice account=root adminlevel=Operator
sudo sacctmgr -i add qos normal priority=100
```

Slurm refuses jobs from users with **no association** in the accounting database (error: `Invalid account`). After adding a user, verify with `sacctmgr show user`, and make `root` the default account for each user if desired (`sacctmgr modify user alice set defaultaccount=root`).

**Reporting:**

| Command | Purpose |
|---|---|
| `sacct -u alice -S 2026-12-01` | Job accounting records for a user since a date. |
| `sacct -j <jobid> --format=JobID,JobName,MaxRSS,Elapsed,State` | Detail for one job (add `-j <jobid>.batch` / `.extern` for steps). |
| `sacctmgr show assoc format=account,user,grpcpus,grpmem` | Current limits. |
| `sshare -l` | Fair-share factors per account/user. |
| `reportseff <jobid>` | Per-job CPU/GPU efficiency (from `slurm-contribs`). |

### 7. User Commands

| Command | Role |
|---|---|
| `sbatch script.sh` | Submit a batch job; returns a job ID. |
| `srun -n 8 ./prog` | Run a parallel program (inside an allocation or as a job by itself). |
| `salloc -N 2 -t 01:00:00` | Get an interactive allocation, then run commands in it. |
| `squeue -u $USER` | Show your queued/running jobs. |
| `scontrol show job <id>` | Full detail on a job; `scontrol hold/release <id>` pauses/resumes it. |
| `scancel <id>` | Cancel a job; `scancel -u $USER -t PENDING` clears a user's queue. |
| `sinfo -o "%P %a %l %D %t %N"` | Partition summary with node counts and states. |
| `scontrol show node <name>` | Node state, reason, resources, GRES. |
| `scontrol show partition` | Partition limits (MaxTime, MaxNodes, QOS, AllowGroups). |
| `sbatch --test-only script.sh` | Check when a job would start without submitting it. |
| `sprio -l` | Priority factors of pending jobs. |

**Example batch script (`job.sh`):**

```bash
#!/bin/bash
#SBATCH --job-name=train
#SBATCH --partition=compute
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=8
#SBATCH --cpus-per-task=2
#SBATCH --mem=64G
#SBATCH --gres=gpu:a100:1
#SBATCH --time=04:00:00
#SBATCH --output=%x-%j.out
#SBATCH --error=%x-%j.err

module load cuda/12.6
srun ./train --config config.yaml
```

Notes that prevent most beginner failures:

- **Resources in the header, not the script body.** Slurm grants exactly what the `#SBATCH` lines request; requesting 8 tasks and then starting 32 processes gives an error (`Requested node configuration is not available`) or runs unscheduled extra work.
- **Use `srun` for parallel launches.** Plain `./prog &` in a batch script runs the whole set on the first node only. `srun` fans out across the allocation.
- **`--mem` is per node** (total memory on each node), `--mem-per-cpu` is per task CPU; pick one.
- **Environment is inherited from the submit host**, except variables not exported and paths that differ per node — prefer `module load` lines in the script and shared filesystems for input/output.
- **`%x-%j.out`** expands to job name and job ID; without `--output` Slurm writes `slurm-<jobid>.out` in the submit directory.
- Interactive work: `srun --pty --gres=gpu:1 -c 4 -t 01:00:00 bash` gives a shell on the allocated resources.

### 8. Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `sinfo` shows nodes `down*` with reason `Not responding` | `slurmd` is not running, port 6818 blocked, or `munge` failing. Check `systemctl status slurmd`, `journalctl -u slurmd -n 50`, and `scontrol show node <n> \| grep Reason`. After fixing, `scontrol update NodeName=<n> State=RESUME`. |
| `sbatch` fails with `Unable to contact slurm controller` | `slurmctld` is down or port 6817 unreachable. `systemctl status slurmctld`, `journalctl -u slurmctld -n 50`. |
| `munge` errors: `Invalid credential`, `Failed to auth` | MUNGE keys differ between hosts, the `munge` service is not running, or clocks are skewed. Compare `/etc/munge/munge.key` hashes across hosts (`sha256sum`) and run `munge -n \| unmunge` on each host against itself and across nodes (`munge -n \| ssh node01 unmunge`). |
| Jobs stay `PENDING` with reason `Resources` | Normal — not enough free resources. Use `squeue -j <id> --start` for the estimated start. Check `sprio -l` and `scontrol show job <id>`. |
| `PENDING` reason `AssocGrpCPUMinutesLimit`, `InvalidAccount`, `QOSMaxJobsPerUserLimit` | Accounting limits. `sacctmgr show assoc` / `scontrol show job <id>` to see which limit is hit. |
| Node shows `State=DOWN` after maintenance | Bring it back: `scontrol update NodeName=node01 State=RESUME`. To drain first: `scontrol update NodeName=node01 State=DRAIN Reason="kernel upgrade"`. |
| Jobs fail instantly with `Requested node configuration is not available` | Requested `--cpus-per-task`/`--mem` exceeds node capacity or `Features` don't match. Compare with `scontrol show node`. |
| `sacct` shows nothing | `slurmdbd` not running or `AccountingStorageType` not set in `slurm.conf`; check `journalctl -u slurmdbd`. |
| Config change has no effect | Run `scontrol reconfigure` on the controller, and make sure the file was updated on **all** hosts (each `slurmd` reads its own copy for node-level settings). |
| Jobs start but get killed immediately (OOM) | Requested memory below actual use. `sacct -j <id> --format=JobID,MaxRSS,ReqMem,State` to compare; increase `--mem`. |

**Where to look:**

```bash
journalctl -u slurmctld -n 100 --no-pager        # systemd packages
sudo tail -n 100 /var/log/slurm/slurmctld.log    # if SlurmctldLogFile is set
sudo tail -n 100 /var/log/slurm/slurmd.log       # on a compute node
scontrol show daemons                            # which daemons are expected
scontrol -v ping                                 # verbose connectivity test
```

A quick health sweep on the controller:

```bash
sinfo -R                                    # only nodes with problems
scontrol show nodes | grep -E 'NodeName|State=' | paste - - | awk '{print $1,$2}'
squeue -t R -h -o '%D' | awk '{n+=$1} END {print n" node-slots allocated"}'
```

### 9. Further Reading

- Official documentation: <https://slurm.schedmd.com/documentation.html>
- `slurm.conf` reference (the authoritative list of every option used above): <https://slurm.schedmd.com/slurm.conf.html>
- Quick start admin guide: <https://slurm.schedmd.com/quickstart_admin.html>
- Command/tutorial pages: `man sbatch`, `man srun`, `man scontrol`, `man slurm.conf`
- Release announcements and security notes: <https://www.schedmd.com/slurm-support/release-announcements>
- Source code and issue tracker: <https://github.com/SchedMD/slurm>
