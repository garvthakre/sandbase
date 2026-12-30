# DataSF open data portal Open Data Facets API: pricing, parameters and code examples

`data-sf/open-data-facets` · data API · DataSF open data portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/datasf-open-data-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-sf%2Fopen-data-facets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover how the portal organises its assets before searching by category or tag.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fopen-data-facets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-sf%2Fopen-data-facets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-sf/open-data-facets", "facet": "categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-sf/open-data-facets', {'facet': 'categories'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-sf/open-data-facets", {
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
	result, err := c.Run(ctx, "data-sf/open-data-facets", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-sf/open-data-facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `facet` | string | yes | Facet.  |

## Details

This API returns the taxonomy facets, such as categories or tags, and their associated dataset counts from the DataSF open data portal. It requires a single request parameter, `facet`, specifying the facet type to inspect. The retrieved values can be used to filter dataset queries on the portal.

### Use cases

- Populate category and tag dropdown filters in a data exploration portal.
- Identify valid filter strings before querying the [data-sf/open-data-datasets](open-data-datasets.md) API.
- Analyze the distribution of open datasets across different municipal domains.
- Monitor changes in published dataset counts across city categories over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-sf/open-data-facets" \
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
  "count": 12,
  "facet": "categories",
  "observed_at_ms": 1798473379124,
  "portal": "data.sf.gov",
  "source_url": "https://api.us.socrata.com/api/catalog/v1/domain_categories?search_context=data.sf.gov",
  "values": [
    {
      "count": 260,
      "value": "City Management and Ethics"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of distinct facet values returned in the list. |
| `facet` | The name of the facet type that was queried, such as categories. |
| `observed_at_ms` | The timestamp when the facet data was captured, represented as epoch milliseconds. |
| `portal` | The hostname of the open data portal scoped for the search (data.sf.gov). |
| `source_url` | The URL of the source catalog endpoint providing the facet counts. |
| `values[]` | A list of facet items containing their names and associated dataset totals. |
| `values[].value` | The display name of the specific category or tag. |
| `values[].count` | The total number of public data assets tagged with this facet value. |

### Notes

- Pass the returned `values[].value` strings directly into the category or tag filter parameters of [data-sf/open-data-datasets](open-data-datasets.md).
- Common values for the `facet` input include `categories` and tags.
- The full list of values for the requested facet is returned in a single response without pagination.
- Data comes from DataSF open data portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-sf/open-data-facets.json`](../../../catalog/models/data-sf/open-data-facets.json) · Store page: https://www.sandbase.ai/model/data-sf/open-data-facets
