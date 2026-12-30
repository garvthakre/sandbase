# ADREC Abu Dhabi real estate market data List Lookup API: pricing, parameters and code examples

`adrec-gov-ae/list-lookup` · data API · ADREC Abu Dhabi real estate market data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/adrec-abu-dhabi-real-estate-market-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adrec-gov-ae%2Flist-lookup#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get exact filter values before calling search_sales, sales_statistics, rent_statistics or price_index; district, community, project and type filters must match these strings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Flist-lookup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Flist-lookup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adrec-gov-ae/list-lookup", "lookup": "municipalities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adrec-gov-ae/list-lookup', {'lookup': 'municipalities'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adrec-gov-ae/list-lookup", {
  "lookup": "municipalities"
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
	result, err := c.Run(ctx, "adrec-gov-ae/list-lookup", sandbase.Params{
		"lookup": "municipalities",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adrec-gov-ae/list-lookup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lookup` | string | yes | Which vocabulary to list.  |
| `language` | string |  | Language of every string value the API returns (district, property type, ...); numbers are unchanged.  |
| `chart_type` | string |  | Optional: restrict municipalities, districts or property-types to the values that chart accepts.  |
| `municipality` | string |  | Optional, districts only: restrict to one municipality (a value of the municipalities lookup).  |

## Details

This API returns standardized filter vocabularies for Abu Dhabi real estate data, including municipalities, districts, communities, property types, and transaction types. It requires a lookup category name and optionally accepts language, chart type, and municipality constraints. The returned strings serve as exact input filters for downstream query and analytics endpoints.

### Use cases

- Populate dropdown menus in real estate search interfaces with valid geographic and property labels.
- Retrieve district names scoped to a specific municipality before searching transactions.
- Obtain exact property type strings required by [adrec-gov-ae/sales-statistics](sales-statistics.md).
- Fetch localized Arabic or English taxonomy values for multilingual reporting dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adrec-gov-ae/list-lookup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lookup": "municipalities"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chart_type` | string | No | Optional: restrict municipalities, districts or property-types to the values that chart accepts. |
| `language` | string | No | Language of every string value the API returns (district, property type, ...); numbers are unchanged. |
| `lookup` | string | Yes | Which vocabulary to list. |
| `municipality` | string | No | Optional, districts only: restrict to one municipality (a value of the municipalities lookup). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chart_type": null,
  "count": 3,
  "language": "en",
  "lookup": "municipalities",
  "municipality": null,
  "observed_at_ms": 1798441893781,
  "source_url": "https://marketintel-api.quanta.ae/adrec/lookups/municipalities?language=en",
  "values": [
    "Abu Dhabi City"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lookup` | The vocabulary category requested, such as municipalities or districts. |
| `language` | The language code applied to the string results, such as en. |
| `count` | The total number of entries contained in the values array. |
| `values[]` | An allowed string value for the requested vocabulary category. |
| `chart_type` | The chart identifier applied to restrict the vocabulary, or null if unrestricted. |
| `municipality` | The parent municipality name used to filter district results, or null if not filtered. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the dataset was retrieved. |
| `source_url` | The underlying endpoint URL and query parameters that generated the response. |

### Notes

- String values returned in the values array must be passed verbatim into filter parameters for [adrec-gov-ae/search-sales](search-sales.md) and [adrec-gov-ae/price-index](price-index.md).
- The municipality parameter only restricts output when lookup is set to retrieve districts.
- Setting language alters the returned text strings into Arabic or English without modifying numerical metadata.
- Data comes from ADREC Abu Dhabi real estate market data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adrec-gov-ae/list-lookup.json`](../../../catalog/models/adrec-gov-ae/list-lookup.json) · Store page: https://www.sandbase.ai/model/adrec-gov-ae/list-lookup
