# PeerSpot Product Search API: pricing, parameters and code examples

`peerspot/search` · data API · PeerSpot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/peerspot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=peerspot%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find PeerSpot product pages for a vendor or product name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=peerspot%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=peerspot%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "peerspot/search", "query": "hubspot"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('peerspot/search', {'query': 'hubspot'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("peerspot/search", {
  "query": "hubspot"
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
	result, err := c.Run(ctx, "peerspot/search", sandbase.Params{
		"query": "hubspot",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/peerspot/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Vendor or product name, e.g. HubSpot, Microsoft Teams, Zendesk.  |

## Details

The PeerSpot Search API looks up software vendors or product names on PeerSpot and returns up to 10 matching products. Each item contains the product title, page URL, match quality rating, and the canonical slug. The endpoint requires a single query string representing the vendor or product name.

### Use cases

- Resolving a product or vendor name into a slug for use with other PeerSpot endpoints.
- Checking whether a specific software vendor or product has an active listing on PeerSpot.
- Discovering distinct product modules and editions offered under a primary vendor brand.
- Retrieving direct links to PeerSpot review pages for target enterprise software.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/peerspot/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "hubspot"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Vendor or product name, e.g. HubSpot, Microsoft Teams, Zendesk. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "exact_match": false,
  "observed_at_ms": 1798475857850,
  "products": [
    {
      "match": "partial",
      "name": "HubSpot CRM",
      "slug": "hubspot-crm",
      "url": "https://www.peerspot.com/products/hubspot-crm-reviews"
    }
  ],
  "query": "hubspot",
  "source": "peerspot.com",
  "source_url": "https://www.peerspot.com/search?item_type=Product&search=hubspot"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of product results returned in the response, up to 10. |
| `exact_match` | Boolean indicating whether at least one product name exactly matches the query terms. |
| `observed_at_ms` | Unix timestamp in milliseconds when the search results were recorded. |
| `products[]` | Array of product listings matching the query. |
| `products[].match` | Confidence category of the match: exact, partial, or fuzzy. |
| `products[].name` | Official display name of the software product on PeerSpot. |
| `products[].slug` | Unique product identifier used as an input parameter for downstream product, review, and comparison APIs. |
| `products[].url` | Full web URL to the product's review page on PeerSpot. |
| `query` | The search term submitted in the request. |

### Notes

- The returned product slug is required as an input parameter for [peerspot/product](product.md) and [peerspot/reviews](reviews.md).
- If exact_match is false and all returned products have a match value of fuzzy, the requested vendor or product is likely not present on PeerSpot.
- The products array returns empty when no matching listings are found.
- Data comes from PeerSpot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/peerspot/search.json`](../../../catalog/models/peerspot/search.json) · Store page: https://www.sandbase.ai/model/peerspot/search
