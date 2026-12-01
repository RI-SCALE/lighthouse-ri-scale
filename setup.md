# Lighthouse Trust Anchor — Operations Guide

> **Stack:** Lighthouse 0.24.0 + PostgreSQL 16 + Caddy 2, Docker Compose, deployed by Ansible
> **Deployment and repository layout:** see [README.md](README.md)
> **Admin API runbook:** see [ADMIN_API.md](ADMIN_API.md)

## Contents

1. [Architecture](#1-architecture)
2. [Deployment](#2-deployment)
3. [Signing keys](#3-signing-keys)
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

- Only Caddy is exposed. Lighthouse ports are published on loopback only.
- **All state is in PostgreSQL** (volume `lighthouse-ta_postgres_data`):
  subordinates and their JWKS, federation endpoints, trust anchors, metadata,
  lifetimes, admin users, statistics **and the TA private keys** (`kms: db`).
- `config.yaml` holds only process settings and is rendered by Ansible.
- Every container's log is rotated (50 MB × 5).
- Host logs are bounded by the role: `logrotate` installed, systemd journal
  capped (`host_journald_max_use`, 500M), UFW packet logging off
  (`host_ufw_logging`).

## 2. Deployment

Always through Ansible — the same playbook for every environment:

```bash
ansible-playbook -i ansible/inventories/<env>/hosts.ini ansible/deploy.yml \
  -u YOUR_SSH_USER --vault-password-file ~/.vault_pass
```

Environment differences live only in `ansible/inventories/<env>/`. Never edit
files on the host by hand — the next run overwrites them.

Network requirements: inbound 22 (SSH), 80 (ACME HTTP-01, must be reachable
before the first deploy), 443 (federation endpoints). DNS of the entity ID
must point to the VM.

## 3. Signing keys

| | |
|---|---|
| Where | PostgreSQL table `private_keys_federation` (private), `public_keys_federation` (public) |
| Algorithm | ES256 |
| Generated | Once, on the bootstrap deploy of a new TA (`-e lighthouse_bootstrap=true`) |
| Protected by | The role's **key guard**: an existing TA refuses to start without keys in the DB; `auto_generate_keys` is `false` |
| Asserted | `lighthouse_expected_kids` — every deploy checks the published key IDs |

Consequences:

- **Every database backup contains the TA private keys** — store dumps
  encrypted, restrict access, never share them.
- Losing the database without a backup means losing the TA identity: all
  members would have to be reconfigured with new keys.

## 4. Distributing the TA public keys

Federation members configure the TA's public keys out of band:

```bash
curl -s https://trust-anchor.dep.dev.rciam.grnet.gr/.well-known/openid-federation | python3 -c '
import sys, json, base64
p = sys.stdin.read().strip().split(".")[1]; p += "=" * (-len(p) % 4)
print(json.dumps(json.loads(base64.urlsafe_b64decode(p))["jwks"], indent=2))' | tee ta-public-jwks.json
```

Members should trust **all** keys in the set (current and next key).

## 5. Verification

Every Ansible run ends with these checks. Manually:

```bash
BASE=https://trust-anchor.dep.dev.rciam.grnet.gr
curl -s -o /dev/null -w 'EC %{http_code}\n' "$BASE/.well-known/openid-federation"
curl -s "$BASE/list"; echo
for e in $(curl -s "$BASE/list" | python3 -c 'import sys,json; print(" ".join(json.load(sys.stdin)))'); do
  printf '%-50s resolve %s\n' "$e" "$(curl -s -o /dev/null -w '%{http_code}' "$BASE/resolve?sub=$e&trust_anchor=$BASE")"
done
echo | openssl s_client -connect trust-anchor.dep.dev.rciam.grnet.gr:443 \
  -servername trust-anchor.dep.dev.rciam.grnet.gr 2>/dev/null | openssl x509 -noout -issuer -enddate
```

## 6. Key rotation

Automatic rotation is **disabled** (Lighthouse default). TA key rotation must
be coordinated with all federation members (OpenID Federation 1.0 §11.2):
publish the new key, keep signing with the old key long enough for members to
pick it up, switch, and remove the old key later. Lighthouse can automate this
(`/api/v1/admin/kms/rotation`, `key_announcement_lead_time`), but only enable
it after a supervised test on dev with all member AAIs.

Subordinate key rotation (an AAI changes its keys) is handled per subordinate
— see [ADMIN_API.md §3](ADMIN_API.md#subordinate-key-rotation).

## 7. Operations and maintenance

```bash
cd /opt/lighthouse-ta
docker compose ps
docker compose logs -f lighthouse          # or caddy / postgres
docker compose restart lighthouse
```

**Upgrade Lighthouse:** change `lighthouse_image` in
`ansible/roles/lighthouse/defaults/main.yml`, read the upstream changelog and
migration notes, deploy to dev, then prod.

**Backups:**

| What | How | Frequency |
|---|---|---|
| Database (incl. TA keys) | `docker exec ta-postgres pg_dump -U lighthouse -d lighthouse -Fc > lighthouse-$(date +%F).pgdump` — store encrypted off-host | Daily + before every change |
| `/opt/lighthouse-ta` (`.env`, Caddy data) | tar | After changes |

**Disk:** container logs, `/var/log` (logrotate, weekly × 4) and the journal
(500M) are bounded by the role. Still monitor `df -h /`.

## 8. Hardening checklist

- [ ] SSH: key-only authentication (`PasswordAuthentication no`). Brute-force
      attempts are constant (dev: ~1–1.5k/day) but cannot succeed with
      key-only auth; fail2ban is deliberately not used
- [ ] Firewall: only 22, 80, 443 inbound
- [ ] Docker daemon not exposed over TCP
- [ ] Ports 7672 / 7673 bound to `127.0.0.1` (default)
- [ ] Caddy blocks `/enroll` and `/api/v1/admin*` (default)
- [ ] `vault_admin_password` strong and only in the vault / secrets manager
- [ ] Encrypted, off-host DB backups (they contain the TA private keys)
- [ ] Disk usage monitoring and alerting
- [ ] Regular `docker compose pull` of patched base images via a deploy

## 9. Troubleshooting

### Public endpoints return 502

Lighthouse is down. `docker compose ps` and `docker compose logs --tail 50 lighthouse`.

| Log message | Cause / fix |
|---|---|
| `the database system is in recovery mode` | PostgreSQL is crash-looping — check `docker logs ta-postgres` |
| `PANIC: … No space left on device` (postgres) | Disk full. Free space (`df -h /`, `du -xh --max-depth=1 /var`), then `docker start ta-postgres ta-lighthouse` |
| `Refusing to start` / `no existing signing key` | TA keys missing from the DB — **do not bootstrap**; restore the DB backup |

Incident 2026-11 (dev): unrotated debug logs (21 GB) filled the disk,
PostgreSQL crash-looped, Lighthouse restarted 37k times; the TA was down
~2.5 weeks unnoticed. `logrotate` was not installed either (`/var/log` had
grown to 3.9 GB). Fixed by Docker log rotation, `info` logging, logrotate +
journal cap in the role, and is the reason for the disk monitoring item above.

### `/resolve` returns 404 `invalid_trust_chain` for one entity

Usually the entity rotated its keys — compare the kids in
`$BASE/fetch?sub=<entity>` with the entity's own
`/.well-known/openid-federation`, then follow
[ADMIN_API.md §3](ADMIN_API.md#subordinate-key-rotation).
Also check the entity's `authority_hints` contain this TA.

### Deploy fails at the key guard

Exactly what it is for: the DB has no TA keys although the TA exists (or
keys although `lighthouse_bootstrap=true`). Restore the DB; never "fix" it by
bootstrapping an existing TA.

### Caddy cannot obtain a certificate

Port 80 not reachable or DNS not pointing to the VM:
`dig +short <host>` and `ss -tlnp | grep ':80'`.

### `/enroll` returns 403

By design on 443 — use an SSH tunnel to port 7672 (ADMIN_API.md §6).
