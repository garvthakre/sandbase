# Wongnai Restaurant Menu API: pricing, parameters and code examples

`wongnai/restaurant-menu` · data API · Wongnai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wongnai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wongnai%2Frestaurant-menu#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For current menu prices and menu photos of a restaurant found with search_restaurants.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Frestaurant-menu#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Frestaurant-menu#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wongnai/restaurant-menu", "public_id": "120309Dg"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wongnai/restaurant-menu', {'public_id': '120309Dg'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wongnai/restaurant-menu", {
  "public_id": "120309Dg"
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
	result, err := c.Run(ctx, "wongnai/restaurant-menu", sandbase.Params{
		"public_id": "120309Dg",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wongnai/restaurant-menu` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A wongnai.com restaurant URL to read the public id from, e.g. `https://www.wongnai.com/restaurants/120309Dg-ข้าวซอยกะโหล้ง` (any sub page works). Pass exactly one of `public_id` or `url`.  |
| `public_id` | string |  | Wongnai public id of the restaurant, e.g. `120309Dg` (numeric id plus a two-letter suffix), as returned by search_restaurants. Pattern: ^[0-9]{1,12}[A-Za-z]{2}$.  |

## Details

Returns accessible menu data for a Wongnai restaurant, including total dish counts, category sections, previewed items with THB prices, top favorited dishes, and the initial page of user-submitted menu photos. It requires either the restaurant's public identifier or a valid Wongnai restaurant URL. Full menu catalogs are not exposed due to source-level protections, providing partial coverage instead.

### Use cases

- Displaying sample dish prices and popular recommendations for a restaurant profile.
- Accessing user-uploaded physical menu photos and price boards to verify current offerings.
- Checking delivery eligibility and stock availability flags across highlighted dishes.
- Retrieving category group identifiers to organize follow-up menu lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wongnai/restaurant-menu" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"public_id": "120309Dg"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `public_id` | string | No | Wongnai public id of the restaurant, e.g. `120309Dg` (numeric id plus a two-letter suffix), as returned by search_restaurants. Pattern: ^[0-9]{1,12}[A-Za-z]{2}$. |
| `url` | string | No | A wongnai.com restaurant URL to read the public id from, e.g. `https://www.wongnai.com/restaurants/120309Dg-ข้าวซอยกะโหล้ง` (any sub page works). Pass exactly one of `public_id` or `url`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Wongnai (wongnai.com)",
  "favourites": [
    {
      "delivery_allowed": true,
      "description": null,
      "favourite_count": 38,
      "id": 176659,
      "name": "ข้าวซอยไก่",
      "offline_price": null,
      "out_of_stock": false,
      "photo": {
        "height": 1536,
        "id": "c63beae5f91c4fc6a7bee1b7ced2b817",
        "url": "https://img.wongnai.com/p/_-x_/2018/01/01/c63beae5f91c4fc6a7bee1b7ced2b817.jpg",
        "width": 1536
      },
      "photo_count": 14,
      "price": null,
      "url": "https://www.wongnai.com/restaurants/120309Dg-%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%A7%E0%B8%8B%E0%B8%AD%E0%B8%A2%E0%B8%81%E0%B8%B0%E0%B9%82%E0%B8%AB%E0%B8%A5%E0%..."
    }
  ],
  "favourites_total": 20,
  "groups": [
    {
      "id": "730981",
      "name": "เมนูข้าวซอย"
    }
  ],
  "item_count": 78,
  "language": "th",
  "market": "TH",
  "menu_photos": {
    "count": 8,
    "items": [
      {
        "height": 877,
        "id": "d956a03237604c3ea4c2deefab6109b2",
        "review_url": "https://www.wongnai.com/reviews/54cc76522b1b4a50bc58e0fba8758479",
        "type": "ป้ายราคาหรือสมุดเมนู",
        "uploaded_at": "2026-12-14T10:41:11+07:00",
        "url": "https://img.wongnai.com/p/_-x_/2026/12/14/d956a03237604c3ea4c2deefab6109b2.jpg",
        "width": 1169
      }
    ],
    "total": 16
  },
  "menu_url": "https://www.wongnai.com/restaurants/120309Dg-%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%A7%E0%B8%8B%E0%B8%AD%E0%B8%A2%E0%B8%81%E0%B8%B0%E0%B9%82%E0%B8%AB%E0%B8%A5%E0%...",
  "name": "ข้าวซอยกะโหล้ง",
  "observed_at_ms": 1798478235158,
  "preview_items": [
    {
      "delivery_allowed": true,
      "description": null,
      "favourite_count": 0,
      "id": 11094435,
      "name": "ข้าวซอยไก่ธรรมดา",
      "offline_price": {
        "currency": "THB",
        "exact": 50,
        "max": null,
        "min": null,
        "text": "THB 50"
      },
      "out_of_stock": false,
      "photo": null,
      "photo_count": 0,
      "price": {
        "currency": "THB",
        "exact": 50,
        "max": null,
        "min": null,
        "text": "THB 50"
      },
      "url": "https://www.wongnai.com/restaurants/120309Dg-%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%A7%E0%B8%8B%E0%B8%AD%E0%B8%A2%E0%B8%81%E0%B8%B0%E0%B9%82%E0%B8%AB%E0%B8%A5%E0%..."
    }
  ],
  "public_id": "120309Dg",
  "source_url": "https://www.wongnai.com/restaurants/120309Dg/menu/photos",
  "updated_at": "2026-12-14T10:41:11+07:00",
  "url": "https://www.wongnai.com/restaurants/120309Dg-%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%A7%E0%B8%8B%E0%B8%AD%E0%B8%A2%E0%B8%81%E0%B8%B0%E0%B9%82%E0%B8%AB%E0%B8%A5%E0%..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | Total count of menu items recorded for the restaurant. |
| `groups[].name` | Name of the menu section or category group. |
| `preview_items[].price.exact` | Online order price for the previewed dish as an integer in THB. |
| `preview_items[].offline_price.exact` | Dine-in or offline price for the previewed dish as an integer in THB. |
| `preview_items[].delivery_allowed` | Boolean indicating whether the dish is available for delivery ordering. |
| `favourites[].favourite_count` | Number of users who marked this dish as a favorite. |
| `menu_photos.items[].url` | Direct URL to an uploaded photo of a physical menu or price board. |
| `menu_photos.total` | Total number of user-uploaded menu photos available for the venue. |
| `updated_at` | Timestamp marking the latest recorded menu update in ISO 8601 format with timezone offset. |

### Notes

- You must pass exactly one parameter: either `public_id` (1 to 12 digits followed by two letters, like `120309Dg`) or `url`.
- Coverage is partial; this endpoint returns category names, popular items, and previews rather than the complete restaurant catalog.
- To look up expanded details for an individual dish ID found in `preview_items` or `favourites`, use [wongnai/menu-item](menu-item.md).
- Menu photo arrays return only the first batch of images, reflected by `menu_photos.count` against `menu_photos.total`.
- Data comes from Wongnai and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wongnai/restaurant-menu.json`](../../../catalog/models/wongnai/restaurant-menu.json) · Store page: https://www.sandbase.ai/model/wongnai/restaurant-menu
