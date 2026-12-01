# Lighthouse Trust Anchor — Operations Guide

Deployment, keys, verification and day-to-day operations. Overview and
upstream links: [README.md](README.md). Subordinates, enrolment and metadata:
[ADMIN_API.md](ADMIN_API.md).

## Contents

1. [Architecture](#1-architecture)
2. [Deployment](#2-deployment)
3. [Signing keys and secrets](#3-signing-keys-and-secrets)
4. [Distributing the TA public keys](#4-distributing-the-ta-public-keys)
5. [Verification](#5-verification)
6. [Key rotation](#6-key-rotation)
7. [Operations and maintenance](#7-operations-and-maintenance)
8. [Hardening checklist](#8-hardening-checklist)
9. [Troubleshooting](#9-troubleshooting)

---

## 1. Architecture

```
Internet :443 ─► Caddy (ta-caddy) ─► Lighthouse (ta-lighthouse) :7672 ─► PostgreSQL (ta-postgres)
                 TLS / Let's Encrypt     Admin API 127.0.0.1:7673
                 403: /enroll, /api/v1/admin/*
```

Design decisions:

- **Only Caddy is exposed.** Lighthouse ports 7672/7673 are published on
  loopback only; `/enroll` and the Admin API are reached through an SSH tunnel.
- **Caddy handles TLS** automatically (ACME HTTP-01, Let's Encrypt).
- **Entity ID = public HTTPS URL**, written into `config.yaml` by Ansible
  (Lighthouse does not expand environment variables in its config).
- **All state is in PostgreSQL** (volume `lighthouse-ta_postgres_data`):
  subordinates and their JWKS, federation endpoints, trust anchors, metadata,
  lifetimes, admin users, statistics **and the TA private keys** (`kms: db`).
  Since Lighthouse 0.22 `config.yaml` holds only process settings.
- **Federation endpoints and trust anchors are owned by Ansible**: seeded
  into the DB from `templates/endpoints-seed.yaml.j2` (`lhmigrate config2db`),
  overwritten when the seed changes.
- **Logs are bounded**: containers 50 MB × 5 (Caddy access log 50 MB × 10),
  `logrotate` on the host, journal capped at 500 MB, UFW packet logging off.

Public endpoints:

| Endpoint | Description |
|---|---|
| `/.well-known/openid-federation` | Signed Entity Configuration |
| `/list` | Enrolled subordinate entity IDs |
| `/fetch?sub=<entity_id>` | Signed subordinate statement |
| `/resolve?sub=<entity_id>&trust_anchor=<ta>` | Trust chain resolution |
| `/enroll-request?sub=<entity_id>` | Self-service enrolment request (stays `pending`) |

## 2. Deployment

### Prerequisites

| Where | Requirement |
|---|---|
| Target VM | Debian 12 x86_64, SSH key login with `sudo`. Docker is installed by the playbook |
| Network | Inbound 22 (SSH), 80 (ACME — must be reachable **before** the first deploy), 443. DNS of the entity ID points to the VM |
| Control node | `ansible-core` ≥ 2.15; `ansible-galaxy collection install -r ansible/requirements.yml` (with ansible-core 2.15/2.16 use `community.docker` 4.x) |

> **WSL:** keep the SSH key on the WSL filesystem (`cp /mnt/c/Users/YOU/.ssh/key ~/.ssh/ && chmod 600 ~/.ssh/key`);
> a passphrase-protected key needs `ssh-agent`. Same for `~/.vault_pass`
> (files under `/mnt/c` look executable to Ansible).

### Configure an environment

1. `ansible/inventories/<env>/hosts.ini` — the VM.
2. `ansible/inventories/<env>/group_vars/trust_anchors/vars.yml` —
   `lighthouse_entity_id`, `lighthouse_expected_kids`,
   `lighthouse_expected_resolvable`. Everything else comes from
   `roles/lighthouse/defaults/main.yml`; override there only what truly differs.
3. Vault, from [`vault.yml.example`](ansible/inventories/vault.yml.example):
   ```bash
   cp ansible/inventories/vault.yml.example ansible/inventories/<env>/group_vars/trust_anchors/vault.yml
   # set vault_postgres_password and vault_admin_password
   ansible-vault encrypt ansible/inventories/<env>/group_vars/trust_anchors/vault.yml
   ```

### Deploy

```bash
ansible-playbook -i ansible/inventories/<env>/hosts.ini ansible/deploy.yml \
  -u YOUR_SSH_USER --vault-password-file ~/.vault_pass
```

Idempotent — a re-run only changes what differs. Never edit files on the
host by hand; the next run overwrites them. Parts can be run with
`--tags host|files|stack|admin|verify`.

What a run does, in order:

1. **host** — packages, Docker CE, logrotate, journal cap, UFW logging
2. **files** — renders `docker-compose.yml`, `config.yaml`, endpoint seed, `Caddyfile`, `.env` into `/opt/lighthouse-ta`
3. **stack** — pulls images, starts PostgreSQL, runs the **key guard**, seeds endpoints/trust anchors, starts the stack
4. **admin** — creates the Admin API user on a fresh DB, otherwise verifies the vault password
5. **verify** — the checks of [§5](#5-verification) (iss/sub, expected key IDs, `/list`, `/resolve`)

### Brand-new Trust Anchor (first deploy only)

```bash
ansible-playbook ... ansible/deploy.yml -e lighthouse_bootstrap=true
```

Lighthouse generates the TA keys in the DB. Afterwards put the published key
IDs into `lighthouse_expected_kids`, distribute the public keys
([§4](#4-distributing-the-ta-public-keys)) and **never pass
`lighthouse_bootstrap` again**.

## 3. Signing keys and secrets

| | |
|---|---|
| Where | PostgreSQL `private_keys_federation` (private), `public_keys_federation` (public) |
| Algorithm | ES256 |
| Generated | Once, on the bootstrap deploy; `auto_generate_keys` is otherwise `false` |
| Key guard | Before Lighthouse starts, every deploy checks the key table: an existing TA must have keys, a bootstrap must start from an empty table. A lost or wrong DB can never silently create a new TA identity |
| Asserted | Every deploy checks the published key IDs against `lighthouse_expected_kids` |

**Every database backup contains the TA private keys** — store dumps
encrypted, restrict access. Losing the DB without a backup means losing the
TA identity: every member would have to be reconfigured with new keys.

| Secret | Location |
|---|---|
| PostgreSQL password | `vault_postgres_password` (per-environment vault) |
| Admin API password | `vault_admin_password` (per-environment vault) |
| TA private keys | PostgreSQL → every DB backup |
| TLS key, ACME account | `/opt/lighthouse-ta/caddy/data` |

## 4. Distributing the TA public keys

Members configure the TA's public keys out of band (in their federation
client / broker as the trusted Trust Anchor key). Extract them from the live
Entity Configuration (`ec_payload` from [§5](#5-verification)):

```bash
ec_payload | python3 -c 'import sys,json; print(json.dumps(json.load(sys.stdin)["jwks"], indent=2))' \
  | tee ta-public-jwks.json
```

Members must trust **all** keys in the set (current and next).

## 5. Verification

Every deploy ends with these checks. Manually, from anywhere:

```bash
BASE=https://trust-anchor.dep.dev.rciam.grnet.gr

# Decoded Entity Configuration payload
ec_payload() { curl -s "$BASE/.well-known/openid-federation" | python3 -c '
import sys, json, base64
p = sys.stdin.read().strip().split(".")[1]; p += "=" * (-len(p) % 4)
print(json.dumps(json.loads(base64.urlsafe_b64decode(p)), indent=2))'; }
ec_payload

# /list and /resolve for every subordinate
curl -s "$BASE/list"; echo
for e in $(curl -s "$BASE/list" | python3 -c 'import sys,json; print(" ".join(json.load(sys.stdin)))'); do
  printf '%-50s resolve %s\n' "$e" "$(curl -s -o /dev/null -w '%{http_code}' "$BASE/resolve?sub=$e&trust_anchor=$BASE")"
done

# TLS certificate
echo | openssl s_client -connect trust-anchor.dep.dev.rciam.grnet.gr:443 \
  -servername trust-anchor.dep.dev.rciam.grnet.gr 2>/dev/null | openssl x509 -noout -issuer -enddate
```

Expected in the payload: `iss` = `sub` = entity ID, `jwks` with the expected
key IDs, `metadata.federation_entity` with the endpoint URLs and
organisation data. `/resolve` returning `200` is the end-to-end test of a
trust chain.

## 6. Key rotation

Automatic rotation is **disabled** (Lighthouse default). TA key rotation must
be coordinated with all federation members (OpenID Federation 1.0 §11.2):
publish the new key, keep signing with the old one long enough for members to
pick it up, switch, remove the old key later. Lighthouse can automate this
(`/api/v1/admin/kms/rotation`, `key_announcement_lead_time`), but enable it
only after a supervised test on dev with all member AAIs.

Subordinate key rotation (an AAI changes its keys): see
[ADMIN_API.md — Subordinate key rotation](ADMIN_API.md#subordinate-key-rotation).

## 7. Operations and maintenance

```bash
cd /opt/lighthouse-ta
docker compose ps
docker compose logs -f lighthouse          # or caddy / postgres
docker compose restart lighthouse
```

Containers use `restart: unless-stopped` and Docker is enabled at boot, so the
stack comes back after a reboot.

**Upgrade Lighthouse:** change `lighthouse_image` in
`roles/lighthouse/defaults/main.yml`, read the upstream changelog and
migration notes, deploy to dev, then prod. Never use rolling tags (`main`,
`latest`).

**Backups:**

| What | How | Frequency |
|---|---|---|
| Database (incl. TA keys) | `docker exec ta-postgres pg_dump -U lighthouse -d lighthouse -Fc > lighthouse-$(date +%F).pgdump` — store encrypted off-host | Daily + before every change |
| `caddy/data` (TLS cert, ACME account) | tar | Weekly (certificates renew automatically) |
| `.env`, config files | Rendered by Ansible from the repo + vault | — |

## 8. Hardening checklist

- [ ] SSH key-only (`PasswordAuthentication no`). Brute-force attempts are
      constant (dev: ~1–1.5k/day) but cannot succeed; fail2ban is
      deliberately not used
- [ ] Firewall: only 22, 80, 443 inbound
- [ ] Docker daemon not exposed over TCP
- [ ] Ports 7672 / 7673 bound to `127.0.0.1` (default)
- [ ] Caddy blocks `/enroll` and `/api/v1/admin*`, sends HSTS (default)
- [ ] `vault_admin_password` strong and only in the vault
- [ ] Encrypted, off-host DB backups
- [ ] Disk usage monitoring and alerting
- [ ] Regular deploys to pick up patched base images

## 9. Troubleshooting

### Public endpoints return 502

Lighthouse is down: `docker compose ps`, `docker compose logs --tail 50 lighthouse`.

| Log message | Cause / fix |
|---|---|
| `the database system is in recovery mode` | PostgreSQL is crash-looping — `docker logs ta-postgres` |
| `PANIC: … No space left on device` (postgres) | Disk full. Free space (`df -h /`, `du -xh --max-depth=1 /var`), then `docker start ta-postgres ta-lighthouse` |
| `no existing signing key` | TA keys missing from the DB — **do not bootstrap**; restore the DB backup |

Incident 2026-11 (dev): unrotated debug logs (21 GB) filled the disk,
PostgreSQL crash-looped and the TA was down ~2.5 weeks unnoticed; `logrotate`
was not installed either. Hence the log limits and the disk monitoring item.

### Deploy fails at the key guard

Exactly what it is for: the DB has no TA keys although the TA exists (or has
keys although `lighthouse_bootstrap=true`). Restore the DB; never "fix" it by
bootstrapping an existing TA.

### Deploy fails in the verify step

| Check | Usual cause |
|---|---|
| Entity Configuration `iss`/`sub` | Wrong `lighthouse_entity_id` in the inventory — fix it and redeploy (Lighthouse reads `config.yaml` only at startup; the role restarts it on change) |
| Expected key IDs | The DB holds other keys than distributed to the members — wrong DB restored? Do not update `lighthouse_expected_kids` without understanding why |
| `/resolve` for an entity | See below |

### `/resolve` returns 404 `invalid_trust_chain` for one entity

Usually the entity rotated its keys — compare the key IDs in
`$BASE/fetch?sub=<entity>` with the entity's own
`/.well-known/openid-federation`, then follow
[ADMIN_API.md — Subordinate key rotation](ADMIN_API.md#subordinate-key-rotation).
Also check that the entity's `authority_hints` contain this TA.

### Caddy cannot obtain a certificate

Port 80 not reachable or DNS not pointing to the VM:
`dig +short <host>`, `sudo ss -tlnp | grep ':80'`.

### `/enroll` returns 403

By design on 443 — use the tunnel to port 7672 ([ADMIN_API.md §5](ADMIN_API.md#enroll-recommended)).
