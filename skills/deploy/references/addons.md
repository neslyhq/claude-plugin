# Backing services (addons)

Contents: the rule · catalog · SQL naming · previews · mail vs mailapi ·
sms · whatsapp · voice · model · removing.

## The rule

If the app needs a database, cache, mail, storage or login, ask the platform
first: `nesly addon add <type> --yes --json` (MCP `add_addon`). The variables
arrive on the next deploy. An app whose setup screen, README or code names
`DATABASE_URL`, `SMTP_URL`, `REDIS_URL` or `MONGODB_URI` means an addon
exists. Never search the machine for those values.

`nesly deploy` itself creates the database or cache the build's own plan
names from a driver in the dependency manifests (`pg`, `pgx`, `ioredis`, ...,
the same line as `model: needs postgres (dependency pgx)`) before the build and
says so: `Addon postgres: created (detected: dependency pgx)`, `addons[]` with
`source`. Two more signals name a service outright: a root `docker-compose.yml`
or `compose.yaml` service (postgres, mysql/mariadb, redis/valkey, mongo) that
starts by default and the app is wired to (`depends_on`, `links`, an environment
value), and the add-ons of a Heroku `app.json`. A compose file under
`.devcontainer`, a test or override file, a profiled service, or a database
nothing is wired to is not read. When the repository names exactly one database
this way it is the choice. A repository the platform clones itself (git deploy)
is read the same way; the deploy log says `addon postgres: created (detected: ...)`.
`[[addon]]` in nesly.toml wins; `--no-addons` (MCP `no_addons`) skips
it. An app with drivers for several databases and no compose/app.json choice
gets none of them (row `action: "not_created"` with its `command`): ask which one.

When credentials of the person's own provider are needed (sms, mailapi,
whatsapp, voice), ask the person for them and pass them on standard input
(`--credentials-file -`); never look for them, never put them in the chat
history, a file in the repository, or a command line.

## Catalog

| type | injects |
|---|---|
| `postgres`, `mysql`, `mssql`, `mongo` | `DATABASE_URL` / `MONGODB_URI`, spelled for the driver the build found |
| `mongo` | MongoDB-compatible, not MongoDB: FerretDB on PostgreSQL. No multi-document transactions, no change streams, no collation in indexes (Parse Server needs `createIndexUserUsernameCaseInsensitive`/`createIndexUserEmailCaseInsensitive` set to false; Rocket.Chat does not start). Do not change the app's code to work around it; say so |
| `valkey` | `REDIS_URL` / `VALKEY_URL`; a server of the project's own, any key and channel name works |
| `bucket` | `AWS_*` (S3-compatible); `--mount <path>` also shows it as a directory (files the app writes to its own disk, e.g. `App_Data`, are kept); repeat `--mount` for several, each its own folder of the one bucket (the flags name the whole set). A deploy mounts every directory the repository declares (Dockerfile `VOLUME`, root compose volumes) |
| `sqlite` | `NESLY_SQLITE_PATH`, `NESLY_SQLITE_REPLICA_URL` next to the bucket's `AWS_*`; `--path <file>` names the app's SQLite file (see `## sqlite`) |
| `oidc` | `OIDC_*` (issuer URL, client id and secret) — login for the app |
| `mail` | `SMTP_URL`, `SMTP_HOST/PORT/USER/PASSWORD/FROM`, `MAIL_*` |
| `mailapi`, `sms`, `voice`, `whatsapp` | the person's own provider account, below |
| `sip` | a SIP account on the platform's border controller: `SIP_URI`, `SIP_USERNAME`, `SIP_PASSWORD`, `SIP_DOMAIN`, `SIP_PROXY`, `SIP_TRANSPORT=tls`; register over TLS, the app opens no UDP port |
| `model` | an OpenAI-compatible base URL, key and model name |

## SQL naming

A SQL database also arrives under the names the framework reads: Laravel gets
`DB_URL` and `DB_CONNECTION/DB_HOST/DB_PORT/DB_DATABASE/DB_USERNAME/
DB_PASSWORD`; .NET gets `ConnectionStrings__Default`. A value the project sets
itself wins.

## Production and previews

