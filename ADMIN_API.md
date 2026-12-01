# Lighthouse Admin API Runbook

> **Lighthouse version:** 0.24.x
> **Base URL (via SSH tunnel):** `http://localhost:7673/api/v1/admin`
> **Swagger UI:** `http://localhost:7673/api/v1/admin/docs`

The Admin API manages everything in the database: users, subordinates and
their keys, Entity Configuration metadata, lifetimes, signing settings,
statistics. Deployment, verification and troubleshooting: [setup.md](setup.md).

> **Owned by Ansible — do not edit via the API:** federation endpoints
> (`/federation-endpoints`) and trust anchors (`/trust-anchors`). Change the
> role variables (`lighthouse_endpoint_paths`, `lighthouse_resolve_*`) and
> redeploy; manual changes are overwritten.

> **0.24 semantics:** `PUT` is a **full replacement** (omitted optional fields
> are reset). Use `PATCH` for partial updates.

## Contents

1. [Access — SSH tunnel](#1-access--ssh-tunnel)
2. [Swagger UI](#2-swagger-ui)
3. [Credentials and users](#3-credentials-and-users)
4. [Subordinates](#4-subordinates)
5. [Enrolling a subordinate](#5-enrolling-a-subordinate)
6. [Entity Configuration and lifetimes](#6-entity-configuration-and-lifetimes)

---

## 1. Access — SSH tunnel

Port 7673 is bound to the VM's loopback interface and additionally blocked by
Caddy on 443. Open a tunnel and keep it open for the session:

```bash
ssh -L 7673:localhost:7673 YOUR_USER@trust-anchor.dep.dev.rciam.grnet.gr
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:7673/api/v1/admin/docs   # 200
```

With an `~/.ssh/config` entry:

```
Host trust-anchor
    HostName trust-anchor.dep.dev.rciam.grnet.gr
    User YOUR_USER
    IdentityFile ~/.ssh/trust_anchor_ed25519
```

this shortens to `ssh -L 7673:localhost:7673 trust-anchor`.

## 2. Swagger UI

With the tunnel open, browse to <http://localhost:7673/api/v1/admin/docs>,
click **Authorize** (top right), enter the admin credentials, and explore or
call any endpoint interactively. It is the authoritative list of endpoints and
request bodies for the running version.

## 3. Credentials and users

The admin user (`admin`) and its password are managed by Ansible
(`vault_admin_password`): created on a fresh database, verified on every
deploy.

```bash
CREDS="admin:$(ansible-vault view ansible/inventories/dev/group_vars/trust_anchors/vault.yml \
  | sed -n 's/^vault_admin_password: "\(.*\)"$/\1/p')"
A=http://localhost:7673/api/v1/admin

curl -s -u "$CREDS" $A/users | python3 -m json.tool                       # list
curl -s -u "$CREDS" -X POST $A/users -H 'Content-Type: application/json' \
  -d '{"username":"admin2","password":"another-strong-password"}'          # create
curl -s -u "$CREDS" -X PUT $A/users/admin2 -H 'Content-Type: application/json' \
  -d '{"password":"new-strong-password"}'                                   # change password
curl -s -u "$CREDS" -X DELETE $A/users/admin2                              # delete
```

Changing the password of `admin` itself: update `vault_admin_password` in
the vault at the same time, otherwise the next deploy fails its credential
check.

## 4. Subordinates

Paths use the numeric subordinate **`id`** from the list.

```bash
curl -s -u "$CREDS" $A/subordinates | python3 -m json.tool      # id, entity_id, status
curl -s -u "$CREDS" $A/subordinates/1                           # one subordinate
curl -s -u "$CREDS" $A/subordinates/1/jwks                      # its stored keys
curl -s -u "$CREDS" $A/subordinates/1/statement                 # the statement the TA signs

curl -s -u "$CREDS" -X PATCH $A/subordinates/1 -H 'Content-Type: application/json' \
  -d '{"status":"active"}'                                      # partial update
curl -s -u "$CREDS" -X DELETE $A/subordinates/1                 # remove
```

### Subordinate key rotation

If a subordinate rotated its federation keys, `/resolve` fails with
`invalid_trust_chain` because the TA still vouches for the old keys. After
confirming the rotation with the entity's operators, replace the stored JWKS
with the keys from its current Entity Configuration:

```bash
E=https://aai-dev.egi.eu/auth/realms/egi; ID=1
JWKS=$(curl -s "$E/.well-known/openid-federation" | python3 -c 'import sys,json,base64
t=sys.stdin.read().split(".")[1]; p=json.loads(base64.urlsafe_b64decode(t+"="*(-len(t)%4)))
assert p["iss"]==p["sub"]; print(json.dumps({"keys":p["jwks"]["keys"]}))')
curl -s -u "$CREDS" -X PUT $A/subordinates/$ID/jwks -H 'Content-Type: application/json' --data "$JWKS"
```

To make future rotations automatic, enable periodic refreshing (works when
the new Entity Configuration is signed with a key the TA still has):

```bash
curl -s -u "$CREDS" -X PATCH $A/subordinates/1 -H 'Content-Type: application/json' \
  -d '{"enable_jwks_update": true, "jwks_poll_interval": 3600}'
```

## 5. Enrolling a subordinate

| Method | Interface | Fetches the entity's keys? | Use for |
|---|---|---|---|
| **`/enroll`** | `GET /enroll?sub=…`, port 7672 (tunnel) | **Yes** — fetches and verifies the Entity Configuration | Enrolling a live entity (recommended) |
| **`/enroll-request`** | `GET /enroll-request?sub=…`, public | Yes | Self-service; stays `pending` until approved |
| **Admin API** | `POST $A/subordinates` | **No** — you supply `jwks` | When the entity cannot be fetched |

### `/enroll` (recommended)

Blocked by Caddy on 443; no authentication — access is the SSH tunnel to the
main port:

```bash
ssh -L 7672:localhost:7672 trust-anchor
curl -i "http://localhost:7672/enroll?sub=https://some-idp.example.org"   # 201 Created
```

### Approve an `/enroll-request`

```bash
curl -s -u "$CREDS" $A/subordinates | python3 -m json.tool     # find the pending id
curl -s -u "$CREDS" -X PATCH $A/subordinates/<id> -H 'Content-Type: application/json' \
  -d '{"status":"active"}'
```

### Admin API

The default status `active` requires keys (`status cannot be active without
keys` otherwise); `POST` is not idempotent (`409` if it exists):

```bash
curl -s -u "$CREDS" -X POST $A/subordinates -H 'Content-Type: application/json' \
  -d '{"entity_id":"https://some-idp.example.org","jwks":{"keys":[ ... ]}}'
```

After enrolling, add the entity to `lighthouse_expected_resolvable` in the
environment's `vars.yml` so every deploy checks it resolves.

## 6. Entity Configuration and lifetimes

```bash
# federation_entity metadata (organization_name, contacts, …)
curl -s -u "$CREDS" $A/entity-configuration/metadata/federation_entity
curl -s -u "$CREDS" -X PUT $A/entity-configuration/metadata/federation_entity \
  -H 'Content-Type: application/json' \
  -d '{"organization_name":"GRNET – Greek Research and Technology Network","contacts":["aai-support@grnet.gr"]}'

# Lifetimes (seconds or duration strings)
curl -s -u "$CREDS" $A/entity-configuration/lifetime          # Entity Configuration JWT
curl -s -u "$CREDS" -X PUT $A/entity-configuration/lifetime -H 'Content-Type: application/json' -d '"24h"'
curl -s -u "$CREDS" $A/subordinates/lifetime                  # subordinate statements
curl -s -u "$CREDS" -X PUT $A/subordinates/lifetime -H 'Content-Type: application/json' -d '"7d"'

# Signing / keys (read-only checks)
curl -s -u "$CREDS" $A/kms
curl -s -u "$CREDS" $A/kms/rotation
curl -s -u "$CREDS" $A/entity-configuration/jwks
```

Automatic TA key rotation is **off** — see
[setup.md §6](setup.md#6-key-rotation) before changing anything under `/kms`.
