# Lighthouse Admin API Runbook

> **Lighthouse version:** 0.24.x
> **Admin API base URL (via SSH tunnel):** `http://localhost:7673/api/v1/admin`
> **Interactive docs (Swagger UI):** `http://localhost:7673/api/v1/admin/docs`

The Admin API is the management interface for everything that lives in the
database: users, subordinates and their keys, entity configuration metadata,
lifetimes, signing settings, statistics.

> **Owned by Ansible — do not edit via the API:** federation endpoints
> (`/federation-endpoints`) and trust anchors (`/trust-anchors`). They are
> seeded from `ansible/roles/lighthouse/templates/endpoints-seed.yaml.j2`;
> manual changes are overwritten when the seed changes. Change the role
> variables (`lighthouse_endpoint_paths`, `lighthouse_resolve_*`) instead.

> **0.24 semantics:** `PUT` is a **full replacement** (omitted optional fields
> are reset). Use `PATCH` for partial updates.

---

## 1. Access — SSH tunnel

Port 7673 is bound to the VM's loopback interface and blocked by Caddy on 443.

```bash
ssh -L 7673:localhost:7673 YOUR_USER@trust-anchor.dep.dev.rciam.grnet.gr
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:7673/api/v1/admin/docs   # 200
```

With an `~/.ssh/config` entry (`Host trust-anchor …`) this shortens to
`ssh -L 7673:localhost:7673 trust-anchor`.

## 2. Credentials

The admin user (`admin`) and its password are managed by Ansible:
`vault_admin_password` in the environment's vault. On a fresh database the
role creates the user; on every deploy it verifies the password is accepted.

```bash
CREDS="admin:$(ansible-vault view ansible/inventories/dev/group_vars/trust_anchors/vault.yml \
  | sed -n 's/^vault_admin_password: "\(.*\)"$/\1/p')"
A=http://localhost:7673/api/v1/admin
```

Users: `GET/POST $A/users`, `PUT $A/users/{username}` (password change — update
the vault too), `DELETE $A/users/{username}`.

## 3. Subordinates

Subordinate paths use the **numeric `id`** from the list.

```bash
# List (id, entity_id, status)
curl -s -u "$CREDS" $A/subordinates | python3 -m json.tool

# Inspect one / its stored JWKS / the statement the TA would sign
curl -s -u "$CREDS" $A/subordinates/1
curl -s -u "$CREDS" $A/subordinates/1/jwks
curl -s -u "$CREDS" $A/subordinates/1/statement

# Partial update (e.g. status)
curl -s -u "$CREDS" -X PATCH $A/subordinates/1 -H 'Content-Type: application/json' \
  -d '{"status":"active"}'

# Remove
curl -s -u "$CREDS" -X DELETE $A/subordinates/1
```

### Enrol a new subordinate

Preferred: `/enroll` on port 7672 (fetches and verifies the entity's
Entity Configuration and keys) — see §6.

Via the Admin API you must supply the JWKS yourself (default status `active`
requires keys; `POST` is not idempotent — `409` if it exists):

```bash
curl -s -u "$CREDS" -X POST $A/subordinates -H 'Content-Type: application/json' \
  -d '{"entity_id":"https://some-idp.example.org","jwks":{"keys":[ ... ]}}'
```

Pending self-service requests (`/enroll-request`) appear with status
`pending`; approve with `PATCH … {"status":"active"}`.

### Subordinate key rotation

If a subordinate rotated its federation keys, `/resolve` fails with
`invalid_trust_chain` because the TA still vouches for the old keys.
Replace the stored JWKS with the keys from the entity's current
Entity Configuration (confirm the rotation with the entity's operators):

```bash
E=https://aai-dev.egi.eu/auth/realms/egi; ID=1
JWKS=$(curl -s "$E/.well-known/openid-federation" | python3 -c 'import sys,json,base64
t=sys.stdin.read().split(".")[1]; p=json.loads(base64.urlsafe_b64decode(t+"="*(-len(t)%4)))
assert p["iss"]==p["sub"]; print(json.dumps({"keys":p["jwks"]["keys"]}))')
curl -s -u "$CREDS" -X PUT $A/subordinates/$ID/jwks -H 'Content-Type: application/json' --data "$JWKS"
```

To make future rotations automatic, enable periodic refreshing per
subordinate (works when the new Entity Configuration is signed with a key
the TA still has):

```bash
curl -s -u "$CREDS" -X PATCH $A/subordinates/1 -H 'Content-Type: application/json' \
  -d '{"enable_jwks_update": true, "jwks_poll_interval": 3600}'
```

## 4. Entity Configuration and lifetimes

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

Automatic TA key rotation is **off**. Do not enable it without a coordinated
plan with the federation members (they configure the TA keys out of band).

## 5. Verify (public endpoints, no tunnel)

```bash
BASE=https://trust-anchor.dep.dev.rciam.grnet.gr
curl -s "$BASE/.well-known/openid-federation" | head -c 200; echo
curl -s "$BASE/list"
curl -s -o /dev/null -w '%{http_code}\n' "$BASE/fetch?sub=https://some-idp.example.org"
curl -s -o /dev/null -w '%{http_code}\n' "$BASE/resolve?sub=https://some-idp.example.org&trust_anchor=$BASE"
```

`/resolve` returning `200` is the end-to-end test of a trust chain.

## 6. Enrolment endpoint (`/enroll`, port 7672)

Blocked by Caddy on 443; reachable through a tunnel to the main port:

```bash
ssh -L 7672:localhost:7672 trust-anchor
curl -i "http://localhost:7672/enroll?sub=https://some-idp.example.org"   # 201 Created
```

| | Admin API (7673) | `/enroll` (7672) |
|---|---|---|
| Authentication | HTTP Basic Auth | none (access = SSH tunnel) |
| Fetches the entity's keys | no — supply `jwks` | yes |
| Remove / metadata / lifetimes / key updates | yes | no |
