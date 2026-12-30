# City of Edmonton Open Data Facets API: pricing, parameters and code examples

`data-edmonton-ca/facets` · data API · City of Edmonton Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-edmonton-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-edmonton-ca%2Ffacets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover how the portal organises its assets before searching by category or tag.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Ffacets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-edmonton-ca%2Ffacets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-edmonton-ca/facets", "facet": "categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-edmonton-ca/facets', {'facet': 'categories'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-edmonton-ca/facets", {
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
	result, err := c.Run(ctx, "data-edmonton-ca/facets", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-edmonton-ca/facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `facet` | string | yes | Facet.  |

## Details

This API returns categories or tags used across the City of Edmonton Open Data portal along with the count of associated datasets for each value. It requires a single request parameter, `facet`, to specify which taxonomy to inspect.

### Use cases

- Populate category or tag filter options in custom data search interfaces.
- Discover valid category and tag names to pass into dataset catalog queries.
- Analyze the distribution of municipal open data assets across different city sectors.
- Identify high-volume data domains on the Edmonton portal prior to bulk extraction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-edmonton-ca/facets" \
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
  "count": 39,
  "facet": "categories",
  "observed_at_ms": 1798473806068,
  "portal": "data.edmonton.ca",
  "source_url": "https://api.us.socrata.com/api/catalog/v1/domain_categories?search_context=data.edmonton.ca&domains=data.edmonton.ca",
  "values": [
    {
      "count": 463,
      "value": "Surveys"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of unique facet values returned in the response. |
| `facet` | The name of the facet type queried, such as categories. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was captured. |
| `portal` | Domain name of the open data portal being indexed. |
| `source_url` | Upstream URL used to retrieve the category or tag counts. |
| `values[]` | Array of facet entries containing the label and its asset count. |
| `values[].count` | Number of open data assets assigned to this specific facet value. |
| `values[].value` | Name of the category or tag. |

### Notes

- Pass either `categories` or `tags` into the `facet` parameter to select the taxonomy.
- Values from `values[].value` can be passed directly into the `category` or `tags` filters of the [data-edmonton-ca/datasets](datasets.md) API.
- Results are sorted in descending order by asset count.
- Data comes from City of Edmonton Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-edmonton-ca/facets.json`](../../../catalog/models/data-edmonton-ca/facets.json) · Store page: https://www.sandbase.ai/model/data-edmonton-ca/facets
