# Auto-Data.net Automotive Specifications List Brands API: pricing, parameters and code examples

`auto-data/list-brands` · data API · Auto-Data.net Automotive Specifications · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auto-data-net-automotive-specifications.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=auto-data%2Flist-brands#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering brand slugs and numeric brand_id values for get_brand_models or search_cars.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=auto-data%2Flist-brands#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=auto-data%2Flist-brands#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "auto-data/list-brands"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('auto-data/list-brands', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("auto-data/list-brands", {});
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
	result, err := c.Run(ctx, "auto-data/list-brands", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/auto-data/list-brands` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum brands to return (default 50).  |
| `query` | string |  | Optional case-insensitive substring filter on brand name or slug (e.g. 'Porsche', 'Toyota').  |
| `letter` | string |  | Optional single-character index filter (e.g. 'P', 'B', '2').  |

## Details

This API returns a list of car manufacturers with their unique identifiers, directory slugs, and logo image URLs. It accepts optional filter parameters to narrow results by a search query, a starting letter or digit, or a custom result limit.

### Use cases

- Populate a manufacturer selection dropdown for an automotive vehicle search form.
- Retrieve the numeric brand_id or brand slug required to fetch models using the model listing endpoint.
- Display car brand logos alongside manufacturer names in a vehicle comparison tool.
- Build an A-Z directory of car brands using the single-character index filter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/auto-data/list-brands" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `letter` | string | No | Optional single-character index filter (e.g. 'P', 'B', '2'). |
| `limit` | number | No | Maximum brands to return (default 50). |
| `query` | string | No | Optional case-insensitive substring filter on brand name or slug (e.g. 'Porsche', 'Toyota'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "brand_id": 382,
      "letter": "2",
      "logo_url": "https://www.auto-data.net/img/logos2/212.png",
      "name": "212",
      "slug": "212-brand-382",
      "url": "https://www.auto-data.net/en/212-brand-382"
    }
  ],
  "matched": 400,
  "returned": 50,
  "total": 400,
  "url": "https://www.auto-data.net/en/allbrands"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of automotive brand entries matching the request criteria. |
| `items[].brand_id` | Unique integer identifier for the vehicle manufacturer. |
| `items[].letter` | Single alphanumeric character used to categorize the brand in alphabetical indexes. |
| `items[].logo_url` | Public URL pointing to the PNG image of the manufacturer's logo. |
| `items[].name` | Standard display name of the automotive brand. |
| `items[].slug` | URL-safe string combining the brand name and brand ID. |
| `items[].url` | Full web address for the brand's directory page. |
| `matched` | Count of brands that match the given filter criteria. |
| `returned` | Number of brand items provided in the current response. |
| `total` | Total count of all brands available across the entire catalog. |

### Notes

- The default response limit is 50 brands if the 'limit' parameter is not specified.
- The 'letter' parameter expects a single character, such as 'A', 'P', or '2', while 'query' performs a case-insensitive substring match on brand names and slugs.
- Use the returned 'brand_id' or 'slug' with [auto-data/get-brand-models](get-brand-models.md) to query individual car models for a manufacturer.
- Data comes from Auto-Data.net Automotive Specifications and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/auto-data/list-brands.json`](../../../catalog/models/auto-data/list-brands.json) · Store page: https://www.sandbase.ai/model/auto-data/list-brands
