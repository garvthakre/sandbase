# Bahrain Tender Board Search Opened Bids API: pricing, parameters and code examples

`tenderboard-gov-bh/search-opened-bids` · data API · Bahrain Tender Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bahrain-tender-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderboard-gov-bh%2Fsearch-opened-bids#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find who bid on a tender and at what price: search here, then call get_opened_bids with the row's tender_id (New-era rows).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Fsearch-opened-bids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Fsearch-opened-bids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderboard-gov-bh/search-opened-bids"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderboard-gov-bh/search-opened-bids', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderboard-gov-bh/search-opened-bids", {});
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
	result, err := c.Run(ctx, "tenderboard-gov-bh/search-opened-bids", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderboard-gov-bh/search-opened-bids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page index; 10 rows per page.  |
| `query` | string |  | Keyword matched by the site against the tender number, PA reference and subject, e.g. 'pigging'.  |
| `ministry` | string |  | Purchasing authority display name exactly as the site lists it (see list_purchasing_authorities). Omitted means all.  |
| `tender_type` | string |  | Tender type.  |

## Details

This API searches opened tender results from the Bahrain Tender Board, returning tenders where bids have been unsealed along with bid counts and identifiers. It accepts optional filters for keyword query, purchasing authority, tender type, and a 1-based page number. The resulting tender identifiers can be used to retrieve detailed bid pricing and vendor lists.

### Use cases

- Find tenders with recently opened bids by keyword or ministry.
- Track the total number of competitive bids submitted for specific public projects.
- Retrieve `tender_id` values to look up detailed bidder prices using the bid details endpoint.
- Monitor public procurement activity across internal and external tender categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderboard-gov-bh/search-opened-bids" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ministry` | string | No | Purchasing authority display name exactly as the site lists it (see list_purchasing_authorities). Omitted means all. |
| `page` | number | No | 1-based page index; 10 rows per page. |
| `query` | string | No | Keyword matched by the site against the tender number, PA reference and subject, e.g. 'pigging'. |
| `tender_type` | string | No | Tender type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "ministry": null,
  "next_page": 2,
  "observed_at_ms": 1798441880273,
  "page": 1,
  "page_count": 927,
  "page_size": 10,
  "query": null,
  "record_count": 9267,
  "results": [
    {
      "bid_type": "1",
      "bids_count": 6,
      "date_opened": "2026-12-28",
      "date_opened_text": "28 Dec,2026",
      "detail_url": "https://www.tenderboard.gov.bh/OpenedTenderDetails/?id=613%2f2026%2fBTB+(MOE%2f2026%2f67)&source=New&envelope=TQ/PB/PQ&type=1",
      "envelope": "TQ/PB/PQ",
      "pa_ref": "MOE/2026/67",
      "purchasing_authority": "Ministry of Education",
      "row_ref": "12140",
      "source": "New",
      "subject": "Provision of Clothing and Accessories for Participants in the Bahrain National Festivals",
      "tender_id": "613/2026/BTB (MOE/2026/67)",
      "tender_type": "External"
    }
  ],
  "source_url": "https://www.tenderboard.gov.bh/Templates/TenderBoardWebService.aspx/GetOpenedTenderF",
  "tender_type": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `record_count` | Total number of opened tender records matching the query criteria across all pages. |
| `page` | Current 1-based page number returned in the response. |
| `page_count` | Total number of available pages based on a fixed size of 10 records per page. |
| `results[].tender_id` | Unique identifier of the tender used to fetch opened bid details. |
| `results[].bids_count` | Number of submitted bids unsealed and recorded for the tender. |
| `results[].date_opened` | Date the bids were opened, formatted as YYYY-MM-DD. |
| `results[].purchasing_authority` | Display name of the government body or ministry that issued the tender. |
| `results[].source` | System origin indicator, such as 'New' or 'Old'. |
| `results[].tender_type` | Procurement classification of the tender, such as 'Internal' or 'External'. |

### Notes

- Results are paginated at 10 items per page using the 1-based `page` parameter.
- Use exact authority display names obtained from [list-purchasing-authorities](list-purchasing-authorities.md) when filtering by the `ministry` parameter.
- Pass `tender_id` to [get-opened-bids](get-opened-bids.md) to fetch individual bidder names and prices; legacy records marked with `source: "Old"` do not have detail pages.
- Data comes from Bahrain Tender Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderboard-gov-bh/search-opened-bids.json`](../../../catalog/models/tenderboard-gov-bh/search-opened-bids.json) · Store page: https://www.sandbase.ai/model/tenderboard-gov-bh/search-opened-bids
