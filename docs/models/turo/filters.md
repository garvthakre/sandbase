# Turo Filters API: pricing, parameters and code examples

`turo/filters` · data API · Turo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/turo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=turo%2Ffilters#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read Turo's public US vehicle-type, sort and fuel labels.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=turo%2Ffilters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=turo%2Ffilters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "turo/filters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('turo/filters', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("turo/filters", {});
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
	result, err := c.Run(ctx, "turo/filters", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/turo/filters` with the body above minus `model`.

## Details

This API returns Turo's public United States search filter options, including vehicle categories, sort options, and fuel type labels. It requires no request parameters or body payload.

### Use cases

- Populating vehicle category and sort dropdown menus in a custom car rental interface.
- Validating sort and vehicle type parameter values before submitting queries to search endpoints.
- Displaying localized pricing presentation terms such as total price indicators.
- Mapping raw vehicle metadata and fuel categories to official Turo display labels.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/turo/filters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "US",
  "fuel_types": [
    {
      "label": "Gas",
      "value": "GAS"
    }
  ],
  "observed_at_ms": 1798441717723,
  "price_display_title": "Total price before taxes",
  "price_display_type": "TOTAL",
  "sort_options": [
    {
      "label": "Relevance",
      "value": "RELEVANCE"
    }
  ],
  "source_url": "https://turo.com/api/v2/search/filters?country=US",
  "vehicle_types": [
    {
      "label": "Cars",
      "value": "CAR"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO country code associated with the filter set. |
| `fuel_types[].label` | Human-readable display name for the fuel category. |
| `fuel_types[].value` | Identifier code representing the fuel type. |
| `observed_at_ms` | Unix timestamp in milliseconds when the filter options were retrieved. |
| `price_display_title` | Descriptive text explaining how vehicle pricing is calculated and displayed. |
| `price_display_type` | Category key for the active price display calculation. |
| `sort_options[].label` | Display label for a search result ordering option. |
| `sort_options[].value` | Exact parameter value accepted by search sorting queries. |
| `vehicle_types[].label` | Display label for a vehicle body style or category. |
| `vehicle_types[].value` | Filter value accepted by vehicle category query parameters. |

### Notes

- The values from `vehicle_types[].value` and `sort_options[].value` can be passed directly as parameters to [turo/search](search.md).
- Items in `fuel_types` are descriptive labels; fuel filtering is not directly supported as a search parameter in this version.
- The endpoint takes no query parameters or request body and returns data scoped to the US market.
- Data comes from Turo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/turo/filters.json`](../../../catalog/models/turo/filters.json) · Store page: https://www.sandbase.ai/model/turo/filters
