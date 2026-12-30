# Chicago Data Portal Facets API: pricing, parameters and code examples

`data-cityofchicago/facets` · data API · Chicago Data Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chicago-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofchicago%2Ffacets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover how the portal organises its assets before searching by category or tag.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Ffacets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofchicago%2Ffacets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofchicago/facets", "facet": "categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofchicago/facets', {'facet': 'categories'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofchicago/facets", {
  "facet": "categories"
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
	result, err := c.Run(ctx, "data-cityofchicago/facets", sandbase.Params{
		"facet": "categories",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofchicago/facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `facet` | string | yes | Facet.  |

## Details

This API returns organizational facet terms—such as categories or tags—along with their associated asset counts from the Chicago Data Portal. It requires a single `facet` parameter to select the classification type to inspect. The resulting values provide valid filter keys for subsequent catalog search requests.

### Use cases

- Populate category or tag filter menus in a data catalog or analytics dashboard.
- Measure the distribution of published city datasets across municipal departments and themes.
- Validate category and tag names prior to programmatically querying dataset listings.
- Collect valid filter strings to pass into the [data-cityofchicago/datasets](datasets.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofchicago/facets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facet": "categories"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `facet` | string | Yes | Facet. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 17,
  "facet": "categories",
  "observed_at_ms": 1798473434854,
  "portal": "data.cityofchicago.org",
  "source_url": "https://data.cityofchicago.org/api/catalog/v1/domain_categories?search_context=data.cityofchicago.org",
  "values": [
    {
      "count": 355,
      "value": "Community & Economic Development"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of distinct facet values returned in the list. |
| `facet` | Identifier of the requested facet type, such as 'categories'. |
| `observed_at_ms` | Timestamp indicating when the facet data was retrieved, formatted as milliseconds since the Unix epoch. |
| `portal` | Domain name of the open data portal evaluated in the query. |
| `source_url` | URL of the underlying discovery endpoint for the requested facet. |
| `values[]` | List containing individual facet terms and their asset counts. |
| `values[].count` | Total number of datasets or assets associated with this specific facet value. |
| `values[].value` | Label of the category or tag. |

### Notes

- The `facet` parameter determines whether domain categories or tags are retrieved.
- The strings returned in `values[].value` can be passed directly to the `category` or `tags` query parameters in [data-cityofchicago/datasets](datasets.md).
- Top-level `count` represents the total number of facet categories returned, while `values[].count` reflects individual asset counts.
- Data comes from Chicago Data Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofchicago/facets.json`](../../../catalog/models/data-cityofchicago/facets.json) · Store page: https://www.sandbase.ai/model/data-cityofchicago/facets
