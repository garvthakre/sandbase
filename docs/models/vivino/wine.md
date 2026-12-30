# Vivino Wine API: pricing, parameters and code examples

`vivino/wine` · data API · Vivino · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vivino.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vivino%2Fwine#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details on a wine found with `search` or `explore`, or on a pasted Vivino wine URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vivino%2Fwine#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vivino%2Fwine#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vivino/wine", "wine_id": 1127795}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vivino/wine', {'wine_id': 1127795})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vivino/wine", {
  "wine_id": 1127795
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
	result, err := c.Run(ctx, "vivino/wine", sandbase.Params{
		"wine_id": 1127795,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vivino/wine` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A vivino.com wine page URL such as https://www.vivino.com/en/chateau-margaux-premier-grand-cru-classe/w/1127795?year=2015.  |
| `year` | number |  | Vintage year, with `wine_id` or `url`. Omit for the wine across all vintages.  |
| `ship_to` | string |  | Ship-to market whose offers and prices are shown, as Vivino's market switch supports it. Default US (prices in USD). Currencies: USD for US; EUR for NL, BE, DE, FR, IT, ES and AT; DKK, SEK, CHF, GBP, CAD and AUD for…  |
| `wine_id` | number |  | Vivino wine id (from `search` or `explore`, or the number after `/w/` in a wine URL).  |
| `vintage_id` | number |  | Vivino vintage id (from `explore` rows).  |

## Details

The Vivino Wine API retrieves detailed profile, taste, vintage, and pricing information for a single wine or specific vintage. Requests accept a Vivino wine ID, vintage ID, or direct wine page URL, with optional year and destination market parameters. It returns characteristics such as grape varieties, food pairings, structural taste scores, and the lowest available price for the specified region.

### Use cases

- Displaying complete wine profiles and community ratings for items found via search.
- Importing flavor groups, acidity, and tannin metrics into recommendation engines.
- Retrieving food pairing suggestions and regional classifications for digital restaurant menus.
- Comparing vintage lists and lowest market purchase prices across supported shipping destinations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vivino/wine" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"wine_id": 1127795}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ship_to` | string | No | Ship-to market whose offers and prices are shown, as Vivino's market switch supports it. Default US (prices in USD). Currencies: USD for US; EUR for NL, BE, DE, FR, IT, ES and AT; DKK, SEK, CHF, GBP, CAD and AUD for DK, SE, CH, GB, CA and AU. |
| `url` | string | No | A vivino.com wine page URL such as https://www.vivino.com/en/chateau-margaux-premier-grand-cru-classe/w/1127795?year=2015. |
| `vintage_id` | number | No | Vivino vintage id (from `explore` rows). |
| `wine_id` | number | No | Vivino wine id (from `search` or `explore`, or the number after `/w/` in a wine URL). |
| `year` | number | No | Vintage year, with `wine_id` or `url`. Omit for the wine across all vintages. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alcohol": 13,
  "country": {
    "code": "FR",
    "name": "France"
  },
  "currency": "USD",
  "description": null,
  "drinking_window": null,
  "foods": [
    "Beef"
  ],
  "grapes": [
    "Cabernet Sauvignon"
  ],
  "name": "Château Margaux Château Margaux (Premier Grand Cru Classé)",
  "observed_at_ms": 1798477259092,
  "price": {
    "amount": 745,
    "bottle_ml": null,
    "currency": "USD",
    "discounted_from": null,
    "offer_url": null,
    "vintage_id": 1704692,
    "year": 2012
  },
  "rating": 4.6,
  "ratings_count": 57762,
  "region": {
    "id": 384,
    "name": "Margaux"
  },
  "ship_to": "US",
  "style": {
    "acidity": "High",
    "body": "Full-bodied",
    "description": "Bordeaux Margaux wines tend to be deep ruby in color, perfumed and floral, particularly with notes of violets and lilacs, and soft, silky tannins.\n\nTypically...",
    "id": 263,
    "name": "Bordeaux Margaux"
  },
  "taste": {
    "flavors": [
      {
        "group": "earth",
        "keywords": [
          "leather"
        ],
        "mentions": 2358
      }
    ],
    "structure": {
      "acidity": 4.1358366,
      "fizziness": null,
      "intensity": 3.6643138,
      "sweetness": 1.62486,
      "tannin": 3.8045142
    }
  },
  "url": "https://www.vivino.com/w/1127795",
  "vintage_id": 1510407,
  "vintages": [
    {
      "vintage_id": 182641129,
      "year": 2025
    }
  ],
  "wine_id": 1127795,
  "wine_name": "Château Margaux (Premier Grand Cru Classé)",
  "wine_rating": 4.6,
  "wine_ratings_count": 57762,
  "wine_type": "red",
  "winery": {
    "id": 1319,
    "name": "Château Margaux"
  },
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The full commercial name of the wine including winery and classification. |
| `alcohol` | The alcohol by volume (ABV) percentage of the wine. |
| `rating` | The average community user rating on a 5-point scale. |
| `ratings_count` | The total number of user ratings submitted for the wine or vintage. |
| `price.amount` | The lowest available purchase price amount in the market's local currency. |
| `taste.structure.acidity` | The calculated community perception score for acidity on a scale typically up to 5. |
| `taste.flavors[].group` | The broader flavor classification category, such as earth, oak, or black_fruit. |
| `taste.flavors[].keywords` | Specific aroma and tasting notes associated with the flavor group. |
| `vintages[].year` | The harvest year corresponding to an available vintage ID. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the wine data was recorded. |

### Notes

- Wine IDs and vintage IDs can be discovered using [vivino/search](search.md) or [vivino/explore](explore.md).
- Setting `ship_to` alters the return currency and lowest offer pricing based on supported market codes like US, FR, DE, or GB.
- Leaving `year` empty returns aggregate statistics across all vintages of the wine, whereas specifying a year scopes the ratings and price to that release.
- Data comes from Vivino and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vivino/wine.json`](../../../catalog/models/vivino/wine.json) · Store page: https://www.sandbase.ai/model/vivino/wine