The addon's database is the production one. A **preview** gets a database of
its own, empty on the first preview and shared by the project's previews
(Postgres, MySQL, MS SQL, MongoDB, Valkey, buckets): nothing to set up. Never
point a preview at production data unless the person asks for exactly that.

With an addon present and the code carrying its own address
(`postgres://localhost/…`, `Server=localhost;…`, a compose service name):
`nesly fix dsn --yes` (MCP `fix_dsn`, `apply=true`; without `--yes` it only
prints the diff). It changes exactly the connection string and nothing else.
No addon yet: it refuses and names `nesly addon add postgres`.

## mail and mailapi

`mail` is the platform relay. `mailapi` is outgoing mail through the person's
own account at resend, sendgrid, postmark, mailgun or ses over the provider's
HTTPS API (provider SMTP ports are closed from apps): `--provider`,
`--sender <verified From>`, credentials on stdin. It injects the provider's SDK
names plus `MAIL_PROVIDER`, `MAIL_API_URL`, `MAIL_FROM`. A project holds one of
the two.

## sms

The person's own account at twilio, plivo, telnyx, netgsm, iletimerkezi or
verimor: `--provider`, `--sender`, credentials as `NAME=VALUE` lines on stdin.
It injects the provider's SDK names plus `SMS_PROVIDER`, `SMS_API_URL`,
`SMS_SENDER`, `SMS_USER/PASSWORD/API_KEY/API_SECRET`. The platform sends no
SMS. Run again with new credentials to replace them.

## whatsapp

The person's own WhatsApp Business Cloud API, credentials on stdin:
`WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_BUSINESS_ACCOUNT_ID`,
`WHATSAPP_VERIFY_TOKEN` (generated if none), `META_APP_SECRET`,
`WHATSAPP_API_URL`. The webhook is the app's own HTTPS URL. The platform sends
nothing; App Review and templates are the person's.

## voice

The person's own account at twilio, verimor (Bulut Santral), plivo or netgsm:
`--provider`, `--caller-id`, credentials on stdin. It injects the provider's
SDK names plus `VOICE_PROVIDER`, `VOICE_API_URL`, `VOICE_CALLER_ID`,
`VOICE_WEBHOOK_SECRET`, `VOICE_API_KEY/API_SECRET`. HTTPS and webhooks only:
the webhook is the app's own HTTPS URL, media stays at the provider (a SIP
stack is the `sip` addon).

## model

`nesly addon add model <id>` takes an id from `nesly models list` (Pro plan);
the app gets `OPENAI_BASE_URL` and `OPENAI_API_KEY` too unless the project sets
its own.

## sqlite

`nesly addon add sqlite --path data/app.db --yes --json` (or `[[addon]] kind = "sqlite"`
with `path` in nesly.toml) for an app whose data lives in one SQLite file. The running
database lives on the instance's local disk; the app must accept WAL journal mode
(one that sets DELETE, TRUNCATE, PERSIST, MEMORY or OFF can fail with `database is
locked`; set the app's own journal mode setting to WAL). Do not delete, rename or
recreate the file. The platform restores it from a copy in the
project's bucket when the app starts and streams it back about once a second. The
bucket is created when the project has none (the answer says `bucket: created (needed
by sqlite)`); the copy counts in its storage. One instance runs: a crash loses at
most the last second, a deploy waits about a minute for the old instance. Ask the
person for the file when the code does not name it; never guess the path. Refused:
a project with a worker or more than one service, `/`, `/tmp`, `:memory:`, system
paths, a path under the bucket's `--mount`; `addon rm bucket` while it exists;
`deploy --image`; a rollback to a release built before it (deploy that commit
again from source). The platform makes the database WAL mode itself: do not change the
app's journal mode. If the app already has a database path or data directory setting, no code change is needed: give the sqlite addon the path `<dir>/<file>.db` (the file the app opens there) and point the setting at it; `/tmp` cannot be used. Only the database file is kept, not other files in that directory. Where it is not open for the account yet, the CLI says so: use
`postgres` instead.

## Removing

`nesly addon rm <type>` cuts access and needs an explicit yes plus the person's
approval (exit 6; several projects: `--project a,b,c`, one approval). A database's data is
held for the recovery window (30 days) and then deleted; adding the addon again gives an
empty database. To delete a whole project use
`nesly project delete <name> --yes` alone: it parks the database for
`project restore`.
