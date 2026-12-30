# Zara Categories API: pricing, parameters and code examples

`zara/categories` · data API · Zara · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zara.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zara%2Fcategories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Before listing, to find a category_id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zara%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zara%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zara/categories", "contains": "dresses", "country": "us"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zara/categories', {'contains': 'dresses', 'country': 'us'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zara/categories", {
  "contains": "dresses",
  "country": "us"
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
	result, err := c.Run(ctx, "zara/categories", sandbase.Params{
		"contains": "dresses",
		"country": "us",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zara/categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page of 100, from 1.  |
| `country` | string | yes | Zara country site, as in its addresses: ad ae al am ao ar at au az ba be bg bh br by ca ch cl co cr cy cz de dk do dz ec ee eg es fi fr ge gr gt hk hn hr hu ic (Canary Islands) id ie il in is it jo jp kr kw kz lb lt lu…  |
| `contains` | string | yes | Part of a category name or of its path, in the chosen language, e.g. dresses or sale. Not case sensitive.  |
| `language` | string |  | Language of names and fabrics, e.g. en, de, pl. Default en, which every site offers; with url, the language in it.  |

## Details

The Zara Categories API searches and returns category structures, storefront URLs, and category IDs for a specified Zara country site. It takes a target country code and a keyword to match against category names and taxonomy paths, with an optional language parameter. The returned IDs can be used to pull item lists from specific departments or sale sections.

### Use cases

- Locating a specific category_id needed to retrieve catalog items from the listing endpoint.
- Finding active sale and clearance category branches during promotional periods.
- Mapping Zara's department and navigation hierarchy across different regional sites.
- Extracting localized category URLs for direct storefront navigation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zara/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"contains": "dresses", "country": "us"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contains` | string | Yes | Part of a category name or of its path, in the chosen language, e.g. dresses or sale. Not case sensitive. |
| `country` | string | Yes | Zara country site, as in its addresses: ad ae al am ao ar at au az ba be bg bh br by ca ch cl co cr cy cz de dk do dz ec ee eg es fi fr ge gr gt hk hn hr hu ic (Canary Islands) id ie il in is it jo jp kr kw kz lb lt lu lv ma mc me mk mo mt mx my ni nl no nz om pa pe ph pl pr pt py qa ro rs sa se sg si sk sv th tn tr tw ua uk (not gb) us uy ve vn xe (Abu Dhabi and other emirates) xk za. Prices, range and stock differ by country. |
| `language` | string | No | Language of names and fabrics, e.g. en, de, pl. Default en, which every site offers; with url, the language in it. |
| `page` | number | No | Page of 100, from 1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "category_id": 2420896,
      "path": [
        "WOMAN"
      ],
      "url": "https://www.zara.com/us/en/woman-dresses-l1066.html?v1=2420896"
    }
  ],
  "count": 17,
  "country": "us",
  "language": "en",
  "next_page": null,
  "observed_at_ms": 1798474131619,
  "page": 1,
  "total_count": 17
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of category entries matching the search criteria. |
| `categories[].category_id` | Unique integer identifier for the category, used in product listing requests. |
| `categories[].path[]` | Breadcrumb list of strings representing the hierarchy from the top department down to the subsection. |
| `categories[].url` | Full web URL to the category page on the Zara site. |
| `count` | Number of category records returned on the current page. |
| `country` | Two-letter country code of the Zara store that was queried. |
| `language` | Two-letter language code used for the category names and paths. |
| `next_page` | Integer indicating the next page number, or null if there are no further pages. |
| `observed_at_ms` | Unix timestamp in milliseconds when the category snapshot was taken. |
| `total_count` | Total number of categories matching the search query across all pages. |

### Notes

- The contains parameter filters against category names and paths only; it does not match product titles.
- Pagination is indexed starting from page 1, with up to 100 categories returned per page.
- Use the returned category_id values with [zara/listing](listing.md) to retrieve products in that category.
- Data comes from Zara and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zara/categories.json`](../../../catalog/models/zara/categories.json) · Store page: https://www.sandbase.ai/model/zara/categories
