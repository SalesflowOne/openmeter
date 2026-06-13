# OpenMeter on Coolify (twenty-crm server)

Deploy OpenMeter to the `twenty-crm` Coolify server at `meter.owallet.one`.

## Prerequisites

- Coolify API token with deploy permissions
- Cloudflare DNS access for `owallet.one`
- DNS A record: `meter.owallet.one` -> `5.161.72.226` (DNS only / not proxied for Let's Encrypt HTTP challenge)

## Deploy via Coolify API

```bash
export COOLIFY_URL="https://your-coolify-instance"
export COOLIFY_API_TOKEN="your-token"

# 1. Create PostgreSQL (if not already provisioned)
curl -sS -X POST -H "Authorization: Bearer $COOLIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  "$COOLIFY_URL/api/v1/databases/postgresql" \
  -d '{
    "name": "openmeter-postgres",
    "project_uuid": "hed7aww4fq2bgimn9vbf6ff5",
    "environment_name": "production",
    "server_uuid": "qeb2fgifnjhc00pyjkazilef",
    "destination_uuid": "y6svzajkofnhq362vw408qhl",
    "postgres_user": "openmeter",
    "postgres_password": "<strong-password>",
    "postgres_db": "openmeter",
    "instant_deploy": true
  }'

# 2. Create Docker Compose service
COMPOSE_B64=$(base64 -w0 deploy/coolify/docker-compose.yaml)
curl -sS -X POST -H "Authorization: Bearer $COOLIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  "$COOLIFY_URL/api/v1/services" \
  -d "{
    \"name\": \"openmeter\",
    \"description\": \"OpenMeter usage metering at meter.owallet.one\",
    \"project_uuid\": \"hed7aww4fq2bgimn9vbf6ff5\",
    \"environment_name\": \"production\",
    \"server_uuid\": \"qeb2fgifnjhc00pyjkazilef\",
    \"destination_uuid\": \"y6svzajkofnhq362vw408qhl\",
    \"docker_compose_raw\": \"$COMPOSE_B64\",
    \"instant_deploy\": true,
    \"urls\": [{\"name\": \"OpenMeter API\", \"url\": \"https://meter.owallet.one\"}]
  }"
```

## Server layout

| Resource | Value |
|----------|-------|
| Coolify server | `twenty-crm` (`5.161.72.226`) |
| Coolify service UUID | `h7sfo25la4duzk3p7hnpr77a` |
| PostgreSQL UUID | `oewwfbztprd1skhy4fsiei9g` |
| Project | `twenty-crm` |
| Domain | `meter.owallet.one` |
| API health | `GET /api/v1/debug/metrics` |

## Secrets

Runtime secrets are configured in Coolify service environment variables. Clerk and API keys can be borrowed from Vercel app env vars (`oneaccess`, `claw-ops-web`) for downstream owallet integrations.

Update `postgres.url` in the embedded config when rotating the database password.
