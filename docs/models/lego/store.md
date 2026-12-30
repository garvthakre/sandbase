# LEGO.com Store API: pricing, parameters and code examples

`lego/store` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Fstore#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for a store from store_directory or find_stores.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fstore#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fstore#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/store", "url_key": "flatiron-district"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/store', {'url_key': 'flatiron-district'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/store", {
  "url_key": "flatiron-district"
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
	result, err := c.Run(ctx, "lego/store", sandbase.Params{
		"url_key": "flatiron-district",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/store` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A lego.com store page URL (/<locale>/stores/store/<url_key> or /stores/stores/<cc>/<url_key>).  |
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |
| `url_key` | string |  | Store key, e.g. flatiron-district. Pattern: ^[a-z0-9][a-z0-9-]*$.  |

## Details

Returns profile details, contact information, hours, coordinates, and currently active in-store events for an individual LEGO Store. Requests accept either the store's identifier slug (`url_key`) or full store page URL, with an optional locale parameter to control language and region.

### Use cases

- Displaying up-to-date operating hours and holiday schedules for a specific retail location.
- Mapping store locations by latitude and longitude coordinates in store locator tools.
- Showing active in-store events, workshops, and celebrations hosted at a given store.
- Checking accepted store features such as gift cards or Insiders Rewards Program support.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/store" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url_key": "flatiron-district"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |
| `url` | string | No | A lego.com store page URL (/<locale>/stores/store/<url_key> or /stores/stores/<cc>/<url_key>). |
| `url_key` | string | No | Store key, e.g. flatiron-district. Pattern: ^[a-z0-9][a-z0-9-]*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "additional_info": "<p>Holiday Hours 2026:<br/>\n11/25/2026 | 10:00 AM | 4:00 PM<br/>\n11/26/2026 | Closed | Closed<br/>\n11/27/2026 | 8:00 AM | 8:00 PM<br/>\n11/28/2026 | 9:00 AM |...",
  "certified": false,
  "city": "New York",
  "coordinates": {
    "lat": 40.742,
    "lng": -73.9899
  },
  "description": "Please be advised that the safety of our visitors and team members remains our first priority. We look forward to welcoming you soon! \nFind out more about ou...",
  "events": [
    {
      "heading": "Grand Opening & Store Anniversary Events",
      "image": {
        "height": 276,
        "url": "https://www.lego.com/cdn/cs/set/assets/blt05073f310512b08f/LBR2642_New_Store_Digital_Asset-ALL_STORES-1280x720_Event.jpg?fit=crop&format=jpg&quality=80&width...",
        "width": 415
      },
      "sub_heading": "Celebrate our new 2026 openings and one-year milestones with us!",
      "url": "https://www.lego.com/en-us/stores/events/lbr-26-store-celebrations",
      "url_key": "lbr-26-store-celebrations"
    }
  ],
  "features": [
    "Insiders Rewards Program"
  ],
  "image": {
    "height": 396,
    "url": "https://www.lego.com/cdn/cs/set/assets/bltb3c91b3a8cfc33cd/Store_FlatIronDistrict_01.png?fit=crop&format=jpg&quality=80&width=660&height=396&dpr=1",
    "width": 660
  },
  "is_coming_soon": false,
  "is_new_store": false,
  "locale": "en-US",
  "name": "LEGO® Store Flatiron District",
  "observed_at_ms": 1798477378731,
  "opening_date": null,
  "opening_times": [
    {
      "day": "Monday",
      "hours": "10AM - 7PM"
    }
  ],
  "phone": "+1 (929) 323-0128",
  "postal_code": "10010",
  "region": "NA",
  "state": "New York",
  "street_address": "200 5th Ave, Flatiron District",
  "url": "https://www.lego.com/en-us/stores/store/flatiron-district",
  "url_key": "flatiron-district"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Official display name of the retail store. |
| `coordinates.lat` | Latitude of the store location in decimal degrees. |
| `coordinates.lng` | Longitude of the store location in decimal degrees. |
| `street_address` | Street address of the store location. |
| `phone` | Local telephone contact number for the store. |
| `opening_times[]` | Standard operating hours grouped by day of the week. |
| `additional_info` | HTML-formatted string providing temporary operational updates, such as holiday hours. |
| `features[]` | In-store programs and amenities available, such as loyalty rewards or early access. |
| `events[].url_key` | Unique slug identifier for an event hosted at the store. |
| `observed_at_ms` | Unix timestamp in milliseconds when the store record was retrieved. |

### Notes

- Identify stores using either `url_key` (e.g., `flatiron-district`) or a complete store page `url` obtained from [lego/store-directory](store-directory.md) or [lego/find-stores](find-stores.md).
- Each item in `events[].url_key` can be passed to [lego/store-event](store-event.md) to fetch complete event descriptions and schedules.
- The `locale` parameter must match the standard `^[a-zA-Z]{2}-[a-zA-Z]{2}$` format (e.g., `en-US`, `en-GB`).
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/store.json`](../../../catalog/models/lego/store.json) · Store page: https://www.sandbase.ai/model/lego/store
