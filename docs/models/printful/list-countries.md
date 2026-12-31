# Printful Print-on-Demand Catalog Shipping Countries API: pricing, parameters and code examples

`printful/list-countries` · data API · Printful Print-on-Demand Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printful-print-on-demand-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printful%2Flist-countries#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking supported Printful shipping destination country codes, regions, and state counts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printful%2Flist-countries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printful%2Flist-countries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printful/list-countries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printful/list-countries', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printful/list-countries", {});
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
	result, err := c.Run(ctx, "printful/list-countries", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printful/list-countries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum countries to return (default 50).  |
| `query` | string |  | Optional country name or ISO code substring filter.  |
| `region` | string |  | Optional region filter (e.g. europe, americas, asia).  |

## Details

This API returns the list of countries supported for Printful order fulfillment and shipping, including two-letter ISO country codes, geographic regions, and state counts. It accepts optional filter parameters for limiting results, matching country names or codes via query substrings, and filtering by region. Use this endpoint to verify delivery availability and configure address selection forms.

### Use cases

- Populating country selection dropdowns in an e-commerce checkout flow.
- Validating whether a customer shipping destination is supported for order fulfillment.
- Checking whether a specific country requires state or province input based on its state count.
- Filtering available delivery destinations by geographic region such as Europe or the Americas.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printful/list-countries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum countries to return (default 50). |
| `query` | string | No | Optional country name or ISO code substring filter. |
| `region` | string | No | Optional region filter (e.g. europe, americas, asia). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "countries": [
    {
      "code": "AD",
      "name": "Andorra",
      "region": "europe",
      "state_count": 0
    }
  ],
  "matched": 245,
  "returned": 50,
  "total": 245,
  "url": "https://api.printful.com/countries"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `countries[]` | List of country objects supported for fulfillment and shipping. |
| `countries[].code` | Two-letter ISO country code. |
| `countries[].name` | Full display name of the country. |
| `countries[].region` | Geographic region identifier assigned to the country, such as europe or asia. |
| `countries[].state_count` | Number of recognized states or provinces for the country. |
| `matched` | Total number of countries matching the specified query or region filters. |
| `returned` | Number of country records returned in the current response payload. |
| `total` | Total number of countries available across the entire catalog. |
| `url` | Source endpoint URL queried for the response. |

### Notes

- The limit parameter controls how many records are returned and defaults to 50.
- Filter results by passing a text substring via query or a lowercase continent identifier via region (e.g., americas, europe, asia).
- Countries with a state_count greater than 0 require subdivision details when submitting delivery addresses.
- To look up catalog items fulfillable for these regions, refer to [printful/search-products](search-products.md).
- Data comes from Printful Print-on-Demand Catalog and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printful/list-countries.json`](../../../catalog/models/printful/list-countries.json) · Store page: https://www.sandbase.ai/model/printful/list-countries
