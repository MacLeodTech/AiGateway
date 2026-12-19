# Threat model

AiGateway handles API keys for upstream providers, client credentials, and prompts and completions that may contain
secrets or personal data. Its job is to stop that data crossing the boundary in either direction and to keep one
client from spending another's budget.

## Assets

- Upstream provider API keys (supplied through environment variables).
- Client credentials and per-client limits.
- Prompt and completion text, which may contain secrets, PII or other sensitive data.
- Availability of the gateway and the upstream budget.

## Trust boundaries

```mermaid
flowchart LR
  subgraph Untrusted
    C[Clients]
    M[Model providers]
  end
  subgraph Gateway
    A[auth + limits] --> P[DLP pipeline]
  end
  C --> A
  P --> M
  M --> P --> C
```

Clients are untrusted callers. Model providers are trusted with the data the gateway lets through, and untrusted for
what they return: responses are scanned before they reach the client.

## Threats and mitigations

| Threat | Mitigation |
|---|---|
| Secrets or PII sent to a provider in a prompt | `secrets_scanner`, `pii_redactor`, `content_policy`, `context_pseudonymizer`; fail closed |
| Secrets or PII returned in a completion | The same middleware runs on responses; streaming is buffered so responses are scanned before the client sees them |
| Unscannable response forwarded | A 2xx body that is not a chat completion fails closed (502) when any middleware is configured |
| Credential guessing or timing attacks | Constant-time compare across all users with no early exit |
| Client impersonation through a header | `x-client-id` is advisory; no security decision keys on it |
| Key or content leaking into logs | `secret.String` redacts itself; block reasons are generic; request and response bodies are never logged |
| Budget exhaustion and abuse | `rate_limiter`, `token_rate_limiter`, `cost_tracker`; request body limits |
| Regex denial of service | Only RE2 `regexp`; no backtracking engine |
| Upstream failure cascading | Circuit breaker, retry and fallback in `internal/upstream` |
| Misconfiguration silently disabling a control | Unknown middleware names are config errors; accepted-but-unhonoured fields log a startup warning |

## Out of scope and residual risk

- Anyone who controls the host, the config file or the environment variables holding the keys.
- DLP is pattern-based; it reduces leakage and does not guarantee it. New secret formats need new rules.
- Accounting middleware fails open by design, so a fault there can under-count cost or tokens.
- `cache`, `redis` and `audit_db` are not implemented; there is no durable audit store yet (see `PLAN.md`).
