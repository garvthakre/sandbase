# mydealz Search Deals API: pricing, parameters and code examples

`mydealz-de/search-deals` · data API · mydealz · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mydealz.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mydealz-de%2Fsearch-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search mydealz deal threads by keyword or merchant ID. Get paginated deal objects with pricing, voting temperature, and match counts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mydealz-de%2Fsearch-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mydealz-de%2Fsearch-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mydealz-de/search-deals", "query": "airpods"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mydealz-de/search-deals', {'query': 'airpods'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mydealz-de/search-deals", {
  "query": "airpods"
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
	result, err := c.Run(ctx, "mydealz-de/search-deals", sandbase.Params{
		"query": "airpods",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mydealz-de/search-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 30 threads.  |
| `query` | string |  | Search words.  |
| `merchant_id` | string |  | mydealz merchant id (merchant.id in results). Pattern: ^[1-9][0-9]*$.  |

## Details

This API searches mydealz deal threads by keyword, merchant ID, or both. It returns a paginated list of up to 30 deal objects alongside total match counts and pagination metadata. You can retrieve specific product deals or all deals posted for a specific merchant.

### Use cases

- Search for discounted products or brand names such as airpods or ps5.
- Monitor all live deals associated with a single merchant ID like Amazon.
- Track community voting temperature and pricing trends for specific search keywords.
- Build product price alerts that flag new deals matching target queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mydealz-de/search-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "airpods"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `merchant_id` | string | No | mydealz merchant id (merchant.id in results). Pattern: ^[1-9][0-9]*$. |
| `page` | number | No | 1-based page of 30 threads. |
| `query` | string | No | Search words. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "deals": [
    {
      "author": "Tedesco",
      "comment_count": 2,
      "deal_id": "2902526",
      "discount_percent": null,
      "ends_at": null,
      "group": {
        "name": "Telefon- & Internet-Verträge",
        "slug": "telefon-internet"
      },
      "image_url": "https://static.mydealz.de/threads/raw/z2B5S/2902526_1/re/300x300/qt/60/2902526_1.jpg",
      "is_expired": false,
      "is_hot": true,
      "is_local": false,
      "link_host": "www.handystar.de",
      "merchant": {
        "id": "12136",
        "name": "Handystar",
        "slug": "handystar.de"
      },
      "next_best_price": null,
      "posted_at": "2026-12-27T14:46:08Z",
      "price": 269,
      "share_url": "https://www.mydealz.de/share-deal/2902526",
      "shipping_free": true,
      "shipping_price": null,
      "starts_at": null,
      "temperature": 165.31,
      "temperature_level": "Hot2",
      "title": "Vodafone Netz: Otelo Allnet/SMS Flat 50GB 5G für 10€/Monat & 29€ für Apple Airpods 5 oder 10€ für Pixel Buds 2a",
      "type": "deal",
      "updated_at": "2026-12-27T14:46:06Z",
      "url": "https://www.mydealz.de/deals/vodafone-netz-otelo-allnetsms-flat-50gb-5g-fur-10eurmonat-29eur-fur-apple-airpods-5-oder-10eur-fur-pixel-buds-2a-2902526",
      "voucher_code": null
    }
  ],
  "group": null,
  "last_page": 10,
  "listing": "search",
  "merchant_id": null,
  "next_page": 2,
  "observed_at_ms": 1798478563539,
  "page": 1,
  "query": "airpods",
  "total_count": 271
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of deals matching the search criteria across all pages. |
| `deals[].deal_id` | Unique string identifier for the deal thread. |
| `deals[].title` | Full headline title of the deal as posted on mydealz. |
| `deals[].price` | Discounted offer price in euros as a float or integer. |
| `deals[].temperature` | Community voting score for the deal represented as a float. |
| `deals[].merchant.id` | Unique identifier string for the merchant associated with the deal, if identified. |
| `deals[].shipping_free` | Boolean flag indicating whether the deal includes free shipping. |
| `deals[].posted_at` | Creation timestamp of the deal thread in ISO 8601 UTC format. |

### Notes

- Pagination is 1-based using the `page` parameter, returning up to 30 threads per request.
- `merchant_id` must match the pattern `^[1-9][0-9]*$` and corresponds to the `merchant.id` field returned in results.
- Queries with no matching threads return an empty `deals` array and a `total_count` of 0.
- For general feeds without search criteria, use [mydealz-de/list-deals](list-deals.md), or retrieve specific thread details using [mydealz-de/get-deal](get-deal.md).
- Data comes from mydealz and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mydealz-de/search-deals.json`](../../../catalog/models/mydealz-de/search-deals.json) · Store page: https://www.sandbase.ai/model/mydealz-de/search-deals
