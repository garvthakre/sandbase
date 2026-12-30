# Federal Student Aid List Data Center Reports API: pricing, parameters and code examples

`studentaid/list-data-center-reports` · data API · Federal Student Aid · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-student-aid.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=studentaid%2Flist-data-center-reports#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding direct download links (.xls, .xlsx, .csv, .pdf) for FSA public datasets under studentaid.gov/data-center.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=studentaid%2Flist-data-center-reports#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=studentaid%2Flist-data-center-reports#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "studentaid/list-data-center-reports"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('studentaid/list-data-center-reports', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("studentaid/list-data-center-reports", {});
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
	result, err := c.Run(ctx, "studentaid/list-data-center-reports", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/studentaid/list-data-center-reports` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum report files to return (1-100).  |
| `query` | string |  | Optional keyword filter across report title, section, and URL.  |
| `section` | string |  | Data Center subpage path (e.g. student/portfolio, student/title-iv, student/application-volume, student/default).  |
| `file_type` | string |  | Optional file extension filter.  |

## Details

This API lists downloadable report files and spreadsheets published across the Federal Student Aid Data Center. It returns direct download links, report titles, file formats, and section categories based on optional filters for subpage path, file type, search query, and result limit.

### Use cases

- Retrieving direct download links for historical federal student loan portfolio spreadsheets.
- Tracking Title IV aid distribution reports by filtering for specific academic years or quarters.
- Locating FAFSA application volume and school-level submission data files in bulk.
- Monitoring cohort default rate data releases and downloading accompanying PDF summaries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/studentaid/list-data-center-reports" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file_type` | string | No | Optional file extension filter. |
| `limit` | number | No | Maximum report files to return (1-100). |
| `query` | string | No | Optional keyword filter across report title, section, and URL. |
| `section` | string | No | Data Center subpage path (e.g. student/portfolio, student/title-iv, student/application-volume, student/default). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "file_type": "xls",
      "section": "2026",
      "title": "September 2026",
      "url": "https://studentaid.gov/sites/default/files/fsawg/datacenter/library/servicer-portfolio-by-loan-status093026.xls"
    }
  ],
  "page_title": "Federal Student Loan Portfolio",
  "page_url": "https://studentaid.gov/data-center/student/portfolio",
  "total": 25
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of report files matching the specified query and section parameters. |
| `items[].file_type` | File extension of the downloadable asset, such as xls, xlsx, csv, or pdf. |
| `items[].section` | Heading or chronological group under which the report is cataloged on the source page. |
| `items[].title` | Display title or reporting period label for the document. |
| `items[].url` | Full HTTPS download link to the file on studentaid.gov. |
| `page_title` | Title of the Data Center subpage queried. |
| `page_url` | Source URL of the Data Center subpage corresponding to the queried section. |
| `total` | Number of report files returned in the response array. |

### Notes

- The limit parameter accepts an integer between 1 and 100 to cap the number of returned files.
- The section parameter filters by Data Center subpages, such as student/portfolio, student/title-iv, student/application-volume, or student/default.
- To retrieve general informational web content rather than Data Center report files, use [studentaid/get-page](get-page.md) or search general text via [studentaid/search-pages](search-pages.md).
- Data comes from Federal Student Aid and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/studentaid/list-data-center-reports.json`](../../../catalog/models/studentaid/list-data-center-reports.json) · Store page: https://www.sandbase.ai/model/studentaid/list-data-center-reports
