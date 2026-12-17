```text
_         _   _       _____                             _   
| |    ___| |_( )___  | ____|_ __   ___ _ __ _   _ _ __ | |_ 
| |   / _ \ __|// __| |  _| | '_ \ / __| '__| | | | '_ \| __|
| |__|  __/ |_  \__ \ | |___| | | | (__| |  | |_| | |_) | |_ 
|_____\___|\__| |___/ |_____|_| |_|\___|_|   \__, | .__/ \__|
                                             |___/|_|        
```

Generating SSL Certificates with Let's Encrypt via Eff's Certbot
================================================================

This is another one of those things, where if you don't do it nearly every week, you will forget. Then when you
look up how to do it, it is so simple, you feel stupid for ever forgetting it. It is pretty easy to do, but it
is not uncommon to run into snags every once in a while. The most common of these snags is caused when a new
certificate is requested for a newly created domain record, and the record has not had enough time to be
propagated through out all the various required DNS servers to identify it's current address as authoritative.

Using Let's Encrypt was not always an option, not too horrifically long ago, there were only two means by
which one could acquire an ssl certificate for their site, either pay for a trusted body to generate one for
you or generate one yourself. Back then, things were not as strict about ssl certificates as they are now, and
you could get by with a self generated certificate. Let's Encrypt is one of the steps forward that allowed the
internet to have the level of security it now does.

## Implementations

It is not the point of this wiki entry to cover all the implementations of Let's Encrypt, as they are too
plentiful in number to exhaustively list, but we will cover two of the more popular implementations; acme.sh
and certbot. 

Of the two, acme.sh is reported as being the easiest and most accessible, but certbot is in our opinion nearly
identical. For both of these we shall assume you already have a webserver up and running.

### Certbot

Certbot is an implementation of Let's Encrypt created by the Electronic Frontier Foundation, who as of the last
time we checked were supposed to be the good guys. Although, these things do change.

#### Generate a certificate

> [!info] Always! Use the test servers first.
> It is ultra super duper highly recommended to check everything is configured correctly by obtaining a
> test certificate first from a staging server. This is done with the `--test-cert` flag.

```bash
sudo certbot certonly --cert-name {$SOME_NAME} --webroot --webroot-path {$SOME_PATH} -d {$DOMAIN or $COMMA_SEPARATED_DOMAINS}
```

#### List Certificates

```bash
sudo certbot certificates
```

#### Revoke Certificate

```bash
sudo certbot revoke --cert-name {$SOME_NAME}
```

1. It will then ask you if you would like to remove the certificate, you type "y" for yes.
2. It will then ask you to confirm, type "y" again for yes.

#### Renaming Certificates

Simply revoke the certificate in question and delete it. Then execute a new request for the desired
certificate. Specifically invoke the `--cert-name` flag.

#### Change webroot or domains

```bash
sudo certbot reconfigure --cert-name {$SOME_NAME}
```

This is interactive, and will prompt you for webroot paths for every domain.

## Let's Encrypt — Certificates with Certbot and Bash Alternatives

> **Summary:** How to obtain free, automated TLS certificates from Let's Encrypt using Certbot, and how to do the same job with pure-shell ACME clients (`acme.sh`, `dehydrated`) when you'd rather script it yourself.

---

### Background: Let's Encrypt and ACME

**Let's Encrypt** is a free, automated certificate authority operated by the nonprofit ISRG. It issues publicly trusted TLS certificates via the **ACME protocol** (RFC 8555). An ACME client automates the whole lifecycle:

1. Register an account with the CA.
2. Place an order for the domains (identifiers) you want.
3. Prove **domain control** by satisfying a **challenge**:
   - **HTTP-01** — the CA fetches `http://<domain>/.well-known/acme-challenge/<token>` on port 80. Requires inbound port 80 and works for ordinary domain certs.
   - **DNS-01** — the client publishes a TXT record at `_acme-challenge.<domain>`. Required for **wildcard** certificates; doesn't need any open port.
   - (TLS-ALPN-01 over port 443 also exists.)
4. Download the issued certificate chain and private key.
5. **Renew** before expiry — Let's Encrypt certs are valid 90 days, and the CA recommends renewing at half-life (~60 days), usually daily randomized checks via a timer.

Production clients supported by Let's Encrypt include Certbot, acme.sh, lego, dehydrated, Caddy, Win-ACME, and more.

---

### Certbot — the reference client

Certbot is the EFF's Python client and the most widely documented. Install it from your distro (`apt install certbot python3-certbot-nginx`, `dnf install certbot`, or via snap for latest).

#### Operation modes

| Mode | How verification works | When to use |
|---|---|---|
| `--nginx` / `--apache` | Certbot edits the server config itself and installs the cert | Typical LAMP/LEMP setups |
| `--standalone` | Certbot spins up its own temporary listener on port 80 | No web server, or can tolerate a brief outage |
| `--webroot` | Files are written into an existing vhost's document root | Running server that must stay up; you wire the challenge path in config |
| `--manual` | You place the challenge response yourself (incl. remote hosts, DNS) | No shell access to the serving host |
| `--dns-<provider>` | DNS TXT record via provider API (cloudflare, route53, gcloud, …) | Wildcards, servers behind restrictive firewalls |

#### Standalone (no web server, or server briefly stopped)

