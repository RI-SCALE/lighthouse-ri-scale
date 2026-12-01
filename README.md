# lighthouse-ri-scale

Ansible-based deployment of a [Lighthouse](https://github.com/go-oidfed/lighthouse)
**OpenID Federation Trust Anchor** for the RI / e-Infra AAI federation.
One role, one playbook, per-environment inventories — dev and prod are deployed
by exactly the same code.

| Environment | Entity ID |
|---|---|
| dev | `https://trust-anchor.dep.dev.rciam.grnet.gr` |
| prod | _to be defined_ (`ansible/inventories/prod`) |

> Upgrading an existing 0.20.x TA? See [MIGRATION-0.24.md](MIGRATION-0.24.md) (one-off).

---

## Stack

| Component | Version | Role |
|---|---|---|
| [Lighthouse](https://github.com/go-oidfed/lighthouse) | `0.24.0` (pinned) | OpenID Federation engine — Trust Anchor, statement signer, resolver |
| [PostgreSQL](https://www.postgresql.org/) | `16-alpine` | All state: subordinates, endpoints, trust anchors, **TA signing keys** (`kms: db`), statistics |
| [Caddy](https://caddyserver.com/) | `2-alpine` | TLS termination, automatic Let's Encrypt, reverse proxy |
| Docker Compose | plugin | Container orchestration (logs rotated 50 MB × 5) |
| Ansible | core ≥ 2.15 | Automated, idempotent deployment |

---

## Architecture

```
Internet  :443
    │
    ▼
  Caddy  (TLS, Let's Encrypt)          /enroll, /api/v1/admin/*  → 403
    │  :7672
    ▼
  Lighthouse 0.24.0  ──────────────►  PostgreSQL 16
    127.0.0.1:7673 Admin API            subordinates, endpoints, trust anchors,
    (SSH tunnel only)                   TA private + public keys, stats
```

Since Lighthouse 0.22 almost all configuration lives **in the database**.
`config.yaml` only holds process settings (entity ID, ports, logging, KMS,
storage driver). Federation endpoints and trust anchors are seeded into the DB
by Ansible from `endpoints-seed.yaml` (Ansible owns them); subordinates,
metadata and lifetimes are managed with the [Admin API](ADMIN_API.md).

---

## Repository layout

```
ansible/
  deploy.yml                         # THE playbook (all environments)
  requirements.yml                   # Ansible collections
  inventories/
    vault.yml.example                # structure of each environment's vault
    dev/hosts.ini                    # dev host
    dev/group_vars/trust_anchors/
      vars.yml                       # dev-only values (entity_id, expected kids, AAIs to check)
      vault.yml                      # Ansible Vault (gitignored)
    prod/...                         # same structure for prod
  roles/lighthouse/
    defaults/main.yml                # shared defaults — single source of truth
    tasks/                           # host, files, stack (key guard + seed), admin_user, verify
    templates/                       # config.yaml, endpoints-seed.yaml, docker-compose.yml, Caddyfile, .env
    handlers/main.yml
  migrate-0.24.yml, migrate-0.24/, rollback-0.24.yml   # ONE-OFF 0.20 → 0.24 migration
```

Only environment-specific values belong in `inventories/<env>/`; everything
else is a role default, so dev and prod cannot drift apart.

---

## Prerequisites

| Where | Requirement |
|---|---|
| Control node | `ansible-core` ≥ 2.15 and `ansible-galaxy collection install -r ansible/requirements.yml` (with ansible-core 2.15/2.16 use `community.docker` 4.x) |
| Control node | SSH key with `sudo` on the target VM (ssh-agent if passphrase-protected) |
| Target VM | Debian 12 x86_64, ports 22 / 80 / 443 open, DNS pointing to it |

Docker is installed by the playbook.

---

## Deploy

```bash
# 1. Vault (once per environment)
cp ansible/inventories/vault.yml.example ansible/inventories/<env>/group_vars/trust_anchors/vault.yml
#    set vault_postgres_password and vault_admin_password, then:
ansible-vault encrypt ansible/inventories/<env>/group_vars/trust_anchors/vault.yml

# 2. Environment values: ansible/inventories/<env>/hosts.ini and group_vars/trust_anchors/vars.yml

# 3. Deploy (idempotent — safe to re-run)
ansible-playbook -i ansible/inventories/<env>/hosts.ini ansible/deploy.yml \
  -u YOUR_SSH_USER --vault-password-file ~/.vault_pass
```

What a run does: installs Docker and bounds host logs (logrotate, journal
cap, UFW logging off), renders the files, starts PostgreSQL,
runs the **key guard**, seeds endpoints/trust anchors, converges the stack,
verifies the Admin API credentials and finally checks the public Entity
Configuration (iss/sub, expected key IDs), `/list` and `/resolve` for every
entity in `lighthouse_expected_resolvable`.

### Brand-new Trust Anchor (first deploy only)

```bash
ansible-playbook ... ansible/deploy.yml -e lighthouse_bootstrap=true
```

Lighthouse generates the TA keys in the DB and the role creates the first
Admin API user from the vault. Afterwards record the published key IDs in
`lighthouse_expected_kids` and **never pass `lighthouse_bootstrap` again**.

### Key guard

With `kms: db` the TA's private keys live in PostgreSQL. Every deploy checks
the key table before starting Lighthouse: an existing TA (default) must have
keys, a bootstrap must start from an empty table. A lost or wrong database
can therefore never silently create a new TA identity.

---

## Admin API

Port `7673`, bound to loopback and blocked by Caddy — use an SSH tunnel:

```bash
ssh -L 7673:localhost:7673 YOUR_USER@<ta-host>
# Swagger UI: http://localhost:7673/api/v1/admin/docs
curl -s -u "admin:PASSWORD" http://localhost:7673/api/v1/admin/subordinates | python3 -m json.tool
```

Enrol a live entity (auto-fetches its keys) through a tunnel to port 7672:

```bash
ssh -L 7672:localhost:7672 YOUR_USER@<ta-host>
curl -i "http://localhost:7672/enroll?sub=https://some-idp.example.org"
```

Full runbook: [ADMIN_API.md](ADMIN_API.md). Note: since 0.24 `PUT` is a full
replacement — use `PATCH` for partial updates.

---

## Federation endpoints (public)

| Endpoint | Description |
|---|---|
| `/.well-known/openid-federation` | Signed Entity Configuration JWT |
| `/list` | Enrolled subordinate entity identifiers |
| `/fetch?sub=<entity_id>` | Signed subordinate statement |
| `/resolve?sub=<entity_id>&trust_anchor=<ta>` | Trust chain resolution |
| `/enroll-request?sub=<entity_id>` | Self-service enrolment request (stays `pending`) |

---

## Secrets

| Secret | Location |
|---|---|
| PostgreSQL password | `vault_postgres_password` (per-env vault) |
| Admin API password | `vault_admin_password` (per-env vault) |
| **TA private keys** | PostgreSQL `private_keys_federation` → **every DB backup contains them** |
| TLS key | Caddy, `/opt/lighthouse-ta/caddy/data` |

---

## Upstream references

| Resource | URL |
|---|---|
| Lighthouse GitHub | <https://github.com/go-oidfed/lighthouse> |
| Documentation | <https://go-oidfed.github.io/lighthouse/> |
| Configuration reference | <https://go-oidfed.github.io/lighthouse/config/> |
| Migration to 0.22 | <https://go-oidfed.github.io/lighthouse/migration/0.22/> |
| OpenID Federation 1.0 | <https://openid.net/specs/openid-federation-1_0.html> |
