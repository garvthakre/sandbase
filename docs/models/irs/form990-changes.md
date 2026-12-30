# IRS Form990 Changes API: pricing, parameters and code examples

`irs/form990-changes` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Fform990-changes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Incremental collection: pass the last batch already collected; page until next_cursor is null.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fform990-changes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fform990-changes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/form990-changes", "after_batch": "2026_TEOS_XML_07A"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/form990-changes', {'after_batch': '2026_TEOS_XML_07A'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/form990-changes", {
  "after_batch": "2026_TEOS_XML_07A"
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
	result, err := c.Run(ctx, "irs/form990-changes", sandbase.Params{
		"after_batch": "2026_TEOS_XML_07A",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/form990-changes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `form` | string |  | Filter by form family (OBJECT_ID digits 9-13). 990PF carries Part XV grants; 990 may carry Schedule I.  |
| `limit` | number |  | Filings per page; each costs one Range request.  |
| `cursor` | string |  | Opaque `next_cursor` from the previous page; pins the batch publication (ETag) and the central-directory offset.  |
| `after_batch` | string | yes | The last batch already collected, e.g. `2026_TEOS_XML_07A`. Pattern: ^[A-Za-z0-9_-]{6,64}$.  |

## Details

The IRS Form990 Changes API returns tax filings published after a specified historical monthly batch release. It accepts a reference batch identifier along with optional pagination cursor, form family filter, and limit parameters. The endpoint walks sequentially through subsequent batches to provide newly published Form 990 records.

### Use cases

- Syncing downstream databases with newly published Form 990 filings since the last sync checkpoint.
- Monitoring recently added nonprofit filings filtered by specific form types like 990, 990PF, or 990T.
- Tracking grant and foundation disbursement updates published in the latest monthly IRS releases.
- Detecting when new bulk IRS monthly ZIP batches become available by checking the new_batches list.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/form990-changes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"after_batch": "2026_TEOS_XML_07A"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `after_batch` | string | Yes | The last batch already collected, e.g. `2026_TEOS_XML_07A`. Pattern: ^[A-Za-z0-9_-]{6,64}$. |
| `cursor` | string | No | Opaque `next_cursor` from the previous page; pins the batch publication (ETag) and the central-directory offset. |
| `form` | string | No | Filter by form family (OBJECT_ID digits 9-13). 990PF carries Part XV grants; 990 may carry Schedule I. |
| `limit` | number | No | Filings per page; each costs one Range request. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "after_batch": "2026_TEOS_XML_07A",
  "batch": "2026_TEOS_XML_08A",
  "count": 20,
  "form": "ALL",
  "new_batches": [
    "2026_TEOS_XML_08A"
  ],
  "next_cursor": "{\"v\":1,\"b\":\"2026_TEOS_XML_08A\",\"p\":\"2026_TEOS_XML_08A@12c20342-65b9948927a78\",\"o\":1500,\"n\":20,\"f\":\"ALL\",\"a\":\"2026_TEOS_XML_07A\"}",
  "page": {
    "entries_before": 0,
    "entries_scanned": 20,
    "etag": "12c20342-65b9948927a78",
    "last_modified": "2026-09-16T13:02:45Z",
    "member_count": 50349,
    "publication_id": "2026_TEOS_XML_08A@12c20342-65b9948927a78",
    "size_bytes": 314704706,
    "year": 2026,
    "zip64": false,
    "zip_url": "https://apps.irs.gov/pub/epostcard/990/xml/2026/2026_TEOS_XML_08A.zip"
  },
  "records": [
    {
      "application_info": null,
      "batch": "2026_TEOS_XML_08A",
      "form": "990T",
      "funder": {
        "address": {
          "city": "Smithfield",
          "country": "US",
          "line1": "706 WILKINS ST STE C",
          "line2": null,
          "postal_code": "275774662",
          "state": "NC"
        },
        "ein": "834046846",
        "name": "N C Educational and Charitable Foundation Inc",
        "state": "NC"
      },
      "grants_paid": [],
      "member_name": "202602059339300000_public.xml",
      "object_id": "202602059339300000",
      "pf": null,
      "publication_id": "2026_TEOS_XML_08A@12c20342-65b9948927a78",
      "retrieved_at": "2026-12-28T06:58:02Z",
      "return_ts": "2026-07-23T22:43:06-04:00",
      "return_type": "990T",
      "return_version": "2025v6.1",
      "schedule_i": null,
      "source_record_id": "202602059339300000",
      "source_url": "https://apps.irs.gov/pub/epostcard/990/xml/2026/2026_TEOS_XML_08A.zip#202602059339300000_public.xml",
      "tax_period_begin": "2025-01-01",
      "tax_period_end": "2025-12-31",
      "tax_year": "2025",
      "total_grants_paid": null,
      "year": 2026,
      "zip_url": "https://apps.irs.gov/pub/epostcard/990/xml/2026/2026_TEOS_XML_08A.zip"
    }
  ],
  "retrieved_at": "2026-12-28T06:58:02Z",
  "skipped": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `after_batch` | The reference batch identifier passed in the request to mark the collection cutoff point. |
| `batch` | The current monthly batch release identifier containing the filings on this page. |
| `new_batches[]` | List of monthly batch identifiers published after the requested after_batch cutoff, ordered chronologically. |
| `next_cursor` | Opaque pagination token encoding the batch, file publication ETag, and byte offset for retrieving the next page, or null if no further pages exist. |
| `page.member_count` | Total count of individual XML filing records contained inside the current batch's ZIP archive. |
| `page.zip_url` | Direct URL to download the full IRS source ZIP archive for the current batch. |
| `records[].object_id` | The 18-digit unique filing return identifier assigned by the IRS. |
| `records[].funder.ein` | The 9-digit Employer Identification Number (EIN) of the filing organization. |
| `records[].return_type` | The specific form type submitted, such as 990, 990PF, or 990T. |
| `records[].tax_period_end` | The ending date of the organization's reporting tax period in YYYY-MM-DD format. |

### Notes

- An empty new_batches array indicates no new batches have been published since the after_batch parameter.
- To paginate through filings, pass the opaque string from next_cursor into subsequent requests until next_cursor is null.
- Filings can be restricted to specific form families using the form parameter (such as 990 or 990PF); for point lookups of single returns, see [irs/form990-get](form990-get.md).
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/form990-changes.json`](../../../catalog/models/irs/form990-changes.json) · Store page: https://www.sandbase.ai/model/irs/form990-changes
