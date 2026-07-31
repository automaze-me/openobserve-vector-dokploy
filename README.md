# openobserve-vector-dokploy

Self-contained log aggregation stack for a [Dokploy](https://dokploy.com) server: [Vector](https://vector.dev) tails the logs of **every Docker container on the host** (all your Dokploy apps, plus Dokploy's own services and Traefik) and ships them to [OpenObserve](https://openobserve.ai), where you can search, filter and dashboard them. The OpenObserve UI is exposed through Dokploy's built-in Traefik with HTTPS.

```
all containers on the host ──▶ Vector ──▶ OpenObserve ◀── Traefik ◀── https://logs.example.com
        (docker.sock)          (ships)    (stores/UI)     (Dokploy)
```

## What's inside

| Service       | Image                                        | Purpose                                             |
| ------------- | -------------------------------------------- | --------------------------------------------------- |
| `openobserve` | `openobserve/openobserve` v0.91              | Log storage, search and dashboards (single node)    |
| `vector`      | `timberio/vector` 0.57 (alpine)              | Collects all container logs via the Docker socket   |

- `vector.yaml` — Vector pipeline: `docker_logs` source → filter (drops containers labeled `vector.exclude: "true"`) → HTTP sink into OpenObserve's `_json` ingestion endpoint, with an on-disk buffer so log events survive OpenObserve restarts.
- The stack's own two containers carry that label, so OpenObserve and Vector don't ingest their own output (OpenObserve logs every ingest request, so collecting it would feed the pipeline its own logs forever). Add `vector.exclude: "true"` as a label to any other container you want kept out.
- Logs land in the `default` org, stream `docker` (configurable via `VECTOR_STREAM`). Every record carries `container_name`, `image`, compose project/service labels and the log line, so you can filter per app.

## Deploy on Dokploy

1. In Dokploy: **Create Project** (or pick an existing one) → **Create Service** → **Compose**.
2. Under **Provider**, select Git/GitHub and point it at this repository (`https://github.com/automaze-me/openobserve-vector-dokploy.git`), branch `main`, compose path `./docker-compose.yml`.
3. In the **Environment** tab, add the variables from [`.env.example`](.env.example):

   ```env
   ZO_ROOT_USER_EMAIL=you@example.com
   ZO_ROOT_USER_PASSWORD=a-strong-password
   VECTOR_STREAM=docker
   ```

   These credentials are both the OpenObserve root login and the basic-auth credentials Vector uses for ingestion. The password must contain an uppercase letter, a lowercase letter, a digit and a special character (8–128 characters) — OpenObserve refuses to start otherwise.

   > **Careful with `$` and ` #` in the password.** Docker Compose interpolates `$X` inside env values (silently dropping it — escape as `$$` if you need a literal `$`) and treats a `#` preceded by a space as the start of a comment. Either one truncates the password before OpenObserve sees it, and OpenObserve then rejects the truncated value as too weak even though what you typed complies. A tell-tale sign is a warning like `The "ecret" variable is not set. Defaulting to a blank string.` in the deploy log; you can also inspect the resolved value with `docker compose config` in the service's compose directory. Safe special characters include `!`, `-`, `.`, `@`.
4. Hit **Deploy**. Vector immediately starts collecting logs from all containers on the host — nothing needs to be changed on your other Dokploy services.

## Expose OpenObserve through Dokploy's Traefik

The compose file already attaches the `openobserve` service to the external `dokploy-network`, which is the only wiring Traefik needs. To publish the UI:

1. Create a DNS `A` record for your chosen hostname (e.g. `logs.example.com`) pointing at your Dokploy server's IP.
2. In Dokploy, open the compose service → **Domains** → **Add Domain** and set:
   - **Service Name**: `openobserve`
   - **Host**: `logs.example.com`
   - **Container Port**: `5080`
   - **HTTPS**: enabled, **Certificate**: Let's Encrypt
3. Save and redeploy if prompted. After the certificate is issued, log in at `https://logs.example.com` with `ZO_ROOT_USER_EMAIL` / `ZO_ROOT_USER_PASSWORD`.

The `vector` service stays internal — it is not attached to `dokploy-network` and has no published ports.

## Enterprise edition (optional)

OpenObserve's Enterprise edition is free up to 50 GB/day of ingestion (no license key needed below that) and adds features like SSO, and this stack stays well under that limit for a single server's logs. To use it, set one extra variable in the Environment tab and redeploy:

```env
OPENOBSERVE_IMAGE=public.ecr.aws/zinclabs/openobserve-enterprise:v0.91.5
```

OpenObserve's docs reference the image as `o2cr.ai/openobserve/openobserve-enterprise`, but that registry did not serve anonymous pulls in our testing — the same image on AWS's public ECR gallery (above) does. If a pull fails with `toomanyrequests: Rate exceeded`, ECR's anonymous rate limit was hit; retry a little later. Switching between editions keeps your data (same `/data` volume), but downgrading from Enterprise back to open source is not guaranteed by upstream — take a copy of the volume if you want a safe way back.

## Finding your logs

In the OpenObserve UI go to **Logs**, select stream `docker`, and query. Useful fields:

- `container_name` — e.g. `myapp-web-1`
- `label_com_docker_compose_project` / `label_com_docker_compose_service` — Dokploy compose project and service
- `message` — the raw log line

## Local testing

```sh
cp .env.example .env            # then edit credentials
docker network create dokploy-network   # exists already on a Dokploy host
docker compose up -d
```

OpenObserve is then reachable on the compose network only (no ports are published); add `ports: ["5080:5080"]` to the `openobserve` service if you want to reach the UI directly during local testing.

## Notes

- **Retention**: OpenObserve keeps data indefinitely by default. To cap it, add e.g. `ZO_COMPACT_DATA_RETENTION_DAYS: 30` to the `openobserve` environment.
- **Docker socket**: Vector mounts `/var/run/docker.sock` read-only; it only reads container metadata and logs.
- **Buffering**: Vector's disk buffer (512 MiB) blocks collection when full rather than dropping events; Docker's own log files then act as the overflow.
- **Service labels must use list syntax** (`- key=value`, as in this repo's compose file): Dokploy merges the Traefik labels for UI-configured domains only into array-form `labels:`. With map-form labels it silently skips the injection and the domain stops routing (Traefik answers `404 page not found`) on the next redeploy.
- **Short-lived containers**: containers that exit within ~a second of starting can have their logs missed — a limitation of Vector's `docker_logs` source, which attaches when it sees a container start.
- **Scope**: this is a single-node setup (local disk storage, no S3, no HA) — appropriate for aggregating the logs of one Dokploy server.
