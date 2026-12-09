<p align="center">
  <img src=".github/logo.svg" alt="" width="80" height="80">
</p>

<h1 align="center">DMARCo</h1>

<p align="center">
  Self-hosted DMARC report aggregation. Point your domains at your own server
  and find out who is sending email as you.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue.svg"></a>
  <a href="https://github.com/dmarcoapp/dmarcoapp/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/dmarcoapp/dmarcoapp/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/dmarcoapp/dmarcoapp/issues"><img alt="Issues" src="https://img.shields.io/github/issues/dmarcoapp/dmarcoapp.svg"></a>
</p>

> [!IMPORTANT]
> **Start here.** This repository installs all of DMARCo with one command, and
> it is the issue tracker for the whole project:
> [open an issue](https://github.com/dmarcoapp/dmarcoapp/issues/new/choose).

DMARC reports show which servers send mail as your domain, and whether that
mail passes SPF and DKIM. Providers send them daily as XML attachments. DMARCo
collects them and shows you who sends mail as you, and what fails.

Everything runs on your own server, and no third party receives your reports.
DMARCo does look up sending IP addresses at ipwho.is, the regional internet
registries, and in DNS, and asks GitHub once a day for the latest release. Both
can be turned off on the Platform page. If you connect an AI assistant over
[MCP](#ai-assistants-over-mcp), what it reads also reaches the company behind
it.

## What you get

- A dashboard for aggregate, [SMTP TLS](#smtp-tls-reports), and
  [failure](#failure-reports) reports, with trends over 7 to 90 days
- Which failing mail still got through, and which was rejected or quarantined
- Each domain's policy and pass rate side by side
- Top senders, failing sources, reporting organizations, and source countries
- A page per domain with its DMARC record, protection level, and DKIM and SPF
  alignment
- Report browsing with filters, record details, and the raw XML
- CSV and JSON exports
- Reports read over IMAP or API
- A blocklist for unwanted reporters
- Optional access for AI assistants over MCP, read only or with changes
- One account, with optional two-factor authentication
- Notifications on the dashboard, by email, ntfy, Discord, or webhook
- Alerts about new sign-ins, password changes, and two-factor changes
- Optional Prometheus metrics
- Automatic deletion of reports past the retention window

## How it works

```text
mailbox -> IMAP -> worker -> PostgreSQL -> dashboard
```

The worker reads each mailbox every 15 minutes by default and stores the
reports. Reports can also be uploaded through the API. Installs on the retired
[mail gateway](#mail-gateway) keep it until they move to a mailbox.

One `docker compose` stack runs all of it:

| Part | What it does |
| --- | --- |
| `caddy` | Serves the dashboard and the API on one domain, with automatic HTTPS |
| `dashboard` | The web UI |
| `php`, `worker` | API, mailbox reading, and background report processing |
| `database`, `valkey` | Storage, and the cache and work queues |
| `postfix`, `processor`, `clamav` | The retired mail gateway, only with the `mail-gateway` profile |

## Requirements

- A Linux server with [Docker](https://docs.docker.com/engine/install/) and
  Docker Compose v2, on x86-64 or ARM64
- Two CPU cores and 4 GB of memory for a handful of domains
- A public IPv4 address with ports `80` and `443` open, or a
  [tunnel](#behind-a-proxy-or-a-tunnel)
- A domain you can add DNS records to
- A mailbox reachable over IMAP with TLS or STARTTLS, ideally a dedicated one
  such as `dmarc@example.com`. Not needed if you only upload through the API
- Optional: an SMTP account, only for notification emails

## Install

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/dmarcoapp/dmarcoapp/main/install.sh)"
```

The installer asks for your domain, your time zone, and how reports come in:
IMAP, API, or both. It checks that it can sign in to the mailbox, generates
every secret, starts the stack, and creates your account. It all takes a couple
of minutes.

Everything else, such as outgoing email and retention, is on the dashboard's
Platform page. Prefer to read before you run? See [install.sh](install.sh), or
the manual route below.

### Manual install

```bash
git clone https://github.com/dmarcoapp/dmarcoapp.git dmarco
cd dmarco
cp .env.example .env
nano .env
```

Fill in the domains. Replace `generated` in `APP_SECRET` and
`POSTGRES_PASSWORD` with the output of `openssl rand -hex 24` each, and in
`APP_ENCRYPTION_KEY` with that of `openssl rand -hex 32`. Then start:

```bash
docker compose up -d --wait
docker compose exec php bin/console lexik:jwt:generate-keypair --skip-if-exists
docker compose exec php bin/console app:user:create
```

`--wait` waits until every container is healthy, which on the first run
includes the database migrations. Then sign in and add your mailbox on the
Platform page, under Report Intake.

## DNS records

The dashboard needs one record:

| Type | Name | Value |
| --- | --- | --- |
| `A` | `dmarc.example.com` | your server's IPv4 address |

The retired mail gateway needs a few more, listed under
[Mail gateway](#mail-gateway).

## Point a domain at DMARCo

Put your report mailbox's address in each domain's DMARC record:

```text
_dmarc.example.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@example.com"
```

When you add a domain on the dashboard, it shows this record with the right
addresses filled in.

`p=none` only asks for reports and does not change delivery. Reports come once
a day, so the first numbers appear a day or two after the record goes live.
Once every legitimate sender passes, you can move to `p=quarantine`, then
`p=reject`.

### The `_report._dmarc` record

Reports for a domain may go to an address on another domain only if that
domain agrees. With reports going to `dmarc@example.com`, watching
`example.net` needs this record on `example.com`:

| Type | Name | Value |
| --- | --- | --- |
| `TXT` | `example.net._report._dmarc.example.com` | `v=DMARC1` |

Without it, the large providers quietly send no reports for `example.net`. A
wildcard, `*._report._dmarc.example.com`, covers every domain at once. It also
lets strangers send reports to your mailbox, which only costs some processing.

Within one registered domain you need no record, for example when `example.com`
sends its reports to `dmarc@example.com`. For the same reason, the report
address has to be on a domain you can add records to, not a mail provider's.

### SMTP TLS reports

Sending servers can also report whether they reached your mail server over TLS,
and why not. Ask for these reports with this record:

```text
_smtp._tls.example.com.  TXT  "v=TLSRPTv1; rua=mailto:dmarc@example.com"
```

They are most useful with MTA-STS or DANE. DMARCo shows them on the TLS Reports
page.

### Failure reports

A `ruf` address asks receivers for a report on each message that fails DMARC:

```text
_dmarc.example.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@example.com; ruf=mailto:dmarc@example.com"
```

Not every receiver sends them, and those that do may include the message
itself, so they can hold personal data. DMARCo shows them on the Failure
Reports page and deletes them with the other reports when the retention window
runs out. A `ruf` address on another domain needs the same
[`_report._dmarc` record](#the-_report_dmarc-record).

## Report intake

Mailboxes, API keys, and the gateway's settings are on the Platform page, under
Report Intake. Any of them can carry reports for any domain.

### Mailboxes over IMAP

Add a mailbox with its server, username, and password, or an app password where
the provider offers one. The password is stored encrypted and never shown
again. How DMARCo treats the mailbox:

- It connects over TLS or STARTTLS only, and checks the certificate
- It reads every 15 minutes by default. The first read goes back 30 days
- It leaves mail that is not a report untouched
- Once a message's reports are stored, it marks the message read, moves it,
  marks it deleted, or leaves it alone, as you choose. It never expunges
- It takes at most 100 messages per read, each up to 10 MB
- After five failed reads in a row, it retries hourly until one works

The Test button signs in and lists the folders, and the log shows what each read
found and skipped. The same from the server:

```bash
docker compose exec php bin/console app:intake:mailbox:list
docker compose exec php bin/console app:intake:mailbox:test <name>
docker compose exec php bin/console app:intake:mailbox:poll <name>
```

### Upload endpoint

Under Report Intake, switch on the API and its upload endpoint, create a key,
and send each report as XML, SMTP TLS JSON, gzip, or zip, up to 10 MB:

```bash
curl --fail -X POST \
  -H "Authorization: Bearer $DMARCO_API_KEY" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @report.xml.gz \
  https://dmarc.example.com/api/v1/intake/reports
```

| Answer | Meaning |
| --- | --- |
| `202` | Taken for processing |
| `200` | Already received, or the sender is blocked |
| `422` | Not a report, with the reason |
| `404` | The API or the upload endpoint is off |

Each IP address may send 600 requests an hour. Keys are stored hashed, so a
lost key is replaced, not recovered.

### Mail gateway

The older way in, now retired: Postfix on port `25`, a ClamAV scan, and a
signed webhook to the backend. New installs cannot pick it. Existing ones keep
it through the `mail-gateway` profile, on its last release, `0.4`, which gets
no more updates, security fixes included. A later release removes it, so move
to a mailbox before then.

<details>
<summary>Moving to a mailbox, and running the gateway until then</summary>

#### Moving to a mailbox

1. Add the mailbox on the Platform page, under Report Intake, and test it. The
   mailbox can sit on any domain you can add DNS records to.
2. In each watched domain's DMARC record, replace the gateway's address in
   `rua` with the mailbox's, and add the
   [`_report._dmarc` record](#the-_report_dmarc-record) where the mailbox is on
   another domain. To keep the addresses as they are instead, point the `MX`
   record of `MAIL_GATEWAY_DOMAIN` at a mail provider that delivers that
   domain's mail into the mailbox.
3. Keep the gateway running for a few days. Providers send reports once a day,
   and some still use the old record for a while. Once
   `docker compose logs processor` shows no new `accepted message` lines,
   switch it off.

To switch the gateway off, take `mail-gateway` out of `COMPOSE_PROFILES`, then
remove its containers, which Compose otherwise leaves running:

```bash
docker compose --profile mail-gateway rm --stop --force postfix processor clamav
```

Also remove the webhook secret on the Platform page.

#### How the gateway is set up

The gateway's domain and hostname are `MAIL_GATEWAY_DOMAIN` and `SMTP_HOSTNAME`
in `.env`. It signs each report with the webhook secret in
`secrets/webhook_secret.txt`, which has to match the one on the Platform page.
The file is `0644`, because the gateway reads it as a user that is not you, and
the `secrets/` directory is `0700`, which keeps other users on the host out.

It needs these DNS records, with `MAIL_GATEWAY_DOMAIN` and `SMTP_HOSTNAME` both
`dmarc.example.com`:

| Type | Name | Value |
| --- | --- | --- |
| `MX` | `dmarc.example.com` | `10 dmarc.example.com.` |
| `TXT` | `*._report._dmarc.dmarc.example.com` | `v=DMARC1` |

The gateway accepts DMARC reports only, so anything else sent to
`MAIL_GATEWAY_DOMAIN` is rejected. If `SMTP_HOSTNAME` differs from
`APP_DOMAIN`, it needs an `A` record as well.

#### Turning off virus scanning

`CLAMAV_SCAN_ENABLED=false` skips the scan but keeps the scanner running, and
ClamAV holds its signature database in memory either way. To drop the container
as well on a small server, create `compose.override.yaml` next to
`compose.yaml`:

```yaml
services:
  processor:
    depends_on: !reset null
  clamav:
    profiles: !override ["disabled"]
```

`!override` needs Docker Compose 2.24 or newer. Then set
`CLAMAV_SCAN_ENABLED=false` in `.env` and remove the `clamav` container as
above. Attachments are still size-checked, extension-checked, and
schema-validated, but no longer scanned for malware.

#### A publicly trusted certificate for the gateway

By default Postfix presents a self-signed certificate. Sending servers use
opportunistic TLS, so they accept it, and report email is not secret. If you
would rather serve a real certificate, and your DNS is on Cloudflare, put an
API token that can edit DNS records for `SMTP_HOSTNAME` in
`secrets/cloudflare_token.txt`, with the same mode as the webhook secret, then
set in `.env`:

```bash
COMPOSE_PROFILES=mail-gateway,letsencrypt
SMTP_TLS_MODE=real
```

Run `docker compose up -d` to apply it. With a certificate from elsewhere, set
`SMTP_TLS_MODE=external` and mount the chain file, which must hold the private
key followed by the full certificate chain, using a `compose.override.yaml`:

```yaml
services:
  postfix:
    volumes:
      - /etc/ssl/mx/chain.pem:/certs/smtp.pem:ro
```

Use `SMTP_TLS_CHAIN_FILE` in `.env` if you would rather mount it elsewhere.
Postfix reads the file at startup, so restart it after a renewal.

</details>

## Configuration

`.env` holds the infrastructure. After a change, run `docker compose up -d`.

| Setting | What it is |
| --- | --- |
| `APP_DOMAIN` | Domain the dashboard and API are served on |
| `ACME_EMAIL` | Address for your Let's Encrypt account |
| `CORS_ALLOW_ORIGIN` | Browser origins allowed to call the API, as a regular expression |
| `CADDY_SITE_SCHEME` | How Caddy listens, `http` when something else terminates TLS |
| `APP_ENCRYPTION_KEY` | Encrypts the passwords and secrets kept in the database |
| `COMPOSE_PROFILES` | `mail-gateway` to keep the retired mail gateway running |
| `MAIL_GATEWAY_DOMAIN`, `SMTP_HOSTNAME`, `SMTP_TLS_MODE`, `CLAMAV_SCAN_ENABLED` | The mail gateway's domain, hostname, certificate, and virus scanning |
| `BACKEND_VERSION`, `DASHBOARD_VERSION` | Image tags, pin both to the same minor release for reproducible upgrades |
| `MAIL_INBOUND_VERSION` | The mail gateway's image tag, `0.4`, its last release |

Everything else is set on the Platform page and kept in the database:
retention, IP lookups, the update check, the time zone, outgoing email,
mailboxes, API keys, the webhook, and notification channels. The time zone only
affects how dates are shown. To set it from the server:

```bash
docker compose exec php bin/console app:platform:timezone Europe/Budapest
```

Keep `APP_ENCRYPTION_KEY` with your backups. Without it, every stored password
has to be entered again.

### Your account

There is no sign-up page. The account is managed on the server:

```bash
docker compose exec php bin/console app:user:create              # create it
docker compose exec php bin/console app:user:reset-password      # forgot the password
docker compose exec php bin/console app:user:disable-two-factor  # lost the authenticator app
```

None of this needs outgoing mail. You can turn on two-factor authentication in
your profile, with any authenticator app.

### AI assistants over MCP

AI assistants can reach DMARCo over the Model Context Protocol at
`https://dmarc.example.com/api/v1/mcp`. It is off until you turn it on, on the
Platform page under AI Access. Each assistant gets one of two kinds of access:

- Read only: domains, aggregate reports, senders, intake status, and the
  blocklist
- Read and change: also checks domains, reads mailboxes now, and edits the
  blocklist. It never deletes reports or changes settings

Text in reports, such as an organization's name, comes from other mail systems
and reaches the assistant as it is. Give change access only to an assistant
that asks before it acts.

To connect:

- **As an app.** In claude.ai, add the endpoint as a custom connector, then
  sign in to DMARCo, choose the access, and allow it. Claude Code does the same
  when you add the endpoint without a token. The app stays connected while it
  is used at least every 90 days, and you can disconnect it on the AI Access
  tab.
- **With an MCP token.** Create one on the AI Access tab, and send it as a
  Bearer token. With Claude Code:

  ```bash
  claude mcp add --transport http dmarco https://dmarc.example.com/api/v1/mcp \
    --header "Authorization: Bearer <mcp token>"
  ```

claude.ai connects from Anthropic's servers, so DMARCo has to be reachable from
the internet over HTTPS, with a publicly trusted certificate and an IPv4
address. Claude Code connects from your own machine.

### Notifications

Notifications stay on the dashboard's Notifications page for a year. To get
them elsewhere too, add channels on the Platform page under Notifications, and
choose which kinds each one receives:

- Email, once outgoing email is set up
- [ntfy](https://ntfy.sh), for push notifications. Anyone who knows a topic's
  name on ntfy.sh can read it, so use a name nobody would guess, or a protected
  topic
- Discord, with a channel's webhook URL
- A webhook of your own, described in the
  [backend's README](https://github.com/dmarcoapp/backend#notifications)

The Test button checks a channel, and the Notifications page shows which
channels got each notification.

Security alerts (new sign-ins, password and two-factor changes) never go to a
channel, because a channel may be shared. They appear on the dashboard, and are
emailed to you when outgoing email is set up. If one was not you, change your
password on your profile page, which signs out every other session, or on the
server:

```bash
docker compose exec php bin/console app:user:reset-password
```

### Prometheus metrics

DMARCo exposes per-domain policy and results, report counts, mailbox health,
queue lengths, and whether an update is out. Switch on the endpoint on the
Platform page, under Monitoring, and create a token, which is shown once. Then
add a job to Prometheus:

```yaml
scrape_configs:
  - job_name: dmarco
    scheme: https
    metrics_path: /api/v1/metrics
    authorization:
      credentials: <metrics token>
    static_configs:
      - targets: ['dmarc.example.com']
```

While it is off it answers `404`, and without the token `401`. The
[backend's README](https://github.com/dmarcoapp/backend#metrics) lists every
metric.

### Behind a proxy or a tunnel

When nginx, Traefik, a load balancer, or a tunnel such as Cloudflare's already
handles TLS, Caddy should serve plain HTTP on a local port. In `.env`:

```bash
CADDY_SITE_SCHEME=http
```

Leave `APP_SCHEME` on `https`, because that is what browsers use. Then, in a
`compose.override.yaml` next to `compose.yaml`:

```yaml
services:
  caddy:
    ports: !override
      - "127.0.0.1:8080:80"
```

`!override` needs Docker Compose 2.24 or newer. Run `docker compose up -d`,
then point your proxy at `http://127.0.0.1:8080`. A proxy in Docker can join
this stack's network instead and reach `caddy:80`.

The proxy has to pass the `Host` header through, because Caddy only serves
`APP_DOMAIN`. Traefik and most tunnels do this on their own, while nginx needs
`proxy_set_header Host $host;`.

For [MCP](#ai-assistants-over-mcp) apps, pass `/.well-known/oauth-*` at the
root of the domain to DMARCo. Anything that keeps strangers out, such as an IP
allowlist or Cloudflare Access, has to let apps reach those paths,
`/api/v1/mcp`, `/api/v1/oauth/register`, and `/api/v1/oauth/token`. The rest
can stay behind it.

The mail gateway's port `25` still has to reach the server directly.

## Running it

```bash
cd dmarco

docker compose ps                 # what is running
docker compose logs -f            # follow everything
docker compose logs -f worker     # follow mailbox reading and report processing
docker compose restart php        # restart one part
docker compose down               # stop, keeping all data
```

### Upgrading

Run the installer in upgrade mode, in the install directory:

```bash
cd dmarco
DMARCO_UPGRADE=1 bash -c "$(curl -fsSL https://raw.githubusercontent.com/dmarcoapp/dmarcoapp/main/install.sh)"
```

It keeps your `.env` and asks only for what a new release needs. The database
migrates on start. `bash install.sh upgrade` in the install directory does the
same. Always upgrade this way, because some releases need steps only the
installer takes.

Until 1.0, upgrade one minor release at a time, such as 0.7 to 0.8 to 0.9.
Any release can bring breaking changes, and skipping releases is best effort.
Upgrading soon after each release is the easiest way.

To decide when new versions land, pin `BACKEND_VERSION` and `DASHBOARD_VERSION`
in `.env`. A backend and a dashboard of the same minor release work together:
`0.7` with `0.7.1`, but not `0.7` with `0.8`. The installer offers to align
the two pins, and moves `MAIL_INBOUND_VERSION` to `0.4`, the gateway's last
release, when it is empty, `latest`, or below `0.4`.

#### From 0.11

Run the installer as above. Nothing in `.env` changes. The migrations add SMTP
TLS and failure reports, and aggregate reports keep more fields from now on,
such as the envelope recipient.

- For the new report types, add the records under
  [SMTP TLS reports](#smtp-tls-reports) and [Failure reports](#failure-reports).
- The Reports menu item is now called Aggregate Reports.
- Security alerts no longer ask for confirmation, and the banner is gone.

To look up the reverse DNS name and sending service of sources stored before
0.11, run:

```bash
docker compose exec php bin/console app:dmarc:record:fill-hostnames
```

#### From 0.10

Run the installer as above. Nothing in `.env` changes. On start, the backend
recounts DMARC, SPF, and DKIM compliance as the share of aligned messages.
Under `p=none` reports used to show 100%, so expect lower, truer numbers.

Domain names are now stored in lower case, so a report finds its domain
whatever case it uses. Records stored before the upgrade have no From domain,
envelope sender, override reason, reverse DNS name, or sending service.

#### From 0.9

Run the installer as above. Nothing in `.env` changes. Notifications get their
own page and channels, and the page starts empty. The weekly overview switch
becomes an Email channel on the Platform page, under Notifications. It keeps
sending the weekly overview, and once outgoing email is set up, also the new
mailbox and DNS alerts. Untick them there if you would rather not get them by
email. The switch for sign-in alert emails is there too, under Account
Security.

The sidebar shows your version, and links here when a newer release is out. For
that, the backend asks GitHub once a day. You can switch this off on the
Platform page, under General.

#### From 0.8

Run the installer as above. Nothing in `.env` changes. It replaces the
`Caddyfile` for the [MCP endpoint](#ai-assistants-over-mcp) and restarts
Caddy, so redo any change you made to it. MCP stays off until you turn it on.

The blocklist now has separate sender and domain lists. Every entry without an
`@` becomes a domain entry, which drops reports about that domain and no longer
matches senders: `*example.com` used to match `noreply@example.com`. Check the
Domains tab, and add any sender you still want blocked under Senders, such as
`*@example.com`.

<details>
<summary>From 0.7 or earlier</summary>

#### From 0.7

Run the installer as above. Nothing in `.env` changes. The dashboard keeps
showing dates in UTC until you pick a time zone on the Platform page, under
General.

#### From 0.6

Run the installer as above. Nothing in `.env` changes, unless the two pins
are on different minor releases. On start, the backend fills in when each
domain last received a report from the reports already stored. Reports stored
before 0.5 show the webhook as the way they came in, because the mail gateway
posted them there.

#### From 0.5

From 0.6, Valkey keeps the cache and the work queues, in place of Redis and
RabbitMQ. Run the installer as above. Before the new version starts, it:

- Offers to raise `BACKEND_VERSION` to 0.6 when it is pinned below
- Stops the API and the mail gateway, lets the previous worker finish what is
  queued in RabbitMQ, then removes RabbitMQ and `RABBITMQ_PASSWORD` from `.env`

Mail that arrives in the meantime is retried by the servers sending it, and
mailboxes keep their reports until they are read. The data RabbitMQ and Redis
kept stays in their volumes, and the installer prints the command that deletes
it.

By hand, first let the previous version finish its queued work. Stop the API
and the gateway, and wait for the queue to empty:

```bash
docker compose stop php postfix processor
docker compose exec rabbitmq rabbitmqctl list_queues name messages
```

Once `messages` shows `0`, stop the worker and check once more, because the
worker queues follow-up work of its own:

```bash
docker compose stop worker
docker compose exec rabbitmq rabbitmqctl list_queues name messages
```

Then get the new `compose.yaml`, remove `RABBITMQ_PASSWORD` from `.env`, and
pull and start as above. Once everything works, remove what RabbitMQ and Redis
left behind:

```bash
docker volume rm dmarco_rabbitmq_data dmarco_redis_data
```

#### From 0.4 or earlier

From 0.5, outgoing email, report retention, IP lookups, the report domain, and
the webhook secret live in the database, the mail gateway runs only with the
`mail-gateway` profile, and DMARCo serves one account. Run the installer again
in the install directory and keep the existing `.env`:

```bash
cd dmarco
bash -c "$(curl -fsSL https://raw.githubusercontent.com/dmarcoapp/dmarcoapp/main/install.sh)"
```

It takes the install through the steps of 0.6 [from 0.5](#from-05) as well.
Before the new version starts, it also:

- Lets the previous version process the reports still queued for MinIO, on an
  install from 0.3 or earlier, then removes the MinIO settings and secrets
- Offers to raise `DASHBOARD_VERSION` when it is pinned below 0.5
- Stops when the database holds more than one account, lists them, and prints
  the command that deletes one with the previous version

Then it saves the old `.env` next to it, adds `APP_ENCRYPTION_KEY`, keeps the
mail gateway on, starts the new version, and removes the lines whose settings
the database took over. `REPORT_DOMAIN` becomes `MAIL_GATEWAY_DOMAIN`, which the
gateway still reads. Delete the saved copy once everything works, because it
holds those settings, passwords among them. The installer can be run again at
any point, and does each step only once.

By hand, empty the queues first, as [from 0.5](#from-05) describes. Up to 0.3,
a report went to a MinIO object store first, and the message queued for the
backend only pointed at it, so emptying the queue before the switch processes
those reports too. Then get the new `compose.yaml`, remove `RABBITMQ_PASSWORD`
from `.env`, and add:

```bash
APP_ENCRYPTION_KEY=<the output of openssl rand -hex 32>
COMPOSE_PROFILES=mail-gateway
```

Then pull and start as above. The backend takes the settings over on its first
start with the key, and the Platform page lists the lines of `.env` that can go.
Once `REPORT_DOMAIN` is gone, set `MAIL_GATEWAY_DOMAIN` to its value. Until
there is a key, the backend keeps reading those lines, as 0.4 did, and offers no
mailboxes or API keys. Once everything works, remove what the older releases
left behind:

```bash
docker volume rm dmarco_rabbitmq_data dmarco_redis_data dmarco_minio_data
rm -f secrets/s3_access_key.txt secrets/s3_secret_key.txt
```

</details>

### Backups

The database is the part you cannot rebuild:

```bash
docker compose exec -T database pg_dump -U dmarco dmarco | gzip > dmarco-$(date +%F).sql.gz
```

Keep `.env` and `secrets/` with it: restoring needs both, and
`APP_ENCRYPTION_KEY` decrypts the passwords in the dump. To restore into an
empty stack:

```bash
docker compose up -d database
gunzip -c dmarco-2026-01-31.sql.gz | docker compose exec -T database psql -U dmarco dmarco
docker compose up -d
```

## Troubleshooting

**No reports arrive from a mailbox.** Press Test on the mailbox and read its
log, which names every skipped message and why. If only some domains report,
check [the `_report._dmarc` record](#the-_report_dmarc-record):

```bash
dig +short TXT '*._report._dmarc.example.com'
```

It should print `"v=DMARC1"`.

**No reports arrive at the mail gateway.** Check the same record on
`MAIL_GATEWAY_DOMAIN`. Then check from another machine that port `25` is open,
because providers often block it: `nc -vz dmarc.example.com 25`. The rest is in
`docker compose logs postfix processor`.

**The gateway's reports stopped after a configuration change.** The processor
keeps every report the backend refuses, for example because the webhook secret
on the Platform page differs from `secrets/webhook_secret.txt`, and every report
that still fails after about five days. `docker compose logs processor` names
the cause. Fix it, then send the kept reports again:

```bash
docker compose exec processor npm run replay-dead-letter
```

**No notification emails arrive.** Send a test email from the Platform page,
which shows the mail server's answer. Then check that the Email channel is on
and ticks the kind you expect. The Notifications page shows which channels got
each notification, and `docker compose logs worker` has the rest.

**The site does not load over HTTPS.** Caddy needs ports `80` and `443` free,
and `APP_DOMAIN` pointing at this server. `docker compose logs caddy` says
which is missing.

**`password authentication failed for user "dmarco"`.** The database volume
kept the password of an earlier install. Running `install.sh` again sets it
from `.env`. By hand:

```bash
docker compose exec database psql -U dmarco -d postgres \
  -c "ALTER ROLE dmarco WITH PASSWORD 'POSTGRES_PASSWORD from .env'"
docker compose up -d
```

**Something else.** `docker compose ps` shows any container that is unhealthy,
and `docker compose logs <name>` shows why.

## Help and issues

Something broken, unclear, or missing?
[Open an issue](https://github.com/dmarcoapp/dmarcoapp/issues/new/choose)
here, whichever part it concerns. Please include the output of
`docker compose ps` and the relevant logs, minus anything sensitive.

Found a security vulnerability? Please follow [`SECURITY.md`](SECURITY.md)
instead of opening a public issue. Want to contribute code? See
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## What this repository is

The installer and the Compose stack, which runs the published images of:

- [`dmarcoapp/dashboard`](https://github.com/dmarcoapp/dashboard): the web UI
- [`dmarcoapp/backend`](https://github.com/dmarcoapp/backend): API, workers, mailbox reading, and report processing
- [`dmarcoapp/mail-inbound`](https://github.com/dmarcoapp/mail-inbound): the mail gateway, retired

## License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE) and
[`NOTICE`](NOTICE).
