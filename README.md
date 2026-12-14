# Rimberio

Self-hosted WhatsApp API, operator inbox and n8n integration. This public repository contains deployment files, documentation, examples and the MIT-licensed n8n community plugin. Application source remains private; deployment uses prebuilt Docker images.

![Rimberio operator console: chat list and a business conversation with reply buttons, a menu list and call-to-action buttons](screenshots/inbox-business-chat.png)

<details>
<summary><strong>More screenshots</strong>: business messages, multiple numbers, account settings, webhooks, API</summary>

#### Business messages

| Lists open as a dialog | Contact info with the business profile |
|---|---|
| ![List dialog](screenshots/list-dialog.png) | ![Contact info](screenshots/contact-info.png) |

#### Multiple WhatsApp numbers in one inbox

| Switch between numbers, or see all chats together | Linked numbers and their settings |
|---|---|
| ![Account switcher](screenshots/multiple-accounts.png) | ![Linked numbers](screenshots/linked-numbers.png) |
| **Each number's privacy settings**, as in WhatsApp | **Business profile**: description, address, hours, contact |
| ![Privacy settings](screenshots/account-privacy.png) | ![Business profile](screenshots/business-profile.png) |

#### Automation and API

| Interactive API reference (Swagger) | Webhooks with delivery history and replay |
|---|---|
| ![API reference](screenshots/api-docs.png) | ![Webhooks](screenshots/webhooks.png) |
| **Scoped API keys** (read, send, admin) | **Auto-reply rules**: keywords, regex, business hours, calls |
| ![API keys](screenshots/api-keys.png) | ![Auto-reply rules](screenshots/auto-reply-rules.png) |

#### More

| Groups with link previews and reactions | Call history |
|---|---|
| ![Group chat](screenshots/group-chat.png) | ![Calls](screenshots/calls.png) |
| **Uptime and message volume** | **Light theme** |
| ![History](screenshots/history.png) | ![Light theme](screenshots/inbox-light.png) |

</details>

Screenshots use invented demo contacts, businesses and keys.

## Deploy

Use a Linux VPS with at least 2 GB RAM (4 GB recommended), persistent storage, Docker and Compose. The image is `thebuildguild/rimberio:0.3.6` (also tagged `latest`), with Linux AMD64 and ARM64 support. Docker selects the matching architecture automatically.

```sh
curl -fsSL https://raw.githubusercontent.com/the-build-guild/rimberio/main/install.sh -o install-rimberio.sh
sudo env RIMBERIO_DOMAIN=chat.example.com bash install-rimberio.sh
```

Point your domain to the server first and allow ports 80/443. The installer generates secrets, starts Postgres and configures automatic HTTPS with Caddy. Open the site and create the owner account immediately. Without a domain it binds to localhost for setup only.

[Deployment guide](deploy/README.md): Hostinger, Hetzner, DigitalOcean and other VPS providers, including automatic cloud-init installation. Provider Marketplace listings require separate approval; these templates do not imply such approval.

For manual installation, copy `docker-compose.yml` and `.env.example`, generate the required secrets, then run `docker compose up -d --wait`. Keep the default localhost binding until an HTTPS reverse proxy is configured. Data and linked-session credentials persist in Docker volumes.

## Features and documentation

