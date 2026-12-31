# Azerty.nl storefront Product Search API: pricing, parameters and code examples

`azerty-nl/search` · data API · Azerty.nl storefront · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/azerty-nl-storefront.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=azerty-nl%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find IT hardware and electronics on Azerty using a search query and page number. Get product listings with matching titles, brands, and models.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=azerty-nl%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=azerty-nl%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "azerty-nl/search", "query": "samsung 990 pro"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('azerty-nl/search', {'query': 'samsung 990 pro'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("azerty-nl/search", {
  "query": "samsung 990 pro"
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
	result, err := c.Run(ctx, "azerty-nl/search", sandbase.Params{
		"query": "samsung 990 pro",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/azerty-nl/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 24 products each (default 1). A page past the last result page is `invalid_input`.  |
| `query` | string | yes | Search keywords (Dutch or brand/model terms).  |

## Details

Keyword search over the Azerty.nl catalogue, one page of up to 24 products in the site's relevance order: article number, name, short spec line, EUR price (incl. and excl. VAT), delivery-time text and product URL. Some keywords redirect to a category page (`landing: listing`) and an exact article number or EAN to its product page (`landing: product`); both are reported as results. Listing cards carry no ratings; use `product` for those.

### When to use

Finding products on the Dutch IT retailer Azerty from a keyword, brand or model (e.g. `samsung 990 pro`, `logitech muis`). Follow `next_page_input` for more results and pass an item's `product_id` to `product` for full details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/azerty-nl/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "samsung 990 pro"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Result page, 24 products each (default 1). A page past the last result page is `invalid_input`. |
| `query` | string | Yes | Search keywords (Dutch or brand/model terms). |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 9,
  "country": "NL",
  "currency": "EUR",
  "has_more": false,
  "items": [
    {
      "image_url": "https://azerty.nl/media/catalog/product/cache/67ee89799642c567a71fc92f3699d937/w/1/w1lTl8.94520c8c3869612697a431c7bafbece1-f2dc313f_2.jpg",
      "name": "Samsung 990 Pro 2TB - SSD",
      "price": 399,
      "price_excl_vat": 329.75,
      "product_id": "4970607",
      "stock_text": "Volgende werkdag in huis",
      "subtitle": "M.2 2280 - PCI Express 4.0 x4 - 2 TB",
      "url": "https://azerty.nl/product/samsung-990-pro-2tb-ssd/4970607"
    }
  ],
  "landing": "search",
  "language": "nl",
  "next_page": null,
  "next_page_input": null,
  "observed_at_ms": 1792807857846,
  "page": 1,
  "page_size": 24,
  "query": "samsung 990 pro",
  "source_url": "https://azerty.nl/catalogsearch/result/?q=samsung+990+pro",
  "total": 9
}
```

### Notes

- Data comes from Azerty.nl storefront and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/azerty-nl/search.json`](../../../catalog/models/azerty-nl/search.json) · Store page: https://www.sandbase.ai/model/azerty-nl/search
