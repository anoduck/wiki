```text
#     _                _     _
#    / \   _ __  _   _| |__ (_)___
#   / _ \ | '_ \| | | | '_ \| / __|
#  / ___ \| | | | |_| | |_) | \__ \
# /_/   \_\_| |_|\__,_|_.__/|_|___/
```


## Anubis — Web AI Firewall Setup Guide

> [!NOTE]
> **What this page covers:** installing and running [Anubis](https://github.com/TecharoHQ/anubis) in front of an existing web service, wired to Caddy, with a starter bot policy that keeps legitimate crawlers and users working.

---

### Table of Contents

1. [What Anubis is (and isn't)](#1-what-anubis-is-and-isnt)
2. [How it fits into your stack](#2-how-it-fits-into-your-stack)
3. [Prerequisites](#3-prerequisites)
4. [Install — Docker (recommended)](#4-install--docker-recommended)
5. [Install — native binary + systemd](#5-install--native-binary--systemd)
6. [Wire it into Caddy](#6-wire-it-into-caddy)
7. [The policy file](#7-the-policy-file)
8. [Configuration reference](#8-configuration-reference)
9. [Verify the deployment](#9-verify-the-deployment)
10. [Tuning & good-bot allowlisting](#10-tuning--good-bot-allowlisting)
11. [Metrics & observability](#11-metrics--observability)
12. [Troubleshooting](#12-troubleshooting)
13. [Pitfalls checklist](#13-pitfalls-checklist)

---

### 1. What Anubis is (and isn't)

Anubis is a **proof-of-work challenge gate** placed in front of a web app. Requests are screened by user-agent, path, headers, IP, etc.:

| Action | Effect |
|---|---|
| `ALLOW` | Pass straight through — no challenge |
| `DENY` | Serve a block page immediately |
| `CHALLENGE` | Serve an interstitial (JavaScript proof-of-work or meta-refresh); the client must solve it and get a signed cookie before reaching the app |
| `WEIGH` | Add/subtract "weight" that later thresholds use to decide whether to challenge |

**It is not a WAF or a CAPTCHA service.** It doesn't inspect payloads; it makes bulk scraping computationally expensive so AI crawlers move on. It will also block or annoy "good" bots (archivers, monitors, RSS readers, API clients) unless you allowlist them — which is the main thing you'll spend time configuring.

> [!WARNING]
> Anubis is deliberately blunt. Think of it as a last resort when you can't or won't put Cloudflare in front. Plan your allowlist before enabling it on a public site.

---

### 2. How it fits into your stack

```
      Internet
         │  ① TLS
         ▼
   ┌───────────┐      ② plain HTTP        ┌───────────┐   ③ HTTP    ┌───────────┐
   │  Caddy    │ ───────────────────────▶ │  Anubis   │ ──────────▶ │ Your app  │
   │ :80/:443  │                          │  :8923    │             │ :8080     │
   └───────────┘                          └───────────┘             └───────────┘
        │
        └─ TLS terminates here. Caddy keeps handling ACME / certs.
```

- **Caddy stays the TLS terminator.** Anubis speaks plain HTTP on the internal side.
- **One Anubis instance protects one backend** (one `TARGET`). Running several is normal — it's small (tens of MB RAM).
- **Anubis needs the real client IP.** Caddy must forward `X-Real-IP` / `X-Forwarded-For`; otherwise every client looks like `127.0.0.1` and per-IP rules, cookies, and logs are useless.
- **Clients must keep cookies.** Anubis sets a signed cookie after the challenge succeeds; it's tied to `COOKIE_DOMAIN`.

---

### 3. Prerequisites

- A working reverse proxy with valid TLS (Caddy in this guide).
- Outbound HTTP from Anubis to `TARGET` (localhost or a Docker network name).
- A stable **Ed25519 signing key** if you run more than one instance or want challenge cookies to survive restarts:
  ```bash
  openssl rand -hex 32 > anubis.key && chmod 600 anubis.key
  ```
- A writable directory for persistent state (`bbolt` or `valkey`) — see [Storage](#storage-backends). Memory-only storage means every Anubis restart invalidates all client cookies and challenges re-issue.
- Port `8923` (HTTP) and optionally `9090` (metrics) free, or bound to `127.0.0.1`.

---

### 4. Install — Docker (recommended)

#### 4.1 Quick test run

```bash
docker run -d \
  --name anubis \
  -p 127.0.0.1:8923:8923 \
  -e BIND=":8923" \
  -e TARGET="http://host.docker.internal:8080" \
  -e DIFFICULTY="4" \
  -e POLICY_FNAME="/config/botPolicy.yaml" \
  -v "$(pwd)/botPolicy.yaml:/config/botPolicy.yaml:ro" \
  ghcr.io/techarohq/anubis:latest
```

- Publish to `127.0.0.1` only — Caddy reaches it locally; the internet shouldn't.
- `host.docker.internal` reaches the host from inside the container (add `--add-host=host.docker.internal:host-gateway` on Linux if needed). If your app is another container, put both on the same Docker network and use the service name.

#### 4.2 Production compose file

```yaml
# docker-compose.yml
services:
  anubis:
    image: ghcr.io/techarohq/anubis:latest
    restart: unless-stopped
    ports:
      - "127.0.0.1:8923:8923"   # HTTP, only local — Caddy fronts it
      - "127.0.0.1:9090:9090"   # metrics, local only
    environment:
      BIND: ":8923"
      TARGET: "http://host.docker.internal:8080"
      DIFFICULTY: "4"
      POLICY_FNAME: "/config/botPolicy.yaml"
      ED25519_PRIVATE_KEY_HEX_FILE: "/secrets/anubis.key"
      COOKIE_DOMAIN: "example.com"
      SERVE_ROBOTS_TXT: "true"
      SLOG_LEVEL: "INFO"
      METRICS_BIND: ":9090"
      # OG_PASSTHROUGH: "true"    # optional: link previews still work
      # OG_EXPIRY_TIME: "24h"
    volumes:
      - ./botPolicy.yaml:/config/botPolicy.yaml:ro
      - ./anubis.key:/secrets/anubis.key:ro
      - anubis_data:/data
    extra_hosts:
      - "host.docker.internal:host-gateway"   # Linux only
    healthcheck:
      test: ["CMD", "anubis", "--healthcheck"]
      interval: 5s
      timeout: 30s
      retries: 5
      start_period: 500ms

volumes:
  anubis_data:
```

> [!IMPORTANT]
> **Persistent storage.** The image writes state to `/data`. Mount a volume there and select the `bbolt` store in your policy file so challenges and cookies survive restarts:
> ```yaml
> store:
>   backend: bbolt
>   parameters:
>     path: /data/anubis.bdb
> ```
> Without this, any restart forces every visitor through a challenge again — and in-flight challenge solves fail with "invalid response".

#### 4.3 Pull policy

Pin `:latest` (or a specific tag) in production. Do **not** use `:main` — that's the moving development build.

---

### 5. Install — native binary + systemd

Useful when you don't want Docker, or when Anubis protects a service on the same host.

#### 5.1 Install

Grab a release tarball or Debian/RPM package from the [releases page](https://github.com/TecharoHQ/anubis/releases). The package places the binary and, on Debian-based systems, the default data directory under `/usr/share/anubis/data` (useful for `(data)/...` imports in policy files).

```bash
# Example: manual binary install
sudo install -m 0755 anubis /usr/local/bin/anubis
sudo useradd --system --no-create-home --shell /usr/sbin/nologin anubis
sudo install -d -o anubis -g anubis /var/lib/anubis /etc/anubis
sudo install -o anubis -g anubis -m 0600 anubis.key /etc/anubis/anubis.key
sudo install -o anubis -g anubis -m 0644 botPolicy.yaml /etc/anubis/botPolicy.yaml
```

#### 5.2 systemd unit

```ini
# /etc/systemd/system/anubis.service
[Unit]
Description=Anubis Web AI Firewall
After=network-online.target
Wants=network-online.target

[Service]
User=anubis
Group=anubis
Environment=BIND=127.0.0.1:8923
Environment=TARGET=http://127.0.0.1:8080
Environment=DIFFICULTY=4
Environment=POLICY_FNAME=/etc/anubis/botPolicy.yaml
Environment=ED25519_PRIVATE_KEY_HEX_FILE=/etc/anubis/anubis.key
Environment=COOKIE_DOMAIN=example.com
Environment=SERVE_ROBOTS_TXT=true
Environment=METRICS_BIND=127.0.0.1:9090
Environment=SLOG_LEVEL=INFO
ExecStart=/usr/local/bin/anubis
Restart=on-failure
RestartSec=2
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/var/lib/anubis

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now anubis
journalctl -u anubis -f
```

Configure `store` with the same `bbolt` block pointed at `/var/lib/anubis/anubis.bdb`.

---

### 6. Wire it into Caddy

Caddy keeps handling TLS and certificate renewal; it just proxies to Anubis instead of the app. The critical extra is forwarding the real client IP.

#### 6.1 Caddyfile (host-native Caddy → host-native Anubis)

```caddyfile
example.com {
    encode zstd gzip

    reverse_proxy 127.0.0.1:8923 {
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
        header_up X-Forwarded-Proto {scheme}
        header_up X-Forwarded-Host {host}
    }
}
```

#### 6.2 Caddyfile (Caddy in Docker → Anubis in Docker)

```caddyfile
example.com {
    reverse_proxy anubis:8923 {
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
    }
}
```

#### 6.3 Multi-service example

Each protected backend gets its own Anubis instance and its own site block:

```caddyfile
blog.example.com {
    reverse_proxy anubis-blog:8923 {
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
    }
}

git.example.com {
    reverse_proxy anubis-git:8923 {
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
    }
}
```

#### 6.4 What not to do

- **Don't** point Anubis at the public hostname (`https://example.com`). That creates a loop: Anubis → Caddy → Anubis → … `TARGET` must be the **internal** address of the app.
- **Don't** enable `X-Accel-Buffering`-style tricks or strip the challenge cookie; Caddy's default proxying passes cookies fine.
- **Don't** skip `header_up X-Real-IP`. Without it, every client is seen as the proxy address and per-IP rules and logs are meaningless.

If you use a CDN in front of Caddy, see [Troubleshooting → real client IP](#12-troubleshooting).

---

### 7. The policy file

The policy file is where all behaviour lives. Start from the shipped default and add your exceptions on top.

#### 7.1 Minimal working policy

```yaml
# botPolicy.yaml
bots:
  # Allow Let's Encrypt / ACME and standard metadata paths
  - name: well-known
    path_regex: ^/\.well-known/.*$
    action: ALLOW

  - name: robots-txt
    path_regex: ^/robots\.txt$
    action: ALLOW

  - name: favicon
    path_regex: ^/favicon\.ico$
    action: ALLOW

  # Let browsers through the weight path, challenge bots
  - name: generic-browser
    user_agent_regex: >-
      Mozilla|Opera
    action: WEIGH
    weight:
      adjust: 10

  # Everything else gets a proof-of-work challenge
  - name: catchall
    user_agent_regex: .* 
    action: CHALLENGE
    challenge:
      algorithm: fast
      difficulty: 4

# Persistent store so restarts don't purge cookies
store:
  backend: bbolt
  parameters:
    path: /data/anubis.bdb

# Keep default status codes (200 for DENY/CHALLENGE) — see note below
status_codes:
  CHALLENGE: 200
  DENY: 200
```

> [!TIP]
> **Regex trailing newlines.** YAML `>` keeps a trailing newline, which breaks Anubis regex validation. Always use `>-` (strip) for multi-line regexes.

> [!NOTE]
> **Why HTTP 200 for DENY?** Aggressive scrapers often retry endlessly on 4xx/5xx and treat 200 as success. Returning 200 for a block page is deliberate — it makes the scraper stop. Change `status_codes` only if you have a concrete reason (e.g. monitoring expects 403).

#### 7.2 Production policy using the shipped rule sets

The default config is an aggregation of imports; extending it is less work than writing everything by hand:

```yaml
bots:
  # Pathological / aggressive scrapers
  - import: (data)/bots/_deny-pathological.yaml
  - import: (data)/bots/aggressive-brazilian-scrapers.yaml
  - import: (data)/common/domain-fronting.yaml

  # AI/LLM bots — pick one aggression level
  - import: (data)/meta/ai-block-aggressive.yaml
  # - import: (data)/meta/ai-block-moderate.yaml
  # - import: (data)/meta/ai-block-permissive.yaml

  # Search engines, archives, Kagi, Marginalia, Mojeek…
  - import: (data)/crawlers/_allow-good.yaml

  # Your own exceptions go AFTER imports so they take precedence
  - name: allow-uptime-monitor
    user_agent_regex: UptimeRobot|Pingdom
    action: ALLOW

  # Generic catch-all
  - name: generic-browser
    user_agent_regex: >-
      Mozilla|Opera
    action: WEIGH
    weight:
      adjust: 10
```

Or, to start from the **entire** stock config in one line and append your rules:

```yaml
bots:
  - import: (data)/meta/default-config.yaml

  - name: allow-my-monitor
    user_agent_regex: MyUptimeBot
    action: ALLOW
```

Import paths prefixed with `(data)` resolve inside Anubis's bundled data directory (`/usr/share/anubis/data` for packages, or the image's built-in copy). Other paths are absolute or relative to the working directory.

#### 7.3 Rule fields

| Field | Meaning |
|---|---|
| `name` | Unique rule ID; appears in logs and metrics |
| `action` | `ALLOW`, `DENY`, `CHALLENGE`, `WEIGH` |
| `user_agent_regex` | Regex against the `User-Agent` header |
| `path_regex` | Regex against the request path (mutually exclusive with `user_agent_regex`) |
| `headers_regex` | Map of header name → regex, e.g. `CF-Worker: .*` |
| `remote_addresses` | List of CIDR blocks |
| `expression` | CEL expression, e.g. `load_1m >= 10.0` |
| `weight.adjust` | For `WEIGH`: how much to add/subtract |
| `challenge.algorithm` | `fast`, `slow`, or `metarefresh` |
| `challenge.difficulty` | Number of leading hex zeroes the client must find (higher = harder) |
| `dnsbl` | Whether DNS blocklist lookups apply to the rule |

Rules evaluate **in order; first match wins**. Put specific allows before generic catch-alls, and put your site-specific exceptions after any bulk imports.

#### 7.4 A sensible "don't break my site" starter

```yaml
bots:
  - import: (data)/meta/default-config.yaml

  # --- things that must never be challenged ---
  - name: allow-letsencrypt
    path_regex: ^/\.well-known/acme-challenge/.*$
    action: ALLOW

  - name: allow-api
    path_regex: ^/api/
    action: ALLOW

  - name: allow-feed-readers
    user_agent_regex: >-
      (?i)(feedly|inoreader|miniflux|fresh-rss|feedbin|newsblur)
    action: ALLOW

  - name: allow-git-clients
    user_agent_regex: >-
      (?i)(^git/|go-http-client|curl/|wget/)
    action: ALLOW

  - name: allow-my-lan
    remote_addresses:
      - 192.168.1.0/24
      - 172.17.0.0/16
    action: ALLOW
```

> [!CAUTION]
> Allowlisting `curl`, `wget`, and generic HTTP clients also allowlists a lot of scrapers that pretend to be them. Only do it if a known consumer needs it — otherwise leave them challenged.

---

### 8. Configuration reference

#### Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `BIND` | `:8923` | Listen address (`:port` or `host:port`, or a socket path with `BIND_NETWORK=unix`) |
| `BIND_NETWORK` | `tcp` | `tcp` or `unix` |
| `TARGET` | `http://localhost:3923` | Backend URL to protect |
| `DIFFICULTY` | `4` | Challenge difficulty (leading hex zeroes). 4 is easy for browsers; 8+ is noticeable |
| `POLICY_FNAME` | built-in default | Path to policy YAML (or JSON since v1.17) |
| `METRICS_BIND` | `:9090` | Prometheus metrics / health endpoint |
| `COOKIE_DOMAIN` | — | Domain scope for the challenge cookie (set to your site domain) |
| `SERVE_ROBOTS_TXT` | `false` | Serve a `robots.txt` that tells AI agents to go away |
| `ED25519_PRIVATE_KEY_HEX_FILE` | — | Path to a hex Ed25519 key for signing cookies; keeps sessions valid across instances/restarts |
| `OG_PASSTHROUGH` | `false` | Let link-preview bots fetch OpenGraph metadata without challenge |
| `OG_EXPIRY_TIME` | `24h` | Cache lifetime for OG metadata |
| `SLOG_LEVEL` | `INFO` | Log verbosity (`DEBUG`, `INFO`, `WARN`, `ERROR`) |
| `SOCKET_MODE` | — | Permission bits when `BIND_NETWORK=unix` |

#### Storage backends

```yaml
store:
  backend: memory          # default — lost on restart
```

```yaml
store:
  backend: bbolt           # single file, good default for one instance
  parameters:
    path: /data/anubis.bdb
```

```yaml
store:
  backend: valkey          # shared across instances / replicas
  parameters:
    url: redis://redis:6379/0
```

Use `valkey` (or `bbolt` on shared storage) only if you run more than one instance. For a single instance, `bbolt` is the sweet spot.

#### Thresholds

`thresholds` map accumulated weight to actions using CEL expressions. The defaults are roughly:

| Weight | Action |
|---|---|
| `<= 0` | `ALLOW` |
| `1–9` | `CHALLENGE` with `metarefresh`, difficulty 1 |
| `10–19` | `CHALLENGE` with `fast` proof-of-work, difficulty 2 |
| `20–29` | `CHALLENGE` with `fast` proof-of-work, difficulty 4 |
| `>= 30` | `CHALLENGE` with `fast` proof-of-work, difficulty 6 |

A `WEIGH` rule can push a browser up into a harder challenge (e.g. during load) or pull a suspected scraped-UA down into an allow. You usually don't need to touch this section.

---

### 9. Verify the deployment

Run these in order. If step 1 fails, nothing else matters.

#### 9.1 Health check

```bash
curl -s http://127.0.0.1:9090/healthz     # expect: OK
docker ps                                  # or: systemctl status anubis
```

#### 9.2 Direct challenge test (bypassing Caddy)

```bash
# A browser-like UA should receive the challenge page or the app, not an error
curl -i -H "User-Agent: Mozilla/5.0 (X11; Linux x86_64) Firefox/130.0" http://127.0.0.1:8923/

# A scraper UA should get the block page
curl -i -H "User-Agent: GPTBot/1.0" http://127.0.0.1:8923/

# An allowlisted path should pass straight through
curl -i http://127.0.0.1:8923/robots.txt
```

A challenge response contains the Anubis interstitial HTML with a proof-of-work script — not your app's HTML. A `DENY` returns the block page (HTTP 200 by default, per `status_codes`).

#### 9.3 Through Caddy

```bash
curl -i https://example.com/ -H "User-Agent: Mozilla/5.0"
curl -i https://example.com/ -H "User-Agent: GPTBot/1.0"
```

Then open `https://example.com` in a real browser. Expected: a brief "Weighing your soul…" interstitial, then the site loads. Reload — the second load should be instant (cookie accepted) and `Set-Cookie` should appear only on the first response.

#### 9.4 Check that the real IP arrives

In the Anubis logs, the `x-forwarded-for` / `x-real-ip` fields should show the public client IP, not `172.x` or `127.0.0.1`.

```bash
docker logs -f anubis        # or: journalctl -u anubis -f
```

---

### 10. Tuning & good-bot allowlisting

Anubis's default stance is hostile to everyone. Decide deliberately what to allow.

#### 10.1 Legitimate crawlers

- Search engines: the `(data)/crawlers/_allow-good.yaml` import already allows Google, Apple, Bing, DuckDuckGo, Qwant, Internet Archive, Kagi, Marginalia, and Mojeek.
- **Internet Archive** matters if you want your site archived: `archive.org_bot`, `ia_archiver`.
- **RSS/feed readers, link previews, uptime monitors**: allowlist by UA prefix or `OG_PASSTHROUGH: "true"`.
- **Social link previews** (Discord, Slack, Twitter): enabled by `OG_PASSTHROUGH` + `OG_EXPIRY_TIME`.

#### 10.2 Verify allowlists by IP where possible

UA strings are trivially spoofed. For a bot that matters (payment webhooks, Googlebot), pin the published IP ranges:

```yaml
- name: allow-googlebot
  user_agent_regex: Googlebot
  remote_addresses:
    - 66.249.64.0/19
    - 34.100.182.96/28
    # …full list from Google's documentation
  action: ALLOW
```

Note: a rule's match fields are ANDed — a request must match **all** criteria, so UA + CIDR together means "this UA from these ranges".

#### 10.3 Difficulty guidance

| Difficulty | Effect |
|---|---|
| 1–2 | Instant for everyone; stops only naive loops |
| **4** | Default. 10–100 ms in a browser on desktop; a few hundred ms on low-end phones |
| 6–8 | Noticeable on phones (1–3 s); good for heavy poisoning of scraper fleets |
| 10+ | Several seconds on desktop; visible user pain. Use only on high-hate targets |

Difficulty is enforced **server-side in the challenge and cookie** — the client just brute-forces leading zeroes. If your audience is mobile-heavy, start at 3–4.

#### 10.4 Challenge algorithms

- `metarefresh` — a lightweight JS + meta-refresh page. Cheap, invisible to most users. Good for weight 1–9.
- `fast` — SHA-256 proof-of-work, WebAssembly/JS. The default workhorse.
- `slow` — deliberately expensive (CPU-heavy). Use rarely; the stock config reserves it for a `generic-bot-catchall` with difficulty 16.

#### 10.5 Surviving Anubis restarts without re-challenging everyone

1. Set `ED25519_PRIVATE_KEY_HEX_FILE` so cookies can be verified after restart (cookies from before the restart stay valid *if* stored in `bbolt`/`valkey`).
2. Use the `bbolt` store with a persistent `/data` volume.

Doing only one of these partially helps; do both.

---

### 11. Metrics & observability

`METRICS_BIND` exposes:

- `GET /healthz` → `OK` (used by the container healthcheck and Caddy load-balancing health checks)
- `GET /metrics` → Prometheus metrics (request outcomes, challenge solves, rule hits)

Restrict the metrics port to localhost (as in the examples above) or bind it behind auth/TLS in the policy:

```yaml
metrics:
  bind: ":9090"
  basicAuth:
    username: "prometheus"
    password: "change-me"
```

Useful things to watch:

- Ratio of `challenge_issued` → `challenge_solved` per UA family (high issue/low solve = scraper traffic being priced out)
- `DENY` rule names — which rules fire most (tells you which allowlist/regex to tighten)
- Latency introduced by Anubis (should be sub-millisecond for allowed requests)

Log lines are structured JSON (`slog`), with fields like `user_agent`, `x-forwarded-for`, `check_result.rule`, `check_result.name`. Grep for `"level":"ERROR"` or `"level":"WARN"` when something breaks; set `SLOG_LEVEL=DEBUG` temporarily when chasing a policy issue.

---

### 12. Troubleshooting

#### "Success!" then "invalid response" in a browser

The challenge was solved, but the server couldn't verify the result — almost always the client's state didn't persist or the challenge was issued by a different instance.

- Ensure a persistent store (`bbolt` at `/data`) is configured **and** mounted as a volume.
- Ensure all replicas share the same store (`valkey`) and the same `ED25519_PRIVATE_KEY_HEX_FILE`.
- Check that `COOKIE_DOMAIN` matches the host visitors use (e.g. `example.com`, not `www.example.com` if visitors use both).

#### Every page load hits the challenge

Cookies aren't sticking. Usually `COOKIE_DOMAIN` mismatch, or a reverse proxy/CDN path bypassing Anubis for some requests, or `store` in `memory` and Anubis restarting frequently.

#### Legitimate users stuck in an infinite loop

A rule is challenging the challenge endpoint. Your policy must not match the Anubis static assets; if you wrote a `user_agent_regex: .*` catch-all, make sure `/` challenge resources and the callback path (`/.within.website/…`) are allowed — the stock default config already does this, so prefer importing it over hand-writing a full policy.

#### Real client IP is the proxy's IP

Caddy is not forwarding the header. Add:

```caddyfile
reverse_proxy 127.0.0.1:8923 {
    header_up X-Real-IP {remote_host}
    header_up X-Forwarded-For {remote_host}
}
```

Behind a CDN (Cloudflare etc.), `{remote_host}` is the CDN's edge — you'd additionally need Caddy to trust the CDN's `CF-Connecting-IP`/`X-Forwarded-For` via `trusted_proxies`:

```caddyfile
{
    servers {
        trusted_proxies static 172.64.0.0/13 104.16.0.0/12 ...
    }
}
```

Then `{client_ip}` (not `{remote_host}`) is the true client address.

#### Caddy returns 502

- Anubis isn't running (`docker ps`, `systemctl status anubis`).
- Wrong `TARGET` — from inside the container, `127.0.0.1` is the *container* itself, not the host. Use `host.docker.internal` (plus `extra_hosts`) or the Docker service name.
- Anubis binds `127.0.0.1` and Caddy is in a different container/network → they can't see each other. Bind `0.0.0.0:8923` inside the Docker network (not published to the public interface).

#### All traffic is being DENIED unexpectedly

Order matters: your catch-all sits above a later ALLOW. Move specific allows above generic rules. Use `SLOG_LEVEL=DEBUG` to see `check_result.rule` for the rule that fired.

#### High CPU under attack

That's the design: clients pay for their requests. If your *server* CPU is pegged, a scraper is hitting something that isn't being challenged (an allow rule matched, or a path like `/api` is allowlisted). Tighten the path allowlists. Also ensure `slow`-algorithm rules aren't being matched by huge bot fleets.

#### Health check fails but the app works

`anubis --healthcheck` exits non-zero if the internal server is unhealthy. Check that `BIND` is reachable from inside the container and that `TARGET` responds; the health endpoint lives on `METRICS_BIND` (`/healthz`).

---

### 13. Pitfalls checklist

Before you consider the deployment done, confirm each:

- [ ] Caddy terminates TLS; Anubis only speaks HTTP on the internal side
- [ ] `TARGET` is the app's **internal** address, never the public hostname (no loops)
- [ ] Caddy forwards `X-Real-IP` / `X-Forwarded-For`; logs show real client IPs
- [ ] `/data` is a mounted volume and `store.backend: bbolt` (or `valkey`) is set
- [ ] `ED25519_PRIVATE_KEY_HEX_FILE` points to a stable key in a secret mount
- [ ] `COOKIE_DOMAIN` matches the hostname users actually visit
- [ ] Policy imports the shipped defaults rather than a hand-rolled full rewrite
- [ ] Multi-line regexes use `>-` (no trailing newline)
- [ ] Specific ALLOW rules appear before generic catch-alls
- [ ] `/robots.txt`, `/.well-known/*`, `/favicon.ico` are allowed
- [ ] Good bots you care about (search engines, archive, feed readers, monitors) are allowlisted — and pinned to IP ranges where feasible
- [ ] `SERVE_ROBOTS_TXT=true` if you want AI agents told off in `robots.txt`
- [ ] Metrics port `9090` is bound to localhost only (or protected with `metrics.basicAuth`)
- [ ] `DIFFICULTY` chosen for your audience (start at 4; don't exceed 6 without testing on a phone)
- [ ] Verified in a real browser: challenge appears once, then site loads instantly on reload
- [ ] Tested a restart: existing browser sessions are not re-challenged

---

### References

- Repository: <https://github.com/TecharoHQ/anubis>
- Documentation: <https://anubis.techaro.lol>
- Policy definitions: <https://anubis.techaro.lol/docs/admin/policies>
- Default policy (source): <https://github.com/TecharoHQ/anubis/blob/main/data/botPolicies.yaml>
- Container image: `ghcr.io/techarohq/anubis`
- Issue tracker: <https://github.com/TecharoHQ/anubis/issues>

---

*Page version: December 2026. Anubis moves quickly — check the releases page for breaking changes to the policy schema and environment variables before upgrading.*
