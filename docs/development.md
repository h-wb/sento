# Development

Sento has a Go backend, a React/TypeScript web UI, and a Kotlin/JVM extension
sidecar. [mise](https://mise.jdx.dev) pins their toolchains in `mise.toml`.
Start from a fresh clone:

```sh
mise trust
mise install
mise run web:install
mise run dev
mise daemons urls
```

Open the **web** URL. Vite proxies `/api` to the backend. The backend does not
serve a development UI unless `web/dist` has been built, so a 404 at its root
is expected. A fresh database answers `GET /api/v1/series` with `200 []`.

## Services and local settings

The dev stack uses mise daemons supervised by pitchfork. Ports are assigned
per checkout, so worktrees can run alongside one another. The first sidecar
build downloads and compiles vendored Suwayomi code; later starts use the cache.

```sh
mise daemons logs -t extensions api web
mise run dev:stop
```

Ctrl-C leaves the log view and keeps the services running. The API rebuilds
on Go changes. If a rebuild fails, `BUILD FAILED` appears in its logs and the
previous binary keeps serving. Vite hot-reloads the UI.

Local SQLite data and library files live under `data/`. Put machine-specific
environment overrides and credentials in `mise.local.toml` (gitignored):

```toml
[env]
SENTO_QBITTORRENT_URL = "http://localhost:8080"
SENTO_PROWLARR_URL = "http://localhost:9696"
```

To run against the cluster's qBittorrent and Prowlarr instead, use the
`cluster` layer: `mise run cluster -- run:watch`. It adds `cluster` to the
machine's mise environments for that command, so `mise.cluster.toml` points
the URLs at the in-cluster services and selects the fnox `cluster` profile
(`fnox.cluster.toml`), whose `k8s` provider reads the Prowlarr key and the
qBittorrent login from the cluster's `sento-secret`. Run it where in-cluster names resolve, such as a Paseo pod.
Never `mise -E cluster` or `MISE_ENV=cluster`: they replace the machine's own
environments instead of adding to them.

Saved connection settings take precedence over these initial seeds. The
extension URL and repository environment settings remain enforced overrides.
See [configuration](installation.md#configuration). Never commit credentials
or a populated database.

Browser tests in the unprivileged Paseo agent image use the hidden
`mise run e2e:paseo` task; see the [environment-specific reference](testing/paseo.md).

For a backend-only session, `mise run run` starts Go without the sidecar or UI.
Extension errors are expected until a sidecar is available; library features
still work. `mise run build` creates `bin/sento` with a version derived from git.
Use `mise tasks` to list all tasks.

## Finding the code

[Architecture](architecture.md) maps packages and their dependencies.
[Editions](domain/editions.md) and [acquisition](domain/acquisition.md) explain
the ownership and download rules. The web entry points live in `web/src`,
and generated API types in `web/src/types`.

After changing Go API structs, run `mise run gen` and include the generated
types in the same PR. Schema changes need matching numbered migrations under
both `internal/db/migrations/sqlite` and `internal/db/migrations/postgres`.
Do not edit migrations that have already shipped.

## Optional Paseo integration

`paseo.json` declares the same services with worktree-specific ports. It is
optional; the terminal workflow above needs no Paseo installation. Start
`extensions`, then `api`, then `web` through Paseo's service controls. Restart
web after restarting api because Paseo may assign a new API port.
`api-cluster` is `api` in the `cluster` layer (`mise run cluster -- run:watch`),
against the cluster's qBittorrent and Prowlarr. It shares the checkout's
`data/` with `api`, so run one of the two.

`.worktreeinclude` has Paseo copy ignored `mise.local.toml` and `fnox.toml`
files from the source checkout into new worktrees before setup installs tools.
This supports host-managed private configuration without committing it.
Existing destination files are preserved. Keep tool-specific credential grants in the local mise config;
the base tasks do not request credentials.

The `fixtures`, `sandboxapi` and `sandboxweb` services run the offline
[exploratory harness](exploratory-testing.md), using a separate database and
library under `data/exploratory/`.

## Checks

See [Testing](testing/README.md) for focused checks and harness conventions.
`mise run ci` runs the standard local suite; PostgreSQL and JVM contract checks
are separate tasks, as they are in GitHub Actions.

## Developer tools

Three manual commands live under `cmd/`, each behind its own build tag so
`./...` and CI never build them:

- `cmd/e2estub` (tag `e2e`) serves deterministic stand-ins for every upstream
  Sento talks to on one port, each under its own prefix: MangaBaka
  (`/mangabaka/v1/...`), the extension sidecar (`/host/api/v1/...`), Prowlarr
  (`/prowlarr/api/v1/...`), qBittorrent (`/qbit/api/v2/...`, plus a second
  client at `/qbit-vpn`) and Torznab
  (`/torznab/api`). Fixtures are fixed (the series search always returns the
  same three series) so tests can name them. Flags: `-addr` (default `:8899`)
  and `-control`, which enables the exploratory scenarios and the request
  journal under `/_control`. Run it with `mise run explore:fixtures`; the
  Playwright suite builds and drives it via `mise run e2e` (or `e2e:ui`),
  which runs `e2e:build` first (`bin/sento` plus `bin/e2estub`). Its own
  Go tests are `mise run test:harness` (`go test -tags e2e ./cmd/e2estub`).
  The hidden `mise run e2e:paseo` variant uses Paseo's cached Chromium in the
  unprivileged agent image; see [testing/paseo.md](testing/paseo.md).
- `cmd/harvest` (tag `harvest`) pulls real chapter names from the running
  sidecar across a spread of sources and languages, runs each through
  `parse.ParseAnchored`, and writes JSONL records to stdout, flagging cases
  worth a corpus fixture: `number-mismatch`, `parsed-nothing`,
  `volume-on-source`, `decimal-chapter`, `range`, `extra`, `low-confidence`
  (below 0.7). Run: `go run -tags harvest ./cmd/harvest > /tmp/harvest.jsonl`.
- `cmd/matchcheck` (tag `matchcheck`) harvests a broad pool of real titles
  (one MangaDex source per language plus Weeb Central), builds a `match.Index`
  with each title as a series, and stress-tests `internal/match`: collisions
  at or above `match.AutoThreshold`, self-match at exactly 1.0, and a
  round-trip of blind-parsing `"<title> v05"` back to the right series.
  Run: `go run -tags matchcheck ./cmd/matchcheck`.

Both harvest and matchcheck hardcode the sidecar at `http://localhost:8901`,
but dev ports are assigned per checkout from that base (`mise.toml` daemon
ports, `port = { auto = true, base = 8901 }`). Get the sidecar's actual port
from `mise daemons urls` and either point the daemon at 8901 or edit the
`hostURL` constant before running.
