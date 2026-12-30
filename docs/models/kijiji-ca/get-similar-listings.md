# Kijiji Canada Get Similar Listings API: pricing, parameters and code examples

`kijiji-ca/get-similar-listings` · data API · Kijiji Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kijiji-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kijiji-ca%2Fget-similar-listings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Alternatives to a listing you already have.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Fget-similar-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Fget-similar-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kijiji-ca/get-similar-listings", "listing_id": "1724548750"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kijiji-ca/get-similar-listings', {'listing_id': '1724548750'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kijiji-ca/get-similar-listings", {
  "listing_id": "1724548750"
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
	result, err := c.Run(ctx, "kijiji-ca/get-similar-listings", sandbase.Params{
		"listing_id": "1724548750",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kijiji-ca/get-similar-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | 1 to 20, default 10.  |
| `listing_id` | string | yes | Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves items recommended by Kijiji as alternatives to a specified ad, corresponding to the similar listings rail on the ad's page. It requires a numeric listing ID and accepts an optional limit parameter to adjust the number of results. Each returned item contains compact card data, including title, location, price, and canonical URL.

### Use cases

- Displaying alternative items when a user views an ad that is out of stock or sold.
- Gathering competitive price benchmarks for comparable items in the same market.
- Discovering adjacent listing IDs to crawl a broader catalog starting from a single ad.
- Populating recommendation feeds on classified ad aggregation tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kijiji-ca/get-similar-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "1724548750"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | 1 to 20, default 10. |
| `listing_id` | string | Yes | Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "CA",
  "currency": "CAD",
  "listing_id": "1724548750",
  "listings": [
    {
      "ad_source": "ORGANIC",
      "category_id": 174,
      "id": "1745824697",
      "image_urls": [
        "https://media.kijiji.ca/api/v1/ca-prod-fsbo-ads/images/e6/e681a42e-af4f-4888-936e-bb90b1cfee6b?rule=kijijica-64-jpg"
      ],
      "location": {
        "id": 1700203,
        "name": "Edmonton"
      },
      "price": {
        "amount": 9500,
        "amount_cents": 950000,
        "currency": "CAD",
        "type": "FIXED"
      },
      "title": "Ford F-350",
      "url": "https://www.kijiji.ca/v-cars-trucks/edmonton/ford-f-350/1745824697"
    }
  ],
  "observed_at_ms": 1798476044595
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of similar listings returned in the response. |
| `listing_id` | The identifier of the source listing provided in the request. |
| `listings[].id` | The unique identifier of the similar listing as a string. |
| `listings[].title` | The headline title of the recommended listing. |
| `listings[].price.amount` | The listing price formatted in whole currency units. |
| `listings[].price.amount_cents` | The listing price represented in cents (for example, 950000 for 9,500 CAD). |
| `listings[].location.name` | The name of the city or region where the item is listed. |
| `listings[].url` | The full web URL pointing to the listing on Kijiji Canada. |
| `observed_at_ms` | The Unix timestamp in milliseconds recording when the listing data was fetched. |

### Notes

- The `listing_id` parameter must be a numeric string matching `^[0-9]{1,12}$`; non-existent or invalid IDs return a not_found error.
- The `limit` parameter accepts values from 1 to 20 and defaults to 10.
- To fetch full attributes, seller information, and descriptions for an ad found in the results, query [kijiji-ca/get-listing](get-listing.md) using the item's `id`.
- Data comes from Kijiji Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kijiji-ca/get-similar-listings.json`](../../../catalog/models/kijiji-ca/get-similar-listings.json) · Store page: https://www.sandbase.ai/model/kijiji-ca/get-similar-listings
