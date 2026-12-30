# IRS Form990 List API: pricing, parameters and code examples

`irs/form990-list` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Fform990-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Bulk collection of grants paid by private foundations (form 990PF) or public charities (form 990, Schedule I) for one batch; page with `cursor` until `next_cursor` is null, then move to the next batch.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fform990-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fform990-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/form990-list", "batch": "2026_TEOS_XML_04A"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/form990-list', {'batch': '2026_TEOS_XML_04A'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/form990-list", {
  "batch": "2026_TEOS_XML_04A"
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
	result, err := c.Run(ctx, "irs/form990-list", sandbase.Params{
		"batch": "2026_TEOS_XML_04A",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/form990-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `form` | string |  | Filter by form family (OBJECT_ID digits 9-13). 990PF carries Part XV grants; 990 may carry Schedule I.  |
| `batch` | string | yes | Batch id from form990_status, e.g. `2026_TEOS_XML_04A` or `download990xml_2020_1`. Pattern: ^[A-Za-z0-9_-]{6,64}$.  |
| `limit` | number |  | Filings per page; each costs one Range request.  |
| `cursor` | string |  | Opaque `next_cursor` from the previous page; pins the batch publication (ETag) and the central-directory offset.  |

## Details

This API retrieves parsed IRS Form 990 filings contained within a specific monthly XML archive batch. It requires a valid batch identifier and optional pagination cursors or form family filters to return structured grant and organization details per filing.

### Use cases

- Harvesting foundation grant awards and recipient details reported on Form 990-PF Part XV.
- Collecting charitable contribution and grant schedules from public charity Form 990 Schedule I filings.
- Sequentially exporting all parsed tax-exempt organization filings published within a specific monthly batch.
- Monitoring changes in tax-exempt entities' reported addresses and EIN metadata across discrete filing batches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/form990-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"batch": "2026_TEOS_XML_04A"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `batch` | string | Yes | Batch id from form990_status, e.g. `2026_TEOS_XML_04A` or `download990xml_2020_1`. Pattern: ^[A-Za-z0-9_-]{6,64}$. |
| `cursor` | string | No | Opaque `next_cursor` from the previous page; pins the batch publication (ETag) and the central-directory offset. |
| `form` | string | No | Filter by form family (OBJECT_ID digits 9-13). 990PF carries Part XV grants; 990 may carry Schedule I. |
| `limit` | number | No | Filings per page; each costs one Range request. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "batch": "2026_TEOS_XML_04A",
  "count": 20,
  "entries_before": 0,
  "entries_scanned": 20,
  "etag": "f9cd5ee-6523f68a27ee8",
  "form": "ALL",
  "last_modified": "2026-05-20T13:02:32Z",
  "member_count": 47627,
  "next_cursor": "{\"v\":1,\"b\":\"2026_TEOS_XML_04A\",\"p\":\"2026_TEOS_XML_04A@f9cd5ee-6523f68a27ee8\",\"o\":1500,\"n\":20,\"f\":\"ALL\"}",
  "publication_id": "2026_TEOS_XML_04A@f9cd5ee-6523f68a27ee8",
  "records": [
    {
      "application_info": null,
      "batch": "2026_TEOS_XML_04A",
      "form": "990T",
      "funder": {
        "address": {
          "city": "Albuquerque",
          "country": "US",
          "line1": "3701 CONDERSHIRE DR SW",
          "line2": null,
          "postal_code": "87121",
          "state": "NM"
        },
        "ein": "272517121",
        "name": "Healing Addiction in Our Community- HAC",
        "state": "NM"
      },
      "grants_paid": [],
      "member_name": "202600869339300000_public.xml",
      "object_id": "202600869339300000",
      "pf": null,
      "publication_id": "2026_TEOS_XML_04A@f9cd5ee-6523f68a27ee8",
      "retrieved_at": "2026-12-28T06:58:02Z",
      "return_ts": "2026-03-26T06:55:31-04:00",
      "return_type": "990T",
      "return_version": "2024v5.1",
      "schedule_i": null,
      "source_record_id": "202600869339300000",
      "source_url": "https://apps.irs.gov/pub/epostcard/990/xml/2026/2026_TEOS_XML_04A.zip#202600869339300000_public.xml",
      "tax_period_begin": "2024-07-01",
      "tax_period_end": "2025-06-30",
      "tax_year": "2024",
      "total_grants_paid": null,
      "year": 2026,
      "zip_url": "https://apps.irs.gov/pub/epostcard/990/xml/2026/2026_TEOS_XML_04A.zip"
    }
  ],
  "retrieved_at": "2026-12-28T06:58:03Z",
  "size_bytes": 261936622,
  "skipped": [],
  "year": 2026,
  "zip64": false,
  "zip_url": "https://apps.irs.gov/pub/epostcard/990/xml/2026/2026_TEOS_XML_04A.zip"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `batch` | The batch identifier string corresponding to the archive being processed. |
| `etag` | The HTTP entity tag pinning the exact archive publication version. |
| `next_cursor` | An opaque JSON-encoded string used to request the next page of filings, or null when complete. |
| `member_count` | The total number of individual XML filing documents stored in the target batch archive. |
| `records[].object_id` | The IRS unique submission identifier string for the filing. |
| `records[].form` | The filing form type, such as 990, 990PF, or 990T. |
| `records[].funder.ein` | The 9-digit Employer Identification Number of the reporting tax-exempt organization. |
| `records[].funder.name` | The legal name of the organization filing the return. |
| `records[].tax_period_end` | The end date of the filing organization's tax accounting period in YYYY-MM-DD format. |
| `records[].source_url` | The direct URL to the source XML filing within the IRS bulk archive zip file. |

### Notes

- Obtain valid `batch` identifiers by querying [irs/form990-status](form990-status.md).
- Pagination relies on passing `next_cursor` into subsequent requests; if the batch archive changes upstream during pagination, the request returns an upstream publication error.
- Filings can be scoped to specific form types like private foundation returns (`990PF`) using the `form` parameter.
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/form990-list.json`](../../../catalog/models/irs/form990-list.json) · Store page: https://www.sandbase.ai/model/irs/form990-list
