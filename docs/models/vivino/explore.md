# Vivino Explore API: pricing, parameters and code examples

`vivino/explore` · data API · Vivino · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vivino.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vivino%2Fexplore#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The main way to find wine to buy: a red from Italy rated 4+ under 30 dollars, the best value Riesling, the cheapest champagne rated above 4.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vivino%2Fexplore#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vivino%2Fexplore#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vivino/explore", "countries": ["IT"], "min_rating": 4, "ship_to": "US", "wine_types": ["red"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vivino/explore', {'countries': ['IT'], 'min_rating': 4, 'ship_to': 'US', 'wine_types': ['red']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vivino/explore", {
  "countries": [
    "IT"
  ],
  "min_rating": 4,
  "ship_to": "US",
  "wine_types": [
    "red"
  ]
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
	result, err := c.Run(ctx, "vivino/explore", sandbase.Params{
		"countries": []any{"IT"},
		"min_rating": 4,
		"ship_to": "US",
		"wine_types": []any{"red"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vivino/explore` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 24 vintages.  |
| `sort` | string |  | `rating` (highest average first), `popularity` (most ratings), `price_asc`, `price_desc` or `discount` (largest discount first).  |
| `grapes` | array |  | Grape names as Vivino lists them, for example `Pinot Noir`, `Nebbiolo`, `Syrah`. Unknown names are rejected.  |
| `ship_to` | string |  | Ship-to market whose offers and prices are shown, as Vivino's market switch supports it. Default US (prices in USD). Currencies: USD for US; EUR for NL, BE, DE, FR, IT, ES and AT; DKK, SEK, CHF, GBP, CAD and AUD for…  |
| `countries` | array |  | Countries of origin as ISO 3166-1 alpha-2 codes, for example IT, FR, ES.  |
| `price_max` | number |  | Maximum bottle price in the ship-to market's currency.  |
| `price_min` | number |  | Minimum bottle price in the ship-to market's currency.  |
| `min_rating` | number |  | Minimum average rating, for example 4 or 4.2.  |
| `wine_types` | array |  | Any of these wine types.  |

## Details

This API returns filtered wine vintage offers available in a selected destination market, matching Vivino's explore discovery feed. Requests accept criteria such as wine type, country of origin, grape variety, price boundaries, minimum rating, and sorting preference.

### Use cases

- Find Italian red wines rated 4.0 or higher available to ship to the United States.
- Discover the highest-rated Riesling bottles priced under 30 dollars.
- List sparkling wines sorted by the largest available merchant discount.
- Identify top-rated vintage bottles within a specific budget range for retail market research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vivino/explore" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"countries": ["IT"], "min_rating": 4, "ship_to": "US", "wine_types": ["red"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `countries` | array<string> | No | Countries of origin as ISO 3166-1 alpha-2 codes, for example IT, FR, ES. |
| `grapes` | array<string> | No | Grape names as Vivino lists them, for example `Pinot Noir`, `Nebbiolo`, `Syrah`. Unknown names are rejected. |
| `min_rating` | number | No | Minimum average rating, for example 4 or 4.2. |
| `page` | number | No | 1-based page of 24 vintages. |
| `price_max` | number | No | Maximum bottle price in the ship-to market's currency. |
| `price_min` | number | No | Minimum bottle price in the ship-to market's currency. |
| `ship_to` | string | No | Ship-to market whose offers and prices are shown, as Vivino's market switch supports it. Default US (prices in USD). Currencies: USD for US; EUR for NL, BE, DE, FR, IT, ES and AT; DKK, SEK, CHF, GBP, CAD and AUD for DK, SE, CH, GB, CA and AU. |
| `sort` | string | No | `rating` (highest average first), `popularity` (most ratings), `price_asc`, `price_desc` or `discount` (largest discount first). |
| `wine_types` | array<string> | No | Any of these wine types. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "currency": "USD",
  "next": {
    "countries": [
      "IT"
    ],
    "min_rating": 4,
    "page": 2,
    "ship_to": "US",
    "sort": "rating",
    "wine_types": [
      "red"
    ]
  },
  "observed_at_ms": 1798477257917,
  "page": 1,
  "page_size": 24,
  "results": [
    {
      "country": "IT",
      "name": "Amarone della Valpolicella Classico",
      "price": {
        "amount": 1495,
        "bottle_ml": 750,
        "currency": "USD",
        "discounted_from": null,
        "offer_url": "https://www.drinkdivino.com/quintarelli-giuseppe-amarone-della-valpol-61894496.html",
        "vintage_id": 1503453,
        "year": 2003
      },
      "rating": 4.8,
      "ratings_count": 1001,
      "region": "Amarone della Valpolicella Classico",
      "url": "https://www.vivino.com/w/84065?year=2003",
      "vintage_id": 1503453,
      "wine_id": 84065,
      "wine_type": "red",
      "winery": "Quintarelli Giuseppe",
      "winery_id": 11601,
      "year": 2003
    }
  ],
  "ship_to": "US",
  "sort": "rating",
  "total": 9717
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of wine vintage results returned in the current response page. |
| `currency` | ISO currency code used for all pricing in the specified ship-to market, such as USD or EUR. |
| `total` | Total count of matching vintage offers available across all pages. |
| `next.page` | Next 1-based page number to query with matching filter parameters. |
| `results[].wine_id` | Unique numeric identifier for the wine product on Vivino. |
| `results[].vintage_id` | Unique numeric identifier for the specific harvest year of the wine. |
| `results[].rating` | Average user rating for the vintage on a 5-point scale. |
| `results[].ratings_count` | Total number of user ratings submitted for the vintage. |
| `results[].price.amount` | Current offer price for the bottle in the market's currency. |
| `results[].price.offer_url` | External link to the merchant store where the wine can be purchased. |

### Notes

- Results are paginated with a fixed page size of 24 vintages per page.
- Countries must be provided as ISO 3166-1 alpha-2 codes, such as IT, FR, or ES.
- Offer pricing and currency depend on the `ship_to` country parameter, defaulting to US and USD.
- To retrieve deeper metadata for a matched wine, pass `results[].wine_id` to [vivino/wine](wine.md).
- Data comes from Vivino and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vivino/explore.json`](../../../catalog/models/vivino/explore.json) · Store page: https://www.sandbase.ai/model/vivino/explore
