# IronPlanet Get Equipment Preview API: pricing, parameters and code examples

`ironplanet/get-equipment-preview` · data API · IronPlanet · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ironplanet.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ironplanet%2Fget-equipment-preview#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Fetch what the site exposes anonymously for an item found with `list_equipment` or `list_auction_lots`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ironplanet%2Fget-equipment-preview#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ironplanet%2Fget-equipment-preview#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ironplanet/get-equipment-preview", "equip_id": "14994469"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ironplanet/get-equipment-preview', {'equip_id': '14994469'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ironplanet/get-equipment-preview", {
  "equip_id": "14994469"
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
	result, err := c.Run(ctx, "ironplanet/get-equipment-preview", sandbase.Params{
		"equip_id": "14994469",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ironplanet/get-equipment-preview` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a pasted item URL: https://www.ironplanet.com/for-sale/{slug}/{equipId}, /jsp/s/item/{equipId} or /jsp/equip/bidPage.jsp?equipId=...  |
| `equip_id` | string |  | Item id from a listing (`equip_id`), digits only. Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves anonymous quick-view details and inspection report media for a specific IronPlanet equipment item. It accepts either a numeric equipment ID or a standard IronPlanet item URL as an input. The response includes equipment features, meter readings, serial numbers, and categorized inspection photo URLs.

### Use cases

- Retrieve inspection report photos and category names for an item discovered via search listings.
- Extract equipment serial numbers and meter usage hours without opening a web browser.
- Confirm the primary feature checklist and available quantity for a listed asset.
- Resolve direct IronPlanet web links into structured item metadata and image galleries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ironplanet/get-equipment-preview" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"equip_id": "14994469"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `equip_id` | string | No | Item id from a listing (`equip_id`), digits only. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | Alternatively a pasted item URL: https://www.ironplanet.com/for-sale/{slug}/{equipId}, /jsp/s/item/{equipId} or /jsp/equip/bidPage.jsp?equipId=... |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "equip_id": "14994469",
  "features": [
    "Air Conditioner"
  ],
  "item_url": "https://www.ironplanet.com/jsp/s/item/14994469",
  "meter": "1,559 Hours",
  "observed_at_ms": 1798477536266,
  "photo_sections": [
    {
      "hidden": true,
      "name": "Brochure Photos",
      "photos": [
        {
          "name": "Picture, Left Front Corner",
          "url": "https://cdn.ironpla.net/i/21668/450/d89cd3c2-92f1-43a9-9e90-16b0709f08a4-small.jpg"
        }
      ]
    }
  ],
  "preview_info_available": true,
  "quantity": 61,
  "serial_number": "SY015GCC23678",
  "status_code": 39,
  "total_photos": 113
}
```

### Response fields

| Field | Meaning |
|---|---|
| `equip_id` | The unique numeric identifier of the equipment item as a string. |
| `features[]` | List of key equipment features and included attachments or specifications. |
| `item_url` | Canonical web link to the full item listing page on IronPlanet. |
| `meter` | Reported usage reading on the machine, including units such as hours. |
| `photo_sections[].name` | Title of the inspection photo category, such as 'Brochure Photos'. |
| `photo_sections[].photos[].url` | Direct HTTPS link to the inspection photograph file. |
| `serial_number` | Manufacturer serial number or PIN assigned to the asset. |
| `total_photos` | Total count of inspection photos available across all sections. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the item details were captured. |

### Notes

- Provide either an `equip_id` containing 1 to 12 digits or a valid IronPlanet item URL in the `url` parameter.
- Equipment IDs can be obtained by browsing or filtering items using [ironplanet/list-equipment](list-equipment.md) or [ironplanet/list-auction-lots](list-auction-lots.md).
- If an invalid or non-existent identifier is provided, the API returns a `not_found` error status.
- This endpoint provides only preview and inspection data; full bidding history and detailed technical specification sheets hosted behind the site's anti-bot system are not included.
- Data comes from IronPlanet and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ironplanet/get-equipment-preview.json`](../../../catalog/models/ironplanet/get-equipment-preview.json) · Store page: https://www.sandbase.ai/model/ironplanet/get-equipment-preview
