# Other ecosystems

Same method, different manifests. The rule everywhere: **one fact, one source**, and mark what the
static pass could not prove as a risk instead of filling it in.

| Stack            | Manifest / marker                         | Start command (typical)                    | Port source                     |
| ---------------- | ----------------------------------------- | ------------------------------------------ | ------------------------------- |
| PHP / Laravel    | `composer.json`, `artisan`                | `php artisan serve` / `php-fpm` + nginx    | `--port`, nginx `listen`        |
| Ruby / Rails     | `Gemfile`, `config/puma.rb`               | `bin/rails server` / `puma`                | `-p`, `PORT`                    |
| Rust             | `Cargo.toml`, `src/main.rs`               | `cargo run --release`                      | literal in bind / env           |
| .NET             | `*.csproj`, `Program.cs`                  | `dotnet run` / `dotnet <dll>`              | `applicationUrl`, `ASPNETCORE_URLS` |
| Elixir / Phoenix | `mix.exs`                                 | `mix phx.server`                           | `config/*.exs` (`port:`)        |
| Deno             | `deno.json`, `main.ts`                    | `deno run -A main.ts`                      | `Deno.serve({ port })`          |
| Static site      | `package.json` with a build script only   | build → serve `dist/`                      | hosting config, not code        |

## What to record regardless of stack

- **Entry point**: the exact command the team would run, taken from a Makefile/script/Dockerfile
  when one exists; do not invent a command the repo never uses.
- **Config precedence**: CLI flag > env > config file > default. State which layer your probe used.
- **Foreign dependencies**: DB/cache/broker/registry — required or optional, and the key that proves it.
- **Container hints**: if compose exists, its `ports:` mapping is the authoritative host port even
  when the app binds something else inside the network.
- **Health surface**: real route > TCP accept > "not provable". Never upgrade the last one to "passed".

## When the stack is mixed

Monorepos commonly ship one frontend plus several backends. Produce one `services[]` entry per
runnable process, keep the port table aligned with compose, and list the shared dependencies once —
then link each service to them. A repo-level "start everything" command belongs in the doc's
quickstart, not in `services[]`.
