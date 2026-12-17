```text
#  ____      _    ____ ___ ____ _     _____
# |  _ \    / \  |  _ \_ _/ ___| |   | ____|
# | |_) |  / _ \ | | | | | |   | |   |  _|
# |  _ <  / ___ \| |_| | | |___| |___| |___
# |_| \_\/_/   \_\____/___\____|_____|_____|
```

# Radicle — Decentralized, Peer-to-Peer Code Collaboration

> **Summary:** Radicle is a decentralized, peer-to-peer alternative to GitHub/GitLab built on top of plain Git. This page covers its model (repos as identity-addressed, replicated objects), the local-first workflow, setup and daily commands, the web interface, and how it differs from centralized forges — plus its current limits.

---

## What Radicle is

**Radicle** is a free and open-source, decentralized stack for code collaboration: think "GitHub without a central server." Repositories, issues, and patches are **self-hosted by their participants** and synchronized over a peer-to-peer network, while every project is at heart a normal **Git** repository that you can keep pushing to any other Git remote.

Design pillars:

- **Local-first.** Your working copy and project data live on your machine; there is no account to create. Identity is a cryptographic key pair (**Node ID**, rendered as `z6Mk…`-style DIDs, backed by an Ed25519 key), and identity/description live in the repo itself (`.rad/` directory, `radicle.json` style project metadata).
- **Replicated storage.** A project is identified by a **URN/RID** (Radicle Identifier, e.g. `rad:z3gqc…`). Each peer maintains signed copies of project data; the set of peers tracking (seeding) a project replicates it around the network — there is no single origin server.
- **Plain Git underneath.** Branches/commits are ordinary Git objects; Radicle adds social layers (issues, patches, CI hooks) as signed, versioned data in the repository's `refs/rad/*` namespace.
- **Optional public gateways.** The official web app **radicle.xyz** and seed nodes (`map.radicle.xyz` seeds) act as *read-only gateways* — usable for browsing, never required for operation.

## The model in one diagram

```
        you (node z6Mk…)            peer A (seeder)         peer B (maintainer)
   ┌─────────────────────┐       ┌──────────────────┐    ┌──────────────────┐
   │ working copy + git  │ sync  │ rad clone of RID │sync│ canonical copy   │
   │ rad node (daemon)   │◀─────▶│ (signed data)   │◀──▶│ accepts patches │
   └─────────────────────┘  P2P  └──────────────────┘    └──────────────────┘
                                   browseable via public gateway (optional)
```

Identity (a person) owns a **Node** (daemon). A **Project/RID** is tracked by many nodes. **Seeding** = holding a replica of some project's data. All coordination — cloning, patch proposals, issue threads — travels as signed Git refs exchanged between daemons, gossiped via a Kademlia-style DHT routing layer.

## Setup

The CLI is `rad` (Rust binary); the daemon is `radicle-node`, and an HTTP proxy `radicle-httpd` can expose your node to a local web UI.

```console
$ curl -s https://radicle.xyz | sh    # or: cargo install radicle-cli
$ rad auth init                        # create identity, keys in ~/.radicle/
   Node ID: z6MkhaX…  (your DID — share this to be found)
$ rad node start                       # daemon; connects to default bootstrap seeds
$ rad node status
```

Existing repo → Radicle project:

```console
$ cd myproject
$ git init (if needed)
$ rad init --name myproject --description "Fancy tool" --default-branch main
   rad:z3gqcU…  (RID — your project address)
$ rad push                              # publishes initial data to your seed(s)
```

## Daily workflow

### Cloning and following projects

```console
$ rad clone rad:z3gqcU…                 # from RID; fetches from network peers
$ rad track z6Mk…                       # follow a person/peer
$ rad inspect                           # what am I looking at?
```

### Issues and patches (the "forge" features)

```console
$ rad issue open --title "Crash on X" --description "steps…"
$ rad issue list
$ rad issue comment <id> --reply-to …

$ git checkout -b fix/crash
$ …commit…
$ rad patch open --title "Fix crash on X"   # opens a patch from current branch
$ rad patch show <id>
$ rad patch comment <id>
$ rad patch merge <id>                        # if you're a maintainer
```

Patches behave like PRs: branches, reviews (comments), revision updates, and merge all stored as signed refs and synchronized via the P2P network. Accepted patches are merged into the project's canonical branch by a maintainer's node; every peer sees the same final state once synced.

### Delegation and ownership

Project **delegates** are the maintainers whose signatures define the canonical project state. On `rad init` you are the sole delegate; you can add more (`rad project` delegation commands) so a project survives even if one peer disappears — the more delegates/seeds, the more resilient.

## Browsing without Radicle

Any browser can view Radicle projects through a public gateway — the RID page at radicle.xyz, e.g. `<https://radicle.xyz/#/rid:z…>` style URLs — or self-host `radicle-httpd` + the web app for your own node's projects. Gateways are read-only conveniences: interaction (issues, patches) still flows through the P2P network by design, since nothing should depend on a central server's availability or policies.

## Radicle vs centralized forges

| Aspect | GitHub/GitLab | Radicle |
|---|---|---|
| Hosting | Central platform | Peer devices (your laptop/VPS), replicate via seeds |
| Account model | Platform username/password/SSO | Self-sovereign keypair identity (DID) |
| Access control | Repo ACLs on the platform | Cryptographic: delegates sign canonical state |
| Discoverability | Excellent (search, trending) | DHT + seed gateways; growing but smaller |
| Collaboration features | Issues, PRs, CI, wikis, packaging | Issues, patches, reviews; CI is DIY/webhooks |
| Availability | Platform SLA | As durable as the seeding swarm |
| Censorship/vendor risk | Single point of control/failure | No central kill switch |
| Onboarding friction | Create account, done | Install daemon, sync keys, understand seeds |

## Strengths, weaknesses, honest assessment

**Strengths**

- Real Git compatibility — `git fetch`/`push` to your Radicle remote keeps working with any tooling; Radicle never "owns" your code.
- Strong cryptographic identity and signed data — no spoofable accounts.
- Offline/local-first; useful even alone as a single-machine issue tracker that can later sync.
- Self-hosting a visible gateway is a single binary, and public infra failure doesn't take your project down.

**Weaknesses / current limits** (largely maturity-related)

- Smaller network effect: findability, code search, and social features lag far behind centralized forges.
- CI pipelines aren't integrated — you'd wire webhooks into a self-hosted runner; the `radicle-node` ecosystem is the target for third-party automation, not something like GitHub Actions equivalents at scale yet.
- UX assumes comfort with CLIs and Git internals; the web UI exists but the canonical interface is `rad`.
- Liveliness depends on seeds — a project with one dormant delegate and no seeders can effectively vanish from public view (though your local copy is always safe).

## References

- Radicle homepage: <https://radicle.xyz>
- Documentation / handbook: <https://docs.radicle.xyz>
- Source (heartwood: node, CLI, httpd): <https://app.radicle.xyz/nodes/radicle.z5… …>; canonical git mirror at <https://git.radicle.xyz / github.com/radicle-dev>
- Radicle blog & roadmap posts explaining heartwood/network: <https://radicle.xyz/blog>
- https://radicle.xyz/download
- https://app.radicle.xyz/nodes/seed.radicle.xyz/rad%3Az4D5UCArafTzTQpDZNQRuqswh3ury
- https://app.radicle.xyz/nodes/seed.radicle.xyz/rad%3Az39mP9rQAaGmERfUMPULfPUi473tY
- https://app.radicle.xyz/nodes/seed.radicle.xyz

