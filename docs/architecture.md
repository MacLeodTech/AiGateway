# Architecture

AiGateway is a single Go process that sits between OpenAI-compatible clients and one or more upstream model providers.
Every request passes through an ordered chain of middleware (DLP, limits, accounting) before it is forwarded.

```mermaid
flowchart LR
  C[Client] -->|/v1/chat/completions| S[server: auth, body limit]
  S --> H[handlers]
  H --> P[pipeline: request middleware]
  P --> U[upstream: route, breaker, retry, fallback]
  U --> T[provider Translator]
  T --> M[(Model provider)]
  M --> T --> U --> R[pipeline: response middleware]
  R --> H --> C
```

## Packages

| Path | Role |
|---|---|
| `cmd/aigateway` | Wiring: config, `AppState`, router, server |
| `internal/config` | YAML schema, defaults, validation, glob model routing |
| `internal/server` | `AppState` atomic swap (hot reload), auth, body limits, error envelope |
| `internal/handlers` | `/v1/chat/completions` (stream and non-stream), `/v1/models`, `/health` |
| `internal/pipeline` | `Middleware` interface, fail-open/closed chain, `GatewayContext` and `Scratch` |
| `internal/middleware/*` | The nine built-in middleware; `registry.go` maps config names to constructors |
| `internal/upstream` | Forwarding, circuit breaker, retry and fallback |
| `internal/provider` | `Translator` boundary; only `openai` (identity) exists so far |
| `internal/chatmodel` | Canonical OpenAI request types; unknown JSON fields are kept in `Extra` |
| `internal/secret` | `secret.String`, which redacts itself in logs and `fmt` |

## Middleware

Nine built-ins, selected and ordered in config: `audit_log`, `content_policy`, `context_pseudonymizer`, `cost_tracker`,
`pii_redactor`, `rate_limiter`, `token_rate_limiter`, `secrets_scanner`, `token_counter`. An unknown name is a
config-time error, not a runtime lookup.

- **Order:** request and response middleware both run in the configured order (the response phase is not reversed).
- **Failure mode:** DLP and enforcement middleware fail closed; accounting middleware (`failOpenDefaults` in `registry.go`) fails open, so a bug there cannot take the gateway down.
- **Streaming:** forced into buffered mode whenever `secrets_scanner`, `pii_redactor` or `content_policy` is enabled, because a passthrough stream would reach the client before response DLP ran.
- **Non-chat 2xx bodies** from upstream fail closed (502) when any middleware is configured; model output the response pipeline cannot scan is never forwarded.

## State and configuration

- Config is YAML (`config/aigateway.blank.yaml` is the documented template). The blank config rejects every chat request on purpose.
- Hot reload swaps `AppState` atomically. A handler calls `CurrentState()` exactly once per request and uses that snapshot for the whole request.
- Upstream API keys come from environment variables named in config (`api_key_env`), never from the file.
- Some fields are accepted but not yet honoured (`cache`, `redis`, `audit_db`, `retention_days`); they log a warning at startup. `PLAN.md` tracks what is done and open.

## Design rules

- Middleware and handlers see only the canonical OpenAI shape; provider translation happens only at the upstream boundary.
- Only the standard library `regexp` (RE2) is used for pattern matching; no backtracking engine.
- The dependency surface is kept small and cgo-free.
