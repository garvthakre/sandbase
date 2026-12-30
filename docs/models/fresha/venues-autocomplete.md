# Fresha Venues Autocomplete API: pricing, parameters and code examples

`fresha/venues-autocomplete` · data API · Fresha · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fresha.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fresha%2Fvenues-autocomplete#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a treatment name to a taxonomy id before search_venues, or find a venue/professional slug by name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fresha%2Fvenues-autocomplete#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fresha%2Fvenues-autocomplete#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fresha/venues-autocomplete", "query": "haircut"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fresha/venues-autocomplete', {'query': 'haircut'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fresha/venues-autocomplete", {
  "query": "haircut"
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
	result, err := c.Run(ctx, "fresha/venues-autocomplete", sandbase.Params{
		"query": "haircut",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fresha/venues-autocomplete` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Partial or full treatment, venue or professional name.  |

## Details

This API returns search suggestions across treatment categories, venues, and individual professionals matching a text string. It requires a partial or complete search query as an input.

### Use cases

- Look up standard treatment taxonomy IDs to use as filters in venue searches.
- Implement an interactive search autocomplete input for salon and spa bookings.
- Resolve a venue name into its unique Fresha slug and identifier.
- Find a specific professional's profile slug using their name or specialty.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fresha/venues-autocomplete" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "haircut"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Partial or full treatment, venue or professional name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "counts": {
    "professionals": "29",
    "taxonomy": "100+",
    "venues": "19"
  },
  "observed_at_ms": 1798475755056,
  "professionals": [
    {
      "description": "Master of haircuts, custom colors and special events styling. • Troutman Park, Fort Collins",
      "display_name": "Hannamari Schwartz",
      "distance_formatted": ">30 mi",
      "id": "6531344",
      "slug": "hannamari-schwartz-6531344",
      "url": "https://www.fresha.com/p/hannamari-schwartz-6531344"
    }
  ],
  "query": "haircut",
  "source": "www.fresha.com",
  "taxonomy": [
    {
      "highlighted_name": "Haircut",
      "id": "tag:haircut",
      "kind": "tag",
      "name": "Haircut",
      "score": 1893.2255
    }
  ],
  "venues": [
    {
      "business_type": "Beauty Salon",
      "description": "Beauty Salon  •  1705 Commercial Circle, Wamego",
      "distance_formatted": ">30 mi",
      "id": "381916",
      "name": "Family Haircutters",
      "slug": "family-haircutters-wamego-1705-commercial-circle-dzy9noxt",
      "url": "https://www.fresha.com/a/family-haircutters-wamego-1705-commercial-circle-dzy9noxt"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `counts` | An object containing estimated total match counts formatted as strings for professionals, taxonomy items, and venues. |
| `taxonomy[].id` | The unique taxonomy identifier with its prefix, such as 'tag:haircut', used to filter venue searches. |
| `taxonomy[].kind` | The classification level of the taxonomy entry, such as 'tag' or 'category'. |
| `taxonomy[].score` | A numerical relevance score determining the ranking of the taxonomy suggestion. |
| `professionals[].id` | The unique numeric string identifier for the individual professional. |
| `professionals[].slug` | The URL-safe slug identifying the professional profile. |
| `venues[].id` | The unique numeric string identifier for the venue. |
| `venues[].slug` | The URL-safe slug identifying the venue's profile page. |
| `venues[].business_type` | The primary business category of the venue, such as 'Beauty Salon' or 'Hair Salon'. |

### Notes

- The returned taxonomy IDs (e.g. 'tag:<slug>') can be passed directly as the treatment_id parameter in [fresha/venues-search-venues](venues-search-venues.md).
- Venue and professional slugs can be used to retrieve full profile information via fresha/venues-venue-detail and [fresha/professionals-professional-detail](professionals-professional-detail.md).
- The 'distance_formatted' values are calculated relative to the request server location and are purely informational.
- Data comes from Fresha and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fresha/venues-autocomplete.json`](../../../catalog/models/fresha/venues-autocomplete.json) · Store page: https://www.sandbase.ai/model/fresha/venues-autocomplete
