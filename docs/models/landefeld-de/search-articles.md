# Landefeld industrial parts catalogue Search Articles API: pricing, parameters and code examples

`landefeld-de/search-articles` · data API · Landefeld industrial parts catalogue · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/landefeld-industrial-parts-catalogue.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=landefeld-de%2Fsearch-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Landefeld articles by part number query or cross-reference. Retrieve matching parts with stock availability, pack sizes, and pricing details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Fsearch-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Fsearch-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "landefeld-de/search-articles", "query": "KH 14 B E"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('landefeld-de/search-articles', {'query': 'KH 14 B E'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("landefeld-de/search-articles", {
  "query": "KH 14 B E"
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
	result, err := c.Run(ctx, "landefeld-de/search-articles", sandbase.Params{
		"query": "KH 14 B E",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/landefeld-de/search-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Part number or fragment.  |
| `offset` | number |  | Number of articles already received; pass the previous `next_offset`.  |

## Details

Searches the Landefeld industrial parts catalogue by Landefeld part number, supplier number, or competitor cross-reference. It accepts a part number or fragment query and an optional pagination offset. Responses return matching articles with pricing, stock availability, pack sizes, and match details.

### Use cases

- Looking up price and stock availability using an exact Landefeld part number.
- Finding direct equivalents for competitor or supplier part numbers via cross-reference.
- Matching incomplete or fragmented part numbers to retrieve candidate articles.
- Extracting canonical article URLs and thumbnails for catalogue integration.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/landefeld-de/search-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "KH 14 B E"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offset` | number | No | Number of articles already received; pass the previous `next_offset`. |
| `query` | string | Yes | Part number or fragment. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "article_id": 146311,
      "article_number": "KH 14 B E",
      "availability": "Ja",
      "days_until_available": 0,
      "exact_match": true,
      "found_as": [
        {
          "match": "unbekannt",
          "number": "KH 14 B E",
          "type": "lf"
        }
      ],
      "hazardous": false,
      "image_url": "https://www.landefeld.de/shop/media/thumbnails/produkte/kh14be_146311_4501.jpg",
      "name": "Messing-Kugelhahn, Eco-Line, Rp 1/4\", 0 - 25bar",
      "original_part": false,
      "pack_size": 1,
      "price": {
        "currency": "EUR",
        "discount_percent": 0,
        "net": 8.47,
        "tiered": false
      },
      "unit": "STK",
      "url": "https://www.landefeld.de/artikel/de/messing-kugelhahn-eco-line-rp-14-0-25bar/KH%2014%20B%20E"
    }
  ],
  "count": 4,
  "country": "DE",
  "currency": "EUR",
  "language": "de",
  "next_offset": null,
  "observed_at_ms": 1798474491768,
  "offset": 0,
  "query": "KH 14 B E",
  "total": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[].article_id` | Unique numeric identifier for the Landefeld article. |
| `articles[].article_number` | Official Landefeld part number string. |
| `articles[].availability` | Stock availability indicator, such as 'Ja'. |
| `articles[].days_until_available` | Number of days until the item is ready to ship, where 0 indicates immediate availability. |
| `articles[].exact_match` | Boolean indicating whether the query matched the article number exactly. |
| `articles[].found_as[].type` | Category of part number matched, such as 'lf' for Landefeld's own reference. |
| `articles[].price.net` | Net unit price in the response currency excluding tax. |
| `articles[].unit` | Sales unit of measure, such as 'STK' (pieces). |
| `next_offset` | Offset value to pass in the next request to fetch the next page of results, or null when on the last page. |
| `total` | Total number of articles matching the search query. |

### Notes

- Pagination is controlled by passing the previous response's `next_offset` value into the `offset` parameter.
- Results are served in pages of up to 20 articles.
- For broad keyword searches or product categories rather than part numbers, use [landefeld-de/search-groups](search-groups.md).
- Data comes from Landefeld industrial parts catalogue and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/landefeld-de/search-articles.json`](../../../catalog/models/landefeld-de/search-articles.json) · Store page: https://www.sandbase.ai/model/landefeld-de/search-articles
