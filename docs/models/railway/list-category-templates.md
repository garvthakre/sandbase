# Railway List Category Templates API: pricing, parameters and code examples

`railway/list-category-templates` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Flist-category-templates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To browse or watch a template category such as AI or storage; read one template with get_template.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Flist-category-templates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Flist-category-templates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/list-category-templates", "category": "ai"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/list-category-templates', {'category': 'ai'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/list-category-templates", {
  "category": "ai"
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
	result, err := c.Run(ctx, "railway/list-category-templates", sandbase.Params{
		"category": "ai",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/list-category-templates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Text to match in the template name, code or description.  |
| `url` | string |  | Alternatively a category URL, e.g. https://railway.com/deploy/category/ai. Pattern: ^https?://.  |
| `limit` | number |  | Maximum records, 1-500. Defaults to 50.  |
| `offset` | number |  | Records to skip; pass the previous call's continuation. Defaults to 0.  |
| `category` | string |  | Category slug, e.g. `ai` or `storage`.  |

## Details

Returns a paginated list of Railway deployment templates belonging to a specific marketplace category, such as AI, analytics, or storage. Requests require either a category slug or a full category URL, with optional keyword filtering. Each template entry includes its unique code, display name, description, and deploy URL.

### Use cases

- Browsing open-source application templates within a specific domain like AI or databases.
- Tracking newly published templates within a curated category over time.
- Filtering category templates by keyword to locate specific tooling before deployment.
- Building catalog views of supported deploy options for developer platforms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/list-category-templates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "ai"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug, e.g. `ai` or `storage`. |
| `limit` | number | No | Maximum records, 1-500. Defaults to 50. |
| `offset` | number | No | Records to skip; pass the previous call's continuation. Defaults to 0. |
| `q` | string | No | Text to match in the template name, code or description. |
| `url` | string | No | Alternatively a category URL, e.g. https://railway.com/deploy/category/ai. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "ai",
  "count": 50,
  "listed_total": 1841,
  "observed_at_ms": 1798478077513,
  "offset": 0,
  "source_url": "https://railway.com/deploy/category/ai.md",
  "templates": [
    {
      "code": "hermes-agent",
      "description": "The agent that grows with you",
      "manifest_url": null,
      "name": "Hermes Agent",
      "url": "https://railway.com/deploy/hermes-agent"
    }
  ],
  "title": "AI Templates: Deploy Open Source AI Apps in One Click",
  "total": 1840,
  "url": "https://railway.com/deploy/category/ai"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | Slug identifier for the requested template category. |
| `count` | Number of templates returned in the current response page. |
| `total` | Total number of templates available matching the category and search filters. |
| `listed_total` | Stated template count published on the category header. |
| `offset` | Zero-based index of the first record returned in this page. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the category data was observed. |
| `templates[].code` | Unique slug identifier for the deploy template. |
| `templates[].name` | Human-readable title of the deploy template. |
| `templates[].description` | Summary text explaining what the template deploys. |
| `templates[].url` | Web page URL for deploying or viewing the template on Railway. |

### Notes

- Provide either `category` (e.g., `ai`, `storage`) or `url` (e.g., `https://railway.com/deploy/category/ai`); unrecognized categories return a `not_found` error.
- Paginate results using `limit` (integer from 1 to 500, default 50) and `offset` (default 0).
- Use the `q` parameter to filter template names, codes, and descriptions by keyword.
- Fetch individual template details and manifest data using [railway/get-template](get-template.md).
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/list-category-templates.json`](../../../catalog/models/railway/list-category-templates.json) · Store page: https://www.sandbase.ai/model/railway/list-category-templates
