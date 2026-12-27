# Configuring the app: nesly.toml, `build set`, `env set`

Contents: precedence · which key lives in which table · the same settings
from the CLI · start and release commands · environment variables · the names
the platform injects · files that do not upload · your own Dockerfile · check
the file.

Everything here is optional: the platform detects the project and a deploy
works without a file. Write a key only to change what the platform chose.
`nesly init` writes a starting file for any project it recognises (a
JavaScript framework, Go, Python, PHP, .NET, Ruby, Java, Rust or a Dockerfile)
and never overwrites an existing one; `nesly app validate` checks it. The file lives in the repository root, so it is
reviewed with the code and travels with a fork and with a rollback.

Every key, with default and what a wrong value does: the docs site's `/docs/config/` page; `nesly docs "<question>"` finds it as the first hit and prints its full URL.

## Precedence

A flag on `nesly deploy` (`--start`, `--release`, `--install`, `--command`,
`--output`, `--memory`, `--port`) wins over everything for that one deploy and
changes nothing on disk or on the project. `nesly.toml` in the repository wins over the project's saved settings
(`nesly build set`, `nesly env set`), which win over a Procfile and over
detection. A setting saved with `build set` for a key the file also sets has no
effect; edit the file instead.

## Which key lives in which table

A key under the wrong table is ignored with `unknown key "…" ignored`: the
message names neither the right table nor the line. The classic mistake is
`release` under `[build]` (it is `[deploy]`) or `start` under `[deploy]` (it
is `[build]`).

```toml
[project]
name = "my-app"

[build]
root = "apps/web"
install = "npm ci"
command = "npm run build"
start = "node server.js"
dockerfile = "deploy/Dockerfile"

[deploy]
release = "node migrate.js"
timeout = "10m"

[resources]
memory = "512Mi"

[web]
port = 8080

[health]
path = "/healthz"
status = 200

[env]
APP_DB_URI = "${{postgres.DATABASE_URL}}"
APP_HOST = "0.0.0.0"

[[addon]]
kind = "postgres"

[[worker]]
name = "queue"
command = "node worker.js"
```

- `[build]` also takes `output` (the directory a static site is served from),
  `machine`, `secrets_scan_omit`, `rescue` and the `[build.args]` table
  (Dockerfile `ARG` values). `output` (a static site) and `start` (a server)
  do not go together: `start` wins.
- `[[addon]]` also takes `mount` or `mounts = [...]` (kind `bucket`), `model` (kind `model`) and `path` (kind `sqlite`, required for it).
- `[[redirect]]` (`from`, `to`, `status`), `[[header]]` (`for`, `values`) and
  `[[rewrite]]` (`from`, `to`) shape a site's responses.
- `release` and `timeout` are `[deploy]` keys: a release command is not a
  build step.

## The same settings from the CLI

```sh
nesly build set --start "node server.js"
nesly build set --release "node migrate.js"
nesly build set --install "npm ci" --command "npm run build" --output dist
nesly build set --root apps/web --dockerfile deploy/Dockerfile --memory 512Mi
nesly build set --port 7860
nesly build set --worker queue="node worker.js"
nesly build show --json
```

`--start`, `--install`, `--command`, `--output`, `--root` and `--dockerfile`
set the `[build]` keys of the same name; `--release` is `[deploy] release`;
`--memory` is `[resources] memory`; `--port` is `[web] port`; `--worker
name="command"` is one `[[worker]]`. An empty value (`--start ""`) clears the
saved setting. Run in a directory whose `nesly.toml` already holds the key,
`build set` refuses it (exit 2): the file would win, so edit the file.

## Start and release commands

`start`, `release` and every worker `command` run through `/bin/sh -c`, in an
environment that already holds the variables the platform injects (below). So
`$PORT`, `$PGHOST`, `&&` and pipes work as in a shell. An app configured by
command-line flags needs no env mapping: put the shell variables in the command.

```toml
[build]
start = "myapp serve --db-host $PGHOST --db-port $PGPORT --db-user $PGUSER --db-name $PGDATABASE --port $PORT"

[deploy]
release = "myapp migrate --db-host $PGHOST --db-user $PGUSER --db-name $PGDATABASE"
```

`$NAME` is read by the shell when the command runs. `${{addon.NAME}}` is
different: it is resolved by the platform when it deploys, and only in an
environment variable's value or in `[env]` (next section), never inside a
command.

## Environment variables

```sh
nesly env set LOG_LEVEL=info
nesly env set DATABASE_URL < connection.txt
nesly env set --from-file .env
nesly env set REDASH_DATABASE_URL='${{postgres.DATABASE_URL}}'
nesly env set SESSION_SECRET --generate
nesly env refs --json
```

