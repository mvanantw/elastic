# Plan: Elastic Stack 8.x Docker Compose with Fleet

## Context
Create a development/POC Elastic Stack cluster from scratch in `/Volumes/External/Projects/elastic`. The stack requires a 3-node Elasticsearch cluster, Kibana, Fleet Server, and an enrolled Elastic Agent — all wired together with TLS and Fleet management enabled.

## Files to Create
- `.env` — all configurable variables
- `docker-compose.yml` — 7 services (setup + 6 runtime)

---

## Service Architecture

### Startup dependency chain (strict ordering)
```
setup (one-shot, writes certs + service token)
  └─> es01 → es02 → es03 (serial to prevent split-brain)
                  └─> kibana
                        └─> fleet-server (bootstraps Fleet in Kibana)
                              └─> elastic-agent (enrolls via Fleet)
```

All `depends_on` use `condition: service_healthy`.

### Services

| Service | Image | Role |
|---|---|---|
| `setup` | `elasticsearch:${STACK_VERSION}` | One-shot: certs, passwords, service token |
| `es01` | `elasticsearch:${STACK_VERSION}` | Master-eligible node 1, port 9200 published |
| `es02` | `elasticsearch:${STACK_VERSION}` | Master-eligible node 2 |
| `es03` | `elasticsearch:${STACK_VERSION}` | Master-eligible node 3 |
| `kibana` | `kibana:${STACK_VERSION}` | Web UI, port 5601 published |
| `fleet-server` | `elastic-agent:${STACK_VERSION}` | Fleet Server mode, port 8220 published |
| `elastic-agent` | `elastic-agent:${STACK_VERSION}` | Standard agent enrolled to Fleet |

---

## Setup Service (one-shot, idempotent)

The `setup` container runs as root using the ES image (which bundles `elasticsearch-certutil` and `openssl`). Steps:

1. Generate PEM CA with `elasticsearch-certutil ca --pem`
2. Write `instances.yml` for: es01, es02, es03, kibana, fleet-server, elastic-agent
3. Generate all service certs in one call: `elasticsearch-certutil cert --in instances.yml --pem`
4. Fix permissions (750 dirs, 640 files)
5. Extract CA SHA-256 fingerprint to `ca/ca.fingerprint`
6. Poll `https://es01:9200/_cluster/health?wait_for_status=green` until green
7. Set `kibana_system` password via `POST /_security/user/kibana_system/_password`
8. Create Fleet Server service token via `POST /_security/service/elastic/fleet-server/credential/token/docker-fleet-token`, write value to `fleet-server-service-token` file

**Healthcheck:** fires when `fleet-server-service-token` file exists (last artefact).

All steps check for existing output before running — safe to restart after partial failure.

---

## Key Configuration Decisions

### TLS
- All inter-service traffic is encrypted using the shared CA
- `verification_mode=certificate` (not `full`) — avoids SAN mismatch issues in Docker networking

### Fleet Server service token
- Written to a file on the `certs` volume by `setup`
- Fleet Server reads it via `FLEET_SERVER_SERVICE_TOKEN_PATH` — never stored in `.env`

### Fleet bootstrap
- `KIBANA_FLEET_SETUP=1` on Fleet Server triggers automatic Fleet setup in Kibana (creates index templates, ILM policies, default policies)
- Policy name `fleet-server-policy` is created automatically

### Elastic Agent enrollment
- Uses `FLEET_TOKEN_POLICY_NAME=Default policy` + Kibana credentials
- Agent's entrypoint auto-fetches the enrollment token — no pre-seeded token needed

### Memory
- ES nodes: `MEM_LIMIT=2147483648` (2 GB each) — reduce to 1 GB on low-memory machines
- `xpack.ml.use_auto_machine_memory_percent=true` — auto-calculates JVM heap from container limit
- `bootstrap.memory_lock=true` + `ulimits.memlock: -1` on all ES nodes

---

## Named Volumes

| Volume | Contents |
|---|---|
| `certs` | CA, all service certs/keys, fingerprint, service token file |
| `esdata01/02/03` | Elasticsearch node data (one per node) |
| `kibanadata` | Kibana saved objects, session data |
| `fleetserverdata` | Fleet Server agent state |
| `agentdata` | Elastic Agent state (prevents re-enrollment on restart) |

---

## `.env` Variables

```
STACK_VERSION=8.17.4
CLUSTER_NAME=es-docker-cluster
ELASTIC_PASSWORD=PleaseChangeMe1!
KIBANA_PASSWORD=PleaseChangeMe2!
LICENSE=basic
ES_PORT=127.0.0.1:9200
KIBANA_PORT=127.0.0.1:5601
FLEET_PORT=127.0.0.1:8220
FLEET_URL=https://fleet-server:8220
MEM_LIMIT=2147483648
KIBANA_MEM_LIMIT=1073741824
AGENT_MEM_LIMIT=536870912
ENCRYPTION_KEY=<32-char hex>
REPORTING_ENCRYPTION_KEY=<32-char hex>
SECURITY_ENCRYPTION_KEY=<32-char hex>
```

---

## Verification

```bash
# Start everything
docker compose up -d

# Watch setup complete (cert gen + password + service token)
docker compose logs -f setup

# Check ES cluster health (after ~2-3 minutes)
curl -ku elastic:PleaseChangeMe1! https://127.0.0.1:9200/_cluster/health?pretty

# Check Fleet Server is alive
curl -k https://127.0.0.1:8220

# Open Kibana → Fleet → Agents — elastic-agent should appear as "Healthy"
open http://127.0.0.1:5601

# Full teardown (keep data)
docker compose down

# Full teardown including all data volumes
docker compose down -v
```

**Pre-flight note:** On Linux, set `vm.max_map_count=262144` (`sysctl -w vm.max_map_count=262144`). On Docker Desktop (Mac/Windows) this is handled automatically.
