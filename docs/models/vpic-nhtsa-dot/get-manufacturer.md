# NHTSA vPIC vehicle decoder Get Manufacturer API: pricing, parameters and code examples

`vpic-nhtsa-dot/get-manufacturer` · data API · NHTSA vPIC vehicle decoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa-vpic-vehicle-decoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vpic-nhtsa-dot%2Fget-manufacturer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After decode_vin (manufacturer_id) or list_manufacturers, to see who a registrant is and where they are; or to search the registry by name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Fget-manufacturer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vpic-nhtsa-dot%2Fget-manufacturer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vpic-nhtsa-dot/get-manufacturer", "manufacturer": "987"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vpic-nhtsa-dot/get-manufacturer', {'manufacturer': '987'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vpic-nhtsa-dot/get-manufacturer", {
  "manufacturer": "987"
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
	result, err := c.Run(ctx, "vpic-nhtsa-dot/get-manufacturer", sandbase.Params{
		"manufacturer": "987",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vpic-nhtsa-dot/get-manufacturer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 100 rows; only name searches page.  |
| `manufacturer` | string | yes | Numeric Mfr_ID (`987`) for an exact match, or a name fragment (`honda`).  |

## Details

This endpoint returns NHTSA registration records for vehicle and equipment manufacturers, including legal names, business addresses, manufacturer classifications, and registered vehicle types with their gross vehicle weight rating (GVWR) ranges. It requires a manufacturer identifier, which can be an exact numeric ID or a name fragment, along with an optional page number for paginated name queries.

### Use cases

- Look up a manufacturer's registered business address and legal name using the ID obtained from [vpic-nhtsa-dot/decode-vin](decode-vin.md).
- Search the NHTSA database for vehicle alterers, dealers, or equipment builders by business name substring.
- Verify the registered vehicle classes and GVWR weight boundaries associated with a specific vehicle manufacturer.
- Check when a registered manufacturer profile was last modified in the NHTSA database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vpic-nhtsa-dot/get-manufacturer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"manufacturer": "987"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `manufacturer` | string | Yes | Numeric Mfr_ID (`987`) for an exact match, or a name fragment (`honda`). |
| `page` | number | No | 1-based page of 100 rows; only name searches page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://vpic.nhtsa.dot.gov/api/vehicles/GetManufacturerDetails/987?format=json",
  "count": 1,
  "manufacturers": [
    {
      "address": "2-3, Toranomon 2-Chome",
      "address2": null,
      "city": "Minato-Ku",
      "common_name": "Honda",
      "country": "JAPAN",
      "dbas": null,
      "equipment_items": [],
      "last_updated": "/Date(1795624014803-0500)/",
      "last_updated_ms": 1795624014803,
      "manufacturer_id": 987,
      "manufacturer_types": [
        "Completed Vehicle Manufacturer"
      ],
      "name": "HONDA MOTOR CO., LTD.",
      "other_details": null,
      "postal_code": "105-8404",
      "primary_product": null,
      "state_province": "Tokyo",
      "vehicle_types": [
        {
          "gvwr_from": "Class 1A: 3,000 lb or less (1,360 kg or less)",
          "gvwr_to": "Class 1A: 3,000 lb or less (1,360 kg or less)",
          "is_primary": false,
          "name": "Motorcycle"
        }
      ]
    }
  ],
  "next_page": null,
  "observed_at_ms": 1798476170834,
  "page": 1,
  "query": "987"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of manufacturer records returned in the current response. |
| `page` | The current 1-based page index of the result set. |
| `manufacturers[].manufacturer_id` | The unique numeric identifier assigned to the registrant by NHTSA. |
| `manufacturers[].name` | The registered legal entity name of the manufacturer. |
| `manufacturers[].common_name` | The commercial or operating brand name commonly associated with the manufacturer. |
| `manufacturers[].last_updated_ms` | The timestamp indicating when the manufacturer's record was last updated, expressed in Unix milliseconds. |
| `manufacturers[].manufacturer_types[]` | Operational categories describing the business, such as 'Completed Vehicle Manufacturer'. |
| `manufacturers[].vehicle_types[].name` | The class or type of vehicle registered, such as 'Passenger Car' or 'Motorcycle'. |
| `manufacturers[].vehicle_types[].gvwr_from` | The lower Gross Vehicle Weight Rating category and pound/kilogram range for the vehicle type. |
| `manufacturers[].vehicle_types[].gvwr_to` | The upper Gross Vehicle Weight Rating category and pound/kilogram range for the vehicle type. |

### Notes

- Providing a numeric `manufacturer` value performs an exact match and returns a single record, while a text fragment searches all matching names (including dealers and alterers) at up to 100 records per page.
- Direct contact details such as individual contact names, telephone numbers, and email addresses are omitted from the response.
- Pair this endpoint with [vpic-nhtsa-dot/list-manufacturers](list-manufacturers.md) to browse available IDs before requesting full registration profiles.
- Data comes from NHTSA vPIC vehicle decoder and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vpic-nhtsa-dot/get-manufacturer.json`](../../../catalog/models/vpic-nhtsa-dot/get-manufacturer.json) · Store page: https://www.sandbase.ai/model/vpic-nhtsa-dot/get-manufacturer
