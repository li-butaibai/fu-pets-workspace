# Go services

Intent: read the module graph and the `main` package, then derive start flags and ports.

## Where to look

- `go.mod` → module path, `go` version, notable deps (`gin`, `echo`, `fiber`, `gorm`, `migrate`).
- `main.go` / `cmd/<svc>/main.go` → `http.ListenAndServe(":8080")`, `os.Getenv("PORT")`, flag parsing.
- `internal/config` or `configs/*.yaml` → port, DB DSN, timeouts.
- `Makefile` → the canonical way the team starts it (`make run`, `make dev`).
- `Dockerfile` / compose for the port mapping and required services.

## Deriving the launch entry

| Signal                       | Start command                                  | Port source                        |
| ---------------------------- | ---------------------------------------------- | ---------------------------------- |
| `Makefile` with `run`        | `make run`                                     | flag default or `PORT` env         |
| `cmd/<svc>/main.go`          | `go run ./cmd/<svc>`                           | literal in `ListenAndServe`        |
| built binary                 | `./<binary> -config configs/local.yaml`         | config value (config wins)         |
| multiple `cmd/` dirs         | one service entry per dir, not one for the repo | per entry                          |

Health check: look for a registered route (`/healthz`, `/health`). If it is only a gRPC health
service, record the gRPC port and that HTTP is not exposed.

## Common failure modes

- Build tags / `CGO_ENABLED` differences between `go run` and the released binary.
- Migrations that run at boot against a DB that is not up yet — record the ordering dependency.
- Config precedence: flags > env > file. State which one the probe actually used.
- Vendored deps (`vendor/`) vs `go.mod` drift.

## Signals that belong in the runtime contract

- `services[]`: one per `cmd/` binary (or the single `main`).
- `ports[]`: the listen address, plus any metrics/pprof port that is enabled.
- `dependencies[]`: DB, cache, broker — citing the config key that requires them.
- `risks[]`: missing health endpoint, boot-time migrations, CGO requirements.
