# Printables API: 8 endpoints with pricing and code examples

Call 8 Printables endpoints through SandBase with one API key: no separate account, one balance, the same request format for every endpoint. Each page has the input schema, the price and curl / Python / TypeScript / Go examples.

| Endpoint | What it does | Price |
|---|---|---|
| [`printables/get-download-link`](../models/printables/get-download-link.md) | Only when a caller needs the actual file URL for a specific file listed by get_model (file_type + id). | variable (reference: $0.01) |
| [`printables/get-maker`](../models/printables/get-maker.md) | When a model card or detail gives a maker id and you need the maker's identity or reach. | variable (reference: $0.01) |
| [`printables/get-model`](../models/printables/get-model.md) | When you have a model id or a printables.com/model/... | variable (reference: $0.01) |
| [`printables/get-model-comments`](../models/printables/get-model-comments.md) | For user feedback and print experiences on a model you already identified. | variable (reference: $0.01) |
| [`printables/list-categories`](../models/printables/list-categories.md) | To find a category id before browsing with list_models, or to map a model's category into the tree. | variable (reference: $0.01) |
| [`printables/list-models`](../models/printables/list-models.md) | Use for charts and browsing rather than keyword search: category_id from list_categories or a model card, user_id from a maker or model… | variable (reference: $0.01) |
| [`printables/related-models`](../models/printables/related-models.md) | To widen from one known model to similar designs. | variable (reference: $0.01) |
| [`printables/search-models`](../models/printables/search-models.md) | Start here when you have a topic or keyword (for example ashtray, Prusa MINI spool holder). | variable (reference: $0.01) |

## Quick start

[Preview `printables/get-download-link` and its catalog price](https://sandbaseai.github.io/cli/catalog/#filters=q=printables%2Fget-download-link) without an API key or a model call.

The curl command below sends a live request and may incur charges.

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printables/get-download-link", "file_id": "257945", "file_type": "stl", "model_id": "60046"}'
```

Get a key at [sandbase.ai](https://www.sandbase.ai/console). Back to [all platforms](README.md).
