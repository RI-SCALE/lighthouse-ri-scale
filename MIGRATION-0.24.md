# Migration runbook: Lighthouse 0.20.x → 0.24 (one-off)

> **Temporary document.** Delete it together with `ansible/migrate-0.24.yml`,
> `ansible/migrate-0.24/` and `ansible/rollback-0.24.yml` once every existing
> Trust Anchor has been migrated. New TAs (e.g. prod) never need this — they
> are deployed directly with `ansible/deploy.yml`.

## What changes

| | 0.20.x (before) | 0.24 (after) |
|---|---|---|
| Image | `oidfed/lighthouse:0.20.3` | `oidfed/lighthouse:0.24.0` |
| TA private keys | PEM files in `lighthouse/data/signing/<kid>.pem` (`kms: filesystem`) | PostgreSQL table `private_keys_federation` (`kms: db`) |
| Federation endpoints, trust anchors | `endpoints:` section in `config.yaml` | DB tables `federation_endpoints`, `trust_anchors` — seeded by Ansible (`lhmigrate config2db`) |
| Logging | debug + SQL debug, unbounded Docker logs | `info`, Docker logs rotated 50 MB × 5 |
| Admin API | `PUT` = partial update | `PUT` = full replacement, `PATCH` = partial update |

Unchanged: entity ID, **TA key IDs and keys**, subordinates and their JWKS,
metadata, lifetimes, admin users, Caddy/TLS, public endpoint URLs.

## Phases

Run from the control node (WSL). All phases use the same `migration_id`
(default: `<UTC date>-lh024`); artefacts go to `~/lighthouse-backups/<migration_id>/`.

```bash
export SSH_AUTH_SOCK=~/.ssh/agent.sock    # ssh-agent with the TA key loaded
export ANSIBLE_COLLECTIONS_PATH=~/.ansible/lh-collections:/usr/lib/python3/dist-packages  # only if ansible-core < 2.17
P="ansible-playbook -i ansible/inventories/dev/hosts.ini ansible/migrate-0.24.yml \
     -u <ssh-user> --vault-password-file ~/.vault_pass"
```

| # | Command | Changes the host? | What it does / stops on |
|---|---|---|---|
| 1 | `$P --tags preflight` | No | Snapshot (EC kids, `/list`, subordinates + JWKS, `/resolve`, DB counts) → `baseline.json`. Stops if the image is not 0.20.x, a `<kid>.pem` is missing, or an entity does not resolve. |
| 2 | `$P --tags backup` | Writes `/var/backups/lighthouse-ta/<id>/` | `pg_dump -Fc` (validated with `pg_restore --list`) + tarball of `/opt/lighthouse-ta`, fetched to the control node with checksum validation. |
| 3 | `$P --tags migrate` | **Yes** (downtime ~1–2 min) | Refuses without baseline + backups. Stops Lighthouse, stages only `<kid>.pem`, `lhmigrate pem-to-db`, asserts DB kids == TA kids, then runs the standard `lighthouse` role (0.24 config, key guard, endpoint seed, start, admin check, post-checks). |
| 4 | `$P --tags compare` | No | New snapshot → `post.json`; asserts identical iss, kids, `/list`, subordinates (status + JWKS kids), no `/resolve` regressions, unchanged `federation_entity` metadata, DB counts. |

### If `migrate` fails after "Assert DB private keys == published TA kids"

The keys are already in the DB — do **not** re-run `--tags migrate`
(it would import them again). Fix the cause and resume with the standard
role, then run phase 4:

```bash
ansible-playbook -i ansible/inventories/dev/hosts.ini ansible/deploy.yml \
  -u <ssh-user> --vault-password-file ~/.vault_pass
$P --tags compare
```

## Rollback

```bash
ansible-playbook -i ansible/inventories/dev/hosts.ini ansible/rollback-0.24.yml \
  -u <ssh-user> --vault-password-file ~/.vault_pass \
  -e migration_id=<id> -e rollback_confirm=yes
```

Drops and restores the database from the phase-2 dump, restores the whole
deployment directory (0.20.x compose/config, `.env`, PEM keys), starts the
stack and asserts the baseline image, kids and `/list`. Anything written after
the backup (e.g. new enrolments) is lost.

## Rehearsal result (2026-12-01, local Docker, real dev data)

0.20.3 vs 0.24.0 on the same restored database: identical Entity Configuration
(iss/sub, kids, signing kid, lifetime, all `federation_entity` metadata),
`/list`, every `/fetch` statement, subordinates + JWKS, users. EC and
subordinate statements signed by 0.24 verify against the distributed TA JWKS.
`config2db`: 6 created → re-run 6 skipped → `--force` 6 updated.

## Dev result (2026-12-01, `migration_id` 20261201-lh024)

Migrated 0.20.3 → 0.24.0; compare phase passed (identical identity, kids,
`/list`, subordinates, metadata; 3/3 resolve). Downtime ~4 min — the first
run stopped at the key guard (type bug, fixed) and was resumed via
`deploy.yml` as described above.

## After a successful migration

- Keep `~/lighthouse-backups/<migration_id>/` (contains the TA private keys —
  store encrypted, e.g. in the team secrets manager).
- The PEM files remain in `/opt/lighthouse-ta/lighthouse/data/signing/` as an
  extra copy; Lighthouse no longer reads them. Remove them only after the
  backups are safely stored.
- DB backups now contain the TA private keys (`kms: db`) — treat every
  `pg_dump` as secret material.