- A value may be `${{addon.NAME}}`, single-quoted so the shell leaves it
  alone: the platform resolves it on every deploy, the stored value stays the
  reference. `nesly env refs` lists the addon names and keys that resolve now;
  `${{project.URL}}`, `${{project.HOST}}` and `${{project.NAME}}` work without
  an addon.
- Use it when the app reads a variable under its own name (`APP_DB_URI`) and
  the platform injects the same value under another (`DATABASE_URL`).
- The same pairing in the file, committed with the code, is the `[env]` table:
  `APP_DB_URI = "${{postgres.DATABASE_URL}}"`. Names are letters, digits and
  `_`; `PORT` is the platform's and is refused; a reference to an addon or a
  name the platform does not inject is an error (`nesly app validate` gives
  the line). The build and the running app both get it, and it outranks a
  variable of the same name saved with `env set` (`env ls --json` gives each
  variable a `source` of `nesly.toml`, `project` or `platform`).
- A secret goes in on standard input or from a file, never as an argument and
  never in `nesly.toml`. A secret the app invents for itself (a session
  secret, a cookie key, a salt): declare it in `[env]` as
  `NAME = "${{generate.hex32}}"` (formats: alnum32, base64-32, hex16, hex32, hex64,
  laravel) and the deploy makes a random value once, stores it and never prints
  it; a name is never taken for such a secret by how it is spelled. A value
  already set is never replaced. A third-party secret only the
  person has: `nesly env request KEY`.

## The names the platform injects

An addon (`nesly addon add <type>`) puts these in the app's environment on the
next deploy. A variable of the same name that the project sets itself wins.

```env
postgres: DATABASE_URL PGHOST PGPORT PGUSER PGPASSWORD PGDATABASE
mysql: MYSQL_HOST MYSQL_PORT MYSQL_USER MYSQL_PASSWORD MYSQL_DATABASE DATABASE_URL MYSQL_DSN
mssql: MSSQL_HOST MSSQL_PORT MSSQL_USER MSSQL_PASSWORD MSSQL_DATABASE DATABASE_URL ConnectionStrings__Default
mongo: MONGO_HOST MONGO_PORT MONGO_USER MONGO_PASSWORD MONGO_DATABASE MONGODB_URI
valkey: VALKEY_HOST VALKEY_PORT VALKEY_USER VALKEY_PASSWORD REDIS_URL VALKEY_URL
mail: SMTP_URL SMTP_HOST SMTP_PORT SMTP_USER SMTP_USERNAME SMTP_PASSWORD SMTP_FROM
```

Every container also gets `PORT`: listen on it, bound to `0.0.0.0`. The `oidc`
addon injects `OIDC_ISSUER_URL`, `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET`
(and the authorization, token, userinfo, logout and JWKS URLs). Other addons:
`references/addons.md`.

## Files that do not upload

`nesly deploy` from a directory leaves out what `.gitignore` excludes, plus
the platform's own list (secret-shaped files such as `.env`). A file the app
needs but git ignores (a `config/database.yml`) is let through by a
`.neslyignore` line in the project root with `!` and the path:

```text
!config/database.yml
```

`.neslyignore` uses `.gitignore` syntax and is read last, so its lines win. A
file git tracks is uploaded whatever `.gitignore` says.

## Your own Dockerfile

A `Dockerfile` in the root is built as written (`[build] dockerfile` names
another path, relative to `[build] root`). With no `start` set, the image runs
exactly as built: its own `ENTRYPOINT` and `CMD`. A `start` from `nesly.toml`
or `build set` replaces both. Say the port the app listens on with `[web]
port`, or have it listen on `$PORT`.

```toml
[build]
dockerfile = "deploy/Dockerfile"

[build.args]
APP_ENV = "production"

[web]
port = 7860
```

## Check the file

```sh
nesly app validate
nesly app validate --json
nesly app plan
nesly app show --json
```

`app validate` reads `nesly.toml` offline, with the rules a deploy applies: no
login, no project. Exit 0: valid, or no file; exit 1: invalid; exit 2: wrong
usage. A key the schema does not have is an error (`--strict=false` makes it a
warning, as a deploy treats it): `--json` `problems[]` gives its table, line,
column and, for a real key in the wrong table (`release` under `[build]`), the
table it belongs to (`[deploy]`). `nesly deploy` of a directory runs the same
check first and stops with exit 2 on a bad file; run `app validate` after
editing to see every problem at once.

- `declare_format` in `env_findings` (`ENCRYPTION_KEY`, `SIGNING_KEY`): the app
  decodes this key and only it knows the format. Read in the source how it is
  decoded, then declare `NAME = "${{generate.<format>}}"` and deploy.