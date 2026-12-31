# Vivino Wine and Producer Search API: pricing, parameters and code examples

`vivino/search` · data API · Vivino · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vivino.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vivino%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding a specific wine or producer by name and getting its `wine_id` for `wine` and `reviews`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vivino%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vivino%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vivino/search", "query": "chateau margaux"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vivino/search', {'query': 'chateau margaux'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vivino/search", {
  "query": "chateau margaux"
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
	result, err := c.Run(ctx, "vivino/search", sandbase.Params{
		"query": "chateau margaux",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vivino/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 24 wines; the index serves at most 42 pages.  |
| `query` | string | yes | Wine, winery, region or grape words, for example `chateau margaux`, `barolo` or `pinot noir`.  |
| `ship_to` | string |  | Ship-to market whose offers and prices are shown, as Vivino's market switch supports it. Default US (prices in USD). Currencies: USD for US; EUR for NL, BE, DE, FR, IT, ES and AT; DKK, SEK, CHF, GBP, CAD and AUD for…  |

## Details

The Vivino Search API queries Vivino's wine database by keywords matching wine names, wineries, regions, or grape varieties. It accepts a search term, an optional ship-to country code, and a page number, returning up to 24 matching wines per page with ratings, regional classifications, and localized pricing.

### Use cases

- Look up a specific wine or winery by name to retrieve its unique `wine_id`.
- Fetch current marketplace pricing and vintage availability for a target bottle within a specific destination country.
- Display Vivino community star ratings and total review counts on an inventory management system.
- Resolve user-typed search queries in an online wine shop to structured Vivino wine records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vivino/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "chateau margaux"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page of 24 wines; the index serves at most 42 pages. |
| `query` | string | Yes | Wine, winery, region or grape words, for example `chateau margaux`, `barolo` or `pinot noir`. |
| `ship_to` | string | No | Ship-to market whose offers and prices are shown, as Vivino's market switch supports it. Default US (prices in USD). Currencies: USD for US; EUR for NL, BE, DE, FR, IT, ES and AT; DKK, SEK, CHF, GBP, CAD and AUD for DK, SE, CH, GB, CA and AU. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "currency": "USD",
  "next": {
    "page": 2,
    "query": "chateau margaux",
    "ship_to": "US"
  },
  "observed_at_ms": 1798474041450,
  "page": 1,
  "page_size": 24,
  "pages": 20,
  "query": "chateau margaux",
  "results": [
    {
      "country": "FR",
      "name": "Château Giscours (Grand Cru Classé)",
      "price": {
        "amount": 91.950005,
        "bottle_ml": null,
        "currency": "USD",
        "discounted_from": null,
        "offer_url": null,
        "vintage_id": 173664395,
        "year": 2023
      },
      "rating": 4.3,
      "ratings_count": 58519,
      "region": "Margaux",
      "url": "https://www.vivino.com/w/13689",
      "vintage_id": 1852703,
      "wine_id": 13689,
      "wine_type": "red",
      "winery": "Château Giscours",
      "winery_id": 4293,
      "year": null
    }
  ],
  "ship_to": "US",
  "total": 457,
  "total_exact": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].wine_id` | Unique Vivino identifier for the wine, used to query wine details or community reviews. |
| `results[].name` | Full display name of the wine, including official classification or designation. |
| `results[].winery` | Name of the producer or winery that makes the wine. |
| `results[].region` | Geographical wine-producing region or appellation where the wine originates. |
| `results[].rating` | Average user rating across vintages, scored on a scale from 1.0 to 5.0. |
| `results[].ratings_count` | Total count of user ratings submitted for this wine across all vintages. |
| `results[].price.amount` | Retail price for the available vintage in the specified currency, or null if no active offer exists in the market. |
| `results[].price.year` | Four-digit harvest year corresponding to the priced offer. |
| `results[].wine_type` | Category of wine, such as `red`, `white`, or `sparkling`. |
| `next.page` | Page number to pass in the subsequent request to fetch the next set of 24 results. |

### Notes

- Pagination is 1-based and serves 24 wines per page, up to a maximum limit of 42 pages.
- The `ship_to` parameter determines the localized offer and currency (defaults to `US` and `USD`); wines without offers in that market return `null` inside the `price` object.
- Use the returned `wine_id` to fetch detailed profiles with [vivino/wine](wine.md) or user feedback with [vivino/reviews](reviews.md).
- To browse and filter wines broadly by grape, country, style, or price rather than searching text keywords, use [vivino/explore](explore.md).
- Data comes from Vivino and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vivino/search.json`](../../../catalog/models/vivino/search.json) · Store page: https://www.sandbase.ai/model/vivino/search
