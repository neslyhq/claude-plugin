# Before the first deploy: the agent checklist

You know this repository better than the platform does: read it, then tell the platform what it
cannot see. In this order:

1. Read the repository's own install sources, in the order `nesly reference install-sources` prints (README,
   INSTALL, docs, Dockerfile and entrypoint, compose file, env example, config samples, Procfile, Makefile,
   UPGRADE notes, the package manifest scripts). `nesly app plan` lists which of them this directory has. Write
   a service (database, cache, queue), a variable name or an install flag in `nesly.toml` only when one of
   those files says it; name the file when you tell the person why. A flag that marks the program as installed
   is written after the install step has run, never made up.
2. Read the settings schema: `nesly docs config` (and `nesly docs env`, `nesly docs release` when you need them).
3. Write `nesly.toml` before the deploy: the build, start and release commands, the names of the
   environment variables, a placeholder for each value that is not a real secret, and
   `nesly env set KEY=VALUE` for the real secrets the person gave you. Never invent a real secret.
4. Check it offline: `nesly app validate --json`.
5. Only then deploy.

The first deploy creates the project, so an addon the app needs (a database, a cache) goes in
`nesly.toml` as `[[addon]]` with `kind = "postgres"` (the deploy creates it with the project):
`nesly addon add` needs the project to exist already. `--ttl` belongs to the deploy that creates
the project (or to `nesly project create`); a deploy of a project made earlier refuses it.

Look in the code for what the app needs to start:

- Required environment variables: search for `fetch_env!`, `ENV.fetch`, `ENV[`, `process.env`,
  `os.environ[`, `os.Getenv`, `Environment.GetEnvironmentVariable`, `getenv(`. Name each one in
  `[env]` or with `nesly env set`.
- A step that must run after the build (asset compile, migrations, a post-install script in
  `composer.json`, `package.json`, a `Makefile`): put it in the build or release command.
- What `/` answers. A blank 404 there is reported as not usable. When the app serves no page at
  `/` (an API, a server with a protocol of its own), declare `[health]` `path` with a route that
  answers 200; the app is then judged by that route.
- A Dockerfile may have been written for another environment: read it before you trust it.

A value that is not a real secret (a feature flag, an OAuth client id for a login you will not
use yet, a bucket name) may be a placeholder: try the first start with it, and replace it when the
person gives the real one. This is a suggestion to you; the platform guesses nothing.

After a deploy, `nesly env ls --json` shows every variable and where it came from; the ones you
wrote in `[env]` have `source: config`. A failed build's whole log: `nesly logs <deployment-id>`
(`--build` for the build output only).
