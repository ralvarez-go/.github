# ralvarez-go

Go libraries for the Ralva platform. Most of the org's repositories are
private and archived — the identity stack and its kit family (grpckit,
pgkit, svckit, protokit and friends), the proto bindings and the robotics
handlers the services were built on. What is open lives below, served by
the [go-vanity](https://github.com/ralvarez-infra/go-vanity) worker under
the `go.ralva.dev` vanity import host (secondary: `go.ralvarez.dev`).

## TinyGo and embedded

- **[tinygo-bno08x](https://github.com/ralvarez-go/tinygo-bno08x)** — helper library for the Hillcrest Laboratories BNO080 IMU (fork).
- **[tinygo-errors](https://github.com/ralvarez-go/tinygo-errors)** — memory-efficient error types for TinyGo.
- **[tinygo-logger](https://github.com/ralvarez-go/tinygo-logger)** — logger implementation for TinyGo.
- **[tinygo-buffers](https://github.com/ralvarez-go/tinygo-buffers)** — data type converters with reused buffers.
- **[tinygo-pullup](https://github.com/ralvarez-go/tinygo-pullup)** — pullup wrapper for TinyGo.
- **[tinygo-escmotor](https://github.com/ralvarez-go/tinygo-escmotor)** — ESC motor handler for TinyGo.
- **[tinygo-servo](https://github.com/ralvarez-go/tinygo-servo)** — servo handler for TinyGo.
- **[tinygo-pwm](https://github.com/ralvarez-go/tinygo-pwm)** — PWM interfaces and functions for TinyGo.

## Shared kits (vanity-served)

- **[lib](https://github.com/ralvarez-go/lib)** — the house Go libraries: one module per library, served as `go.ralva.dev/lib/<module>`
- **[notifier](https://github.com/ralvarez-go/notifier)** — email and Web Push delivery: idempotent enqueue, retrying worker, rate limits, attempt history and dead letters.
- **[fx](https://github.com/ralvarez-go/fx)** — reusable module for multi-source exchange rates, exact decimal quotes, Postgres or memory stores.
- **[vefx](https://github.com/ralvarez-go/vefx)** — dependency-free Venezuelan exchange rates: BCV official, Binance P2P market quotes and the brecha.
- **[repokit](https://github.com/ralvarez-go/repokit)** — Shared developer tooling for the ralvarezdev Go repositories: keep Mermaid diagram sources and the markdown blocks that show them in sync
- **[stylekit](https://github.com/ralvarez-go/stylekit)** — house Go style as a test gate: fails on anonymous structs, const inside a function, or one-line function bodies.

## API clients

- **[go-tmdb-api](https://github.com/ralvarez-go/go-tmdb-api)** — simple TMDB API library.
- **[mercadolibre-go-sdk](https://github.com/ralvarez-go/mercadolibre-go-sdk)** — SDK for the MercadoLibre Developers API.
- **[go-football-data-v4](https://github.com/ralvarez-go/go-football-data-v4)** — Football Data package for API v4.
- **[go-espn](https://github.com/ralvarez-go/go-espn)** — sport-agnostic client for ESPN's public scoreboard and site API.

## Utilities

- **[go-morse](https://github.com/ralvarez-go/go-morse)** — Morse code translator.
- **[go-concurrent-logger](https://github.com/ralvarez-go/go-concurrent-logger)** — concurrent logger implementation.
- **[golangci-lint](https://github.com/ralvarez-go/golangci-lint)** — template for golangci-lint config files.
