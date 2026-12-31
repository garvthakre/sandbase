# PS Auction Filter Options API: pricing, parameters and code examples

`psauction-se/get-filters` · data API · PS Auction · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ps-auction.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=psauction-se%2Fget-filters#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before search_items, to turn a category name or a town into the item_type_ids or location slug the search takes, or to see how many lots each category currently has.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Fget-filters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Fget-filters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "psauction-se/get-filters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('psauction-se/get-filters', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("psauction-se/get-filters", {});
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
	result, err := c.Run(ctx, "psauction-se/get-filters", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/psauction-se/get-filters` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `language` | string |  | Language.  |
| `sections` | array |  | Sections to return; default all five. Sections not requested are null in the output.  |

## Details

This API returns the complete search taxonomy and current lot counts for auctions. It provides category trees with IDs and slugs, location codes for Swedish cities and counties, auction types, shipping options, and upcoming closing dates. You can optionally filter the response by language or request specific data sections.

### Use cases

- Map category names to numeric item type IDs and slugs before querying item search endpoints.
- Retrieve formatted location identifiers for Swedish counties and municipalities to filter search results by location.
- Build dynamic search navigation menus with live inventory counts for categories, auction types, and shipping methods.
- Identify upcoming auction closing dates and their associated auction IDs to schedule tracking jobs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/psauction-se/get-filters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language. |
| `sections` | array<string> | No | Sections to return; default all five. Sections not requested are null in the output. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_days": [
    {
      "auctions": [
        {
          "auction_number": 71758,
          "count": 23,
          "id": 71808,
          "label": "Msund Livs AB i konkurs"
        }
      ],
      "count": 227,
      "id": 4623,
      "label": "Måndag 28 december 2026"
    }
  ],
  "auction_types": [
    {
      "count": 94,
      "label": "Avveckling",
      "value": "dismantling"
    }
  ],
  "item_types": [
    {
      "children": [
        {
          "count": 65,
          "id": 113,
          "label": "Belysning",
          "parent_id": 40,
          "parent_slug": "bygg",
          "slug": "belysning"
        }
      ],
      "count": 1416,
      "icon": "HardHat",
      "id": 40,
      "label": "Bygg",
      "slug": "bygg",
      "unique_count": 1298
    }
  ],
  "language": "sv",
  "locations": [
    {
      "counties": [
        {
          "cities": [
            {
              "count": 29,
              "id": "Kalmar",
              "label": "Kalmar",
              "location": "SE_Kalmar_Kalmar",
              "slug": "Kalmar"
            }
          ],
          "count": 29,
          "id": 10,
          "label": "Kalmar",
          "location": "SE_Kalmar",
          "slug": "Kalmar"
        }
      ],
      "id": "SE",
      "label": "Sverige"
    }
  ],
  "observed_at_ms": 1798474308956,
  "shipping_types": [
    {
      "count": 656,
      "label": "Ingen frakt",
      "value": "none"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auction_days[].label` | Text description of the closing date in the requested language. |
| `auction_days[].auctions[].auction_number` | Unique integer identifier for an auction closing on that day. |
| `auction_types[].value` | String code for the auction type, such as 'bankruptcy', 'dismantling', or 'divestment'. |
| `item_types[].id` | Numeric ID for a primary category. |
| `item_types[].children[].slug` | URL-friendly string slug for a subcategory. |
| `locations[].counties[].cities[].location` | Formatted location string for a city, such as 'SE_Stockholm_Solna', used to filter searches. |
| `shipping_types[].value` | String code representing shipping availability, such as 'none', 'available', or 'free'. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the counts and taxonomy were captured. |

### Notes

- By default, all five sections are returned; setting the `sections` parameter limits the response to those named, leaving unrequested sections as null.
- Category IDs and location slugs returned here can be supplied directly to [psauction-se/search-items](search-items.md) to refine search queries.
- The `count` properties across all sections reflect real-time active lot counts at the time of the request.
- Data comes from PS Auction and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/psauction-se/get-filters.json`](../../../catalog/models/psauction-se/get-filters.json) · Store page: https://www.sandbase.ai/model/psauction-se/get-filters
