# Rimberio

A self-hosted WhatsApp team inbox and automation API with an operator console, webhooks, an event stream and an n8n community integration.

**Image:** `{{REPOSITORY}}:{{VERSION}}` · **Platforms:** Linux AMD64 and ARM64

```sh
docker pull {{REPOSITORY}}:{{VERSION}}
```

The image requires PostgreSQL and persistent storage. Use the installer or Compose deployment below to provision them together.

![Rimberio operator console: chat list and a business conversation with reply buttons and a menu list](https://raw.githubusercontent.com/the-build-guild/rimberio/main/screenshots/inbox-business-chat.png)

![Contact info with the business profile](https://raw.githubusercontent.com/the-build-guild/rimberio/main/screenshots/contact-info.png)

![Several WhatsApp numbers in one inbox](https://raw.githubusercontent.com/the-build-guild/rimberio/main/screenshots/multiple-accounts.png)

![Each number's WhatsApp privacy settings](https://raw.githubusercontent.com/the-build-guild/rimberio/main/screenshots/account-privacy.png)

![Interactive API reference](https://raw.githubusercontent.com/the-build-guild/rimberio/main/screenshots/api-docs.png)

![Webhooks with delivery history](https://raw.githubusercontent.com/the-build-guild/rimberio/main/screenshots/webhooks.png)

Screenshots use invented demo contacts, businesses and keys. More on [GitHub](https://github.com/the-build-guild/rimberio#readme).

## Install with automatic HTTPS

Use an Ubuntu or Debian VPS with persistent storage, at least 2 GB RAM for one linked number, and Docker Compose. We recommend 4 GB RAM; additional linked numbers need roughly 1 GB each for Chromium.

Point your domain to the server, allow TCP 80/443, then run:

```sh
curl -fsSL https://raw.githubusercontent.com/the-build-guild/rimberio/main/install.sh -o install-rimberio.sh
sudo env RIMBERIO_DOMAIN=chat.example.com bash install-rimberio.sh
```

The installer provisions Docker when needed, PostgreSQL, persistent volumes and Caddy for automatic HTTPS. It generates fresh credentials in the server's protected `.env` file. Open your HTTPS URL to create the owner account, activate the installation and link WhatsApp.

For manual Compose deployment, provider instructions, cloud-init and Terraform:

- [Deployment guide](https://github.com/the-build-guild/rimberio/tree/main/deploy)
- [Compose file](https://github.com/the-build-guild/rimberio/blob/main/docker-compose.yml)
- [Hetzner and DigitalOcean automation](https://github.com/the-build-guild/rimberio/tree/main/deploy/terraform)

## Features

- Operator inbox with cached conversations, paginated history, media and live updates.
- Business messages as WhatsApp shows them: reply buttons, lists, link previews and contact info with business profiles. Buttons and list options can be answered from the console or the API.
- Messages handled as in WhatsApp: forward several at once, deleted messages stay in the conversation (a contact's deleted message stays readable, media included, when it arrived first), and more than three pinned chats.
- Each linked number's WhatsApp account settings: profile photo, name and About, privacy (including "My contacts except…" and blocked contacts) and the business profile, from the console or the API.
- REST API, webhooks, Server-Sent Events, queued sends and auto-reply rules.
- Multiple WhatsApp numbers, scoped API keys, audit logs and session backup tools.
- n8n community package: [`@thebuildguild/n8n-nodes-rimberio`](https://www.npmjs.com/package/@thebuildguild/n8n-nodes-rimberio).
- Optional interactive API reference at `/api-docs` (light and dark, grouped by area, copyable endpoint URLs), controlled from the console.
- Update notices in the console, and one-click updates with automatic backup and rollback on servers set up with the installer.

[API documentation](https://github.com/the-build-guild/rimberio/blob/main/endpoints.md) · [n8n examples](https://github.com/the-build-guild/rimberio/blob/main/examples/n8n.md)

The console supports editable forwarding captions and fresh copies without the Forwarded
label, cancellable document downloads, photo zoom and drawing controls, and preserves the
conversation's scroll position when selecting messages. Edit is offered only where WhatsApp
allows it. See the [release notes](https://github.com/the-build-guild/rimberio/blob/main/CHANGELOG.md)
for details.

Read privately without sending read receipts while clearing local unread badges; replies
mark the chat read in WhatsApp. Attachment dialogs adapt to phones and tablets, and the
inbox reconnects after sleep or network interruptions without replaying failed sends.

Custom chat lists can link to existing WhatsApp Business labels, with manual import/apply
or opt-in automatic membership imports from WhatsApp. Automatic imports leave WhatsApp labels
unchanged. Product messages show their carried details; order details are read-only. These
features do not add catalogue management, checkout or native label creation/editing.

## Configuration and persistence

The application listens on port **3000** inside the container. Mount persistent storage at **`/data`** for linked-session profiles and connect a persistent PostgreSQL database. The supplied Compose file configures both. Keep the application behind HTTPS and leave the database inaccessible from the public Internet.

Console chat attachments stream as binary files, supporting documents up to **2 GB per file**.
Select Document to preserve photos/videos as files; media mode uses WhatsApp's native format
and preparation limits. Temporary uploads require disk space (4 GiB total pending capacity
per process), are deleted after success and expire after 24 hours. Pending uploads do not
survive an application restart. Configure reverse proxies for large bodies and upload times.
The compatible base64 JSON API retains a **128 MiB encoded request limit**, configurable
with `API_BODY_LIMIT`; that setting does not restrict the streamed binary endpoint.

`GET /v1/health/live` is the unauthenticated liveness endpoint. Detailed health at `/v1/health` requires authentication.

## Versions and upgrades

Use the exact release tag `{{VERSION}}` for predictable deployments. `latest` tracks the current release. The console shows when a newer release exists (set `DISABLE_UPDATE_CHECK=true` to turn the daily check off). Servers set up with the installer can install it from Settings ▸ Updates, with an automatic backup and rollback. To update by hand, back up PostgreSQL and session data, update the image version in Compose, then run:

```sh
docker compose pull
docker compose up -d --wait
```

Retain the existing `.env` file and named volumes. Container replacement preserves linked sessions only when their data remains mounted. See the [release notes](https://github.com/the-build-guild/rimberio/blob/main/CHANGELOG.md).

## Licensing and account safety

The Rimberio application requires an active license; the n8n plugin is MIT-licensed. Rimberio uses an unofficial WhatsApp Web client and cannot guarantee account safety or uninterrupted compatibility with WhatsApp changes. Use consent-based messaging and conservative limits.

## Support

[Report an issue](https://github.com/the-build-guild/rimberio/issues) with your version, expected behavior and sanitized diagnostics. Never publish tokens, `.env` files, session backups or customer messages.
