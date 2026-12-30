# Channel3 Brands List API: pricing, parameters and code examples

`channel3-catalog/brands-list` · data API · Channel3 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/channel3.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=channel3-catalog%2Fbrands-list#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to see the leading brands in a category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fbrands-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=channel3-catalog%2Fbrands-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "channel3-catalog/brands-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('channel3-catalog/brands-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("channel3-catalog/brands-list", {});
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
	result, err := c.Run(ctx, "channel3-catalog/brands-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/channel3-catalog/brands-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Items to return, 1 to 50. Default 20. First page only.  |
| `country` | string |  | ISO 3166-1 alpha-2 country, such as US or GB. Default US.  |
| `category_ids` | array |  | Category slugs (from categories/search) to restrict to. An unknown slug is refused.  |

## Details

The Channel3 Brands List API returns a ranked list of top brands, either globally or filtered by specific product categories. Requests accept optional parameters for category slugs, an ISO 3166-1 alpha-2 country code, and a result limit up to 50 items. The response returns a single page of brand profiles ordered by rank.

### Use cases

- Displaying leading brand logos and descriptions on category landing pages.
- Populating brand filter menus with top-performing brands for a specific retail category.
- Identifying key market leaders across selected product sectors in a specific country.
- Benchmarking brand prominence when analyzing category-level product catalogs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/channel3-catalog/brands-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Items to return, 1 to 50. Default 20. First page only. |
| `category_ids` | array<string> | No | Category slugs (from categories/search) to restrict to. An unknown slug is refused. |
| `country` | string | No | ISO 3166-1 alpha-2 country, such as US or GB. Default US. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": "Ricoh is a global technology company providing innovative office solutions.\n",
      "id": "00QL",
      "logo_url": "https://cdn.trychannel3.com/logo-brand-00QL",
      "name": "Ricoh"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of brand objects ordered from highest to lowest ranking. |
| `items[].id` | Unique alphanumeric identifier assigned to the brand. |
| `items[].name` | Official display name of the brand. |
| `items[].description` | Plain text overview describing the brand and its core products. |
| `items[].logo_url` | Direct HTTPS URL to the hosted image asset for the brand logo. |

### Notes

- The API returns at most 50 items on a single page; pagination or next-page cursors are not supported.
- Values in `category_ids` must be valid category slugs sourced from [channel3-catalog/categories-search](categories-search.md), as unrecognized slugs are rejected.
- The `country` parameter defaults to US and requires an ISO 3166-1 alpha-2 country code.
- To search for specific brands by keyword rather than category ranking, use [channel3-catalog/brands-search](brands-search.md).
- Data comes from Channel3 and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/channel3-catalog/brands-list.json`](../../../catalog/models/channel3-catalog/brands-list.json) · Store page: https://www.sandbase.ai/model/channel3-catalog/brands-list
