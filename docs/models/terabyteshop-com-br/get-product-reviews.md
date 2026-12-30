# Terabyteshop Get Product Reviews API: pricing, parameters and code examples

`terabyteshop-com-br/get-product-reviews` · data API · Terabyteshop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/terabyteshop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=terabyteshop-com-br%2Fget-product-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reviews beyond the five embedded in get_product, or all reviews from offset 0.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=terabyteshop-com-br%2Fget-product-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=terabyteshop-com-br%2Fget-product-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "terabyteshop-com-br/get-product-reviews", "offset": 0, "slug": "processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('terabyteshop-com-br/get-product-reviews', {'offset': 0, 'slug': 'processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("terabyteshop-com-br/get-product-reviews", {
  "offset": 0,
  "slug": "processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f"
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
	result, err := c.Run(ctx, "terabyteshop-com-br/get-product-reviews", sandbase.Params{
		"offset": 0,
		"slug": "processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/terabyteshop-com-br/get-product-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A terabyteshop.com.br/produto/{id}/{slug} URL.  |
| `slug` | string |  | Product URL slug, e.g. "processador-intel-core-ultra-7-265f-...-bx80768265f". Exactly one of slug or url. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `offset` | number |  | 0-based index of the first review to return; pass next_offset to continue.  |

## Details

This API retrieves customer reviews for a specific Terabyteshop product in batches of five. It requires either the product slug or full product URL, along with a 0-based offset for pagination.

### Use cases

- Fetch customer reviews beyond the initial set included in a product details query.
- Track customer satisfaction and star ratings over time for specific PC hardware components.
- Analyze geographical distribution of buyer feedback using reviewer city and state data.
- Extract user-generated text feedback for product sentiment analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/terabyteshop-com-br/get-product-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"offset": 0, "slug": "processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offset` | number | No | 0-based index of the first review to return; pass next_offset to continue. |
| `slug` | string | No | Product URL slug, e.g. "processador-intel-core-ultra-7-265f-...-bx80768265f". Exactly one of slug or url. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `url` | string | No | A terabyteshop.com.br/produto/{id}/{slug} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "country": "BR",
  "next_offset": 5,
  "observed_at_ms": 1798477430603,
  "offset": 0,
  "reviews": [
    {
      "author": "Talita Soares",
      "date": "2026-05-02",
      "location": "Pelotas / RS",
      "rating": 4,
      "text": "Excelente produto. Investimento que valeu a pena, produto de primeira linha."
    }
  ],
  "slug": "processador-intel-core-ultra-7-265f-24ghz-53ghz-turbo-serie-2-20-cores-20-threads-lga-1851-bx80768265f",
  "source_url": "https://www.terabyteshop.com.br/Avaliacoes/VerMais.obj"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of reviews returned in the current response batch. |
| `next_offset` | Zero-based index to supply as the offset in the next request to fetch the subsequent page of reviews. |
| `offset` | Zero-based index of the first review returned in this batch. |
| `reviews[].author` | Display name of the customer who submitted the review. |
| `reviews[].date` | Date the review was posted, formatted as YYYY-MM-DD. |
| `reviews[].location` | City and Brazilian state of the reviewer in "City / UF" format. |
| `reviews[].rating` | Customer rating given to the product on a 1 to 5 integer scale. |
| `reviews[].text` | Full text comment written by the reviewer. |
| `slug` | Unique product URL identifier matching the queried item. |
| `observed_at_ms` | Unix timestamp in milliseconds when the review data was retrieved. |

### Notes

- You must provide exactly one product identifier: either `slug` or `url`.
- You can obtain the product slug via [terabyteshop-com-br/search-products](search-products.md) or [terabyteshop-com-br/list-category](list-category.md).
- Pagination returns 5 items per call; supply the `next_offset` value into `offset` to fetch the next batch.
- If the provided `slug` does not match an existing product, the API returns a not_found error.
- Data comes from Terabyteshop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/terabyteshop-com-br/get-product-reviews.json`](../../../catalog/models/terabyteshop-com-br/get-product-reviews.json) · Store page: https://www.sandbase.ai/model/terabyteshop-com-br/get-product-reviews
