# US Energy Information Administration Facet Values API: pricing, parameters and code examples

`eia/facet-values` · data API · US Energy Information Administration · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-energy-information-administration.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=eia%2Ffacet-values#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List every value of one facet on a route (for example `sectorid` on `electricity/retail-sales`, or `series` on `petroleum/pri/spt`) with its code, readable name and alias, so `data` can be filtered by code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=eia%2Ffacet-values#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=eia%2Ffacet-values#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eia/facet-values", "facet_id": "sectorid", "route": "electricity/retail-sales"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('eia/facet-values', {'facet_id': 'sectorid', 'route': 'electricity/retail-sales'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("eia/facet-values", {
  "facet_id": "sectorid",
  "route": "electricity/retail-sales"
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
	result, err := c.Run(ctx, "eia/facet-values", sandbase.Params{
		"facet_id": "sectorid",
		"route": "electricity/retail-sales",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/eia/facet-values` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `route` | string | yes | Route path with data, such as `electricity/retail-sales`. Pattern: ^/?[a-z0-9_-]+(/[a-z0-9_-]+)*/?$.  |
| `facet_id` | string | yes | Facet id from the route's metadata, such as `stateid` or `series`. Pattern: ^[A-Za-z0-9_-]+$.  |
| `api_key_param` | string |  | Registered EIA API key. Omitted, the public data-browser key is discovered live (see `routes`). Pattern: ^[A-Za-z0-9_]+$.  |

## Details

This endpoint returns all available values, codes, and descriptive names for a specific metadata facet on a given EIA route. It requires the route path and the target facet identifier, such as sector or series. The returned codes can be used to construct filtered time-series queries.

### Use cases

- Populating user interface filter menus with readable names and corresponding facet IDs.
- Looking up the exact code needed to filter petroleum or electricity datasets by series or sector.
- Mapping short raw codes like COM and RES to human-readable labels in report visualizations.
- Validating facet parameters prior to requesting series data from the data endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/eia/facet-values" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facet_id": "sectorid", "route": "electricity/retail-sales"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `api_key_param` | string | No | Registered EIA API key. Omitted, the public data-browser key is discovered live (see `routes`). Pattern: ^[A-Za-z0-9_]+$. |
| `facet_id` | string | Yes | Facet id from the route's metadata, such as `stateid` or `series`. Pattern: ^[A-Za-z0-9_-]+$. |
| `route` | string | Yes | Route path with data, such as `electricity/retail-sales`. Pattern: ^/?[a-z0-9_-]+(/[a-z0-9_-]+)*/?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "count": 6,
  "facet_id": "sectorid",
  "next_cursor": null,
  "observed_at_ms": 1798476121045,
  "records": [
    {
      "alias": "(OTH) other",
      "facet_id": "sectorid",
      "id": "OTH",
      "name": "other",
      "route": "electricity/retail-sales",
      "source_url": "https://api.eia.gov/v2/electricity/retail-sales/facet/sectorid"
    }
  ],
  "retrieved_at": "2026-12-28T16:42:01Z",
  "route": "electricity/retail-sales",
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": "https://api.eia.gov/v2/electricity/retail-sales/facet/sectorid",
  "total": 6,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facet_id` | The identifier of the queried facet, such as sectorid or stateid. |
| `route` | The route path associated with the facet values, such as electricity/retail-sales. |
| `count` | The number of facet records returned in this response. |
| `total` | The total number of facet values available for this route and facet ID. |
| `records` | List of valid facet values and their display metadata. |
| `records[].id` | The specific code or identifier used to filter data queries for this facet value. |
| `records[].name` | The standard human-readable name of the facet value. |
| `records[].alias` | A display label that combines the code and readable name. |
| `retrieved_at` | ISO 8601 UTC timestamp indicating when the response was retrieved. |

### Notes

- To discover available facet IDs for a given route, query [eia/routes](routes.md).
- Use the values in `records[].id` as parameter filters when querying records via [eia/data](data.md).
- Pagination state is represented by `next_cursor`, which evaluates to `null` and sets `complete` to `true` when all facet values have been returned.
- If `api_key_param` is omitted, requests default to an automatically discovered public key.
- Data comes from US Energy Information Administration and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/eia/facet-values.json`](../../../catalog/models/eia/facet-values.json) · Store page: https://www.sandbase.ai/model/eia/facet-values
