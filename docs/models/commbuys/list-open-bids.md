# COMMBUYS List Open Bids API: pricing, parameters and code examples

`commbuys/list-open-bids` · data API · COMMBUYS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/commbuys.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=commbuys%2Flist-open-bids#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate everything currently open for responses without choosing a filter; follow `next_cursor` for later pages and pass a row's `bid_number` to get_bid.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=commbuys%2Flist-open-bids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=commbuys%2Flist-open-bids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "commbuys/list-open-bids"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('commbuys/list-open-bids', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("commbuys/list-open-bids", {});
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
	result, err := c.Run(ctx, "commbuys/list-open-bids", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/commbuys/list-open-bids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Row offset of the page to return (a multiple of 25), from the previous answer's `next_cursor`. Omit for the first page. Pattern: ^[0-9]{1,6}$.  |

## Details

Returns the active public solicitations currently open for responses on Massachusetts' COMMBUYS procurement portal. It takes an optional cursor parameter to paginate through results without requiring search filters. Results match the data structure used by [commbuys/search-bids](search-bids.md).

### Use cases

- Enumerate all open public solicitations across Massachusetts state and municipal entities.
- Poll for newly published procurement opportunities without specifying search keywords.
- Collect active `bid_number` identifiers to look up detailed documentation using [commbuys/get-bid](get-bid.md).
- Monitor upcoming bid opening deadlines to track active procurement timelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/commbuys/list-open-bids" \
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
  "observed_at_ms": 1798473259068,
  "offset": 0,
  "page_size": 25,
  "records": [
    {
      "alternate_id": null,
      "awarded_vendors": null,
      "bid_number": "BD-27-1030-0H100-0H002-136500",
      "bid_opening_date_local": "2027-02-02T14:00:00",
      "bid_opening_date_text": "02/02/2027 2:00 PM",
      "blanket_number": null,
      "buyer": "Alex Deng",
      "description": "616323 AMHERST-SUNDERLAND FAP No. NHP(NHS)-004S(044)X Pavement Preservation on SR116 (MM 24.06-28.",
      "detail_url": "https://www.commbuys.com/bso/external/bidDetail.sda?docId=BD-27-1030-0H100-0H002-136500&external=true&parentUrl=close",
      "organization_name": "Department of Transportation",
      "status": "Sent"
    }
  ],
  "source_url": "https://www.commbuys.com/bso/view/search/external/advancedSearchBid.xhtml?openBids=true",
  "time_zone": "America/New_York",
  "total_count": 810
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of bid records returned in the current page. |
| `next_cursor` | String offset identifier to pass into subsequent requests to retrieve the next page of results, or null when on the last page. |
| `total_count` | Total number of open bids matching the open solicitation view across all pages. |
| `records[].bid_number` | Unique identifier assigned to the solicitation document. |
| `records[].description` | Title or summary description of the goods or services requested in the bid. |
| `records[].organization_name` | Government department or public entity issuing the solicitation. |
| `records[].buyer` | Name of the procurement officer or buyer managing the solicitation. |
| `records[].bid_opening_date_local` | Local date and time when the solicitation opens for submissions or evaluation, formatted as an ISO 8601 string. |
| `records[].detail_url` | Direct URL to view the public bid detail page on the COMMBUYS portal. |
| `records[].status` | Current publication status of the solicitation, such as 'Sent'. |

### Notes

- To retrieve the first page, send an empty request body `{}` or omit the `cursor` property.
- Pagination advances in increments of 25 records; pass the string value from `next_cursor` into the `cursor` parameter for subsequent pages.
- Retrieve the full specification and associated attachments for a listed item by passing `records[].bid_number` to [commbuys/get-bid](get-bid.md).
- Data comes from COMMBUYS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/commbuys/list-open-bids.json`](../../../catalog/models/commbuys/list-open-bids.json) · Store page: https://www.sandbase.ai/model/commbuys/list-open-bids
