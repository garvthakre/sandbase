# NAPA Auto Parts Product Details API: pricing, parameters and code examples

`napa/product` · data API · NAPA Auto Parts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/napa-auto-parts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=napa%2Fproduct#inspect)

**Price:** $0.01 per call · **Modes:** sync

Look up full product specifications, regional pricing, store availability, warranty links, and customer reviews from NAPA Auto Parts using a product identifier.

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=napa%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=napa%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "napa/product", "product_id": "CRC05050"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('napa/product', {'product_id': 'CRC05050'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("napa/product", {
  "product_id": "CRC05050"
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
	result, err := c.Run(ctx, "napa/product", sandbase.Params{
		"product_id": "CRC05050",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/napa/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `num` | string |  | Parameter defines the number of reviews to return, from 1 to 100. It defaults to 8, like on napaonline.com.  |
| `store_id` | string |  | Parameter defines the NAPA Auto Parts store to get the price, promotions, and availability from. It's the number at the end of the URL of the store page on napaonline.com (e.g., 22706 for…  |
| `product_id` | string | yes | Parameter defines the NAPA Auto Parts product to get. It's the end of the URL of the product page on napaonline.com (e.g., CRC05050 for https://www.napaonline.com/en/p/CRC05050), or the product_id of a product in the…  |

## Details

This API retrieves detailed catalog and inventory data for individual automotive items listed on NAPA Auto Parts. It returns pricing, local pickup and delivery options, product attributes, ratings, and feedback. Requests require a product ID and can optionally take a specific store location and review count.

### Use cases

- Track store-level pricing and active discount promotions across specific retail branches.
- Verify product specifications and safety documentation for vehicle repair parts.
- Audit in-store inventory and fulfillment options before directing customers to local branches.
- Aggregate user ratings and verified customer feedback for automotive part comparisons.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/napa/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "CRC05050"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | Yes | Parameter defines the NAPA Auto Parts product to get. It's the end of the URL of the product page on napaonline.com (e.g., CRC05050 for https://www.napaonline.com/en/p/CRC05050), or the product_id of a product in the NAPA Search API results. |
| `store_id` | string | No | Parameter defines the NAPA Auto Parts store to get the price, promotions, and availability from. It's the number at the end of the URL of the store page on napaonline.com (e.g., 22706 for https://www.napaonline.com/en/ca/healdsburg/store/22706). It defaults to 28693, a store in Chicago, IL. **Prices and availability differ between stores. When the product isn't sold in the region of the store, restriction is Sorry, this item is not available in your region, as on napaonline.com.** |
| `num` | string | No | Parameter defines the number of reviews to return, from 1 to 100. It defaults to 8, like on napaonline.com. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "product_results": {
    "brand": "CRC",
    "delivery": "Unavailable",
    "description": "Maintaining clean brake and disc parts can improve the life of your car's braking system and keep you safe on the roads. Using a brake parts cleaner for clea...",
    "extracted_old_price": 8.99,
    "extracted_price": 5.89,
    "features": [
      "Patented PowerJet® Spray Nozzle: Brākleen® Brake Parts Cleaner Non-Chlorinated 50 State comes in a 14-ounce aerosol can and uses our patented PowerJet® spray..."
    ],
    "images": [
      "https://media.napaonline.com/is/image/GenuinePartsCompany/287383127"
    ],
    "link": "https://www.napaonline.com/en/p/CRC05050",
    "nearby_pickup": "Also Available for Pick up near 60622-6233",
    "old_price": "$8.99",
    "part_number": "CRC 05050",
    "pickup": "Order now, Pick up Tomorrow",
    "price": "$5.89",
    "product_id": "CRC05050",
    "product_line": "CRC",
    "promotions": [
      "Monthly Special"
    ],
    "rating": 5.0,
    "ratings": [
      {
        "count": 4,
        "stars": 5
      }
    ],
    "recommended_percentage": 100,
    "reviews": 4,
    "safety_information": [
      {
        "description": "Brakleen® Brake Parts Cleaner - 14 oz",
        "link": "https://assets.genpt.com/pdf/id/219775916",
        "title": "MSDS"
      }
    ],
    "specifications": [
      {
        "name": "Aerosol",
        "value": "Yes"
      }
    ],
    "thumbnail": "https://media.napaonline.com/is/image/GenuinePartsCompany/NWMTMBLG?$Product=GenuinePartsCompany/287383127",
    "title": "CRC Brākleen Brake Parts Cleaner 50 State Compliant 14 fl oz (US) Non-Chlorinated",
    "unit": "Each",
    "upc": "078254050508",
    "user_reviews": [
      {
        "badges": [
          "verifiedPurchaser"
        ],
        "date": "2024-02-08T21:45:03.000+00:00",
        "images": [
          "https://photos-us.bazaarvoice.com/photo/2/cGhvdG86bmFwYS1hdXRv/3f64fa2f-36dd-5948-a16b-566fe6569b8c"
        ],
        "is_recommended": true,
        "location": "Honolulu, HI",
        "negative_feedback": 0,
        "positive_feedback": 0,
        "rating": 5,
        "subratings": [
          {
            "name": "Performance",
            "rating": 5
          }
        ],
        "text": "Brākleen makes a great parts cleaner. Nothing cleans better than CRC Brākleen",
        "title": "Brākleen cleans more than just brakes!",
        "user_nickname": "LC",
        "vehicle": "2007 Chevy Tahoe"
      }
    ],
    "vehicle_specific": false,
    "warranty": {
      "links": [
        "https://assets.genpt.com/pdf/id/1638591"
      ]
    }
  },
  "search_metadata": {
    "created_at": "2026-12-28 03:50:34 UTC",
    "id": "6b31dc8a936151579ffa8d06",
    "json_endpoint": "https://serpapi.com/searches/33tvE_RKCT4Nmoy80Y_IydmyAlGtEZrzS5DekvWx7K4/6b31dc8a936151579ffa8d06.json",
    "markdown_endpoint": "https://serpapi.com/searches/33tvE_RKCT4Nmoy80Y_IydmyAlGtEZrzS5DekvWx7K4/6b31dc8a936151579ffa8d06.md",
    "napa_product_url": "https://www.napaonline.com/en/p/CRC05050?store=28693",
    "prettify_html_file": "https://serpapi.com/searches/33tvE_RKCT4Nmoy80Y_IydmyAlGtEZrzS5DekvWx7K4/6b31dc8a936151579ffa8d06.prettify",
    "processed_at": "2026-12-28 03:50:34 UTC",
    "raw_html_file": "https://serpapi.com/searches/33tvE_RKCT4Nmoy80Y_IydmyAlGtEZrzS5DekvWx7K4/6b31dc8a936151579ffa8d06.html",
    "status": "Success",
    "total_time_taken": 1.93
  },
  "search_parameters": {
    "engine": "napa_product",
    "product_id": "CRC05050",
    "store_id": "28693"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_results.product_id` | The unique identifier of the automotive part on NAPA Auto Parts. |
| `product_results.extracted_price` | The numeric current price of the item at the selected store. |
| `product_results.pickup` | Availability status and timeline for in-store order pickup. |
| `product_results.features[]` | Key promotional highlights and functional characteristics of the product. |
| `product_results.safety_information[].link` | Direct URL to safety data sheets or compliance notices such as MSDS and Prop 65. |
| `product_results.specifications[].value` | The technical value corresponding to a named product specification. |
| `product_results.user_reviews[].rating` | The numerical review score submitted by an individual reviewer. |
| `search_metadata.napa_product_url` | The direct web address of the product page including the applied store identifier. |

### Notes

- Pricing and pickup availability depend on the specified store_id, which defaults to store 28693 in Chicago, IL.
- Regional item restrictions return a notice stating the item is not available in that region.
- The num parameter configures the volume of customer reviews returned, accepting values between 1 and 100 with a default of 8.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/napa/product.json`](../../../catalog/models/napa/product.json) · Store page: https://www.sandbase.ai/model/napa/product
