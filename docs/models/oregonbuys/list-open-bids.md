# OregonBuys List Open Bids API: pricing, parameters and code examples

`oregonbuys/list-open-bids` · data API · OregonBuys · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oregonbuys.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oregonbuys%2Flist-open-bids#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate everything currently open for responses without choosing a filter; follow `next_cursor` for later pages and pass a row's `bid_number` to get_bid.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oregonbuys%2Flist-open-bids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oregonbuys%2Flist-open-bids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oregonbuys/list-open-bids"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oregonbuys/list-open-bids', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oregonbuys/list-open-bids", {});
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
	result, err := c.Run(ctx, "oregonbuys/list-open-bids", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/oregonbuys/list-open-bids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Row offset of the page to return (a multiple of 25), from the previous answer's `next_cursor`. Omit for the first page. Pattern: ^[0-9]{1,6}$.  |

## Details

This API lists active solicitations currently marked as open for responses on OregonBuys. It accepts an optional pagination cursor to advance through the full result set in batches of 25. An empty request body returns the first page of open bids.

### Use cases

- Enumerate all current procurement opportunities open for responses across Oregon state agencies.
- Collect `bid_number` identifiers to query complete solicitation specifications using the [oregonbuys/get-bid](get-bid.md) endpoint.
- Monitor newly published public bids to alert vendors of relevant opportunities as they appear.
- Track upcoming submission deadlines by reading local bid opening dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oregonbuys/list-open-bids" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Row offset of the page to return (a multiple of 25), from the previous answer's `next_cursor`. Omit for the first page. Pattern: ^[0-9]{1,6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "next_cursor": "25",
  "observed_at_ms": 1798473705490,
  "offset": 0,
  "page_size": 25,
  "records": [
    {
      "alternate_id": null,
      "awarded_vendors": null,
      "bid_number": "S-Q10089-00018700",
      "bid_opening_date_local": "2027-01-25T23:59:00",
      "bid_opening_date_text": "01/25/2027 11:59 PM",
      "blanket_number": null,
      "buyer": "Dan Bryant",
      "description": "RFP-KTHFS-2027-001 - Chiloquin Fitness Center Gym Equipment Purchase and Installation",
      "detail_url": "https://oregonbuys.gov/bso/external/bidDetail.sda?docId=S-Q10089-00018700&external=true&parentUrl=close",
      "organization_name": "Klamath Tribal Health and Family Services",
      "status": "Sent"
    }
  ],
  "source_url": "https://oregonbuys.gov/bso/view/search/external/advancedSearchBid.xhtml?openBids=true",
  "time_zone": "America/Los_Angeles",
  "total_count": 153
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of bid records returned in the current page response. |
| `next_cursor` | String offset representing the next page position, used as the `cursor` parameter in subsequent requests. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the data was retrieved. |
| `total_count` | Total count of open solicitations matching the public open bids view. |
| `records[].bid_number` | Unique identifier for the solicitation on OregonBuys. |
| `records[].bid_opening_date_local` | Bid submission deadline and opening time in local ISO 8601 format (YYYY-MM-DDTHH:MM:SS). |
| `records[].buyer` | Name of the procurement officer or buyer handling the solicitation. |
| `records[].description` | Title or summary description of the goods, services, or project being solicited. |
| `records[].organization_name` | Public agency, department, or local municipality issuing the bid. |
| `records[].status` | Current workflow status of the bid, such as "Sent". |

### Notes

- Pagination proceeds in fixed increments of 25 rows; omit `cursor` for page 1 and pass `next_cursor` from the previous response for subsequent pages.
- The `cursor` value must be a string containing up to 6 digits matching a multiple of 25.
- Detailed bid metadata, documents, and item lists can be retrieved by passing `records[].bid_number` to [oregonbuys/get-bid](get-bid.md).
- To filter or search bids by specific criteria rather than listing all open bids, use [oregonbuys/search-bids](search-bids.md).
- Data comes from OregonBuys and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oregonbuys/list-open-bids.json`](../../../catalog/models/oregonbuys/list-open-bids.json) · Store page: https://www.sandbase.ai/model/oregonbuys/list-open-bids