- Operator console: conversations, paginated history, media, calls, contacts, groups, status and channels.
- Business messages as WhatsApp shows them: reply buttons, lists, link and call buttons, link previews; buttons and list options can be answered from the console or the API.
- Messages handled as in WhatsApp: forward several at once, messages deleted for everyone stay in the conversation (a contact's deleted message stays readable, media included, when it arrived first), and pin more than three chats.
- Each linked number's WhatsApp account settings from the console and the API: profile photo, name and About; privacy, including "My contacts except…" and blocked contacts; and the business profile (description, address, hours, email, websites).
- REST API, webhooks, SSE event feed, queued sends and auto-reply rules.
- Scoped API keys, audit logs, session backup and operational diagnostics.
- [API guide](endpoints.md); enable Swagger in Settings to browse your instance's exact API at `/api-docs`. Download its OpenAPI document at `/api-docs-json`.
- [n8n examples](examples/n8n.md) and [reverse proxies](examples/reverse-proxy.md).
- [Release notes](CHANGELOG.md).

Version 0.3.6 adds streamed chat documents up to 2 GB, private reading with local unread
progress, WhatsApp-style custom lists and optional Business-label imports. It also improves
contact identity matching, account names, channel publishing, connection recovery after sleep,
and attachment layouts on phones and tablets. Product and order details are read-only;
catalogue management stays in WhatsApp Business. See [release notes](CHANGELOG.md#036).

## n8n

In self-hosted n8n, open Settings ▸ Community nodes and install `@thebuildguild/n8n-nodes-rimberio`. Use a scoped API key; the trigger requires admin scope to register its webhook. [Plugin source and documentation](plugins/n8n-nodes-rimberio/README.md).

The 0.1.13 plugin supports chat pagination, cursor-based history and browser-compatible video download on Rimberio 0.3.0 and later. It does not fetch every conversation's history during initial loading.

## Upgrades and backups

Rimberio checks the public release list once a day and shows a notice in the console when a newer version exists. Nothing about your installation is sent; set `DISABLE_UPDATE_CHECK=true` to turn the check off.

On a server set up with `install.sh`, an owner or admin can install the update from **Settings ▸ Updates**. The server backs up the database and every linked number's login, switches to the new version and restarts (a minute or two offline). If the new version does not start, it restores the backup and the previous version automatically. Installs from before one-click updates gain them by running `install.sh` again.

To update by hand: compose pins the application version. Back up Postgres and session data before changing that tag, then run `docker compose pull && docker compose up -d --wait`. Do not delete named volumes during an upgrade. See the [deployment guide](deploy/README.md#backup-upgrade-and-recovery).

## Account safety and licensing

Rimberio uses an unofficial WhatsApp Web client. It cannot guarantee account safety or uninterrupted compatibility with WhatsApp changes. Use consent-based messaging and conservative limits. The application requires an active Rimberio license; the n8n plugin is MIT-licensed. Do not link a number you cannot afford to lose.

## Support

Open an issue with your version, expected behavior and sanitized diagnostics. Never post tokens, `.env`, session backups or customer messages.


Custom chat lists can link to existing WhatsApp Business labels, with manual import/apply
or opt-in automatic membership imports from WhatsApp. Automatic imports leave WhatsApp labels
unchanged. Product messages show their carried details; order details are read-only. These
features do not add catalogue management, checkout or native label creation/editing.

## Upload request limits

Console chat attachments use a streamed binary upload endpoint, supporting documents up to
**2 GB per file** without base64 overhead. Select Document to preserve the original file,
including photos and videos. Media mode uses WhatsApp's native preparation and format limits.
The server spools uploads to temporary disk (4 GiB total pending capacity per process), deletes
successful uploads and expires unsent files after 24 hours. Allow adequate temporary disk space.
Queued uploads are held in memory and do not survive an application restart.

API clients can use `POST /v1/whatsapp/sessions/:id/messages/file-upload` with raw
`application/octet-stream` bytes, Content-Length and an `X-Upload-Metadata` header containing
`encodeURIComponent(JSON.stringify({to,filename,mimetype,caption,mode:"document"}))`.
The existing base64 JSON API remains available with a 128 MiB encoded request limit
(`API_BODY_LIMIT=128mb`). This JSON setting does not limit binary uploads. Configure reverse
proxies to allow the full binary file size and enough request time; do not raise JSON limits
to several gigabytes. WhatsApp's account, file and format restrictions still apply.

## Support

Open an issue with your version, expected behavior and sanitized diagnostics. Never post tokens, `.env`, session backups or customer messages.
