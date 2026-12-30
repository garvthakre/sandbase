# Wongnai Restaurant Photos API: pricing, parameters and code examples

`wongnai/restaurant-photos` · data API · Wongnai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wongnai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wongnai%2Frestaurant-photos#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For dish and venue photos with dates for a restaurant found with search_restaurants; restaurant_menu covers menu/price-board photos specifically.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Frestaurant-photos#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Frestaurant-photos#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wongnai/restaurant-photos", "public_id": "120309Dg"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wongnai/restaurant-photos', {'public_id': '120309Dg'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wongnai/restaurant-photos", {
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
	result, err := c.Run(ctx, "wongnai/restaurant-photos", sandbase.Params{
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

Same call via the path form: `POST /v1/api/wongnai/restaurant-photos` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A wongnai.com restaurant URL to read the public id from, e.g. `https://www.wongnai.com/restaurants/120309Dg-ข้าวซอยกะโหล้ง` (any sub page works). Pass exactly one of `public_id` or `url`.  |
| `public_id` | string |  | Wongnai public id of the restaurant, e.g. `120309Dg` (numeric id plus a two-letter suffix), as returned by search_restaurants. Pattern: ^[0-9]{1,12}[A-Za-z]{2}$.  |

## Details

Returns the first page of user-submitted photos for a Wongnai restaurant, including photo category, image dimensions, upload date, and uploader username. It accepts either a restaurant's public ID or a full Wongnai restaurant URL.

### Use cases

- Display recent dish and venue preview images on a restaurant profile page.
- Inspect storefront or interior atmosphere photos to verify venue appearance.
- Monitor user photo upload activity and overall image volume for a specific venue.
- Retrieve source review links associated with user-uploaded food photos.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wongnai/restaurant-photos" \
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
  "count": 24,
  "language": "th",
  "market": "TH",
  "name": "ข้าวซอยกะโหล้ง",
  "observed_at_ms": 1798478236100,
  "photos": [
    {
      "height": 1440,
      "id": "ebe3ccbeaf6c42a8b1658201483e6665",
      "like_count": 0,
      "review_url": "https://www.wongnai.com/reviews/54cc76522b1b4a50bc58e0fba8758479",
      "type": "หน้าร้าน",
      "type_id": 13,
      "uploaded_at": "2026-12-14T10:41:13+07:00",
      "uploader": "กินไม่อ้วน 💋",
      "url": "https://img.wongnai.com/p/_-x_/2026/12/14/ebe3ccbeaf6c42a8b1658201483e6665.jpg",
      "width": 1920
    }
  ],
  "public_id": "120309Dg",
  "source_url": "https://www.wongnai.com/restaurants/120309Dg/photos",
  "total": 726,
  "url": "https://www.wongnai.com/restaurants/120309Dg/photos"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `public_id` | Wongnai public identifier of the restaurant, composed of digits and a two-letter suffix. |
| `count` | Number of photos returned in the current response array, typically up to 24. |
| `total` | Total count of user-uploaded photos available on Wongnai for the restaurant. |
| `photos[].id` | Unique alphanumeric identifier of the uploaded photo. |
| `photos[].url` | Direct URL to the full-size image file hosted on Wongnai's image CDN. |
| `photos[].type` | Subject category of the photo in Thai, such as storefront, food/beverage, or menu. |
| `photos[].type_id` | Numeric code identifying the category classification of the photo. |
| `photos[].uploaded_at` | ISO 8601 timestamp with UTC offset indicating when the user uploaded the photo. |
| `photos[].uploader` | Display name of the Wongnai user who submitted the photo. |
| `photos[].review_url` | Web link to the specific Wongnai review containing the uploaded photo. |

### Notes

- You must pass exactly one parameter: either `public_id` or `url`.
- Results are restricted to the first 24 photos; pagination is not supported.
- Public IDs can be retrieved through [wongnai/search-restaurants](search-restaurants.md).
- To retrieve price boards and structured food menus specifically, use [wongnai/restaurant-menu](restaurant-menu.md).
- Data comes from Wongnai and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wongnai/restaurant-photos.json`](../../../catalog/models/wongnai/restaurant-photos.json) · Store page: https://www.sandbase.ai/model/wongnai/restaurant-photos
