# Amazon Spain Keyword Search API: pricing, parameters and code examples

`amazon-es/search` · data API · Amazon Spain · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-spain.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-es%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Amazon.es by keyword and return one result page: ASIN, title, EUR price and list price, rating and rating count, Prime badge, sponsored flag and product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-es%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-es%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-es/search", "query": "microcorrientes facial"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-es/search', {'query': 'microcorrientes facial'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-es/search", {
  "query": "microcorrientes facial"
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
	result, err := c.Run(ctx, "amazon-es/search", sandbase.Params{
		"query": "microcorrientes facial",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-es/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search keywords, as typed in the Amazon.es search box.  |
| `postcode` | string |  | Spanish postcode to deliver to (e.g. 28001). Without it, a session Amazon places outside Spain is moved to 28001, because Amazon.es hides the price of items that do not ship to the session's country. Pattern: ^[0-9]{5}$.  |

## Details

This API searches Amazon Spain (Amazon.es) using a text query and returns a single page of product listings. Each result includes product ASINs, titles, EUR prices, customer ratings, delivery estimates, and sponsored ad indicators. Requests require a search keyword, with optional parameters for page number and Spanish delivery postcode.

### Use cases

- Track organic and sponsored search ranking positions for target keywords on Amazon.es.
- Monitor competitor sale prices and discounts against manufacturer list prices across product categories.
- Collect product ASINs matching search terms to trigger detailed catalog enrichment pipelines.
- Audit localized delivery time estimates across different Spanish postal regions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-es/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "microcorrientes facial"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `postcode` | string | No | Spanish postcode to deliver to (e.g. 28001). Without it, a session Amazon places outside Spain is moved to 28001, because Amazon.es hides the price of items that do not ship to the session's country. Pattern: ^[0-9]{5}$. |
| `query` | string | Yes | Search keywords, as typed in the Amazon.es search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 49,
  "country": "ES",
  "delivery_postcode": "28001",
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798473864239,
  "page": 1,
  "query": "microcorrientes facial",
  "results": [
    {
      "asin": "B0CFXQP9MP",
      "badge": null,
      "bought_past_month": null,
      "delivery_text": "Entrega GRATIS el sáb, 9 de ene",
      "image_url": "https://m.media-amazon.com/images/I/71160xAkBQL._AC_UL320_.jpg",
      "list_price": {
        "amount": 429,
        "currency": "EUR",
        "display": "429,00 €"
      },
      "price": {
        "amount": 199.4,
        "currency": "EUR",
        "display": "199,40 €"
      },
      "prime": false,
      "rating": 4.4,
      "rating_count": 438,
      "sponsored": true,
      "title": "Anuncio patrocinado: FOREO Bear 2 - Dispositivo facial avanzado de microcorriente para levantamiento y tonificación, herramienta antienvejecimiento, firme y ...",
      "url": "https://www.amazon.es/dp/B0CFXQP9MP"
    }
  ],
  "url": "https://www.amazon.es/s?k=microcorrientes+facial&ref=nb_sb_noss"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].asin` | The unique 10-character Amazon Standard Identification Number for the item. |
| `results[].price.amount` | The current item purchase price as a numeric value in EUR. |
| `results[].list_price.amount` | The original reference or list price before discounts in EUR, or null if not displayed. |
| `results[].rating` | The average customer review score on a 5.0 scale. |
| `results[].rating_count` | The total number of customer ratings and reviews received. |
| `results[].sponsored` | Boolean indicator that is true if the result is a paid advertisement and false if organic. |
| `results[].delivery_text` | The delivery timeline string displayed for the target postal code. |
| `has_more` | Boolean indicating whether additional search result pages exist. |

### Notes

- Supports pagination via the `page` parameter from page 1 up to page 20.
- The optional `postcode` parameter accepts a 5-digit Spanish postal code format (`^[0-9]{5}$`); when omitted, it defaults to 28001 to ensure prices for items that only ship within Spain remain visible.
- For complete product details and technical specifications of a discovered ASIN, query the [amazon-es/product](product.md) endpoint.
- Data comes from Amazon Spain and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-es/search.json`](../../../catalog/models/amazon-es/search.json) · Store page: https://www.sandbase.ai/model/amazon-es/search
