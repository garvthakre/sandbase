# T.C. Resmî Gazete (resmigazete.gov.tr) Get Issue by Date API: pricing, parameters and code examples

`resmigazete-gov-tr/get-issue-by-date` · data API · T.C. Resmî Gazete (resmigazete.gov.tr) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/t-c-resm-gazete-resmigazete-gov-tr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=resmigazete-gov-tr%2Fget-issue-by-date#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving the table of contents and document links for a specific Resmî Gazete publication date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=resmigazete-gov-tr%2Fget-issue-by-date#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=resmigazete-gov-tr%2Fget-issue-by-date#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "resmigazete-gov-tr/get-issue-by-date", "date": "2026-12-16"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('resmigazete-gov-tr/get-issue-by-date', {'date': '2026-12-16'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("resmigazete-gov-tr/get-issue-by-date", {
  "date": "2026-12-16"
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
	result, err := c.Run(ctx, "resmigazete-gov-tr/get-issue-by-date", sandbase.Params{
		"date": "2026-12-16",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/resmigazete-gov-tr/get-issue-by-date` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string | yes | Publication date in YYYY-MM-DD format (e.g. '2026-12-16'). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `mukerrer` | number |  | Optional supplementary (mükerrer) issue number (e.g. 1).  |

## Details

This API retrieves the table of contents and publication entries for a specific issue of the Turkish Official Gazette (T.C. Resmî Gazete) by date. It requires a publication date in YYYY-MM-DD format and accepts an optional supplementary (mükerrer) issue number. The response contains document links, official sections, issue metadata, and direct URLs to the underlying HTML and PDF files.

### Use cases

- Locating specific presidential decrees or ministerial regulations published on a known calendar date.
- Downloading complete daily gazette PDF bundles for legal compliance archiving.
- Checking whether supplementary (mükerrer) editions were published on a given day.
- Tracking section-level legislative updates across tax, commerce, and regulatory categories over historical dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/resmigazete-gov-tr/get-issue-by-date" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-12-16"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | Yes | Publication date in YYYY-MM-DD format (e.g. '2026-12-16'). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `mukerrer` | number | No | Optional supplementary (mükerrer) issue number (e.g. 1). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2026-12-16",
  "header_text": null,
  "issue_number": null,
  "items": [
    {
      "document_type": "pdf",
      "section": "CUMHURBAŞKANI KARARI",
      "title": "Bazı Mallara Uygulanan Özel Tüketim Vergisi Tutarlarının Yeniden Belirlenmesi Hakkında Karar (Karar Sayısı: 12131)",
      "url": "https://www.resmigazete.gov.tr/eskiler/2026/12/20261216-1.pdf"
    }
  ],
  "mukerrer": null,
  "pdf_url": "https://www.resmigazete.gov.tr/eskiler/2026/12/20261216.pdf",
  "source_url": "https://www.resmigazete.gov.tr/fihrist?tarih=2026-12-16",
  "total_count": 17
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date` | The publication date of the retrieved gazette issue in YYYY-MM-DD format. |
| `items` | List of individual legal acts, announcements, and notices published in this issue. |
| `items[].document_type` | File format of the published document, such as 'pdf' or 'html'. |
| `items[].section` | The gazette section header classifying the publication, such as 'CUMHURBAŞKANI KARARI' or 'YÖNETMELİKLER'. |
| `items[].title` | Full official title and reference number of the regulation, decree, or announcement. |
| `items[].url` | Direct URL to access the individual article or document on resmigazete.gov.tr. |
| `mukerrer` | The supplementary issue number, or null if the response represents the primary daily issue. |
| `pdf_url` | Direct URL to download the consolidated full-issue PDF for the specified date. |
| `source_url` | Web page URL of the index listing on the official gazette website. |
| `total_count` | Total number of published items cataloged in the issue. |

### Notes

- The 'date' parameter must strictly match the YYYY-MM-DD regex pattern ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.
- Set the optional 'mukerrer' parameter to an integer (e.g., 1) to query supplementary editions released on the same calendar day.
- Metadata fields such as 'header_text' and 'issue_number' return null if not indexed for that issue.
- To fetch the most recent publication without providing a date, use [resmigazete-gov-tr/get-latest-issue](get-latest-issue.md).
- Data comes from T.C. Resmî Gazete (resmigazete.gov.tr) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/resmigazete-gov-tr/get-issue-by-date.json`](../../../catalog/models/resmigazete-gov-tr/get-issue-by-date.json) · Store page: https://www.sandbase.ai/model/resmigazete-gov-tr/get-issue-by-date
