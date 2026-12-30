# Recreation.gov Campsites API: pricing, parameters and code examples

`recreation/campsites` · data API · Recreation.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/recreation-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=recreation%2Fcampsites#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List the sites of a campground_id, optionally filtered to a stay; then `campsite` for one site's full detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fcampsites#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fcampsites#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "recreation/campsites", "campground_id": "232447"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('recreation/campsites', {'campground_id': '232447'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("recreation/campsites", {
  "campground_id": "232447"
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
	result, err := c.Run(ctx, "recreation/campsites", sandbase.Params{
		"campground_id": "232447",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/recreation/campsites` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `size` | number |  | Sites per page (1-100).  |
| `start` | number |  | Offset; use `next_start` from the previous page.  |
| `end_date` | string |  | Departure date YYYY-MM-DD, after `start_date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | Arrival date YYYY-MM-DD; with `end_date`, adds per-site availability for the stay. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `campground_id` | string | yes | Recreation.gov campground id (digits), e.g. from `search`, or a pasted https://www.recreation.gov/camping/campgrounds/{id} URL.  |

## Details

Returns a paginated list of campsites for a specified campground, including site names, loops, types, coordinates, equipment rules, and base nightly rates. Requires a numeric campground ID or campground URL, with optional arrival and departure dates to retrieve stay-specific availability. Use this endpoint to inspect all individual sites in a campground before querying full site details.

### Use cases

- List all campsites in a campground to display loop layouts and RV length limits.
- Check multi-site availability across a campground for a specific arrival and departure date range.
- Plot campsite pins on an interactive map using geographic coordinates.
- Filter campground inventory by site attributes such as pet allowances and accessibility.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/recreation/campsites" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"campground_id": "232447"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `campground_id` | string | Yes | Recreation.gov campground id (digits), e.g. from `search`, or a pasted https://www.recreation.gov/camping/campgrounds/{id} URL. |
| `end_date` | string | No | Departure date YYYY-MM-DD, after `start_date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `size` | number | No | Sites per page (1-100). |
| `start` | number | No | Offset; use `next_start` from the previous page. |
| `start_date` | string | No | Arrival date YYYY-MM-DD; with `end_date`, adds per-site availability for the stay. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "campground_id": "232447",
  "campground_name": "Upper Pines Campground",
  "campsites": [
    {
      "accessible": false,
      "attributes": [
        {
          "category": "site_details",
          "name": "Pets Allowed",
          "value": "Yes"
        }
      ],
      "availability": null,
      "average_rating": 4.4583335,
      "campsite_id": "105",
      "campsite_type": "STANDARD NONELECTRIC",
      "latitude": 37.73799345,
      "longitude": -119.5643068,
      "loop": "Upper Pines",
      "name": "001",
      "number_of_ratings": 24,
      "permitted_equipment": [
        {
          "max_length": 0,
          "name": "Tent"
        }
      ],
      "preview_image_url": "https://cdn.recreation.gov/public/2021/01/14/18/31/105_7c8f70b8-12f9-4464-b65c-2e1da0e8328f_700.webp",
      "price_range": {
        "amount_max": 36,
        "amount_min": 36,
        "currency": "USD",
        "note": null,
        "per_unit": "night"
      },
      "reservable": true,
      "reserve_type": "Site-Specific",
      "source_url": "https://www.recreation.gov/camping/campsites/105",
      "status": "Open",
      "type_of_use": "Overnight"
    }
  ],
  "currency": "USD",
  "end_date": null,
  "fees_note": "Base use fees published by Recreation.gov, USD. The per-reservation fee and any taxes are unknown and not included.",
  "next_start": 20,
  "observed_at_ms": 1798473192973,
  "size": 20,
  "source_url": "https://www.recreation.gov/camping/campgrounds/232447",
  "start": 0,
  "start_date": null,
  "total": 237
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of indexed campsites available within the specified campground. |
| `next_start` | Offset index to pass into the `start` parameter to fetch the next page of campsites. |
| `campsites[].campsite_id` | Unique numeric string identifier for the individual campsite. |
| `campsites[].loop` | Name of the loop or section within the campground where the site is located. |
| `campsites[].permitted_equipment[].max_length` | Maximum permitted length for the equipment in feet, or 0 if unconstrained. |
| `campsites[].price_range.amount_min` | Minimum base nightly rate in USD, excluding taxes and reservation fees. |
| `campsites[].attributes[].value` | Configuration setting or rule for the named attribute, such as check-in times or pet rules. |
| `campsites[].availability` | Availability status for the stay defined by `start_date` and `end_date`, or null if dates were not supplied. |

### Notes

- Pagination is controlled using `start` for offset and `size` for page limit (up to 100), with `next_start` providing the subsequent page offset.
- Arrival and departure dates must follow the YYYY-MM-DD format; omitting them sets `campsites[].availability` to null.
- An unknown campground ID or a campground with no indexed sites returns a `not_found` response.
- Find campground IDs using [recreation/search](search.md), or retrieve single-site metadata using [recreation/campsite](campsite.md).
- Data comes from Recreation.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/recreation/campsites.json`](../../../catalog/models/recreation/campsites.json) · Store page: https://www.sandbase.ai/model/recreation/campsites
