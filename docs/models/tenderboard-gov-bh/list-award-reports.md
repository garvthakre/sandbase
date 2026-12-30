# Bahrain Tender Board List Award Reports API: pricing, parameters and code examples

`tenderboard-gov-bh/list-award-reports` · data API · Bahrain Tender Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bahrain-tender-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderboard-gov-bh%2Flist-award-reports#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To locate the award report covering a tender's award month (for T78717(20) that is the April 2025 report).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Flist-award-reports#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Flist-award-reports#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderboard-gov-bh/list-award-reports"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderboard-gov-bh/list-award-reports', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderboard-gov-bh/list-award-reports", {});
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
	result, err := c.Run(ctx, "tenderboard-gov-bh/list-award-reports", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderboard-gov-bh/list-award-reports` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Keep only reports whose title names this year.  |

## Details

This API lists monthly Awarded Tenders Report PDF documents published by the Bahrain Tender Board from January 2016 onward. It returns metadata including report titles, reporting months, file sizes, and direct links to the PDFs. An optional year parameter allows users to filter results by a specific calendar year.

### Use cases

- Locate the official award report PDF for a tender whose award month is known.
- Track monthly publications of government contract awards and decision amounts.
- Download historical award report files for a specific calendar year.
- Monitor newly posted PDF links to update local archives of public procurement outcomes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderboard-gov-bh/list-award-reports" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `year` | number | No | Keep only reports whose title names this year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 131,
  "observed_at_ms": 1798441873589,
  "reports": [
    {
      "file_size_bytes": 717619,
      "file_size_text": "700.8 KB",
      "index": 1,
      "month": "2026-10",
      "pdf_url": "https://www.tenderboard.gov.bh/MediaHandler/ImageHandler/Pdf/Awarded/Awarded%20Tenders%20Oct%202026.pdf",
      "title": "Awarded Tenders Report - October 2026"
    }
  ],
  "source_url": "https://www.tenderboard.gov.bh/Tenders/AwardedTenders/",
  "total_count": 131,
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of award report items returned in this response. |
| `total_count` | The total number of award reports matching the query criteria. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the report listing was retrieved. |
| `source_url` | The web page URL on the Bahrain Tender Board portal from which the list was collected. |
| `year` | The year filter applied to the request, or null if all available years are returned. |
| `reports[].index` | The sequential 1-based order index of the report within the returned list. |
| `reports[].month` | The month covered by the report, formatted as YYYY-MM. |
| `reports[].title` | The official document title of the monthly awarded tenders report. |
| `reports[].pdf_url` | The direct public URL to download the award report PDF file. |
| `reports[].file_size_bytes` | The file size of the PDF document expressed in bytes. |

### Notes

- The API provides links to the PDF files but does not parse or extract the text and tables inside them.
- Set the optional `year` parameter as a numeric value (e.g., 2025) to restrict the list to reports naming that year.
- To inspect specific tender details before reviewing award decisions, use [tenderboard-gov-bh/get-tender](get-tender.md).
- Data comes from Bahrain Tender Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderboard-gov-bh/list-award-reports.json`](../../../catalog/models/tenderboard-gov-bh/list-award-reports.json) · Store page: https://www.sandbase.ai/model/tenderboard-gov-bh/list-award-reports
