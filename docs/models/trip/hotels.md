# Trip.com Hotels API: pricing, parameters and code examples

`trip/hotels` · data API · Trip.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trip-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trip%2Fhotels#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List featured hotel profiles from a known city directory.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trip%2Fhotels#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trip%2Fhotels#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trip/hotels", "url": "https://www.trip.com/hotels/tokyo-hotels-list-228/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trip/hotels', {'url': 'https://www.trip.com/hotels/tokyo-hotels-list-228/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trip/hotels", {
  "url": "https://www.trip.com/hotels/tokyo-hotels-list-228/"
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
	result, err := c.Run(ctx, "trip/hotels", sandbase.Params{
		"url": "https://www.trip.com/hotels/tokyo-hotels-list-228/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trip/hotels` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Pattern: ^https://www\.trip\.com/hotels/[a-z0-9-]+-hotels-list-[0-9]+/?$.  |

## Details

This API retrieves curated hotel directory profiles from a Trip.com city hotel listing page. It requires a specific city directory URL as input. The response provides hotel summary records containing property names, addresses, descriptions, ratings, review counts, and detail URLs.

### Use cases

- Compiling a baseline catalog of popular hotels across specific global cities.
- Discovering individual hotel page URLs to query deeper property endpoints.
- Aggregating guest rating scores and review volumes across city accommodation markets.
- Extracting physical addresses and neighborhood locations for local travel mapping.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trip/hotels" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.trip.com/hotels/tokyo-hotels-list-228/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Pattern: ^https://www\.trip\.com/hotels/[a-z0-9-]+-hotels-list-[0-9]+/?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": false,
  "observed_at_ms": 1798473232734,
  "records": [
    {
      "availability": null,
      "description": "Nishi-Kasai metro is 200 m away, three minutes on foot, with a pharmacy 70 m and a supermarket in the same block. Coin laundry and a dryer sit on the second ...",
      "location": "📍 6-chōme-17-9 Nishikasai, Edogawa Ward, Tokyo",
      "name": "KOKO HOTEL Tokyo Nishikasai ★★★",
      "rating_text": "8.5",
      "review_count_text": "(1,452 reviews)",
      "url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/"
    }
  ],
  "source_url": "https://www.trip.com/hotels/tokyo-hotels-list-228/",
  "warnings": [
    "Published directory/profile content only. No date-specific availability, offers, tax-inclusive totals or booking. Room types do not establish vacancy. Source..."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[]` | List of hotel entries featured on the targeted city directory page. |
| `records[].name` | The property name, including star symbols representing hotel classification. |
| `records[].location` | The street address, neighborhood, and city of the property. |
| `records[].description` | A brief summary snippet or featured review quote describing the property. |
| `records[].rating_text` | The overall user review score formatted as a decimal string. |
| `records[].review_count_text` | The total volume of guest reviews formatted as a parenthetical string. |
| `records[].url` | The canonical URL for the individual hotel detail page. |
| `records[].availability` | Always null in this endpoint because dated room availability is not retrieved. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data was recorded. |
| `complete` | Boolean flag indicating whether the directory data processing finished successfully. |

### Notes

- The input `url` must adhere to the pattern `https://www.trip.com/hotels/<city>-hotels-list-<id>/`.
- This endpoint provides curated directory listings only and does not return dated availability, room vacancies, or prices.
- URLs from `records[].url` can be passed to [trip/hotel](hotel.md) or [trip/rooms](rooms.md) to retrieve comprehensive property specifications and room types.
- Data comes from Trip.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trip/hotels.json`](../../../catalog/models/trip/hotels.json) · Store page: https://www.sandbase.ai/model/trip/hotels
