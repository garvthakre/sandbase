# HKEXnews List IPO Applications API: pricing, parameters and code examples

`hkexnews-hk/list-ipo-applications` · data API · HKEXnews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hkexnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hkexnews-hk%2Flist-ipo-applications#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who has applied to list on HKEX, and where their application proof or PHIP documents are.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Flist-ipo-applications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Flist-ipo-applications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hkexnews-hk/list-ipo-applications"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hkexnews-hk/list-ipo-applications', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hkexnews-hk/list-ipo-applications", {});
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
	result, err := c.Run(ctx, "hkexnews-hk/list-ipo-applications", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hkexnews-hk/list-ipo-applications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Calendar year for status=year (the site posts 2013 onwards).  |
| `board` | string |  | sehk (Main Board, default) or gem.  |
| `limit` | number |  | Applicants per call; default 25.  |
| `query` | string |  | Case-insensitive substring the applicant name must contain.  |
| `offset` | number |  | Skip this many matching applicants; default 0.  |
| `status` | string |  | Feed: active_ap (default; active application proofs), active_phip, inactive, listed, returned, or year (needs `year`).  |
| `language` | string |  | en (default) or zh (Traditional Chinese).  |

## Details

This API lists new listing and initial public offering (IPO) applications published on HKEXnews for either the Main Board or GEM. It provides applicant identities, initial filing dates, warning statement links, and URLs for application proofs, PHIPs, and OC announcements. Queries can be filtered by board, status category, calendar year, or applicant name with pagination support.

### Use cases

- Monitor newly submitted IPO application proofs and regulatory warning statements on the HKEX Main Board.
- Retrieve post hearing information packs (PHIP) and related announcement PDFs for active listing candidates.
- Track historical IPO application outcomes by filtering for listed, inactive, or returned submissions.
- Audit annual HKEX listing application volumes by querying historical status feeds by calendar year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hkexnews-hk/list-ipo-applications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board` | string | No | sehk (Main Board, default) or gem. |
| `language` | string | No | en (default) or zh (Traditional Chinese). |
| `limit` | number | No | Applicants per call; default 25. |
| `offset` | number | No | Skip this many matching applicants; default 0. |
| `query` | string | No | Case-insensitive substring the applicant name must contain. |
| `status` | string | No | Feed: active_ap (default; active application proofs), active_phip, inactive, listed, returned, or year (needs `year`). |
| `year` | number | No | Calendar year for status=year (the site posts 2013 onwards). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applicants": [
    {
      "applicant_id": 107796,
      "documents": [
        {
          "date": "2025-10-17",
          "kind": null,
          "label": "OC Announcement - Appointment",
          "secondary_label": null,
          "secondary_url": null,
          "url": "https://www1.hkexnews.hk/app/sehk/2025/107796/documents/sehk25101701883.pdf"
        }
      ],
      "has_phip": false,
      "name": "SIMCo Infrastructure Private Credit OFC",
      "phip_documents": [],
      "posting_date": "Oct 17, 2025",
      "status_code": "A",
      "submitted_on": "2025-10-17",
      "warning_statement_url": "https://www1.hkexnews.hk/app/sehk/2025/107796/documents/warn25101701815.pdf"
    }
  ],
  "board": "sehk",
  "count": 25,
  "generated_at_ms": 1798473610001,
  "language": "en",
  "next_offset": 25,
  "observed_at_ms": 1798474726471,
  "offset": 0,
  "query": null,
  "source_url": "https://www1.hkexnews.hk/ncms/json/eds/appactive_app_sehk_e.json",
  "status": "active_ap",
  "total": 295,
  "updated_on": "2026-12-24",
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `applicants[].applicant_id` | The unique numerical identifier assigned to the applicant on HKEXnews. |
| `applicants[].name` | The legal name of the entity applying for listing. |
| `applicants[].submitted_on` | The date when the initial listing application was submitted, formatted as YYYY-MM-DD. |
| `applicants[].status_code` | The internal single-letter status code representing the state of the application, such as 'A'. |
| `applicants[].warning_statement_url` | The direct URL to the PDF version of the applicant's official warning statement. |
| `applicants[].documents[].url` | The direct URL to the filing document PDF, such as an application proof or OC appointment announcement. |
| `applicants[].documents[].kind` | The category of the document, such as 'Application Proof (1st submission)', or null for general announcements. |
| `applicants[].has_phip` | A boolean indicating whether a Post Hearing Information Pack (PHIP) has been published for this applicant. |
| `next_offset` | The offset integer to pass in the next request to retrieve the subsequent page of applicants. |
| `total` | The total number of applicants matching the selected board, status, and query filters. |

### Notes

- Pagination is controlled using the `limit` (default 25) and `offset` (default 0) parameters, with `next_offset` provided in the response when additional records exist.
- When setting `status` to `year`, the `year` parameter is required and accepts calendar years from 2013 onward.
- To inspect or download specific filing PDFs retrieved in document URLs, use [hkexnews-hk/get-document](get-document.md).
- Data comes from HKEXnews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hkexnews-hk/list-ipo-applications.json`](../../../catalog/models/hkexnews-hk/list-ipo-applications.json) · Store page: https://www.sandbase.ai/model/hkexnews-hk/list-ipo-applications
