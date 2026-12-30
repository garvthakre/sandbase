# Apple Store Refurbished Listing API: pricing, parameters and code examples

`apple/refurbished-listing` · data API · Apple Store · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-store.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apple%2Frefurbished-listing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List certified refurbished Apple inventory by storefront and line of business. Retrieve available models, specs, shipping turnaround, and product URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apple%2Frefurbished-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apple%2Frefurbished-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apple/refurbished-listing", "lob": "mac", "storefront": "tw"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apple/refurbished-listing', {'lob': 'mac', 'storefront': 'tw'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apple/refurbished-listing", {
  "lob": "mac",
  "storefront": "tw"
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
	result, err := c.Run(ctx, "apple/refurbished-listing", sandbase.Params{
		"lob": "mac",
		"storefront": "tw",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apple/refurbished-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lob` | string | yes | Line of business segment of the refurbished URL: mac, ipad, iphone, watch, appletv, accessories, homepod, airpods. Pattern: ^[a-z][a-z0-9-]{1,30}$.  |
| `storefront` | string | yes | Two-letter storefront path segment: tw, us, uk, jp, ... (`us` is the plain /shop path). Pattern: ^[a-z]{2}$.  |
| `model_param` | string |  | Optional model slug as in the URL (mac-mini, macbook-air, imac, ipad-pro). Omit for the whole line of business. Pattern: ^[a-z][a-z0-9-]{1,40}$.  |

## Details

This API retrieves current certified-refurbished inventory from Apple storefronts for a specified line of business, such as Mac, iPad, or iPhone. It requires a storefront country code and a line of business slug, with an optional model filter. Responses include available product listings, pricing, shipping turnaround times, filter dimensions, and product URLs.

### Use cases

- Track daily inventory fluctuations and restocks for refurbished Apple hardware in specific regions.
- Monitor refurbished Mac and iPad pricing across different country storefronts.
- Extract available hardware specifications such as memory, storage capacity, and release year for in-stock devices.
- Verify shipping turnaround estimates and direct product links for currently available refurbished units.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apple/refurbished-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lob": "mac", "storefront": "tw"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lob` | string | Yes | Line of business segment of the refurbished URL: mac, ipad, iphone, watch, appletv, accessories, homepod, airpods. Pattern: ^[a-z][a-z0-9-]{1,30}$. |
| `model_param` | string | No | Optional model slug as in the URL (mac-mini, macbook-air, imac, ipad-pro). Omit for the whole line of business. Pattern: ^[a-z][a-z0-9-]{1,40}$. |
| `storefront` | string | Yes | Two-letter storefront path segment: tw, us, uk, jp, ... (`us` is the plain /shop path). Pattern: ^[a-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 59,
  "currency": "TWD",
  "dimensions": [
    {
      "key": "refurbClearModel",
      "legend": "機型",
      "values": [
        {
          "label": "MacBook Neo",
          "value": "macbookneo"
        }
      ]
    }
  ],
  "items": [
    {
      "base_part_number": "FHFA4",
      "dimensions": {
        "dimensionCapacity": "256gb",
        "dimensionColor": "silver",
        "dimensionRelYear": "2026",
        "dimensionScreensize": "13inch",
        "refurbClearModel": "macbookneo",
        "tsMemorySize": "8gb"
      },
      "image_url": "https://store.storeimages.cdn-apple.com/1/as-images.apple.com/is/refurb-mac-neo-a18-pro-silver-202606?wid=800&hei=800&fmt=webp&qlt=90&.v=VFV6RG10eUMvaGwrUDMr...",
      "part_number": "FHFA4TA/A",
      "price": {
        "amount": 20490,
        "currency": "TWD",
        "display": "NT$20,490"
      },
      "ships_in": "24 小時內",
      "title": "MacBook Neo Apple A18 Pro 晶片 - 銀色 (整修品)",
      "url": "https://www.apple.com/tw/shop/product/fhfa4ta/a/MacBook-Neo-Apple-A18-Pro-%E6%99%B6%E7%89%87-%E9%8A%80%E8%89%B2-%E6%95%B4%E4%BF%AE%E5%93%81"
    }
  ],
  "lob": "mac",
  "model": null,
  "observed_at_ms": 1798473952734,
  "storefront": "tw",
  "title": "Mac 整修品 - Apple (台灣)",
  "url": "https://www.apple.com/tw/shop/refurbished/mac"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of refurbished items returned for the queried line of business and storefront. |
| `currency` | Three-letter ISO currency code used for pricing in this storefront (for example, TWD or USD). |
| `dimensions[].key` | Machine-readable identifier for a catalog facet filter, such as refurbClearModel or dimensionScreensize. |
| `dimensions[].values[].label` | Localized display label for an individual filter facet option. |
| `items[].part_number` | Full regional Apple part number assigned to the refurbished product unit. |
| `items[].price.amount` | Current selling price represented as a numeric value in the storefront currency. |
| `items[].ships_in` | Localized estimated dispatch turnaround time from order placement. |
| `items[].dimensions.tsMemorySize` | Installed system memory capacity for the refurbished device (for example, 8gb). |
| `items[].dimensions.dimensionCapacity` | Internal storage capacity of the refurbished unit (for example, 256gb or 512gb). |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the catalog snapshot was retrieved. |

### Notes

- The storefront parameter requires a two-letter lowercase country code (such as tw or jp), while the United States catalog uses us.
- Refurbished stock levels fluctuate frequently throughout the day, so availability is only valid at the recorded timestamp.
- You can inspect standard configuration options and base pricing for new machines via [apple/mac-configurations](mac-configurations.md) or check retail stock using [apple/product-availability](product-availability.md).
- Data comes from Apple Store and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apple/refurbished-listing.json`](../../../catalog/models/apple/refurbished-listing.json) · Store page: https://www.sandbase.ai/model/apple/refurbished-listing
