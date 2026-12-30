# MSC shipment tracking and schedules List Advisories API: pricing, parameters and code examples

`msc/list-advisories` · data API · MSC shipment tracking and schedules · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msc-shipment-tracking-and-schedules.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msc%2Flist-advisories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Surcharges, service changes, port congestion notices and rate announcements MSC has published; paginate with `page` while `next_page` is not null.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msc%2Flist-advisories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msc%2Flist-advisories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msc/list-advisories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msc/list-advisories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msc/list-advisories", {});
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
	result, err := c.Run(ctx, "msc/list-advisories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msc/list-advisories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page.  |
| `date_to` | string |  | Latest publication date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `date_from` | string |  | Earliest publication date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page_size` | number |  | Page size.  |

## Details

Returns customer advisories and rate announcements published in the MSC newsroom, ordered from newest to oldest. Requests accept optional publication date boundaries and zero-based pagination parameters. Each record includes the article identifier, publication date, headline, direct link, and notice category.

### Use cases

- Track new MSC freight rate announcements and surcharge updates across trade lanes.
- Monitor official notifications about port congestion, operational disruptions, and route adjustments.
- Archive historical customer advisories for compliance and contractual dispute reviews.
- Alert logistics teams when cargo release procedures or local documentation rules change.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msc/list-advisories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | Earliest publication date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Latest publication date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `page` | number | No | 0-based page. |
| `page_size` | number | No | Page size. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "date_from": null,
  "date_to": null,
  "facets": [
    {
      "code": "customer_advisory_tags",
      "name": "Customer Advisories",
      "values": [
        {
          "name": "ERC - Equipment Repositioning Charge",
          "occurrences": 1,
          "selected": false
        }
      ]
    }
  ],
  "next_page": 1,
  "observed_at_ms": 1798441281861,
  "page": 0,
  "page_size": 8,
  "results": [
    {
      "date": "2026-12-23",
      "id": "04a75642b13644928e30035ac009d733",
      "title": "EU Price Announcement - Trade from India and Pakistan to Europe",
      "type": "Price Announcements",
      "url": "https://www.msc.com/en/newsroom/customer-advisories/2026/december/price-announcement-trade-from-india-and-pakistan-to-europe"
    }
  ],
  "source_url": "https://www.msc.com/en/newsroom/customer-advisories",
  "total_results": 1481
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of advisory items returned in the current response page. |
| `total_results` | Total number of advisories matching the requested date range across all pages. |
| `page` | The current zero-based page index. |
| `next_page` | The index of the next page to fetch, or null if there are no additional pages. |
| `facets[].code` | Internal machine-readable code for the advisory categorization filter. |
| `facets[].values[].occurrences` | Count of matching articles tagged with this specific category or surcharge. |
| `results[].id` | Unique alphanumeric identifier assigned to the advisory article by MSC. |
| `results[].date` | Publication date of the advisory formatted as an ISO YYYY-MM-DD string. |
| `results[].title` | Headline title of the advisory or price announcement. |
| `results[].url` | Absolute web URL to the full advisory article on the MSC website. |

### Notes

- The date filters `date_from` and `date_to` require the strict YYYY-MM-DD format.
- Pagination is zero-based via `page`; continue requesting subsequent pages until `next_page` returns null.
- To review vessel itineraries affected by service advisories, see [msc/vessel-schedule](vessel-schedule.md) or check [msc/port-arrivals-departures](port-arrivals-departures.md).
- Data comes from MSC shipment tracking and schedules and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msc/list-advisories.json`](../../../catalog/models/msc/list-advisories.json) · Store page: https://www.sandbase.ai/model/msc/list-advisories
