# AIZone

AIZone is a downstream reseller deployment based on [Dujiao-Next](https://github.com/dujiao-next/dujiao-next).

## Intended business flow

AIZone (Site A) connects to the upstream provider `shop.zynexus.top` (Site B), synchronizes upstream products and SKUs, maps selected items, sets local retail prices, then purchases asynchronously after the customer pays. Fulfillment status and delivery content return through the upstream callback.

This is the official Dujiao-Next site-integration model. See:
- [Site integration guide](https://dujiao-next.com/api/integration-guide)
- [Open API reference](https://dujiao-next.com/api/integration-open-api)
- [Docker Compose deployment](https://dujiao-next.com/deploy/docker-compose)

## Repository contents

- `compose.yaml`: official-pattern SQLite + Redis deployment.
- `.env.example`: environment template.
- `config/config.yml.example`: Dujiao-Next config template adapted for the Compose network.
- `.gitignore`: excludes production secrets and persistent data.

## Deployment prerequisites

A public domain, Linux server, Docker Engine + Compose plugin, and HTTPS reverse proxy are required. This repository does not provision a server or domain.

### Prepare the server

Create the deployment directories and grant the container's non-root user the write access required by the official deployment guide:

```bash
mkdir -p /opt/aizone/{config,data/db,data/uploads,data/logs,data/redis}
cd /opt/aizone
chmod -R 0777 ./data/logs ./data/db ./data/uploads ./data/redis
```

Clone this repository or copy its deployment files into `/opt/aizone`.

### Configure secrets

```bash
cp .env.example .env
cp config/config.yml.example config/config.yml
```

Generate three distinct secrets (e.g. with `openssl rand -hex 32`) and replace:
- `app.secret_key`
- `jwt.secret`
- `user_jwt.secret`

Set a strong `REDIS_PASSWORD` in `.env`, and set the exact same value in both `redis.password` and `queue.password` in `config/config.yml`. Set a unique initial admin username/password in `.env`.

Never commit `.env`, `config/config.yml`, credentials, or production data.

### Start the stack

```bash
docker compose up -d
docker compose logs -f dujiao-next
```

The app listens on container port 8080 and is bound to host loopback only (default 127.0.0.1:8080). Put an HTTPS reverse proxy in front of it. Do not expose Redis publicly.

## Connect the upstream provider

After AIZone is deployed and publicly reachable over HTTPS:

1. Confirm the upstream provider has approved and enabled your API Key + API Secret.
2. In AIZone admin, open **对接管理 → 连接管理 → 新增**.
3. Enter connection name, upstream root URL `https://shop.zynexus.top`, protocol `Dujiao OpenAPI`, API Key, API Secret, and AIZone's public callback URL.
4. Test the connection.
5. Open **对接管理 → 商品映射**, synchronize products, map the desired product/SKU, and set AIZone retail prices.
6. Monitor **对接管理 → 采购单管理** and **对账中心**.

The upstream API credentials must be entered only in the AIZone admin UI or a secure secret store. Do not put them in GitHub or chat.

## Important behavior

- Purchase is asynchronous after the customer payment succeeds.
- Mapped products must wait for the upstream callback for fulfillment.
- An upstream procurement failure is marked for administrator handling; it is not automatically cancelled/refunded.
- Cancellation requires upstream cancellation to succeed first.
- Back up the database, uploads, and production config securely. The app encryption key is essential for decrypting stored secrets.

## Scope note

The `reseller.enabled` setting in this config controls whether AIZone itself offers a reseller program to its own customers. It is intentionally disabled by default. It does not disable AIZone's ability to connect upstream as Site A.

## License

Dujiao-Next is GPL-3.0. Preserve upstream notices and comply with its license when modifying or redistributing the application. This repository contains deployment configuration and documentation; it does not relicense Dujiao-Next.
