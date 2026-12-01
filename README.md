# lighthouse-ri-scale

Ansible deployment of a [Lighthouse](https://github.com/go-oidfed/lighthouse)
**OpenID Federation Trust Anchor** for the RI / e-Infra AAI federation.
One role, one playbook, per-environment inventories — dev and prod are
deployed by exactly the same code.

| Environment | Entity ID |
|---|---|
| dev | `https://trust-anchor.dep.dev.rciam.grnet.gr` |
| prod | _to be defined_ (`ansible/inventories/prod`) |

## Stack

| Component | Version | Role |
|---|---|---|
| Lighthouse | `0.24.0` (pinned) | Trust Anchor: Entity Configuration, subordinate statements, resolver |
| PostgreSQL | `16-alpine` | All state, including the TA signing keys |
| Caddy | `2-alpine` | TLS (Let's Encrypt), reverse proxy |
| Docker Compose, Ansible | — | Runtime, deployment |

```
Internet :443 ─► Caddy ─► Lighthouse :7672 ─► PostgreSQL
                          Admin API 127.0.0.1:7673 (SSH tunnel)
```

## Repository layout

```
ansible/
  deploy.yml                  # the playbook, for every environment
  requirements.yml            # Ansible collections
  inventories/
    vault.yml.example         # structure of each environment's vault
    <env>/hosts.ini
    <env>/group_vars/trust_anchors/vars.yml    # environment-specific values only
    <env>/group_vars/trust_anchors/vault.yml   # Ansible Vault (gitignored)
  roles/lighthouse/
    defaults/main.yml         # shared settings — single source of truth
    tasks/  templates/  handlers/
```

## Quick start

```bash
ansible-galaxy collection install -r ansible/requirements.yml
ansible-playbook -i ansible/inventories/dev/hosts.ini ansible/deploy.yml \
  -u YOUR_SSH_USER --vault-password-file ~/.vault_pass
```

First time, new environment or brand-new TA: see [setup.md §2](setup.md#2-deployment).

## Documentation

| Document | Contents |
|---|---|
| [setup.md](setup.md) | Architecture, deployment, signing keys, secrets, verification, operations, troubleshooting |
| [ADMIN_API.md](ADMIN_API.md) | Admin API and `/enroll`: users, enrolling subordinates, subordinate key updates, metadata, lifetimes |

## Upstream references

| Resource | URL |
|---|---|
| Lighthouse GitHub | <https://github.com/go-oidfed/lighthouse> |
| Documentation | <https://go-oidfed.github.io/lighthouse/> |
| Configuration reference | <https://go-oidfed.github.io/lighthouse/config/> |
| Endpoints reference | <https://go-oidfed.github.io/lighthouse/config/endpoints/> |
| Migration to 0.22 (config moved to the DB) | <https://go-oidfed.github.io/lighthouse/migration/0.22/> |
| Docker Hub image | <https://hub.docker.com/r/oidfed/lighthouse> |
| OpenID Federation 1.0 | <https://openid.net/specs/openid-federation-1_0.html> |
