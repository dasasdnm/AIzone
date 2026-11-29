# AIZone

AIZone is a reseller deployment project based on [Dujiao-Next](https://github.com/dujiao-next/dujiao-next).

## Business role

AIZone is intended to act as the downstream integrator (Site A): connect to an upstream Dujiao-Next provider, synchronize products/SKUs, map selected products, set local selling prices, and process paid orders through asynchronous upstream procurement and callback fulfillment.

The upstream provider configured for this project is expected to be `shop.zynexus.top`. Do not put API keys, API secrets, passwords, or production secrets in this repository.

## Current status

This repository contains deployment scaffolding only. It is not yet a running store. A server, domain/DNS, HTTPS reverse proxy, Dujiao-Next configuration, and upstream API credentials are still required.

## Deployment files

- `compose.yaml`: Dujiao-Next full-stack container and Redis, using the official SQLite + Redis deployment pattern.
- `.env.example`: environment variable template. Copy to `.env` on the server and replace every placeholder.
- `config/config.yml.example`: Dujiao-Next configuration template based on the upstream project's official example, adjusted for the Compose network and SQLite volume.

## Before deployment

1. Provision a Linux server and point the chosen domain to it.
2. Install Docker Engine and the Docker Compose plugin.
3. Copy `.env.example` to `.env`; set a strong Redis password and initial admin credentials.
4. Copy `config/config.yml.example` to `config/config.yml`.
5. Generate three different random secrets (at least 32 characters) for `app.secret_key`, `jwt.secret`, and `user_jwt.secret`. Never commit the resulting `config.yml` or `.env`.
6. Set `reseller.enabled: false` unless AIZone itself will also provide a reseller program to its own downstream customers. This is separate from AIZone acting as a buyer/reseller of upstream goods.
7. Configure the public hostname and trusted reverse proxy according to the actual server network, then deploy behind HTTPS.
8. In the Dujiao-Next admin panel, create an upstream connection for `shop.zynexus.top`, test it, synchronize products, create mappings, and set AIZone's retail prices.

## Upstream integration

Official guides:
- [Site integration guide](https://dujiao-next.com/api/integration-guide)
- [Open API reference](https://dujiao-next.com/api/integration-open-api)
- [Docker Compose deployment](https://dujiao-next.com/deploy/docker-compose)

The upstream connection requires credentials issued by the upstream provider. Keep the API Key and API Secret private and enter them only in the admin panel. Do not commit them to GitHub or paste them into chat.

## Important operational notes

- Upstream-mapped products rely on upstream callbacks for fulfillment.
- Upstream procurement is asynchronous after payment.
- If upstream procurement fails, inspect the procurement record and handle it from the admin panel; do not assume the system will automatically refund the customer.
- Back up the database, uploads, and the production configuration (including the encryption key) securely.

## License

Dujiao-Next is distributed under GPL-3.0. Review the upstream license and preserve applicable notices when redistributing or modifying the software. This repository's deployment files do not relicense Dujiao-Next.
