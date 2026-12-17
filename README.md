# Pterodactyl Panel 2.0 on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pterodactyl-panel-1)

Self-host the [Pterodactyl](https://github.com/pterodactyl/panel) game server panel on Railway in one click.
The Panel runs on Railway; your game servers run on your own machine with the Wings daemon.

> **Unofficial community template.** Not affiliated with the Pterodactyl project.
> For problems with Pterodactyl itself, use the [upstream repository](https://github.com/pterodactyl/panel).

**Current version:** Panel **v2.0.0** (first stable 2.0 release), pinned by digest
`ghcr.io/pterodactyl/panel@sha256:f10a5fe30ff099dc3f74e46e6e1bb462bba6d2c2d5f3c60898684e7fbc67790f`
(Updated Dec 2026).

## What you get

| Service | Image | Public | Storage |
|---|---|---|---|
| **Pterodactyl Panel** (web, queue worker, scheduler) | `ghcr.io/pterodactyl/panel:v2.0.0` (digest-pinned) | Yes, HTTPS domain (port 80) | none needed (keys are variables) |
| **MariaDB** 11.8.10 | `mariadb:11.8.10` (digest-pinned) | No | volume |
| **Redis** 8.6.8 | `redis:8.6.8` (digest-pinned) | No | volume |

- **Zero inputs.** Every secret is generated at deploy time (`APP_KEY`, `HASHIDS_SALT`, database, Redis and admin passwords).
- **No shell needed.** On every start the Panel runs `migrate --seed` (a no-op when nothing changed) and creates the
  admin account on the first boot.
- **Queue worker and scheduler** run inside the Panel service under supervisord.
- **No Bitnami images.** Official MariaDB and Redis images, pinned by digest.
- **Email on Hobby.** Railway blocks SMTP on Free/Trial/Hobby. Pterodactyl 2.0 ships HTTP mail transports
  (Postmark, Mailgun, Amazon SES), see [Email](#email).

## After deploy

1. Open the Panel's public URL.
2. Log in with username **`admin`** and the **`ADMIN_PASSWORD`** variable of the `Pterodactyl Panel` service.
3. Account → change the email from `admin@example.com` to yours, and enable 2FA.

Optional variables on the `Pterodactyl Panel` service (defaults are built into the start command):
`ADMIN_EMAIL` (default `admin@example.com`), `ADMIN_USERNAME` (`admin`), `APP_TIMEZONE` (`UTC`),
`MAIL_MAILER` (`log`), `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME`, `TRUSTED_PROXIES` (`*`).

## Connect a game server machine (Wings)

Wings needs Docker and root on a real Linux machine, so it **cannot run on Railway**. Use a VPS
(Hetzner, OVH, Oracle Free Tier...) or a home server.

1. In the Panel: **Locations** → create one. **Nodes** → create a node:
   - FQDN: your machine's hostname (e.g. `node1.example.com`, an A record pointing to it)
   - Communicate over SSL: **yes** (the Panel is HTTPS, browsers block mixed content)
   - Daemon port `8080`, SFTP port `2022`
2. On the machine: install Docker and Wings, following the
   [official Wings install guide](https://pterodactyl.io/wings/installing.html). Get a certificate for the FQDN
   (for example `certbot certonly --standalone -d node1.example.com`).
3. Node → **Configuration** tab → copy the `config.yml` into `/etc/pterodactyl/config.yml`
   (it already contains your Railway Panel URL), then `systemctl enable --now wings`.
4. Open ports **8080** and **2022** and your game ports. Add allocations (IP + ports) to the node.
5. Create a server from the Panel. The heart icon next to the node turns green when Wings is connected.

## Email

| Provider | Variables on `Pterodactyl Panel` |
|---|---|
| Postmark | `MAIL_MAILER=postmark`, `POSTMARK_TOKEN=...` |
| Mailgun | `MAIL_MAILER=mailgun`, `MAILGUN_DOMAIN=...`, `MAILGUN_SECRET=...` (`MAILGUN_ENDPOINT=api.eu.mailgun.net` for EU) |
| Amazon SES | `MAIL_MAILER=ses`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION` |
| SMTP (Railway Pro only) | `MAIL_MAILER=smtp`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_ENCRYPTION` |

Always set `MAIL_FROM_ADDRESS` to an address on your verified sending domain. With the default `log`
mailer, emails are only written to the logs.

## Cost

Measured idle: Panel ~110 MB, MariaDB ~110 MB, Redis ~10 MB RAM. Expect roughly **$3–6/month** on Railway
usage pricing for the Panel stack. Game servers run (and cost) on your own machine.

## Upgrades

The template is pinned. To upgrade an existing deploy within 2.x:

1. Back up the database (`MariaDB` service → Backups, or `mariadb-dump`).
2. Read the [release notes](https://github.com/pterodactyl/panel/releases).
3. `Pterodactyl Panel` → Settings → Source image → set the new `ghcr.io/pterodactyl/panel:<tag>@sha256:<digest>`.
4. Deploy. Migrations run automatically on start; check the logs for `Nothing to migrate` or the migration list.

**Keep `APP_KEY` and `HASHIDS_SALT` unchanged.** Losing `APP_KEY` makes encrypted data (node tokens, 2FA secrets)
unreadable. Copy both somewhere safe.

## Security notes

- Public registration does not exist in Pterodactyl; only admins create users.
- `TRUSTED_PROXIES=*` is set so the Panel sees real client IPs behind Railway's proxy (the Panel is only
  reachable through that proxy).
- The admin account is only created when it does not exist yet. If you rename the `admin` user **and** change
  its email, a new `admin` account with `ADMIN_PASSWORD` would be created on the next start: delete the
  `ADMIN_PASSWORD` variable after your first login to prevent that.

## Local test

`docker-compose.yml` mirrors the template (same images and the same start command, from `start-command.txt`).

```sh
cp .env.example .env   # fill in the secrets
docker compose up -d   # then open http://localhost:8088
```

## License

The files in this repository are MIT licensed. Pterodactyl is MIT licensed by its authors.
