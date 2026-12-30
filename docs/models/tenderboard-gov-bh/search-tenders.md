# Bahrain Tender Board Search Tenders API: pricing, parameters and code examples

`tenderboard-gov-bh/search-tenders` · data API · Bahrain Tender Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bahrain-tender-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderboard-gov-bh%2Fsearch-tenders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a tender by keyword or purchasing authority; archived covers tenders whose closing date has passed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Fsearch-tenders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Fsearch-tenders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderboard-gov-bh/search-tenders"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderboard-gov-bh/search-tenders', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderboard-gov-bh/search-tenders", {});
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
	result, err := c.Run(ctx, "tenderboard-gov-bh/search-tenders", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderboard-gov-bh/search-tenders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number; the site serves 10 rows per page.  |
| `sort` | string |  | Site sort order (sortingType 0, 1, 2, 4, 5).  |
| `query` | string |  | Keyword matched by the site against the tender number, PA reference and subject (the page's 'Tender No.' box). Empty or omitted lists everything.  |
| `scope` | string |  | published: tenders currently open for buy/bidding (GetCurrentPublicTenderByPage). archived: closed tenders (GetArchivedTenderByPage).  |
| `ministry` | string |  | Purchasing authority display name exactly as the site lists it (see list_purchasing_authorities), e.g. 'Bapco Energies'. Omitted means all.  |
| `tender_type` | string |  | External: tenders issued by the Tender Board (BTB). Internal: tenders issued by the purchasing authorities themselves. Omitted means both.  |

## Details

This API lists public tenders published by the Bahrain Tender Board, covering both currently open and archived tenders. It accepts optional filters for keyword search, purchasing authority, tender classification, and scope, returning 10 tender records per page.

### Use cases

- Find active government tenders in Bahrain matching specific project keywords.
- Track all procurement solicitations published by a specific purchasing authority.
- Retrieve historical archived tenders whose submission deadlines have passed.
- Obtain unique tender identifiers to fetch full tender details via downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderboard-gov-bh/search-tenders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ministry` | string | No | Purchasing authority display name exactly as the site lists it (see list_purchasing_authorities), e.g. 'Bapco Energies'. Omitted means all. |
| `page` | number | No | 1-based page number; the site serves 10 rows per page. |
| `query` | string | No | Keyword matched by the site against the tender number, PA reference and subject (the page's 'Tender No.' box). Empty or omitted lists everything. |
| `scope` | string | No | published: tenders currently open for buy/bidding (GetCurrentPublicTenderByPage). archived: closed tenders (GetArchivedTenderByPage). |
| `sort` | string | No | Site sort order (sortingType 0, 1, 2, 4, 5). |
| `tender_type` | string | No | External: tenders issued by the Tender Board (BTB). Internal: tenders issued by the purchasing authorities themselves. Omitted means both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "ministry": null,
  "next_page": 2,
  "observed_at_ms": 1798441877752,
  "page": 1,
  "page_count": 46,
  "query": null,
  "scope": "published",
  "source_url": "https://www.tenderboard.gov.bh/Templates/TenderBoardWebService.aspx/GetCurrentPublicTenderByPage",
  "tender_type": null,
  "tenders": [
    {
      "closing_date": "2027-01-20",
      "closing_date_text": "20 Jan,2027",
      "detail_url": "https://www.tenderboard.gov.bh/TenderDetails/?id=635%2f2026%2fBTB+(HP-14-26)",
      "pa_ref": "HP-14-26",
      "published_date": "2026-12-27",
      "published_date_text": "27, Dec,2026",
      "purchase_before": "2027-01-13",
      "purchase_before_text": "13, Jan,2027",
      "purchasing_authority": "Ministry of Housing and Urban Planning",
      "row_ref": "239412968",
      "subject": "UPGRADE LEGACY IP TELEPHONY TO CLOUD SOLUTION (CISCO WEBEX CALLING IPT TECHNOLOGY PROJECT)",
      "tender_id": "635/2026/BTB (HP-14-26)",
      "tender_type": "External"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of tender items returned in the current response page. |
| `page` | The current 1-based page number. |
| `page_count` | The total number of available pages matching the query criteria. |
| `scope` | The search scope applied, either 'published' for active tenders or 'archived' for closed tenders. |
| `tenders[].tender_id` | The unique Tender Board identification number, which can be passed to [tenderboard-gov-bh/get-tender](get-tender.md). |
| `tenders[].pa_ref` | The reference code assigned by the purchasing authority. |
| `tenders[].purchasing_authority` | The display name of the issuing ministry, department, or state-owned enterprise. |
| `tenders[].subject` | The title or brief summary of the goods, works, or services being procured. |
| `tenders[].published_date` | The date the tender was published, in YYYY-MM-DD format. |
| `tenders[].closing_date` | The submission deadline for the tender, in YYYY-MM-DD format. |

### Notes

- Results are fixed at 10 items per page; use the 'page' parameter and check 'next_page' or 'page_count' to paginate through results.
- To filter by entity, the 'ministry' parameter must match the exact authority name as returned by [tenderboard-gov-bh/list-purchasing-authorities](list-purchasing-authorities.md).
- Tender award values are not included in these search results; consult [tenderboard-gov-bh/list-award-reports](list-award-reports.md) for monthly award PDF reports.
- Data comes from Bahrain Tender Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderboard-gov-bh/search-tenders.json`](../../../catalog/models/tenderboard-gov-bh/search-tenders.json) · Store page: https://www.sandbase.ai/model/tenderboard-gov-bh/search-tenders
