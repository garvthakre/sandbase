# Affiliate.com Networks List API: pricing, parameters and code examples

`affiliate/networks-list` · data API · Affiliate.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/affiliate-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=affiliate%2Fnetworks-list#inspect)

**Price:** variable (reference: $0.05) · **Modes:** sync

Find which affiliate networks (Impact, Awin, Rakuten, CJ and their regional instances) Affiliate.com indexes, with merchant and product counts per network.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.05)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fnetworks-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fnetworks-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "affiliate/networks-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('affiliate/networks-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("affiliate/networks-list", {});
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
	result, err := c.Run(ctx, "affiliate/networks-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/affiliate/networks-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, starting at 1.  |
| `fields` | string |  | Comma-separated field names to keep in each record, for example `id,name,logo_url`. Omit for every field.  |
| `search` | string |  | Case-insensitive name fragment, for example `impact` or `awin`.  |
| `per_page` | number |  | Networks per page, 1 to 100. Upstream default 100.  |

## Details

This API returns a paginated list of regional affiliate networks, including their active merchant counts, product inventory volumes, and supported countries. It requires no mandatory parameters, but accepts optional filters for text search, field projection, and page navigation.

### Use cases

- Discover numeric network IDs needed to filter results in affiliate/merchants-search.
- Identify which affiliate platforms operate in specific countries using ISO region codes.
- Compare catalog coverage and active merchant counts across competing affiliate networks.
- Fetch official website links and logo image URLs to display network directories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/affiliate/networks-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `search` | string | No | Case-insensitive name fragment, for example `impact` or `awin`. |
| `per_page` | number | No | Networks per page, 1 to 100. Upstream default 100. |
| `page` | number | No | Page number, starting at 1. |
| `fields` | string | No | Comma-separated field names to keep in each record, for example `id,name,logo_url`. Omit for every field. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "canonical_id": "net_01kkgbymywvbf5qjdcdwchxdh5",
      "countries": [
        "RO"
      ],
      "icon_url": "https://img.affiliate.com/logos/groups/10039/64x64.png",
      "id": 18,
      "links": {
        "canonical": "https://api.affiliate.com/v1/networks/net_01kkgbymywvbf5qjdcdwchxdh5?extended=1",
        "self": "https://api.affiliate.com/v1/networks/rnet_01kkgbyn4dnmmk5nestj5e8f0j?extended=1",
        "view": "https://api.affiliate.com/v1/networks/rnet_01kkgbyn4dnmmk5nestj5e8f0j?extended=1"
      },
      "logo_url": "https://img.affiliate.com/logos/groups/10039/64x64.png",
      "merchant_count": 258,
      "merchant_count_active": 101,
      "merchant_network_types": [
        "standard"
      ],
      "name": "2Performant",
      "object_id": "rnet_01kkgbyn4dnmmk5nestj5e8f0j",
      "product_count": 2114357,
      "promotion_count": 0,
      "record_types": [
        "products"
      ],
      "region": "RO",
      "slug": "rnet_tj5e8f0j",
      "url": "https://2performant.com"
    }
  ],
  "meta": {
    "current_page": 1,
    "fields": [
      "id"
    ],
    "from": 1,
    "last_page": 2,
    "per_page": 100,
    "to": 100,
    "total": 175
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].id` | Unique integer identifier for the regional affiliate network. |
| `data[].name` | Display name of the regional network instance. |
| `data[].canonical_id` | Global identifier representing the parent affiliate network entity across regions. |
| `data[].countries[]` | Two-letter ISO country code representing an operating market for the network. |
| `data[].merchant_count` | Total number of merchants tracked on this network. |
| `data[].merchant_count_active` | Number of currently active merchants tracked on this network. |
| `data[].product_count` | Total count of indexed products available through the network. |
| `data[].region` | Primary regional or country code assigned to this network instance. |
| `meta.total` | Total number of regional affiliate networks matching the query. |
| `meta.per_page` | Number of network records returned per page. |

### Notes

- Pagination is controlled using `page` (starting at 1) and `per_page` (between 1 and 100, defaulting to 100).
- Use the `search` parameter with a case-insensitive name fragment like `impact` or `awin` to narrow results.
- You can specify a comma-separated list of keys in `fields` (e.g., `id,name,logo_url`) to omit unwanted properties.
- Use the returned numeric `id` to fetch detailed network records via [affiliate/networks-get](networks-get.md) or filter merchant listings in [affiliate/merchants-search](merchants-search.md).
- Data comes from Affiliate.com and is returned as the source publishes it.

### Pricing

$0.05 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/affiliate/networks-list.json`](../../../catalog/models/affiliate/networks-list.json) · Store page: https://www.sandbase.ai/model/affiliate/networks-list
