# Channel3 Merchants Search API: pricing, parameters and code examples

`channel3-catalog/merchants-search` · data API · Channel3 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/channel3.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=channel3-catalog%2Fmerchants-search#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to check whether Channel3 covers a retailer and to get the website id the product filters take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fmerchants-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fmerchants-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "channel3-catalog/merchants-search", "query": "Nordstrom"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('channel3-catalog/merchants-search', {'query': 'Nordstrom'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("channel3-catalog/merchants-search", {
  "query": "Nordstrom"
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
	result, err := c.Run(ctx, "channel3-catalog/merchants-search", sandbase.Params{
		"query": "Nordstrom",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/channel3-catalog/merchants-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results to return, 1 to 20. Default 5.  |
| `query` | string | yes | Retailer name or domain, such as Nordstrom or nike.com.  |
| `country` | string |  | ISO 3166-1 alpha-2 country, such as US or GB. Default US.  |
| `category_ids` | array |  | Category slugs (from categories/search) to restrict to. An unknown slug is refused.  |

## Details

This API searches for retailers by name or domain and returns matching merchant records sorted by relevance. It requires a query string and supports optional filters for category slugs, country code, and result limits.

### Use cases

- Verify if a specific merchant or retailer domain is covered in the catalog.
- Retrieve website IDs required to filter catalog queries in [channel3-catalog/products-search](products-search.md).
- Display merchant metadata such as company descriptions and logo image URLs.
- Find retailer domains operating within a specific ISO country code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/channel3-catalog/merchants-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Nordstrom"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Retailer name or domain, such as Nordstrom or nike.com. |
| `limit` | number | No | Results to return, 1 to 20. Default 5. |
| `category_ids` | array<string> | No | Category slugs (from categories/search) to restrict to. An unknown slug is refused. |
| `country` | string | No | ISO 3166-1 alpha-2 country, such as US or GB. Default US. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "websites": [
    {
      "countries": [
        "US"
      ],
      "description": "Nordstrom is an American upmarket fashion department store chain and retailer.",
      "id": "asdf",
      "logo_url": "https://cdn.trychannel3.com/logo-merchant-asdf",
      "name": "Nordstrom",
      "url": "nordstrom.com"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `websites` | List of merchant records matching the search query, ordered by relevance. |
| `websites[].id` | Unique string identifier for the merchant website used in product filter parameters. |
| `websites[].name` | Display name of the merchant or retailer. |
| `websites[].url` | Root domain of the retailer website. |
| `websites[].description` | Text summary describing the retailer business. |
| `websites[].logo_url` | Direct URL to the hosted logo image for the merchant. |
| `websites[].countries` | Array of two-letter ISO 3166-1 alpha-2 country codes where the retailer operates. |

### Notes

- The limit parameter accepts an integer between 1 and 20, defaulting to 5.
- Country filters expect an ISO 3166-1 alpha-2 code, defaulting to US.
- Any category slugs supplied in category_ids must be valid values fetched from [channel3-catalog/categories-search](categories-search.md) or the request is rejected.
- Merchant IDs returned in websites[].id can be passed to [channel3-catalog/merchants-get](merchants-get.md) for direct lookup.
- Data comes from Channel3 and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/channel3-catalog/merchants-search.json`](../../../catalog/models/channel3-catalog/merchants-search.json) · Store page: https://www.sandbase.ai/model/channel3-catalog/merchants-search
