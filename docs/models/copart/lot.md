# Copart Lot API: pricing, parameters and code examples

`copart/lot` · data API · Copart · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/copart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=copart%2Flot#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_lots gave you a lot_number, or when the user pastes a copart.com/lot/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=copart%2Flot#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=copart%2Flot#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "copart/lot", "lot_number": "51042006"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('copart/lot', {'lot_number': '51042006'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("copart/lot", {
  "lot_number": "51042006"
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
	result, err := c.Run(ctx, "copart/lot", sandbase.Params{
		"lot_number": "51042006",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/copart/lot` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Lot page URL, e.g. https://www.copart.com/lot/58179006/clean-title-2017-nissan-armada-sl-tx-dallas-south. Pattern: ^https?://(www\.)?copart\.com/lot/[0-9]{5,10}(/[^?#]*)?([?#].*)?$.  |
| `lot_number` | string |  | Copart lot number, e.g. `58179006`. Pattern: ^[0-9]{5,10}$.  |

## Details

This API retrieves full listing details for a single Copart vehicle lot, including auction timing, current bids, odometer readings, damage assessments, and location data. Requests require either a numeric Copart lot number or a direct Copart lot page URL.

### Use cases

- Fetch complete vehicle specifications and title data for lot numbers discovered via [copart/search-lots](search-lots.md).
- Parse user-submitted Copart listing URLs to extract live auction dates and bidding status.
- Evaluate vehicle salvage opportunities by comparing repair costs against estimated retail values.
- Verify primary damage categories and vehicle key status prior to submitting auction bids.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/copart/lot" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lot_number": "51042006"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lot_number` | string | No | Copart lot number, e.g. `58179006`. Pattern: ^[0-9]{5,10}$. |
| `url` | string | No | Lot page URL, e.g. https://www.copart.com/lot/58179006/clean-title-2017-nissan-armada-sl-tx-dallas-south. Pattern: ^https?://(www\.)?copart\.com/lot/[0-9]{5,10}(/[^?#]*)?([?#].*)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "condition_report": null,
  "country": "US",
  "exterior_color": null,
  "interior_color": null,
  "last_updated_ms": 1798134494000,
  "lot": {
    "auction_date_ms": 1798480800000,
    "auction_name": "MS - JACKSON",
    "auction_time": "12:00:00",
    "auction_time_zone": "CST",
    "body_style": "SPORT UTILITY VEHICLE",
    "color": "BLACK",
    "condition": "ENGINE START PROGRAM",
    "currency": "USD",
    "current_bid": 38000,
    "cylinders": "6",
    "drive": "ALL WHEEL DRIVE",
    "engine": "3.5L 6",
    "estimated_retail_value": 79354,
    "features": [
      "No License Required"
    ],
    "fuel_type": "GAS",
    "has_keys": "YES",
    "highlights": [
      "CERT-S"
    ],
    "location_city": "FLORENCE",
    "location_country": "USA",
    "location_state": "MS",
    "lot_number": "51042006",
    "lot_status": "O",
    "make": "NISSAN",
    "model": "ARMADA",
    "model_group": "ARMADA",
    "odometer": 716,
    "odometer_status": "ACTUAL",
    "primary_damage": "FRONT END",
    "repair_cost": 79354,
    "sale_status": "Minimum Bid",
    "secondary_damage": null,
    "seller_brand": "COPART",
    "thumbnail_url": "https://cs.copart.com/v1/AUTH_svc.pdoc00001/lpp/0426/89f4027c5b124aa59a7f1fed13b51aa5_thb.jpg",
    "title": "2026 NISSAN ARMADA PRO-4X",
    "title_description": "CERT OF TITLE-SALVAGED",
    "title_group": "SALVAGE TITLE",
    "title_group_code": "TITLEGROUP_S",
    "transmission": "AUTOMATIC",
    "trim": "PRO-4X",
    "url": "https://www.copart.com/lot/51042006/salvage-2026-nissan-armada-pro-4x-ms-jackson"
  },
  "observed_at_ms": 1798478640364,
  "time_zone_iana": "America/Chicago"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lot.lot_number` | The unique numeric identifier for the Copart listing. |
| `lot.current_bid` | The current high bid amount in the currency specified by lot.currency. |
| `lot.estimated_retail_value` | Estimated pre-accident retail market value of the vehicle in local currency. |
| `lot.repair_cost` | Estimated cost to repair the vehicle's damage in local currency. |
| `lot.odometer` | Recorded vehicle mileage as an integer. |
| `lot.primary_damage` | Primary classified damage type, such as FRONT END or HAIL. |
| `lot.auction_date_ms` | Scheduled auction start time expressed as a Unix epoch timestamp in milliseconds. |
| `lot.vin_masked` | Vehicle Identification Number with the final six characters obscured. |
| `condition_report` | Itemized damage inspection details and photos, or null when not available. |
| `time_zone_iana` | Standard IANA time zone identifier for the storage yard hosting the vehicle. |

### Notes

- Provide either `lot_number` as a 5 to 10 digit string or `url` matching standard Copart lot page paths.
- If extended lot details cannot be retrieved, `condition_report`, `exterior_color`, and `interior_color` return null.
- Non-existent or unrecognized lot numbers return a not found error.
- To obtain high-resolution vehicle photo sets for a listing, use [copart/lot-images](lot-images.md).
- Data comes from Copart and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/copart/lot.json`](../../../catalog/models/copart/lot.json) · Store page: https://www.sandbase.ai/model/copart/lot
