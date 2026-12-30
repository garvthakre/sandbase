# Landefeld industrial parts catalogue List Group Articles API: pricing, parameters and code examples

`landefeld-de/list-group-articles` · data API · Landefeld industrial parts catalogue · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/landefeld-industrial-parts-catalogue.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=landefeld-de%2Flist-group-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List article variants, technical specs, stock, and filter facets for a component line using a Landefeld group ID or group page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Flist-group-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Flist-group-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "landefeld-de/list-group-articles", "group_id": "KH14BE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('landefeld-de/list-group-articles', {'group_id': 'KH14BE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("landefeld-de/list-group-articles", {
  "group_id": "KH14BE"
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
	result, err := c.Run(ctx, "landefeld-de/list-group-articles", sandbase.Params{
		"group_id": "KH14BE",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/landefeld-de/list-group-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a landefeld.de/.com group page URL.  |
| `offset` | number |  | Articles already received; pass the previous `next_offset`.  |
| `filters` | object |  | Spec filters: key = facet `column` number as a string (from `filters[].column`), value = one facet value exactly as listed, e.g. {"20": "Rp 1/2\""}.  |
| `group_id` | string |  | Article-group id, e.g. `KH14BE`.  |

## Details

This API returns paginated lists of parts belonging to a specific Landefeld article group, including pricing, stock availability, and technical specifications for each variant. It also returns available filter facets for the group to allow server-side narrowing by specific attributes. Requests require either an article group identifier such as `group_id` or a Landefeld group page URL.

### Use cases

- List all product variants and part numbers associated with a specific series group ID.
- Filter group variants by thread size or nominal diameter using facet column identifiers.
- Check net prices, currency, and immediate stock availability across all articles in a product line.
- Retrieve breadcrumb navigation paths and category hierarchy for a specific component family.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/landefeld-de/list-group-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"group_id": "KH14BE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filters` | object | No | Spec filters: key = facet `column` number as a string (from `filters[].column`), value = one facet value exactly as listed, e.g. {"20": "Rp 1/2\""}. |
| `group_id` | string | No | Article-group id, e.g. `KH14BE`. |
| `offset` | number | No | Articles already received; pass the previous `next_offset`. |
| `url` | string | No | Alternatively a landefeld.de/.com group page URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applied_filters": {},
  "articles": [
    {
      "article_id": 146311,
      "article_number": "KH 14 B E",
      "availability": "Ja",
      "days_until_available": 0,
      "found_as": [],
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
      "specs": [
        {
          "name": "Ausführung",
          "value": "Standard"
        }
      ],
      "unit": "STK",
      "url": "https://www.landefeld.de/artikel/de/messing-kugelhahn-eco-line-rp-14-0-25bar/KH%2014%20B%20E"
    }
  ],
  "count": 17,
  "country": "DE",
  "currency": "EUR",
  "filters": [
    {
      "column": 10,
      "name": "Ausführung",
      "values": [
        {
          "active": true,
          "color": null,
          "selected": false,
          "value": "Standard"
        }
      ]
    }
  ],
  "group_id": "KH14BE",
  "language": "de",
  "next_offset": null,
  "observed_at_ms": 1798477462122,
  "offset": 0,
  "page": 1,
  "path": [
    {
      "id": "{D5196351-71C0-4CAF-A696-EA3642916CB4}",
      "title": "Kugelhähne - Klappen - Rückschlagventile - Schmutzfänger",
      "type": "category",
      "url": "https://www.landefeld.de/katalog/de/kugelhaehne-klappen-rueckschlagventile-schmutzfaenger/%7BD5196351-71C0-4CAF-A696-EA3642916CB4%7D"
    }
  ],
  "title": "Kugelhähne 2-teilig, voller Durchgang, kurze Bauform, PN 25 (Eco-Line)",
  "total": 17,
  "url": "https://www.landefeld.de/gruppe/de/kugelhaehne-2-teilig-voller-durchgang-kurze-bauform-pn-25-eco-line-/KH14BE"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[].article_number` | Part number string used to identify the specific component variant. |
| `articles[].availability` | Availability status indicator string, such as 'Ja'. |
| `articles[].price.net` | Net price per unit in the specified currency as a decimal number. |
| `articles[].specs[].name` | Label of the technical specification parameter, such as thread type or diameter. |
| `articles[].specs[].value` | Measured or assigned value for the corresponding specification. |
| `filters[].column` | Numeric identifier for the filter facet, passed as a string key in request filter objects. |
| `filters[].values[].value` | Exact string value available for selection within the corresponding filter column. |
| `next_offset` | Integer offset to pass into subsequent requests to load the next page of articles, or null when at the end. |
| `path[].title` | Name of the catalog node or category leading to the current article group. |

### Notes

- Pagination is handled via `offset`, with each page returning up to 20 articles; pass the value from `next_offset` to retrieve the next page.
- The `filters` input requires an object where keys are the facet `column` numbers formatted as strings and values match the exact string from `filters[].values[].value`.
- Group IDs can be discovered using [landefeld-de/search-groups](search-groups.md) or [landefeld-de/browse-catalog](browse-catalog.md), while full individual part details can be inspected using [landefeld-de/get-article](get-article.md).
- Data comes from Landefeld industrial parts catalogue and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/landefeld-de/list-group-articles.json`](../../../catalog/models/landefeld-de/list-group-articles.json) · Store page: https://www.sandbase.ai/model/landefeld-de/list-group-articles
