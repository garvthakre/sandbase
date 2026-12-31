# OzBargain Deal Listings API: pricing, parameters and code examples

`ozbargain-com-au/list-deals` · data API · OzBargain · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ozbargain.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ozbargain-com-au%2Flist-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for Australian deals, trending bargains, or deals in a category (computing, electrical-electronics, ...) or tag (camera, ...).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ozbargain-com-au%2Flist-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ozbargain-com-au%2Flist-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ozbargain-com-au/list-deals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ozbargain-com-au/list-deals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ozbargain-com-au/list-deals", {});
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
	result, err := c.Run(ctx, "ozbargain-com-au/list-deals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ozbargain-com-au/list-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Tag slug from /tag/<slug>, e.g. camera; lists new deals with it (single page). Pattern: ^[a-z0-9-]+$.  |
| `feed` | string |  | new: newest deals; frontpage: deals promoted to the front page; popular: most voted in the last 30 days.  |
| `page` | number |  | 1-based page; OzBargain challenges pages past 9.  |
| `category` | string |  | Category slug from /cat/<slug>, e.g. computing; lists new deals in it (single page). Pattern: ^[a-z0-9-]+$.  |

## Details

This API returns a paginated list of deal listings from OzBargain, including titles, extracted prices, external merchant URLs, vote counts, and metadata. You can retrieve listings across different feed types—such as newest deals, front-page items, or popular deals—or filter listings by a category or tag slug.

### Use cases

- Monitor recently posted Australian bargain listings in real time.
- Track top-voted and trending products from the frontpage or 30-day popular feeds.
- Filter active deals for specific product types or sectors such as computing or gaming.
- Harvest deal identifiers to fetch full descriptions and coupon codes using related endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ozbargain-com-au/list-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug from /cat/<slug>, e.g. computing; lists new deals in it (single page). Pattern: ^[a-z0-9-]+$. |
| `feed` | string | No | new: newest deals; frontpage: deals promoted to the front page; popular: most voted in the last 30 days. |
| `page` | number | No | 1-based page; OzBargain challenges pages past 9. |
| `tag` | string | No | Tag slug from /tag/<slug>, e.g. camera; lists new deals with it (single page). Pattern: ^[a-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 30,
  "deals": [
    {
      "author": "RentFree",
      "category": {
        "name": "Gaming",
        "slug": "gaming"
      },
      "click_count": 188,
      "comment_count": 0,
      "deal_url": "https://store.epicgames.com/p/alien-isolation",
      "expires_at": "2026-12-30T03:00:00+11:00",
      "image_url": "https://files.ozbargain.com.au/n/33/990933l.jpg?h=c19ecbb4",
      "list_price": null,
      "node_id": "990933",
      "posted_at": "2026-12-29T02:02:27+11:00",
      "price": null,
      "starts_at": "2026-12-29T03:00:00+11:00",
      "store_domain": "store.epicgames.com",
      "summary": "Next freebie from Epic games. As usual, available from 2am AEST. Checkout https://store.epicgames.com/purchase?offers=1-df37f065c3f14e…",
      "tags": [
        {
          "name": "Alien: Isolation",
          "slug": "alien-isolation",
          "type": "product"
        }
      ],
      "title": "[PC, Epic] Free - Alien: Isolation @ Epic Games",
      "url": "https://www.ozbargain.com.au/node/990933",
      "votes_neg": 0,
      "votes_pos": 10
    }
  ],
  "feed": "new",
  "next_page": 2,
  "observed_at_ms": 1798474209208,
  "page": 1,
  "tag": null,
  "title": "OzBargain | New Deals, Coupons, Vouchers and Freebies"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `deals[].node_id` | The unique identifier string for the deal post on OzBargain. |
| `deals[].title` | The submission title as written by the user, usually containing product name, price, and store. |
| `deals[].price` | The detected deal price as a number, or null if free or not parsed from the title. |
| `deals[].deal_url` | The direct destination URL pointing to the merchant's product page. |
| `deals[].store_domain` | The domain name of the merchant offering the deal. |
| `deals[].votes_pos` | The total number of positive upvotes submitted by community members. |
| `deals[].votes_neg` | The total number of negative downvotes submitted by community members. |
| `deals[].posted_at` | An ISO 8601 timestamp with timezone offset indicating when the deal was created. |
| `deals[].category.slug` | The URL slug identifying the category the deal belongs to. |
| `next_page` | The integer for the next page of results, or null if there are no more pages. |

### Notes

- The 'page' parameter starts at 1, and requests beyond page 9 may be challenged or restricted.
- Category and tag filters require slug strings matching the pattern ^[a-z0-9-]+$, such as 'computing' or 'camera'.
- Pass a deal's 'node_id' into [ozbargain-com-au/get-deal](get-deal.md) to access full post text, comments, and coupon codes.
- Data comes from OzBargain and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ozbargain-com-au/list-deals.json`](../../../catalog/models/ozbargain-com-au/list-deals.json) · Store page: https://www.sandbase.ai/model/ozbargain-com-au/list-deals
