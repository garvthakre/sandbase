# Trip.com Policies API: pricing, parameters and code examples

`trip/policies` · data API · Trip.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trip-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trip%2Fpolicies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read published property policy sections including check-in/out, children, pets and fees when present.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trip%2Fpolicies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trip%2Fpolicies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trip/policies", "url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trip/policies', {'url': 'https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trip/policies", {
  "url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/"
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
	result, err := c.Run(ctx, "trip/policies", sandbase.Params{
		"url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trip/policies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Pattern: ^https://www\.trip\.com/hotels/[a-z0-9-]+-hotel-detail-[0-9]+/[a-z0-9-]+/?$.  |

## Details

This API retrieves published hotel property policies directly from a Trip.com hotel detail page URL. It returns structured text blocks covering topics such as check-in times, children rules, cribs, extra beds, and fee structures. These policies reflect general property guidelines and do not constitute a live booking contract.

### Use cases

- Extract check-in and check-out time windows to display on hotel itinerary pages.
- Check property guidelines regarding age limits and extra fees for children.
- Determine whether a hotel supports extra beds or cribs for family trip planning.
- Aggregate property-level restriction notices alongside room details from [trip/rooms](rooms.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trip/policies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Pattern: ^https://www\.trip\.com/hotels/[a-z0-9-]+-hotel-detail-[0-9]+/[a-z0-9-]+/?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": false,
  "observed_at_ms": 1798476605164,
  "records": [
    {
      "text": "Check-in and Check-out Times Check-in: 15:00–24:00 Check-out: Before 11:00 Front desk hours: 24/7"
    }
  ],
  "source_url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/",
  "warnings": [
    "Published directory/profile content only. No date-specific availability, offers, tax-inclusive totals or booking. Room types do not establish vacancy. Source..."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `complete` | Boolean flag indicating whether the policy data retrieval completed without interruption. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the property policies were fetched. |
| `records` | List containing individual policy sections retrieved from the hotel page. |
| `records[].text` | The raw text description of a specific property policy, such as check-in hours or child policies. |
| `source_url` | The canonical Trip.com hotel URL that was queried for policy information. |
| `warnings` | Array of string notices describing extraction constraints or data limitations. |
| `warnings[]` | A specific warning message indicating that content is directory information and does not establish room availability. |

### Notes

- The input `url` must follow the pattern `^https://www\.trip\.com/hotels/[a-z0-9-]+-hotel-detail-[0-9]+/[a-z0-9-]+/?$`.
- Policies are published at the property level and can vary depending on the specific room category selected.
- Returned content does not reflect date-specific availability, tax totals, or final booking contracts.
- To retrieve general property metadata or physical features, use [trip/hotel](hotel.md) and [trip/amenities](amenities.md).
- Data comes from Trip.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trip/policies.json`](../../../catalog/models/trip/policies.json) · Store page: https://www.sandbase.ai/model/trip/policies