```console
# systemctl stop nginx        # free up port 80
# certbot certonly --standalone \
    -d example.com -d www.example.com \
    --agree-tos -m admin@example.com
# systemctl start nginx
```

Output lands in `/etc/letsencrypt/live/example.com/`:

```
cert.pem      # leaf certificate
chain.pem     # intermediates
fullchain.pem # cert + chain (what most servers want)
privkey.pem   # private key (keep secret, 0600)
```

#### Webroot (server keeps running)

```console
# certbot certonly --webroot -w /var/www/html \
    -d example.com -d www.example.com
```

Ensure the challenge path is served:

```nginx
# nginx
location ^~ /.well-known/acme-challenge/ {
    root /var/www/html;
}
```

```apache
# Apache
Alias /.well-known/acme-challenge/ /var/www/html/.well-known/acme-challenge/
<Directory /.well-known/acme-challenge/>
    Require all granted
</Directory>
```

#### DNS-01 (wildcards)

```console
# With a DNS provider plugin (credentials in a protected env file)
# certbot certonly --dns-cloudflare \
    --dns-cloudflare-credentials /etc/letsencrypt/.cloudflare.ini \
    -d "*.example.com" -d example.com

# Purely manual (prints TXT records to publish yourself)
# certbot certonly --manual --preferred-challenges dns \
    -d "*.example.com"
```

#### Renewal

Certbot installs a renewal schedule (systemd `certbot-renew.service/.timer` or a cron entry) which you should normally not duplicate. Verify with:

```console
# certbot renew --dry-run
# systemctl list-timers | grep certbot
```

Renewal hooks let you react to new certificates:

```
# /etc/letsencrypt/renewal-hooks/deploy/reload.sh
#!/bin/sh
systemctl reload nginx
```

(`--pre-hook`, `--post-hook` and `--deploy-hook` can also be set on the command line; deploy hooks run only when the certificate was actually renewed.)

---

### The bash equivalents

Two pure-shell clients dominate the "no Python" niche: **acme.sh** and **dehydrated**.

#### acme.sh — pure shell, batteries included

```console
$ curl https://get.acme.sh | sh -s email@example.com
$ source ~/.bashrc
$ acme.sh --set-default-ca --server letsencrypt
```

Issue with webroot / standalone / DNS:

```console
$ acme.sh --issue -d example.com -d www.example.com \
    --webroot /var/www/html
$ sudo systemctl stop nginx && acme.sh --issue -d example.com --standalone \
    && sudo systemctl start nginx
$ export CF_Token="xxxx"   # DNS-01 via Cloudflare API
$ acme.sh --issue -d "*.example.com" --dns dns_cf
```

Deploy into place and hook a reload (acme.sh registers its own cron by default):

```console
$ acme.sh --install-cert -d example.com \
    --key-file       /etc/nginx/ssl/key.pem \
    --fullchain-file /etc/nginx/ssl/fullchain.pem \
    --reloadcmd      "systemctl reload nginx"
```

Supports ECC (`--keylength ec-256`) and ~150 DNS provider integrations.

#### dehydrated — minimal Bash, hook-driven

Dehydrated never touches your web-server config; it writes files and calls **hook scripts** you supply. Good fit for scripted, reviewable infrastructure:

```console
# git clone https://github.com/dehydrated-io/dehydrated
# cd dehydrated && cp docs/examples/domains.txt .
domains.txt:        example.com www.example.com
# ./dehydrated --register --accept-terms
# ./dehydrated -c                    # cron = issue/renew
```

Challenge type and hooks are configured in `config` (`CHALLENGE_TYPE="dns-01"`, `HOOK=...`). A deploy hook receives the domains and cert paths and can scp/ssh/reload from anywhere — which is why dehydrated is popular for mail servers, HAProxy and non-web use.

#### Choosing between them

| | Certbot | acme.sh | dehydrated |
|---|---|---|---|
| Language | Python | POSIX-ish shell | Bash |
| Auto-edits nginx/apache config | Yes | Yes | No (hooks only) |
| DNS providers | Plugin packages | ~150 built-in | Whatever you script |
| Footprint | Largest | Tiny | Tiny |
| Default renewal scheduling | systemd timer / cron | Self-installed cron | Your cron |
| Best for | Mainstream web servers | Lightweight boxes, many DNS providers | Fully scripted/CI-like automation |

---

### Practical notes

- **Rate limits exist.** 50 certificates per registered domain per week and 5 duplicate certs per week; test against the **staging** endpoint (`--test-cert` in Certbot, `--test` in acme.sh) until everything works.
- **Port 80 must stay reachable** for HTTP-01 — firewalls, NAT and CDN proxies that block `.well-known/acme-challenge/` are the top failure cause.
- **Restart vs reload:** deploy hooks generally want `reload` so in-flight connections survive.
- **Certificate transparency:** every issuance is logged publicly in CT logs.
- **Short lifetime by design:** the 90-day validity is deliberate — automation, not ceremony, is the point of the ecosystem.

### References

- Let's Encrypt — Getting started & clients: <https://letsencrypt.org/docs/client-options/>
- Certbot documentation: <https://certbot.eff.org/>
- ACME protocol, RFC 8555: <https://datatracker.ietf.org/doc/rfc8555/>
- acme.sh: <https://github.com/acmesh-official/acme.sh>
- dehydrated: <https://github.com/dehydrated-io/dehydrated>

