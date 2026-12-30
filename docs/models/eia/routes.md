# US Energy Information Administration Routes API: pricing, parameters and code examples

`eia/routes` · data API · US Energy Information Administration · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-energy-information-administration.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=eia%2Froutes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Navigate the EIA API v2 route hierarchy.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=eia%2Froutes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=eia%2Froutes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eia/routes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('eia/routes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("eia/routes", {});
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
	result, err := c.Run(ctx, "eia/routes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/eia/routes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string |  | Route path such as `electricity/retail-sales`. Omit or null for the top-level route list. Pattern: ^/?[a-z0-9_-]+(/[a-z0-9_-]+)*/?$\|^/?$.  |
| `cursor` | string |  | `next_cursor` from a previous page of child routes. Pattern: ^[0-9]{1,12}$.  |
| `page_size` | number |  | Child routes per page (the API returns all children at once; pages are cut here).  |
| `api_key_param` | string |  | Registered EIA API key (free at https://www.eia.gov/opendata/register.php). Omitted, the workflow discovers live the public client key EIA serves inside its own data browser (two extra requests, shared quota) and falls…  |

## Details

This API navigates the EIA API v2 route hierarchy to retrieve catalog metadata for a given endpoint path. It returns child categories, supported temporal frequencies, available facets, and data columns with their units. Pass a specific category path to inspect leaf-level data structures, or omit the path to retrieve top-level categories.

### Use cases

- Inspect available child routes to navigate from top-level energy sectors down to specific survey series.
- Identify supported temporal frequencies and date formats for a dataset before issuing timeseries queries.
- Retrieve valid facet identifiers and data columns to configure query parameters in the [eia/data](data.md) API.
- Check whether a specific route node contains retrievable data records or serves strictly as a directory category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/eia/routes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `api_key_param` | string | No | Registered EIA API key (free at https://www.eia.gov/opendata/register.php). Omitted, the workflow discovers live the public client key EIA serves inside its own data browser (two extra requests, shared quota) and falls back to api.data.gov's DEMO_KEY (10 requests/hour/IP) with a warning. Pattern: ^[A-Za-z0-9_]+$. |
| `cursor` | string | No | `next_cursor` from a previous page of child routes. Pattern: ^[0-9]{1,12}$. |
| `page_size` | number | No | Child routes per page (the API returns all children at once; pages are cut here). |
| `path` | string | No | Route path such as `electricity/retail-sales`. Omit or null for the top-level route list. Pattern: ^/?[a-z0-9_-]+(/[a-z0-9_-]+)*/?$/^/?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "child_route_count": 14,
  "complete": true,
  "has_data": false,
  "next_cursor": null,
  "observed_at_ms": 1798476120855,
  "records": [
    {
      "description": "EIA coal energy data",
      "id": "coal",
      "name": "Coal",
      "route": "coal",
      "source_url": "https://api.eia.gov/v2/coal"
    }
  ],
  "retrieved_at": "2026-12-28T16:42:00Z",
  "route": {
    "api_version": "2.1.14",
    "data_columns": [],
    "default_date_format": null,
    "default_frequency": null,
    "description": null,
    "end_period": null,
    "facets": [],
    "frequencies": [],
    "name": "EIA Open Data API v2",
    "route": "",
    "source_id": null,
    "source_url": "https://api.eia.gov/v2/",
    "start_period": null
  },
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": "https://api.eia.gov/v2/",
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `child_route_count` | The total number of child routes directly beneath the queried path. |
| `has_data` | Boolean indicating whether this route node serves actual data series rather than subcategories. |
| `records[].id` | The unique identifier string for a specific child route segment. |
| `records[].name` | The human-readable title of the child category or data product. |
| `records[].route` | The relative path segment used to navigate into this child route. |
| `route.api_version` | The current semantic version of the upstream EIA API serving the route metadata. |
| `route.data_columns` | An array of measurement column definitions and units available when querying data at this route. |
| `route.facets` | An array of filterable facet identifiers supported by this route. |
| `route.frequencies` | An array of supported reporting frequencies and their expected period string formats. |

### Notes

- Leave the `path` parameter null or empty to fetch the root category directory, or pass forward-slash delimited paths such as `electricity/retail-sales` to inspect specific subdirectories.
- When `has_data` is true, use the discovered route, frequency, and column metadata to query series via [eia/data](data.md) or find filter options via [eia/facet-values](facet-values.md).
- Pagination over child routes is controlled with `page_size` and sequential string values returned in `next_cursor`.
- Data comes from US Energy Information Administration and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/eia/routes.json`](../../../catalog/models/eia/routes.json) · Store page: https://www.sandbase.ai/model/eia/routes
