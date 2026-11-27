# fink-ai-mlflow

MLflow tracking server for Fink, deployed with Docker Compose



| Service | Role |
|---|---|
| `postgres` | MLflow backend store |
| `rustfs` + `rustfs-create-buckets` | S3-compatible artifact store, buckets created on first boot |
| `mlflow` | Tracking server with [`mlflow-oidc-auth`](https://github.com/mlflow-oidc/mlflow-oidc-auth), built from `Dockerfile.mlflow` |
| `webhook-relay` | Triggers a GitHub CI run when a model alias (e.g. `@champion`) is set, see [`webhook_relay/README.md`](webhook_relay/README.md) |

## Quickstart

```bash
git clone https://github.com/Farid841/fink-ai-mlflow.git
cd fink-ai-mlflow

cp .env.template .env
# edit .env: Postgres, RustFS, OIDC client, webhook relay values

docker compose build
docker compose up -d
docker compose ps
```

MLflow listens on `MLFLOW_PORT` (`24001` in the template). In production NGINX terminates TLS and proxies to that port.

## Update

```bash
git pull
docker compose build
docker compose up -d
```

### When the pinned `mlflow-oidc-auth` version changes

A new version brings a new MLflow, whose database schema must be migrated. The migration
cannot be undone: back up first. MLflow does not start on an old schema, so the migration runs
in a one-off container, not with `exec`.

```bash
docker compose stop mlflow webhook-relay
scripts/backup.sh                                   # Postgres dump + RustFS mirror
docker compose build mlflow
docker compose run --rm --entrypoint pip mlflow show mlflow sqlalchemy | grep -E "^(Name|Version)"
docker compose run --rm --entrypoint sh mlflow -c 'mlflow db upgrade "$MLFLOW_BACKEND_STORE_URI"'
docker compose up -d
```

To go back: restore the Postgres dump, set the previous version in `Dockerfile.mlflow`, rebuild.

`Dockerfile.mlflow` installs both Postgres drivers: SQLAlchemy 2.1 and later open
`postgresql://` URLs with `psycopg` (v3) instead of `psycopg2`, and fail with
`No module named 'psycopg'` without it.


## Layout

```
docker-compose.yml       the whole stack
.env.template            every variable the stack needs
Dockerfile.mlflow        MLflow + OIDC image
scripts/                 MLflow container entrypoint, backup
webhook_relay/           relay service + manage_webhooks.py CLI
```