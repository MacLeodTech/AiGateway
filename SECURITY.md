# Security policy

## Reporting a vulnerability

Please report it privately through GitHub: the **Security** tab, then **Report a vulnerability**. Don't open a
public issue for it. Include what you found, how to reproduce it, and what it lets an attacker do.

This is a small project maintained by one person, so I can't promise a fixed response time.

## What counts

AiGateway sits between clients and upstream AI providers and handles API keys and prompts, so these are in scope:

- Getting around client authentication, rate or cost limits, or the body-size limits.
- A prompt, response or log line that leaks an upstream API key, a secret, or text the DLP middleware should have
  redacted or pseudonymized.
- A way to make the pseudonymization map reveal or mix up another session's values.
- Request smuggling or header injection toward an upstream.
- Crashes or unbounded memory use triggered by a request.

Not in scope: anything that needs control of the host, the config file or the environment variables that hold the keys.
