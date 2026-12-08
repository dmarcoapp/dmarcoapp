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
> it is the issue tracker for the whole project. Whatever goes wrong, whichever
> component it comes from, report it here:
> [open an issue](https://github.com/dmarcoapp/dmarcoapp/issues/new/choose).

DMARC reports tell you which servers send mail using your domain, and whether
that mail passes SPF and DKIM. Mailbox providers send those reports as XML
attachments, every day, from every provider, for every domain. DMARCo collects
them, parses them, and turns them into something you can actually read: senders,
volumes, authentication results, and the traffic you did not expect.

Everything runs on your own machine, and no third-party service receives your
reports. DMARCo does look up the IP addresses that send mail as you, at
ipwho.is, the regional internet registries, and in DNS, to show who owns them,
where they are, and which sending service they belong to. It also asks GitHub
once a day for the latest release, to tell you when there is a newer one. You
can turn both off on the Platform page. An AI assistant you connect over
[MCP](#ai-assistants-over-mcp) reads what it asks for, and so does the company
that runs it.

```text
mailbox you already have  --IMAP-->  DMARCo  ->  dashboard
```

## What you get

- A dashboard that keeps aggregate, TLS, and failure reports apart, each with
  its own numbers and the trend behind them, over 7, 14, 30, or 90 days
- Mail that failed DMARC and was still delivered, mail receivers rejected or
  quarantined, and every domain's policy and pass rate side by side
- When each type of report last arrived, and a warning while a mailbox cannot
  be read
- Top senders, top failing sources, reporting organizations, and source
  countries
- Per-domain pages with the published DMARC record, a protection level, and
  DKIM and SPF alignment
- Report browsing with filtering, sorting, record details, and the raw XML
- SMTP TLS reports, which tell you whether other servers could deliver mail to
  yours over TLS, and why not
- DMARC failure reports, the single messages that failed, for the receivers
  that send them
- The aggregate, TLS, and failure reports a filter selects exported as CSV or
  JSON, and the TLS and failure reports counted on the dashboard and in the
  weekly overview
- Reports read from the mailboxes they already arrive in, over IMAP, from as
  many mailboxes as you like
- Optional report uploads through the API, with revocable keys
- A blocklist for reporters you do not care about
- Optional access for AI assistants such as Claude, over MCP, read only or
  with changes allowed, by token or by connecting the app from its own settings
- One account for you, with optional two-factor authentication by authenticator
  app
- Notifications on the dashboard, with a badge for new ones: a weekly overview,
  a mailbox that cannot be read, and a domain gone from DNS, each also sent by
  email, ntfy, Discord, or a webhook if you choose
- Alerts about sign-ins from new addresses, password changes, and two-factor
  changes, on the dashboard and by email
- Optional Prometheus metrics, behind a token
- Automatic deletion of reports past the retention window

## How it works

```text
mailbox -> IMAP -> worker -> PostgreSQL -> dashboard
```

The worker signs in to each mailbox you add, every 15 minutes unless you choose
otherwise, and stores the reports it finds. Reports can also be uploaded through
the API. Installs that received their reports through the
[mail gateway](#mail-gateway), the retired way in, keep it until they move to a
mailbox.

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
- Two CPU cores and 4 GB of memory are enough for a handful of domains
- A public IPv4 address, with ports `80` and `443` reaching the server
- A domain you can add DNS records to
- A mailbox for your DMARC reports that DMARCo can reach over IMAP, with TLS or
  STARTTLS. A dedicated one, such as `dmarc@example.com`, keeps the reports
  apart from other mail. Uploads through the API need none
- Optional: an SMTP account for outgoing mail, if you want the notification
  emails. Any provider works, including a free tier

## Install

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/dmarcoapp/dmarcoapp/main/install.sh)"
```

The installer checks your Docker setup, asks for your domain and how reports
should come in: from a mailbox over IMAP, through uploads with an API key, or
both. It asks for what the choice needs, such as
the mailbox's server and password, and checks that DMARCo can sign in. It
generates every password and secret, starts the stack, and creates your
account. It also asks which time zone the dashboard shows dates in, suggesting
the server's own. It takes a couple of minutes, most of it spent pulling images.

Outgoing email, report retention, IP lookups, and the time zone are set
afterwards, on the dashboard's Platform page.

Prefer to read before you run? The script is [install.sh](install.sh), and the
manual route is below.

### Manual install

```bash
git clone https://github.com/dmarcoapp/dmarcoapp.git dmarco
cd dmarco
cp .env.example .env
nano .env
```

Fill in the domains. Replace `generated` in `APP_SECRET` and
`POSTGRES_PASSWORD` with a long random string each, for example from
`openssl rand -hex 24`, and in `APP_ENCRYPTION_KEY` with the 64 characters of
`openssl rand -hex 32`. Now start everything:

```bash
docker compose up -d --wait
docker compose exec php bin/console lexik:jwt:generate-keypair --skip-if-exists
docker compose exec php bin/console app:user:create
```

`--wait` returns once every container reports healthy, which on the first run
means waiting for the database migrations. Sign in and add your mailbox on the
Platform page, under Report Intake.

## DNS records

The dashboard needs one record:

| Type | Name | Value |
| --- | --- | --- |
| `A` | `dmarc.example.com` | your server's IPv4 address |

An install that still runs the mail gateway needs more, see
[Mail gateway](#mail-gateway).

## Point a domain at DMARCo

Put the address of the mailbox your reports go to in the domain's DMARC record:

```text
_dmarc.example.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@example.com"
```

Sign in and add a domain, and DMARCo shows this record with the addresses it
takes reports at: the report address of each mailbox, and the mail gateway's
where it still runs.

`p=none` only asks for reports and changes nothing about how your mail is
delivered. Providers send them once every 24 hours, so the first numbers appear
a day or two after the record goes live.

Once you can see who sends mail as you, and everything legitimate passes, you
can move the policy to `p=quarantine` and then `p=reject`.

### The `_report._dmarc` record

A domain may not send its DMARC reports to an address on someone else's domain
unless that domain agrees to it. With reports going to `dmarc@example.com`,
watching `example.net` needs this record on `example.com`:

| Type | Name | Value |
| --- | --- | --- |
| `TXT` | `example.net._report._dmarc.example.com` | `v=DMARC1` |

Without it, every provider that follows the spec, which is all the large ones,
quietly stops sending you reports for `example.net`. A wildcard,
`*._report._dmarc.example.com`, covers every domain at once. It also lets
strangers aim their reports at the mailbox, which costs a little wasted
processing and nothing else.

You need no record when the watched domain and the report address sit under
the same registered domain, such as watching `example.com` with reports going to
`dmarc@example.com` or to `dmarc.example.com`. For the same reason, the report
address has to be on a domain you can add records to: reports for your domains
cannot go to an address at a mail provider's domain.

### SMTP TLS reports

Servers that send mail to your domain can also report whether they managed to
do it over TLS, and why not when they did not. Ask for these reports with a
TXT record that points at the same mailbox:

```text
_smtp._tls.example.com.  TXT  "v=TLSRPTv1; rua=mailto:dmarc@example.com"
```

They are of most use with MTA-STS or DANE, which tell senders that your mail
server must be reached over TLS. DMARCo shows them on the TLS Reports page.

### Failure reports

A `ruf` address in the DMARC record asks receivers for a report on each message
that fails DMARC, as it fails:

```text
_dmarc.example.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@example.com; ruf=mailto:dmarc@example.com"
```

Not every receiver sends them. Those that do may include the message itself,
so a failure report can hold personal data. DMARCo keeps each one whole on the
Failure Reports page, and deletes it with the other reports when the retention
window runs out. A `ruf` address on another domain needs the same
[`_report._dmarc` record](#the-_report_dmarc-record) as a `rua` address.

## Report intake

Mailboxes, API keys, and the mail gateway's settings are on the dashboard's
Platform page, under Report Intake. Any of them can carry reports for any of
your domains, side by side.

### Mailboxes over IMAP

Add a mailbox with its server, username, and password, an app password where
the provider offers one. DMARCo stores the password encrypted with
`APP_ENCRYPTION_KEY` and never shows it again.

- It connects with TLS or STARTTLS only, and checks the server's certificate.
- It reads every 15 minutes by default. The first read goes back 30 days.
- It fetches messages without marking them read, and leaves every message
  that is not a report as it was.
- Every report attached to a message is read. Once they are all stored, the
  email is marked read, moved to another folder, marked deleted, or left alone,
  as you choose. DMARCo never expunges.
- At most 100 messages per read, none over 10 MB.
- After five failed reads in a row, the mailbox is tried hourly until a read
  works again.

The Test button signs in and lists the folders, and the log shows what each read
found and skipped. The same is available on the server:

```bash
docker compose exec php bin/console app:intake:mailbox:list
docker compose exec php bin/console app:intake:mailbox:test <name>
docker compose exec php bin/console app:intake:mailbox:poll <name>
```

### Upload endpoint

On the Platform page, under Report Intake, switch on the API and its upload
endpoint, create a key, and send each report file, as XML, the JSON of an SMTP
TLS report, or the gzip or zip it came in, up to 10 MB:

```bash
curl --fail -X POST \
  -H "Authorization: Bearer $DMARCO_API_KEY" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @report.xml.gz \
  https://dmarc.example.com/api/v1/intake/reports
```

The answer is `202` when the report is stored, `200` when it was stored before,
and `422` with the reason when the file is not a report. Each address may make
600 requests an hour. Only a hash of each key is kept, so a lost key is revoked
and replaced. While the API or the upload endpoint is off, it answers `404`.

### Mail gateway

The older way in, now retired. Postfix receives report email on port `25` for
a domain whose `MX` record points here, ClamAV scans each attachment, and the
reports are posted to the backend with a signed webhook.

New installs cannot pick it. An install that already used it keeps it, with
`mail-gateway` in `COMPOSE_PROFILES`, on its last release, `0.4`, which gets no
more updates, security fixes included. A later release removes it, so move to
a mailbox before then.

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
Docker mounts the file into the container keeping the owner and mode it has
here, and the gateway's processor runs as an unprivileged user that is not you,
so the file is `0644`, and the `0700` directory around it keeps other users on
the host away from it.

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
`secrets/cloudflare_token.txt`, with the same modes as the webhook secret, then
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

## Configuration

`.env` holds the infrastructure. Change a setting, then run `docker compose up
-d` to apply it.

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

Everything else is on the dashboard's Platform page and kept in the database:
report retention, IP lookups, the update check, the time zone, outgoing email
and its sender address, mailboxes, the API switches, API keys, the webhook's
domain and secret, and notification channels. Outgoing email is optional, and
the page sends a test email to check it.

The time zone only changes what the dashboard shows: dates and times appear in
it. `docker compose exec php bin/console app:platform:timezone Europe/Budapest` sets
it from the server.

Keep `APP_ENCRYPTION_KEY` with your backups. Without it, the stored passwords
cannot be read, and each has to be entered again.

### Your account

DMARCo has no sign-up page. Accounts are made on the server, which is also
where you fix one:

```bash
docker compose exec php bin/console app:user:create              # create it
docker compose exec php bin/console app:user:reset-password      # forgot the password
docker compose exec php bin/console app:user:disable-two-factor  # lost the authenticator app
```

None of this needs outgoing mail. Two-factor authentication is off until you
turn it on in your profile, with any authenticator app.

### AI assistants over MCP

DMARCo can answer AI assistants through the Model Context Protocol, at

```text
https://dmarc.example.com/api/v1/mcp
```

It is off until you turn it on, on the Platform page under AI Access. Each
assistant gets one of two kinds of access:

- Read only: domains, reports, senders, intake status, and the blocklist
- Read and change: also checks domains, reads mailboxes now, and edits the
  blocklist, but never deletes reports or changes settings

Report emails are written by other mail systems, and text in them, such as an
organization's name, reaches the assistant as it is. Give change access only to
an assistant that asks before it acts.

An assistant connects in one of two ways:

- **Connecting the app.** In claude.ai, add the endpoint as a custom connector.
  It opens DMARCo, where you sign in, choose the access, and allow it. Claude
  Code does the same when you add the endpoint without a token. The app stays
  connected while it uses DMARCo at least every 90 days, and the AI Access tab
  lists it, where you can disconnect it.
- **An MCP token.** Create one on the AI Access tab, and send it as a Bearer
  token. With Claude Code:

  ```bash
  claude mcp add --transport http dmarco https://dmarc.example.com/api/v1/mcp \
    --header "Authorization: Bearer <mcp token>"
  ```

claude.ai connects from Anthropic's servers, not from your browser, so DMARCo
has to be reachable from the internet over HTTPS, with a publicly trusted
certificate and an IPv4 address. Claude Code connects from your own machine.

### Notifications

Every notification is kept on the dashboard's Notifications page for a year, and
the bell at the top shows how many you have not seen. Channels also send them
on. Add them on the Platform page under Notifications, and tick which kinds go
to each:

- Email, to your account's address or another one, once outgoing email is set
  up
- [ntfy](https://ntfy.sh), for push notifications on your phone, from ntfy.sh
  or your own ntfy server. Anyone who knows a topic's name on ntfy.sh can read
  it, so use a name nobody would guess, as the dashboard suggests, or a topic
  that needs a token or a password
- Discord, with a webhook URL from a channel's Integrations settings
- A webhook of your own. The
  [backend's README](https://github.com/dmarcoapp/backend#notifications)
  describes what it receives and how to check its signature

Send Test on a channel shows whether it works. A channel that fails says why,
and the Notifications page shows which channels got each notification.

Sign-ins from a new address, password changes, and two-factor changes never go
to a channel, because a channel may be shared. They are emailed to your
account's address when outgoing email is set up, and the dashboard shows them
too. Without outgoing email, you see them at the latest the next time you sign
in. There is nothing to confirm: if one was not you, change your password on
your profile page, which signs out every other session, or on the server:

```bash
docker compose exec php bin/console app:user:reset-password
```

### Prometheus metrics

DMARCo can give Prometheus its numbers: reports of each type, DMARC results and
SMTP TLS sessions per domain over the last seven full days and for yesterday,
failure reports, each domain's published policy, when reports last arrived, the
health of each mailbox, the length of the work queues, and whether a newer
release is out. On the Platform page, under
Monitoring, switch on the metrics endpoint and create a token. The token is
shown once, and creating another replaces it. Then add a job like this to
Prometheus:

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

While the endpoint is off it answers `404`, and without the token `401`. The
[backend's README](https://github.com/dmarcoapp/backend#metrics) lists every
metric.

### Behind a proxy or a tunnel

If something in front of DMARCo already terminates TLS, an existing nginx or
Traefik, a load balancer, or a tunnel such as Cloudflare's, then Caddy should
neither bind ports `80` and `443` nor ask for a certificate of its own.

In `.env`, tell Caddy to serve plain HTTP, and leave the address browsers use
alone:

```bash
CADDY_SITE_SCHEME=http
```

`APP_SCHEME` stays `https`, because that is what browsers reach. The backend is
told the same, so it keeps marking cookies secure.

Then bind Caddy to a local port instead of `80` and `443`, in a
`compose.override.yaml` next to `compose.yaml`:

```yaml
services:
  caddy:
    ports: !override
      - "127.0.0.1:8080:80"
```

`!override` replaces the published ports instead of adding to them, and needs
Docker Compose 2.24 or newer. Run `docker compose up -d` to apply it, then point
your proxy at `http://127.0.0.1:8080`. A proxy that runs in Docker itself can
skip the published port and join this stack's network instead, where the whole
application answers as `caddy:80`.

Caddy serves only the site that matches `APP_DOMAIN`, so the proxy has to pass
that name through. Traefik and most tunnels do so without being asked, while
nginx needs `proxy_set_header Host $host;`, because it otherwise sends the
address of the upstream.

Apps that connect to the [MCP endpoint](#ai-assistants-over-mcp) look up its
sign-in addresses under `/.well-known/oauth-` at the root of the domain, so the
proxy has to pass those paths to DMARCo instead of answering `/.well-known/`
itself. Anything in front that keeps strangers out, such as an IP allowlist, a
password prompt, or Cloudflare Access, has to let the app reach those paths,
`/api/v1/mcp`, `/api/v1/oauth/register`, and `/api/v1/oauth/token`. The rest,
the page where you allow the app included, can stay behind it, because your
own browser opens it.

With the mail gateway, port `25` still has to reach this server directly,
because no HTTP proxy or tunnel carries SMTP.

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

Run the installer from GitHub in the install directory, in upgrade mode:

```bash
cd dmarco
DMARCO_UPGRADE=1 bash -c "$(curl -fsSL https://raw.githubusercontent.com/dmarcoapp/dmarcoapp/main/install.sh)"
```

It always runs the current installer and stack, reuses the answers already in
`.env`, and asks only when a release needs something `.env` does not hold.
Database migrations run on start. Upgrade this way every time, even when a
release seems to change only the images: whatever else a release needs is in
the installer, and nowhere else.

Until 1.0, upgrade one minor release at a time, such as 0.7 to 0.8 to 0.9,
without skipping one. Any release can still bring breaking changes, and the
installer keeps the steps of earlier releases, but carrying an install across
several releases at once is best effort. The easiest way is to upgrade soon
after each release comes out.

The installer also keeps a copy of itself in the install directory, from 0.6
on. `bash install.sh upgrade` there does the same as the command above: it
fetches the current installer first and continues with that one.

Pin `BACKEND_VERSION` and `DASHBOARD_VERSION` in `.env` to release tags if you
would rather decide when new versions land. From 0.7 on, every minor release
ships the backend and the dashboard together, and the rule is simple: a
dashboard works with a backend of the same minor release. `0.7` and `0.7.1` go
together, `0.7` and `0.8` do not. When the two pins are on different minor
releases and one is 0.7 or later, the installer offers to raise the older one.
It sets `MAIL_INBOUND_VERSION` to `0.4`, the mail gateway's last release, when
it is `latest` or older.

#### From 0.11

Run the installer as above. Nothing in `.env` changes. The database migrations
on start add the tables for SMTP TLS reports and failure reports, and keep more
of what each aggregate report says from now on, such as the envelope recipient.
Reports stored before the upgrade do not have these fields.

To get the new report types, add the records described under
[SMTP TLS reports](#smtp-tls-reports) and [Failure reports](#failure-reports).
The Reports menu item is now called Aggregate Reports.

Sign-ins from a new address, and password and two-factor changes, no longer
wait for a confirmation: they stay on the Notifications page, and the banner
at the top of the dashboard is gone.

Sources of records stored before 0.11 have no reverse DNS name or sending
service. To look them up, run:

```bash
docker compose exec php bin/console app:dmarc:record:fill-hostnames
```

#### From 0.10

Run the installer as above. Nothing in `.env` changes. On start, the backend
recounts the DMARC, SPF, and DKIM compliance of the reports already stored, as
the share of messages that align. Under `p=none` a report used to show 100%
whatever it held, so expect lower, truer numbers for such domains.

It also writes the domains of stored domains and reports in lower case, where
that spelling is not already taken. From now on a report finds its domain
whatever case the reporter writes it in.

Records stored before the upgrade have no From domain, envelope sender, or
override reason, and their sources no reverse DNS name or sending service:
DMARCo did not keep these before 0.11.

#### From 0.9

Run the installer as above. Nothing in `.env` changes. Notifications get their
own page, and channels. The weekly overview switch becomes an Email channel on
the Platform page, under Notifications, which keeps sending the weekly overview
if it was on. It also sends the new alerts, about a mailbox that cannot be read
and a domain gone from DNS, once outgoing email is set up. Untick them there if
you would rather only see them on the dashboard. The switch for sign-in alert
emails is there too, under Account Security.

The Notifications page starts empty: notifications sent before the upgrade are
not on it.

The sidebar shows the version you run, and a link to these steps when a newer
release is out. To know that, the backend asks GitHub for the latest release
once a day. Switch it off on the Platform page, under General.

#### From 0.8

Run the installer as above. Nothing in `.env` changes. It replaces the
`Caddyfile`, which now passes the [MCP endpoint](#ai-assistants-over-mcp)'s
sign-in addresses to the backend, and restarts Caddy. If you changed the
`Caddyfile` yourself, make the change again. MCP stays off until you turn it
on.

The blocklist now has two lists, senders and domains. Every entry without an
`@` becomes a domain entry: it drops the reports about a matching domain,
whoever sends them, and no longer matches the address a report email comes
from. In 0.8 such an entry could only match a sender through a wildcard, as
`*example.com` matched `noreply@example.com`. After the upgrade, look through
the Domains tab of the Blocklist page, and block any sender you still want
blocked again under Senders, with an `@`, such as `*@example.com`.

#### From 0.7

Run the installer as above. Nothing in `.env` changes. The dashboard keeps
showing dates in UTC until you pick a time zone on the Platform page, under
General.

#### From 0.6

Run the installer as above. Nothing in `.env` changes, unless the two pins
are on different minor releases. On start, the backend fills in when each domain last received a report
from the reports already stored. Reports stored before 0.5 show the webhook as
the way they came in, because the mail gateway posted them there.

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

### Backups

Everything durable lives in Docker volumes. The database is the part you cannot
rebuild:

```bash
docker compose exec -T database pg_dump -U dmarco dmarco | gzip > dmarco-$(date +%F).sql.gz
```

Keep a copy of `.env` and `secrets/` with it, because restoring needs both, and
`APP_ENCRYPTION_KEY` in `.env` is what reads the passwords in the dump. To
restore into an empty stack:

```bash
docker compose up -d database
gunzip -c dmarco-2026-01-31.sql.gz | docker compose exec -T database psql -U dmarco dmarco
docker compose up -d
```

## Troubleshooting

**No reports arrive from a mailbox.** Open the mailbox on the Platform page and
press Test, then look at its log. A sign-in that fails names the reason, and the
log names every message that was skipped and why. If reports arrive for some
domains only, check [the `_report._dmarc` record](#the-_report_dmarc-record) on
the report address's domain:

```bash
dig +short TXT '*._report._dmarc.example.com'
```

It should print `"v=DMARC1"`.

**No reports arrive at the mail gateway.** Check the authorization record as
above, on `MAIL_GATEWAY_DOMAIN`. Then check that port `25` reaches the server,
from another machine: `nc -vz dmarc.example.com 25`. Providers often block it by
default. Finally look at `docker compose logs postfix processor`.

**The gateway's reports stopped after a configuration change.** When the
backend refuses report email for a reason that waiting cannot fix, such as a
webhook secret that differs between the Platform page and
`secrets/webhook_secret.txt`, the processor keeps each refused report instead
of dropping it. So does a report that still fails after about five days of
retries, which is what happens while the webhook is switched off. `docker
compose logs processor` names the cause. Fix it, then send the kept reports
through again:

```bash
docker compose exec processor npm run replay-dead-letter
```

**No notification emails arrive.** DMARCo sends mail only when outgoing email
is set up on the Platform page. Send a test email from there, which shows the
mail server's answer. Then check, under Notifications on the same page, that
the Email channel is on and ticks the kind you expect. The Notifications page
shows, for each notification, whether each channel got it, and
`docker compose logs worker` has the rest.

**The site does not load over HTTPS.** Caddy needs ports `80` and `443` free,
and `APP_DOMAIN` has to resolve to this server before it can get a certificate.
`docker compose logs caddy` says which of the two went wrong.

**`password authentication failed for user "dmarco"`.** The database still has
the password of an earlier install. Postgres reads `POSTGRES_PASSWORD` only when
it creates its data directory, and Docker volumes outlive the directory you
installed into, so a reinstall with fresh secrets cannot sign in to the data it
finds. Running `install.sh` again sets the stored password from `.env`. By
hand, with the value from `.env`:

```bash
docker compose exec database psql -U dmarco -d postgres \
  -c "ALTER ROLE dmarco WITH PASSWORD 'POSTGRES_PASSWORD from .env'"
docker compose up -d
```

**Something else.** `docker compose ps` shows any container that is unhealthy,
and `docker compose logs <name>` shows why.

## Help and issues

Something broken, unclear, or missing? Open an issue here, in this repository:

- [Report a problem](https://github.com/dmarcoapp/dmarcoapp/issues/new/choose):
  installation, upgrades, mail delivery, the dashboard, the API, anything
- [Suggest a feature](https://github.com/dmarcoapp/dmarcoapp/issues/new/choose)

Include the output of `docker compose ps` and the relevant `docker compose
logs`, and leave out anything sensitive.

Found a security vulnerability? Please do not open a public issue. See
[`SECURITY.md`](SECURITY.md) instead.

Want to contribute code? See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## What this repository is

The installer and the Compose stack. The application itself is developed in
three repositories, and this stack runs their published images:

- [`dmarcoapp/dashboard`](https://github.com/dmarcoapp/dashboard): the web UI
- [`dmarcoapp/backend`](https://github.com/dmarcoapp/backend): API, workers, mailbox reading, and report processing
- [`dmarcoapp/mail-inbound`](https://github.com/dmarcoapp/mail-inbound): the mail gateway, retired

## License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE) and
[`NOTICE`](NOTICE).
