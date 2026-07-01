# deterministic-llm-service

[![CI](https://github.com/maxpetrusenko/deterministic-llm-service/workflows/CI/badge.svg)](https://github.com/maxpetrusenko/deterministic-llm-service/actions)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-20+-green)](https://nodejs.org/)

Production LLM gateway for routing chat completions through OpenAI or Anthropic with deterministic request handling, retry policy, circuit breakers, rate limits, idempotency, schema validation, structured logs, OpenAPI, and tests.

![Deterministic LLM Service workflow](docs/assets/deterministic-llm-service-workflow-poster.png)

[Watch the 8-second workflow video](docs/assets/deterministic-llm-service-workflow.mp4)

![Reliability control plane](docs/assets/reliability-control-plane.svg)

## What This Proves

| Capability | Implementation | Proof |
| --- | --- | --- |
| Fastify HTTP API | `src/server.ts`, `src/routes/chat.ts`, `src/routes/health.ts` | `/health`, `/v1/chat/completions` |
| OpenAI and Anthropic abstraction | `src/providers/*`, `src/services/llm-service.ts` | Provider selected by request body or `DEFAULT_PROVIDER` |
| Retries | `src/services/retry.ts` | Unit tests cover backoff and retryable failures |
| Circuit breakers | `src/services/circuit-breaker.ts`, `opossum` | Unit tests cover open, half-open, fallback behavior |
| Rate limits | `src/middleware/rate-limit.ts` | Per-IP headers and `429` response |
| Idempotency | `src/services/idempotency.ts` | `X-Idempotency-Key` returns cached response with `X-Cached: true` |
| Schemas | `src/schemas/request.ts`, `zod` | Invalid requests return `400` with validation details |
| OpenAPI | `openapi.yaml` | Documents headers, request body, responses, and errors |
| Tests | `tests/unit`, `tests/integration`, `tests/chaos`, `tests/benchmark` | `npm test`, `npm run typecheck` |

Metrics and request coalescing modules are present under `src/middleware/metrics.ts` and `src/services/request-coalescing.ts`. Wire `metricsRoutes` and coalescing into `buildServer()` before advertising `/metrics` or upstream request dedupe as live API behavior.

## Quick Start

```bash
npm install

export OPENAI_API_KEY=sk-...
export ANTHROPIC_API_KEY=sk-ant-...
export DEFAULT_PROVIDER=openai

npm run dev
```

Health check:

```bash
curl -i http://localhost:3000/health
```

Chat completion through the default provider:

```bash
curl -i http://localhost:3000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-Request-Id: demo-req-001" \
  -H "X-Idempotency-Key: demo-chat-001" \
  -d '{
    "model": "gpt-4o-mini",
    "provider": "openai",
    "temperature": 0,
    "messages": [
      {
        "role": "system",
        "content": "Return compact JSON only."
      },
      {
        "role": "user",
        "content": "Summarize why idempotency matters in one sentence."
      }
    ]
  }'
```

Run the same request again with the same `X-Idempotency-Key` to exercise the cache path. The gateway returns the cached response and adds `X-Cached: true`.

Validation smoke test, no provider key required:

```bash
curl -i http://localhost:3000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"invalid":"schema"}'
```

Expected status: `400`.

## API Surface

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Liveness and uptime |
| `POST` | `/v1/chat/completions` | Provider-neutral chat completion |

Core request fields:

| Field | Required | Notes |
| --- | --- | --- |
| `model` | Yes | OpenAI or Anthropic model id |
| `messages` | Yes | `system`, `user`, or `assistant` messages |
| `provider` | No | `openai` or `anthropic`; defaults to `DEFAULT_PROVIDER` |
| `temperature` | No | `0` to `2`; use `0` for deterministic demos |
| `maxTokens` | No | Provider max token cap |
| `timeout` | No | Request timeout in milliseconds |

Response headers:

| Header | Why it matters |
| --- | --- |
| `X-Request-Id` | Trace one request through logs and client retries |
| `X-RateLimit-Limit` | Current window size |
| `X-RateLimit-Remaining` | Remaining requests in this window |
| `X-RateLimit-Reset` | Reset timestamp |
| `X-Cached` | Present when idempotency cache served the response |

See [openapi.yaml](./openapi.yaml) for the full OpenAPI 3.0 contract.

## Failure Modes

| Failure mode | Gateway behavior | Client action |
| --- | --- | --- |
| Invalid JSON shape | `400` validation error with Zod details | Fix the payload before retrying |
| Rate limit exceeded | `429` plus `retryAfter` and rate limit headers | Back off until reset |
| Provider transient failure | Retry with exponential backoff for retryable errors | Keep the same idempotency key when retrying |
| Provider outage | Circuit breaker opens after threshold | Fail over by sending `provider` for another configured backend |
| Duplicate client retry | Same `X-Idempotency-Key` returns cached response | Reuse keys for retry-safe writes |
| Unknown provider | Request fails with server error today | Prefer `openai` or `anthropic`; harden this to `400` before public multi-tenant use |

## Configuration

| Env var | Default | Description |
| --- | --- | --- |
| `PORT` | `3000` | HTTP listen port |
| `OPENAI_API_KEY` | none | OpenAI API key |
| `ANTHROPIC_API_KEY` | none | Anthropic API key |
| `DEFAULT_PROVIDER` | `openai` | Provider used when request omits `provider` |
| `RATE_LIMIT_MAX` | `100` | Requests per window per IP |
| `RATE_LIMIT_WINDOW_MS` | `60000` | Rate limit window duration |
| `IDEMPOTENCY_TTL_MS` | `3600000` | Response cache TTL |

Retry defaults are currently encoded in `src/services/llm-service.ts`: `3` attempts, `100ms` initial delay, `5000ms` max delay, factor `2`.

## Tests

```bash
npm test
npm run typecheck
npm run test:coverage
```

Focused suites:

```bash
npm test -- tests/unit/services/retry.test.ts
npm test -- tests/unit/services/circuit-breaker.test.ts
npm test -- tests/integration/chat-api.test.ts
npm test -- tests/chaos/chaos.test.ts
```

## Deploy And Docker Smoke

The committed runtime entrypoint is:

```bash
npm ci
npm run typecheck
npm test
npm start
```

Reproducible Docker smoke without adding a Dockerfile:

```bash
docker run --rm -p 3000:3000 \
  -e OPENAI_API_KEY="$OPENAI_API_KEY" \
  -e ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" \
  -e DEFAULT_PROVIDER=openai \
  -v "$PWD":/app \
  -w /app \
  node:20-bookworm \
  bash -lc "npm ci && npm run typecheck && npm test -- --run && npm start"
```

Before claiming a production container artifact, add a committed `Dockerfile`, run the same typecheck/test gate during image build, and smoke `/health` from the built image.

## License

MIT
