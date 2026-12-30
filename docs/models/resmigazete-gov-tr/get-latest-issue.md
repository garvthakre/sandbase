# T.C. Resmî Gazete (resmigazete.gov.tr) Get Latest Issue API: pricing, parameters and code examples

`resmigazete-gov-tr/get-latest-issue` · data API · T.C. Resmî Gazete (resmigazete.gov.tr) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/t-c-resm-gazete-resmigazete-gov-tr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=resmigazete-gov-tr%2Fget-latest-issue#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring today's Turkish Official Gazette publications and regulatory changes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=resmigazete-gov-tr%2Fget-latest-issue#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=resmigazete-gov-tr%2Fget-latest-issue#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "resmigazete-gov-tr/get-latest-issue"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('resmigazete-gov-tr/get-latest-issue', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("resmigazete-gov-tr/get-latest-issue", {});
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
	result, err := c.Run(ctx, "resmigazete-gov-tr/get-latest-issue", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/resmigazete-gov-tr/get-latest-issue` with the body above minus `model`.

## Details

This endpoint returns the latest published issue of Turkey's Official Gazette (Resmî Gazete), including its issue number, publication date text, and direct download links. It delivers a categorized list of newly promulgated laws, regulations, and announcements without requiring any input parameters.

### Use cases

- Tracking new Turkish laws, presidential decrees, and ministerial regulations published daily.
- Downloading the full PDF edition of today's Official Gazette for institutional recordkeeping.
- Triggering automated compliance notifications when new regulatory entries are detected.
- Extracting document URLs to retrieve full legislative text for legal analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/resmigazete-gov-tr/get-latest-issue" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "header_text": "28 Aralık 2026 Tarihli ve 33474 Sayılı Resmî Gazete",
  "issue_number": "33474",
  "items": [
    {
      "document_type": "html",
      "section": "YÖNETMELİKLER",
      "title": "Ankara Hacı Bayram Veli Üniversitesi Yapay Zeka Hukuku Uygulama ve Araştırma Merkezi Yönetmeliği",
      "url": "https://www.resmigazete.gov.tr/eskiler/2026/12/20261228-1.htm"
    }
  ],
  "pdf_url": "https://www.resmigazete.gov.tr/eskiler/2026/12/20261228.pdf",
  "source_url": "https://www.resmigazete.gov.tr/",
  "total_count": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `header_text` | Full publication header string indicating the release date and issue number in Turkish. |
| `issue_number` | Official Gazette issue identifier represented as a numeric string. |
| `pdf_url` | Direct URL to download the entire issue as a single PDF file. |
| `source_url` | Web page URL of the Official Gazette issue on the primary government portal. |
| `total_count` | Total count of individual document items published within this issue. |
| `items[].section` | Category or section under which the document is published, such as regulations or decisions. |
| `items[].title` | Official title or heading of the published regulation, decree, or announcement. |
| `items[].url` | Direct URL pointing to the web page containing the specific document text. |
| `items[].document_type` | File or media type indicator of the linked document, such as html. |

### Notes

- This endpoint takes an empty JSON object as the request payload and requires no query parameters.
- To look up historical Gazettes for a specific day rather than the current release, use [resmigazete-gov-tr/get-issue-by-date](get-issue-by-date.md).
- Individual publication URLs from the items list can be fetched and parsed using [resmigazete-gov-tr/get-document](get-document.md).
- Data comes from T.C. Resmî Gazete (resmigazete.gov.tr) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/resmigazete-gov-tr/get-latest-issue.json`](../../../catalog/models/resmigazete-gov-tr/get-latest-issue.json) · Store page: https://www.sandbase.ai/model/resmigazete-gov-tr/get-latest-issue
