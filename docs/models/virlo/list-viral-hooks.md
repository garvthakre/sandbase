# Virlo List Viral Hooks API: pricing, parameters and code examples

`virlo/list-viral-hooks` · data API · Virlo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virlo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virlo%2Flist-viral-hooks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Hook templates for scripting short-form videos, by psychological category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-viral-hooks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-viral-hooks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virlo/list-viral-hooks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virlo/list-viral-hooks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virlo/list-viral-hooks", {});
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
	result, err := c.Run(ctx, "virlo/list-viral-hooks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virlo/list-viral-hooks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum hooks per category; all when omitted.  |
| `category` | string |  | Hook category slug to keep, e.g. `authority-expertise-hooks`. Pattern: ^[a-z0-9][a-z0-9-]{0,63}$.  |

## Details

This API returns a library of short-form video opening lines organized into psychological categories, complete with real-world examples and behavioral tags. It accepts an optional category slug to filter results to a specific category and an optional limit to restrict the number of hooks returned per category. When called without parameters, it returns all categories and their complete hook lists.

### Use cases

- Scripting opening lines for short-form video content based on specific psychological triggers.
- Injecting structured hook templates and examples into automated video copywriting prompts.
- Auditing and categorizing marketing scripts against established audience engagement patterns.
- Generating alternative opening variations for paid video ad creatives.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virlo/list-viral-hooks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Hook category slug to keep, e.g. `authority-expertise-hooks`. Pattern: ^[a-z0-9][a-z0-9-]{0,63}$. |
| `limit` | number | No | Maximum hooks per category; all when omitted. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "hook_count": 36,
      "hooks": [
        {
          "example": "I've helped creators hit 100K followers — this is the pattern I see.",
          "hook_text": "I've helped 30+ creators hit 100K — here's what works.",
          "id": "01b71bb6-c8c2-4b41-99c1-6f17cab3933b",
          "psychology": "Social proof + \"tested on others\" trust.",
          "psychology_tags": [
            "social proof"
          ],
          "tags": []
        }
      ],
      "name": "Authority & Expertise Hooks",
      "slug": "authority-expertise-hooks"
    }
  ],
  "category": null,
  "count": 33,
  "observed_at_ms": 1798437070662,
  "source_url": "https://virlo.ai/api/data/hooks",
  "total_hooks": 1000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].name` | The human-readable display name of the hook category. |
| `categories[].slug` | The kebab-case identifier for the category, used as the category query parameter. |
| `categories[].hook_count` | The total number of hooks available in this category. |
| `categories[].hooks[].id` | The unique UUID string identifying the hook. |
| `categories[].hooks[].hook_text` | The template sentence or framework for the opening line. |
| `categories[].hooks[].example` | A sample sentence showing how to apply the hook template in practice. |
| `categories[].hooks[].psychology` | A short summary of the psychological principle behind the hook's effectiveness. |
| `categories[].hooks[].psychology_tags[]` | Individual psychological triggers associated with the hook, such as authority or social proof. |
| `total_hooks` | The total count of hooks contained across all categories in the database. |

### Notes

- Supplying an unrecognized category slug returns a not_found error instead of an empty list.
- The limit parameter caps the number of items in each categories[].hooks array; it does not reduce the number of returned categories.
- To pair video opening scripts with broader creative research, analyze winning ads using [virlo/list-winning-meta-ads](list-winning-meta-ads.md) or check current viral topics with [virlo/list-emerging-trends](list-emerging-trends.md).
- Data comes from Virlo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virlo/list-viral-hooks.json`](../../../catalog/models/virlo/list-viral-hooks.json) · Store page: https://www.sandbase.ai/model/virlo/list-viral-hooks
