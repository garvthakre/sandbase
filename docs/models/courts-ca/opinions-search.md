# California Courts Opinions Search API: pricing, parameters and code examples

`courts-ca/opinions-search` · data API · California Courts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-courts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=courts-ca%2Fopinions-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To list recent opinions or to locate one by case number (the case-number filter returns the row with its filing date, which opinion needs).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fopinions-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fopinions-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "courts-ca/opinions-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('courts-ca/opinions-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("courts-ca/opinions-search", {});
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
	result, err := c.Run(ctx, "courts-ca/opinions-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/courts-ca/opinions-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `court` | string |  | Restrict to one court (the site's Source filter). Omit for all courts.  |
| `title` | string |  | Title words filter (party names).  |
| `published` | boolean |  | true: published/citable list; false: unpublished/non-citable list.  |
| `case_number` | string |  | Case number filter, e.g. `S126387` or `A174838`.  |
| `items_per_page` | number |  | Items per page.  |

## Details

Returns slip opinions filed by the California Supreme Court and Courts of Appeal within the last 120 days. The endpoint accepts optional filters for case number, court, title keywords, publication status, and pagination controls.

### Use cases

- Locate a recent slip opinion's filing date and direct PDF download link by case number.
- Monitor newly filed published opinions from the California Supreme Court.
- Search for recent appellate decisions involving specific party names.
- Retrieve the formats URL needed to fetch full opinion content using courts-ca/opinion.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/courts-ca/opinions-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_number` | string | No | Case number filter, e.g. `S126387` or `A174838`. |
| `court` | string | No | Restrict to one court (the site's Source filter). Omit for all courts. |
| `items_per_page` | number | No | Items per page. |
| `page` | number | No | Page. |
| `published` | boolean | No | true: published/citable list; false: unpublished/non-citable list. |
| `title` | string | No | Title words filter (party names). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "case_number": null,
  "court": null,
  "items_per_page": 50,
  "last_page": 5,
  "next_page": 1,
  "observed_at_ms": 1798473696583,
  "opinions": [
    {
      "case_details_url": "https://appellatecases.courtinfo.ca.gov/search/searchResults.cfm?dist=0&search=number&useSession=0&query_caseNumber=S291235",
      "case_number": "S291235",
      "citings_archive_url": null,
      "court": "Supreme Court",
      "filing_date": "2026-12-24",
      "formats_url": "https://courts.ca.gov/opinion/published/2026-12-24/s291235",
      "pdf_url": "https://www.courts.ca.gov/opinions/documents/S291235.PDF",
      "published": true,
      "title": "P. v. Luu 12/24/26 SC"
    }
  ],
  "page": 0,
  "published": true,
  "range_end": 50,
  "range_start": 1,
  "title": null,
  "total": 279,
  "url": "https://courts.ca.gov/opinions/publishedcitable-opinions?field_opinion_source_target_id=All&field_case_number_plain_value=&title=&items_per_page=50&page=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of opinions matching the filter criteria within the 120-day window. |
| `page` | Current zero-based page index. |
| `last_page` | Zero-based index of the final available page. |
| `opinions[].case_number` | Appellate or Supreme Court case identifier, such as S291235 or B336278. |
| `opinions[].court` | Name of the issuing court, such as Supreme Court or 2nd District Court of Appeal. |
| `opinions[].filing_date` | Date the opinion was filed, in YYYY-MM-DD format. |
| `opinions[].title` | Caption and case title as listed on the court docket. |
| `opinions[].pdf_url` | Direct URL to download the slip opinion PDF document. |
| `opinions[].formats_url` | Webpage URL listing available formats for the opinion, used as input for [courts-ca/opinion](opinion.md). |
| `opinions[].case_details_url` | URL to the case details search result on appellatecases.courtinfo.ca.gov. |

### Notes

- Only opinions filed within the last 120 days are indexed; queries for older cases return a total of 0.
- Pagination uses a zero-based index for `page`, and `items_per_page` accepts values such as 50, 100, or 200.
- Set `published` to true for citable opinions or false for non-citable unpublished opinions.
- The `formats_url` and `filing_date` values can be passed to [courts-ca/opinion](opinion.md) to retrieve specific opinion text and formats.
- Data comes from California Courts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/courts-ca/opinions-search.json`](../../../catalog/models/courts-ca/opinions-search.json) · Store page: https://www.sandbase.ai/model/courts-ca/opinions-search
