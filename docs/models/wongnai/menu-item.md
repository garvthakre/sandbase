# Wongnai Menu Item API: pricing, parameters and code examples

`wongnai/menu-item` · data API · Wongnai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wongnai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wongnai%2Fmenu-item#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For the detail of a dish whose `id` came from restaurant_menu or restaurant (`favourite_menus`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Fmenu-item#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Fmenu-item#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wongnai/menu-item", "item_id": 11094435}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wongnai/menu-item', {'item_id': 11094435})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wongnai/menu-item", {
  "item_id": 11094435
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
	result, err := c.Run(ctx, "wongnai/menu-item", sandbase.Params{
		"item_id": 11094435,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wongnai/menu-item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A wongnai.com restaurant URL to read the public id from, e.g. `https://www.wongnai.com/restaurants/120309Dg-ข้าวซอยกะโหล้ง` (any sub page works). Pass exactly one of `public_id` or `url`.  |
| `item_id` | number | yes | Menu item id from restaurant_menu / restaurant `favourite_menus[].id`.  |
| `public_id` | string |  | Wongnai public id of the restaurant, e.g. `120309Dg` (numeric id plus a two-letter suffix), as returned by search_restaurants. Pattern: ^[0-9]{1,12}[A-Za-z]{2}$.  |

## Details

This API retrieves detailed information for a specific restaurant menu item, including its name, pricing, stock status, delivery and pickup options, and associated photos. Requests require the numeric item ID along with either the restaurant's public ID or its Wongnai webpage URL.

### Use cases

- Displaying detailed dish information and descriptions on a restaurant profile page.
- Checking real-time price, stock status, and delivery eligibility for a specific meal.
- Fetching user-submitted food photos tied to an individual menu entry.
- Auditing pricing consistency across restaurant menus and delivery channels.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wongnai/menu-item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_id": 11094435, "public_id": "120309Dg"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | number | Yes | Menu item id from restaurant_menu / restaurant `favourite_menus[].id`. |
| `public_id` | string | No | Wongnai public id of the restaurant, e.g. `120309Dg` (numeric id plus a two-letter suffix), as returned by search_restaurants. Pattern: ^[0-9]{1,12}[A-Za-z]{2}$. |
| `url` | string | No | A wongnai.com restaurant URL to read the public id from, e.g. `https://www.wongnai.com/restaurants/120309Dg-ข้าวซอยกะโหล้ง` (any sub page works). Pass exactly one of `public_id` or `url`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Wongnai (wongnai.com)",
  "delivery_order_available": true,
  "item": {
    "delivery_allowed": true,
    "description": null,
    "favourite_count": 0,
    "id": 11094435,
    "name": "ข้าวซอยไก่ธรรมดา",
    "offline_price": null,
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
  },
  "language": "th",
  "market": "TH",
  "observed_at_ms": 1798478228803,
  "photos": {
    "count": 0,
    "items": [],
    "total": 0
  },
  "pickup_order_available": false,
  "public_id": "120309Dg",
  "restaurant_name": "ข้าวซอยกะโหล้ง",
  "restaurant_url": "https://www.wongnai.com/restaurants/120309Dg-%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%A7%E0%B8%8B%E0%B8%AD%E0%B8%A2%E0%B8%81%E0%B8%B0%E0%B9%82%E0%B8%AB%E0%B8%A5%E0%...",
  "review_count": 0,
  "source_url": "https://www.wongnai.com/restaurants/120309Dg/menu/items/11094435"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item.id` | The unique numerical identifier of the menu item. |
| `item.name` | The dish or item title in Thai text. |
| `item.price.exact` | The exact price of the dish as an integer in Thai Baht (THB), or null if the item uses a price range. |
| `item.price.currency` | The currency code for the item price, such as THB. |
| `item.out_of_stock` | A boolean indicating whether the item is currently marked as out of stock. |
| `item.delivery_allowed` | A boolean indicating if the specific item is eligible for delivery orders. |
| `delivery_order_available` | A boolean indicating whether delivery ordering is active for the restaurant. |
| `photos.items` | An array containing the first page of photo objects associated with the menu item. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |

### Notes

- Supply either `public_id` or `url`, but not both, alongside the required `item_id`.
- Menu item IDs can be discovered via the [wongnai/restaurant-menu](restaurant-menu.md) endpoint or the favourite menus field in [wongnai/restaurant](restaurant.md).
- The `public_id` must follow the format of 1 to 12 digits followed by a two-letter suffix (for example, `120309Dg`).
- Only the first page of item photos is returned in `photos.items`; `photos.total` indicates the total count available.
- Data comes from Wongnai and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wongnai/menu-item.json`](../../../catalog/models/wongnai/menu-item.json) · Store page: https://www.sandbase.ai/model/wongnai/menu-item
