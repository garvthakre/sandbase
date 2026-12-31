# Artificial Analysis Model Search API: pricing, parameters and code examples

`artificial-analysis/search-models` · data API · Artificial Analysis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/artificial-analysis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=artificial-analysis%2Fsearch-models#inspect)

**Price:** $0.01 per call · **Modes:** async

Search for models by name or slug. Performs client-side filtering against the full models list, matching the query string against model name, slug, and shortName fields (case-insensitive substring match).

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=artificial-analysis%2Fsearch-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=artificial-analysis%2Fsearch-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "artificial-analysis/search-models", "query": "gpt"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('artificial-analysis/search-models', {'query': 'gpt'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("artificial-analysis/search-models", {
  "query": "gpt"
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "artificial-analysis/search-models", sandbase.Params{
		"query": "gpt",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

With plain HTTP, async runs return `{"id", "status": "pending"}`. Poll until `completed` or `failed`:

```bash
curl https://api.sandbase.ai/v1/run/$RUN_ID -H "Authorization: Bearer $SANDBASE_API_KEY"
```

Same call via the path form: `POST /v1/api/artificial-analysis/search-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Search keyword to match against model names, slugs, and short names (e.g., 'claude', 'gpt', 'llama')  |

## Details

Search for models by name or slug. Performs client-side filtering against the full models list, matching the query string against model name, slug, and shortName fields (case-insensitive substring match).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/artificial-analysis/search-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "gpt"}'
```

This API runs asynchronously. The call returns a task `id` with status `pending`; poll `GET https://api.sandbase.ai/v1/run/{id}` until `status` is `completed` and read the result from `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Search keyword to match against model names, slugs, and short names (e.g., 'claude', 'gpt', 'llama') |

### Pricing

Flat price per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/artificial-analysis/search-models.json`](../../../catalog/models/artificial-analysis/search-models.json) · Store page: https://www.sandbase.ai/model/artificial-analysis/search-models
