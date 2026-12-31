# CBC News Region Taxonomy Lookup API: pricing, parameters and code examples

`cbc-ca/lookup-region` · data API · CBC News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cbc-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cbc-ca%2Flookup-region#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a user's city or region name into CBC's taxonomy path and the candidate category slug for list_articles.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cbc-ca%2Flookup-region#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cbc-ca%2Flookup-region#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cbc-ca/lookup-region", "query": "Edmonton"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cbc-ca/lookup-region', {'query': 'Edmonton'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cbc-ca/lookup-region", {
  "query": "Edmonton"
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
	result, err := c.Run(ctx, "cbc-ca/lookup-region", sandbase.Params{
		"query": "Edmonton",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cbc-ca/lookup-region` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | City or place name, for example `Edmonton`.  |

## Details

This API resolves Canadian place names into CBC's hierarchical location taxonomy. It takes a single text query containing a city or region name and returns matching places with geographic coordinates, taxonomy paths, and section slugs.

### Use cases

- Find the corresponding CBC category slug for a user's local city to retrieve regional news.
- Resolve free-text Canadian city queries into standardized geographic coordinates and province labels.
- Map local municipalities into CBC's broader continental and national taxonomy hierarchy.
- Validate whether a given place name corresponds to an indexed CBC news coverage region.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cbc-ca/lookup-region" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Edmonton"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | City or place name, for example `Edmonton`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cities": [
    {
      "id": "10945",
      "label": "Edmonton, AB",
      "latitude": 53.5344445,
      "leaf_slug": "edmonton",
      "leaf_source_id": "https://taxo.cbcrc.ca/id/9aef9477-48d9-40d3-9cc0-9a8faac6932c",
      "longitude": -113.4902778,
      "path": "The Americas/North America/Canada/Alberta/Edmonton",
      "slug_path": "the-americas/north-america/canada/alberta/edmonton"
    }
  ],
  "count": 1,
  "observed_at_ms": 1798472980373,
  "query": "Edmonton"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cities[].id` | Internal numeric identifier for the taxonomy location. |
| `cities[].label` | Formatted place name, typically including the city name and two-letter province abbreviation. |
| `cities[].latitude` | Latitude of the location in decimal degrees. |
| `cities[].longitude` | Longitude of the location in decimal degrees. |
| `cities[].leaf_slug` | The final slug in the taxonomy path, used as the category slug for regional queries. |
| `cities[].leaf_source_id` | Canonical URI for the taxonomy entity in CBC's taxonomy system. |
| `cities[].path` | Full human-readable taxonomy breadcrumb separated by slashes. |
| `cities[].slug_path` | Full URL-friendly slug hierarchy matching the taxonomy path. |
| `count` | Total number of matching cities returned in the response. |

### Notes

- Unrecognized place names return an empty `cities` list and a `count` of 0 rather than an HTTP error.
- The `leaf_slug` field corresponds to the category identifier accepted by [cbc-ca/list-articles](list-articles.md) to filter stories by region.
- Coordinates in `latitude` and `longitude` use standard WGS 84 decimal format.
- Data comes from CBC News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cbc-ca/lookup-region.json`](../../../catalog/models/cbc-ca/lookup-region.json) · Store page: https://www.sandbase.ai/model/cbc-ca/lookup-region
