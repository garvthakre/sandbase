# Trip.com Amenities API: pricing, parameters and code examples

`trip/amenities` · data API · Trip.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trip-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trip%2Famenities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read published popular hotel amenities with source charge labels.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trip%2Famenities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trip%2Famenities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trip/amenities", "url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trip/amenities', {'url': 'https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trip/amenities", {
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
	result, err := c.Run(ctx, "trip/amenities", sandbase.Params{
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

Same call via the path form: `POST /v1/api/trip/amenities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Pattern: ^https://www\.trip\.com/hotels/[a-z0-9-]+-hotel-detail-[0-9]+/[a-z0-9-]+/?$.  |

## Details

This API retrieves published popular hotel amenities and charge labels from a Trip.com property page. It requires a valid Trip.com hotel detail URL as input. The returned data includes amenity records, metadata flags, and observation timestamps.

### Use cases

- Displaying standard on-site hotel services like dining and transport booking on property profile pages.
- Auditing whether key amenities such as currency exchange or dining are published for a partner hotel.
- Cataloging property service features across competing hotels in a target destination.
- Populating searchable amenity filter tags within accommodation search interfaces.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trip/amenities" \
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
  "observed_at_ms": 1798476603992,
  "records": [
    {
      "name_and_charge": "Restaurant "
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
| `complete` | Boolean flag indicating whether the retrieved list represents full coverage of the property's amenities. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the property details were extracted. |
| `records` | Array containing the list of extracted hotel amenity items. |
| `records[].name_and_charge` | Text label describing the amenity or service, including any associated fee or charge notes. |
| `source_url` | The exact Trip.com hotel detail URL evaluated for this request. |
| `warnings` | List of advisory messages regarding data coverage limits and lack of live booking availability. |

### Notes

- The `url` parameter must match the canonical Trip.com hotel detail URL structure with destination, hotel ID, and slug.
- Amenity coverage is partial; unlisted facilities or services cannot be inferred as absent.
- Combine with [trip/hotel](hotel.md) for general hotel metadata or [trip/policies](policies.md) for check-in and cancellation rules.
- Data comes from Trip.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trip/amenities.json`](../../../catalog/models/trip/amenities.json) · Store page: https://www.sandbase.ai/model/trip/amenities
