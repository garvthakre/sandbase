# IRS Forms Search API: pricing, parameters and code examples

`irs/forms-search` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Fforms-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the current or a prior-year PDF of a form, instruction or publication and when it was posted.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fforms-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fforms-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/forms-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/forms-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/forms-search", {});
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
	result, err := c.Run(ctx, "irs/forms-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/forms-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based; default 0.  |
| `order` | string |  | Default posted_date.  |
| `query` | string |  | Product number or title fragment (`1040`, `Schedule C`, `publication 17`). Empty lists everything.  |
| `cursor` | string |  | Continuation from a previous page; overrides `page`.  |
| `per_page` | number |  | Default 25.  |
| `descending` | boolean |  | Default: true for dates, false for product number and title.  |
| `prior_year` | boolean |  | Search the prior-year picklist instead; default false.  |

## Details

The IRS Forms Search API searches the IRS forms, instructions, and publications catalog for current and prior-year tax documents. It accepts optional filter parameters such as search queries, sorting preferences, pagination controls, and a toggle for prior-year records. The response returns matching document metadata along with direct URLs to the corresponding official PDF files.

### Use cases

- Locate and download the latest revision of a specific tax form or schedule by product number.
- Retrieve historical or prior-year instructions and publications for past tax audits or amendments.
- Monitor newly posted IRS tax forms and publication updates by sorting by posting date.
- Integrate an automated tax form lookup directly into accounting and tax preparation software.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/forms-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Continuation from a previous page; overrides `page`. |
| `descending` | boolean | No | Default: true for dates, false for product number and title. |
| `order` | string | No | Default posted_date. |
| `page` | number | No | 0-based; default 0. |
| `per_page` | number | No | Default 25. |
| `prior_year` | boolean | No | Search the prior-year picklist instead; default false. |
| `query` | string | No | Product number or title fragment (`1040`, `Schedule C`, `publication 17`). Empty lists everything. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "descending": true,
  "items": [
    {
      "file_name": "p596.pdf",
      "file_url": "https://www.irs.gov/pub/irs-pdf/p596.pdf",
      "posted_date": "2026-12-23",
      "product_number": "Publication 596",
      "revision": "2026",
      "title": "Earned Income Credit (EIC)"
    }
  ],
  "next_page": 1,
  "order": "posted_date",
  "page": 0,
  "per_page": 25,
  "prior_year": false,
  "query": "",
  "retrieved_at": "2026-12-28T06:58:06Z",
  "showing_from": 1,
  "showing_to": 25,
  "source_url": "https://www.irs.gov/forms-instructions-and-publications?find=&items_per_page=25&order=posted_date&sort=desc&page=0",
  "total": 3153
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].file_name` | The filename of the PDF on the IRS server, such as p596.pdf. |
| `items[].file_url` | The absolute URL pointing directly to the downloadable IRS PDF file. |
| `items[].posted_date` | The date the document was published by the IRS, formatted as YYYY-MM-DD. |
| `items[].product_number` | The official product identifier, including the document type and number like 'Publication 596' or 'Form 1120-S (Schedule K-2)'. |
| `items[].revision` | The revision year or revision month and year assigned to the document release. |
| `items[].title` | The official title or descriptive name of the form, instruction, or publication. |
| `next_page` | The index for the subsequent page of results, or null if no further pages exist. |
| `total` | The total number of documents matching the search criteria across all pages. |

### Notes

- Pagination uses 0-based page indexing with allowed per_page counts of 25, 50, 100, or 200, or you can provide cursor to override page navigation.
- Set prior_year to true to search historical form archives instead of the active picklist.
- For broader IRS website content beyond standard forms and publication picklists, use [irs/site-search](site-search.md).
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/forms-search.json`](../../../catalog/models/irs/forms-search.json) · Store page: https://www.sandbase.ai/model/irs/forms-search
