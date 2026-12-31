# Flipp Local Flyers API: pricing, parameters and code examples

`flipp/list-flyers` · data API · Flipp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/flipp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flipp%2Flist-flyers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding which retailers post a weekly ad near a location, or a flyer id for get_flyer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flipp%2Flist-flyers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flipp%2Flist-flyers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flipp/list-flyers", "postal_code": "10001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flipp/list-flyers', {'postal_code': '10001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flipp/list-flyers", {
  "postal_code": "10001"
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
	result, err := c.Run(ctx, "flipp/list-flyers", sandbase.Params{
		"postal_code": "10001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flipp/list-flyers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum flyers returned, in Flipp's priority order.  |
| `category` | string |  | Flipp category to keep, case-insensitive (Groceries, Pharmacy, General Merchandise, Black Friday...).  |
| `merchant` | string |  | Retailer name to keep, matched case- and punctuation-insensitively as a substring (cvs matches CVS Pharmacy).  |
| `postal_code` | string | yes | US ZIP code (10001, ZIP+4 accepted) or Canadian postal code (M5V 2T6); the format picks the US or Canadian Flipp catalogue.  |

## Details

The Flipp List Flyers API returns available weekly circulars, store ads, and flyers near a specified location. It requires a US ZIP code or Canadian postal code, with optional parameters to filter by merchant name or flyer category. Each result includes flyer identifiers, merchant details, validity date ranges, and image links.

### Use cases

- Discover active retail circulars and weekly grocery ads around a specific postal code.
- Obtain flyer identifiers required to fetch detailed item listings using the get-flyer endpoint.
- Filter local store flyers by specific retail categories such as Groceries or Pharmacy.
- Identify which merchants are currently running promotional campaigns in a given regional market.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flipp/list-flyers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"postal_code": "10001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Flipp category to keep, case-insensitive (Groceries, Pharmacy, General Merchandise, Black Friday...). |
| `limit` | number | No | Maximum flyers returned, in Flipp's priority order. |
| `merchant` | string | No | Retailer name to keep, matched case- and punctuation-insensitively as a substring (cvs matches CVS Pharmacy). |
| `postal_code` | string | Yes | US ZIP code (10001, ZIP+4 accepted) or Canadian postal code (M5V 2T6); the format picks the US or Canadian Flipp catalogue. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    "General Merchandise"
  ],
  "category": null,
  "count": 58,
  "flyers": [
    {
      "available_to": "2026-12-27T21:00:59-05:00",
      "categories": [
        "General Merchandise"
      ],
      "flyer_id": 8286909,
      "merchant": "Ollie's Bargain Outlet",
      "merchant_id": 2261,
      "merchant_logo": "http://images.wishabi.net/merchants/216841d7-d024-4ab0-8254-2ae08fcb25fb/mini_magick20230628-1-c8w49z.png",
      "name": "Current Flyer",
      "thumbnail_url": "http://f.wishabi.net/flyers/8286909/web_organic/1797538631.jpg",
      "valid_from": "2026-12-21T00:00:00-05:00",
      "valid_to": "2026-12-27T21:00:59-05:00"
    }
  ],
  "locale": "en-us",
  "matched": 58,
  "merchant": null,
  "observed_at_ms": 1798333203550,
  "postal_code": "10001",
  "source_url": "https://backflipp.wishabi.com/flipp/flyers?locale=en-us&postal_code=10001",
  "total": 58
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of flyer objects returned in the current response array. |
| `categories[]` | A string representing a distinct category present across all available flyers for the given location. |
| `flyers[].flyer_id` | The unique integer identifier for the flyer, used to retrieve full flyer details. |
| `flyers[].merchant` | The display name of the retailer publishing the circular. |
| `flyers[].merchant_id` | The unique integer identifier for the retailer. |
| `flyers[].merchant_logo` | The direct URL to the retailer's logo image. |
| `flyers[].thumbnail_url` | The direct URL to the flyer cover image thumbnail. |
| `flyers[].valid_from` | The start timestamp of the promotion in ISO 8601 format with timezone offset. |
| `flyers[].valid_to` | The end timestamp of the promotion in ISO 8601 format with timezone offset. |
| `postal_code` | The postal code string applied to locate local flyers, supporting US ZIP and Canadian formats. |

### Notes

- The format of `postal_code` determines whether the catalog searches the US (e.g., '10001') or Canada (e.g., 'M5V 2T6').
- Filtering by `merchant` performs a case-insensitive and punctuation-insensitive substring match against the retailer's name.
- Use the returned `flyers[].flyer_id` values with [flipp/get-flyer](get-flyer.md) to inspect full product lists and items inside a specific ad.
- Set the optional `limit` parameter to restrict the total number of returned flyer objects according to priority ranking.
- Data comes from Flipp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flipp/list-flyers.json`](../../../catalog/models/flipp/list-flyers.json) · Store page: https://www.sandbase.ai/model/flipp/list-flyers
