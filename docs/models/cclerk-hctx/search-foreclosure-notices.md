# Harris County Clerk records search Foreclosure Notices API: pricing, parameters and code examples

`cclerk-hctx/search-foreclosure-notices` · data API · Harris County Clerk records search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/harris-county-clerk-records-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cclerk-hctx%2Fsearch-foreclosure-notices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need the list of trustee sale notices for a Harris County sale month (first Tuesday sales) or the notices filed in a month.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cclerk-hctx%2Fsearch-foreclosure-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cclerk-hctx%2Fsearch-foreclosure-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cclerk-hctx/search-foreclosure-notices", "year": 2026}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cclerk-hctx/search-foreclosure-notices', {'year': 2026})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cclerk-hctx/search-foreclosure-notices", {
  "year": 2026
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
	result, err := c.Run(ctx, "cclerk-hctx/search-foreclosure-notices", sandbase.Params{
		"year": 2026,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cclerk-hctx/search-foreclosure-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Site page (38 rows each).  |
| `year` | number | yes | Sale or file year as offered by the site's year list (2013 to next year).  |
| `month` | number |  | Month; omit for the whole year.  |
| `date_type` | string |  | Which date the year/month applies to.  |

## Details

This API retrieves foreclosure and trustee sale notices filed with the Harris County Clerk. It accepts a target year, an optional month, and a date filter type indicating whether the search targets the notice file date or the scheduled sale date. Results include metadata such as document identifiers, page counts, filing dates, and direct links to notice PDFs.

### Use cases

- Compile a schedule of upcoming first-Tuesday trustee auction sales for a given month in Harris County.
- Track new foreclosure notices officially recorded by the county clerk during a specific calendar period.
- Extract direct links to public trustee sale notice PDF documents for offline archiving or document review.
- Monitor monthly foreclosure filing volume and trend patterns across the county.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cclerk-hctx/search-foreclosure-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date_type": "sale_date", "month": 10, "year": 2026}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_type` | string | No | Which date the year/month applies to. |
| `month` | number | No | Month; omit for the whole year. |
| `page` | number | No | Site page (38 rows each). |
| `year` | number | Yes | Sale or file year as offered by the site's year list (2013 to next year). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 38,
  "date_type": "sale_date",
  "month": 10,
  "next_page": 2,
  "notices": [
    {
      "document_id": "FRCL-2025-4592",
      "file_date": "06/12/2025",
      "file_date_iso": "2025-06-12",
      "page_count": 1,
      "pdf_url": "https://www.cclerk.hctx.net/Applications/WebSearch/ViewECdocs.aspx?ID=bWXqGXasMeuE7YZXR3B2NTMpaBXnukMxGqAWQp70aL+oDRj10jLLyE+Ky7sCl8+rromhDoMwLmTJx6brECXf8++...",
      "sale_date": "10/06/2026",
      "sale_date_iso": "2026-10-06"
    }
  ],
  "observed_at_ms": 1798476789264,
  "page": 1,
  "page_size": 38,
  "postings_through": "12/23/2026",
  "source": "https://www.cclerk.hctx.net/Applications/WebSearch/FRCL_R.aspx",
  "total_pages": 25,
  "total_rows": 927,
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of notice records returned in the current response page. |
| `date_type` | The date field used to filter the search, such as 'sale_date'. |
| `next_page` | The page number for the next set of results, or null if on the last page. |
| `notices[].document_id` | The Harris County Clerk identifier for the foreclosure notice in the format FRCL-YYYY-NNNN. |
| `notices[].file_date_iso` | The date the notice was recorded with the clerk, in YYYY-MM-DD format. |
| `notices[].page_count` | The total number of pages in the recorded notice document. |
| `notices[].pdf_url` | A direct URL to view or download the recorded notice PDF document. |
| `notices[].sale_date_iso` | The scheduled date for the trustee sale, in YYYY-MM-DD format. |
| `total_pages` | The total number of paginated pages available for the specified query. |
| `total_rows` | The total count of foreclosure notices matching the query criteria. |

### Notes

- Results return up to 38 items per page; advance through results by incrementing the `page` parameter according to `next_page`.
- Omit the `month` parameter to retrieve all notices filed or scheduled across the entire selected `year`.
- To look up details for a specific notice document ID, use [cclerk-hctx/get-foreclosure-notice](get-foreclosure-notice.md).
- Data comes from Harris County Clerk records search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cclerk-hctx/search-foreclosure-notices.json`](../../../catalog/models/cclerk-hctx/search-foreclosure-notices.json) · Store page: https://www.sandbase.ai/model/cclerk-hctx/search-foreclosure-notices
