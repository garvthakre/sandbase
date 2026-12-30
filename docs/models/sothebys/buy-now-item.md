# Sotheby's Buy Now Item API: pricing, parameters and code examples

`sothebys/buy-now-item` · data API · Sotheby's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sotheby-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sothebys%2Fbuy-now-item#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use when a search hit has type Buy Now (its url is https://www.sothebys.com/en/buy/_{slug}) or when the user pastes such a URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sothebys%2Fbuy-now-item#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sothebys%2Fbuy-now-item#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sothebys/buy-now-item", "slug": "pablo-picasso-the-workshop-89ea"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sothebys/buy-now-item', {'slug': 'pablo-picasso-the-workshop-89ea'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sothebys/buy-now-item", {
  "slug": "pablo-picasso-the-workshop-89ea"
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
	result, err := c.Run(ctx, "sothebys/buy-now-item", sandbase.Params{
		"slug": "pablo-picasso-the-workshop-89ea",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sothebys/buy-now-item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A sothebys.com Buy Now item URL instead of slug.  |
| `slug` | string |  | The part of the item URL after /en/buy/_ (e.g. pablo-picasso-the-workshop-89ea).  |

## Details

This API retrieves detailed metadata for a single Sotheby's Buy Now marketplace item using its URL slug or full URL. It returns listing information including creators, pricing, availability, condition notes, dimensions, provenance, and image assets. It is designed specifically for fixed-price marketplace listings rather than live or timed auction lots.

### Use cases

- Displaying complete item details, high-resolution photos, and provenance when a user opens a Buy Now search result.
- Monitoring price changes, listing availability, and minimum offer thresholds for tracked inventory.
- Extracting physical dimensions, medium types, and condition ratings for catalog indexing and valuation pipelines.
- Validating checkout options such as instant purchase, make-an-offer, or enquiry flags prior to order routing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sothebys/buy-now-item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "pablo-picasso-the-workshop-89ea"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | The part of the item URL after /en/buy/_ (e.g. pablo-picasso-the-workshop-89ea). |
| `url` | string | No | A sothebys.com Buy Now item URL instead of slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": null,
  "buy_now_enabled": true,
  "catalogue_note": null,
  "categories": [
    {
      "id": 22,
      "name": "Fine Art"
    }
  ],
  "condition": {
    "notes": "<p>A very pale band of mount staining in the margins.</p>",
    "overall": 4
  },
  "creators": [
    "Pablo Picasso"
  ],
  "department": "Collectibles",
  "description": "<p><em>The Workshop</em> (<em>L’atelier</em>), by <a href=\"https://www.sothebys.com/en/search?query=Pablo+Picasso&amp;pfilters.dateRange=upcoming\" rel=\"noope...",
  "enquire_enabled": false,
  "guarantee_line": "<p>Pablo Picasso</p>",
  "images": [
    {
      "height": 3208,
      "title": "pablo-picasso-the-workshop-11657.jpg",
      "url": "https://sothebys-md.brightspotcdn.com/d6/41/8ce13d1f4de88e8b62fb120df596/pablo-picasso-the-workshop-11657.jpg",
      "width": 4164
    }
  ],
  "is_available": false,
  "objects": [
    {
      "dimensions": [
        {
          "key": "Height",
          "unit": "mm",
          "value": 346
        }
      ],
      "exhibition": null,
      "literature": "<p>1. Bloch, G. (1968). <em>Pablo Picasso: Tome II, Catalogue of the Printed Graphic Work 1904-67</em>, Bern: Editions Kornfeld et Klipstein. Reference: Bloc...",
      "metadata": [
        {
          "key": "Signed",
          "value": true
        }
      ],
      "object_type": "Print",
      "provenance": "<p>Henri Marie Petiet (1894-1980).</p><p>Georges Bloch (1901-1984).</p>",
      "sothebys_approved": false
    }
  ],
  "observed_at_ms": 1798477441951,
  "offer_enabled": false,
  "pricing": {
    "currency": "USD",
    "estimated_retail_price": null,
    "list_price": 16800,
    "min_offer": 11760
  },
  "property_type": "PeerToPeer",
  "retail_item_id": "dc8dbe4c-981e-4907-92f0-af3c6ea89f07",
  "sale_designation_line": null,
  "shipping": {
    "free_shipping": false,
    "origin_city": "Hampstead, London",
    "origin_country": "United Kingdom",
    "origin_state": ""
  },
  "sku": "DNBKV",
  "slug": "pablo-picasso-the-workshop-89ea",
  "tags": [
    "inventory:supply-dealer-gallery"
  ],
  "title": "The Workshop | L’atelier",
  "url": "https://www.sothebys.com/en/buy/_pablo-picasso-the-workshop-89ea"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `is_available` | Boolean indicating whether the marketplace item is currently available for purchase. |
| `pricing.list_price` | The fixed purchase price in the unit specified by pricing.currency. |
| `pricing.min_offer` | The lowest acceptable negotiation offer in the unit specified by pricing.currency. |
| `condition.overall` | A numeric rating summarizing the item's physical condition. |
| `objects[].dimensions[].value` | Numeric measurement of the item corresponding to the dimension key and unit specified. |
| `objects[].provenance` | HTML-formatted text detailing the ownership history of the item. |
| `shipping.origin_country` | The country from which the item will be dispatched. |
| `images[].url` | Direct URL to a hosted photograph of the item. |
| `buy_now_enabled` | Boolean indicating if the item can be purchased immediately at the list price. |

### Notes

- Accepts either the item slug (the portion after `/en/buy/_` in the URL) or the complete Sotheby's item URL.
- This endpoint only supports Buy Now marketplace items; use [sothebys/lot](lot.md) for auction lots.
- Find item slugs and URLs from marketplace results using [sothebys/search](search.md).
- Data comes from Sotheby's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sothebys/buy-now-item.json`](../../../catalog/models/sothebys/buy-now-item.json) · Store page: https://www.sandbase.ai/model/sothebys/buy-now-item
