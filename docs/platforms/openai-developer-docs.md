# OpenAI developer docs API: 8 endpoints with pricing and code examples

Call 8 OpenAI developer docs endpoints through SandBase with one API key: no separate account, one balance, the same request format for every endpoint. Each page has the input schema, the price and curl / Python / TypeScript / Go examples.

| Endpoint | What it does | Price |
|---|---|---|
| [`developers-openai/changelog`](../models/developers-openai/changelog.md) | To see what changed in the OpenAI API recently, or when a model or feature was released. | variable (reference: $0.01) |
| [`developers-openai/get-api-endpoint`](../models/developers-openai/get-api-endpoint.md) | To look up the parameters and response schema of an OpenAI API endpoint. | variable (reference: $0.01) |
| [`developers-openai/get-model`](../models/developers-openai/get-model.md) | To check a model's context window, price, cutoff, endpoints or rate limits from OpenAI's own docs. | variable (reference: $0.01) |
| [`developers-openai/get-page`](../models/developers-openai/get-page.md) | To read or quote an official OpenAI guide, reference or cookbook page, or just one section of it. | variable (reference: $0.01) |
| [`developers-openai/list-models`](../models/developers-openai/list-models.md) | To see which OpenAI models exist, find a model ID, or pick a recommended model before calling get_model. | variable (reference: $0.01) |
| [`developers-openai/model-deprecations`](../models/developers-openai/model-deprecations.md) | To check whether an OpenAI model or endpoint is deprecated, when it shuts down and what replaces it. | variable (reference: $0.01) |
| [`developers-openai/model-pricing`](../models/developers-openai/model-pricing.md) | To compare OpenAI model prices or get the official per-token price of a model in a given processing tier. | variable (reference: $0.01) |
| [`developers-openai/search-docs`](../models/developers-openai/search-docs.md) | To find which OpenAI docs page or section answers a question before reading it with get_page. | variable (reference: $0.01) |

## Quick start

[Preview `developers-openai/changelog` and its catalog price](https://sandbaseai.github.io/cli/catalog/#filters=q=developers-openai%2Fchangelog) without an API key or a model call.

The curl command below sends a live request and may incur charges.

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developers-openai/changelog"}'
```

Get a key at [sandbase.ai](https://www.sandbase.ai/console). Back to [all platforms](README.md).
