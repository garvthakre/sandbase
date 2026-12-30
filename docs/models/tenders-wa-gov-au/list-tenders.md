# Tenders WA (tenders.wa.gov.au) List Tenders API: pricing, parameters and code examples

`tenders-wa-gov-au/list-tenders` · data API · Tenders WA (tenders.wa.gov.au) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenders-wa-tenders-wa-gov-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenders-wa-gov-au%2Flist-tenders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what is currently open, new, recently closed or awarded across all WA agencies without a keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Flist-tenders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Flist-tenders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenders-wa-gov-au/list-tenders"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenders-wa-gov-au/list-tenders', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenders-wa-gov-au/list-tenders", {});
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
	result, err := c.Run(ctx, "tenders-wa-gov-au/list-tenders", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenders-wa-gov-au/list-tenders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Keep only the first N rows of the page as the site orders them; omit for the whole list. count is the rows returned, total the rows on the page.  |
| `status` | string |  | Which standing list to read. Defaults to open.  |

## Details

This API retrieves standing lists of public procurement tenders from Tenders WA, including open requests, newly published listings, closed opportunities, awards, and early tender advice. It accepts an optional standing list status and a row limit, returning all matching records in a single page without server-side pagination. Each record includes identifying numbers, issuing agencies, key dates, classification codes, and briefing requirements.

### Use cases

- Monitor newly advertised Western Australian government tenders published during the current week.
- Track upcoming procurement notices through early tender advice to prepare bids in advance.
- Review recently closed or awarded tenders across all WA public sector agencies.
- Identify open tenders that mandate attendance at a briefing or site inspection before submitting a proposal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenders-wa-gov-au/list-tenders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Keep only the first N rows of the page as the site orders them; omit for the whole list. count is the rows returned, total the rows on the page. |
| `status` | string | No | Which standing list to read. Defaults to open. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 120,
  "observed_at_ms": 1798441915895,
  "status": "open",
  "tenders": [
    {
      "briefing_mandatory": false,
      "category": "Education and Training Services",
      "date_iso": "2027-12-31T14:30:00+08:00",
      "date_label": "closing",
      "date_text": "31 Dec, 2027 2:30 PM",
      "flags": [],
      "has_documents": true,
      "issued_by": "Demonstration Agency",
      "notes": [],
      "request_type": "Tender",
      "state": "Current",
      "tender_id": "67609",
      "tender_number": "DEMOTENDER",
      "title": "DEMONSTRATION TENDER - Practice Downloading Specification Documents and Uploading an Electronic Tender Lodgement (ETL)",
      "unspsc": [
        {
          "name": "Procurement or supply chain training",
          "percent": 100
        }
      ],
      "url": "https://www.tenders.wa.gov.au/watenders/tender/display/tender-details.action?id=67609&action=display-tender-details"
    }
  ],
  "total": 120,
  "url": "https://www.tenders.wa.gov.au/watenders/tender/search/tender-search.action?action=advanced-tender-search-open-tender"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of tender items returned in the current response. |
| `total` | The total number of tender items available on the selected standing list. |
| `status` | The standing list category queried, such as 'open', 'new_this_week', 'closed', or 'awarded'. |
| `tenders[].tender_id` | Unique internal identifier for the tender record, used to retrieve full details via [tenders-wa-gov-au/get-tender](get-tender.md). |
| `tenders[].tender_number` | Official reference number assigned to the procurement request by the issuing body. |
| `tenders[].date_iso` | The closing, closed, or estimated advertising date and time formatted in ISO 8601 with Perth time offset (+08:00). |
| `tenders[].briefing_mandatory` | Boolean indicating whether prospective suppliers are required to attend a briefing or site visit. |
| `tenders[].issued_by` | Name of the government department, agency, or public entity publishing the tender. |
| `tenders[].unspsc[].name` | United Nations Standard Products and Services Code (UNSPSC) classification name associated with the tender. |
| `tenders[].has_documents` | Boolean indicating whether downloadable tender specification files are attached to the notice. |

### Notes

- Supported `status` values include `open`, `new_this_week`, `closed`, `awarded`, `early_advice`, and `open_dcsp`; if omitted, it defaults to `open`.
- The source renders the complete list in one view without server-side pagination, though you can truncate output using the `limit` parameter.
- To search tenders with specific keywords, date ranges, or agency filters rather than fetching static standing lists, use [tenders-wa-gov-au/search-tenders](search-tenders.md).
- Data comes from Tenders WA (tenders.wa.gov.au) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenders-wa-gov-au/list-tenders.json`](../../../catalog/models/tenders-wa-gov-au/list-tenders.json) · Store page: https://www.sandbase.ai/model/tenders-wa-gov-au/list-tenders
