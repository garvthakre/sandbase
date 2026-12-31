# FCC EDOCS Search API: pricing, parameters and code examples

`fcc/edocs-search` · data API · FCC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fcc%2Fedocs-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Commission orders, public notices and news releases about a docket or by number; follow `documents[].slug` into `edocs_document`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fedocs-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fedocs-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fcc/edocs-search", "docket": "17-108"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fcc/edocs-search', {'docket': '17-108'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fcc/edocs-search", {
  "docket": "17-108"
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
	result, err := c.Run(ctx, "fcc/edocs-search", sandbase.Params{
		"docket": "17-108",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fcc/edocs-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page; pass `next_page` from the previous result.  |
| `title` | string |  | Words that must appear in the document title.  |
| `docket` | string |  | Docket / RM number, e.g. `17-108`. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{1,19}$.  |
| `da_number` | string |  | DA number without the prefix, e.g. `25-613` for DA-25-613. Pattern: ^[0-9]{1,2}-[0-9]{1,5}$.  |
| `fcc_number` | string |  | FCC number without the prefix, e.g. `26-62` for FCC-26-62. Pattern: ^[0-9]{1,2}-[0-9]{1,5}$.  |

## Details

The FCC Edocs Search API searches the Federal Communications Commission's EDOCS index for orders, notices, and news releases. It accepts query filters including docket numbers, DA or FCC document numbers, title keywords, and page offsets. Each result returns document metadata, official citations, publication dates, and download links for attached PDF, Word, and text files.

### Use cases

- Find all Commission orders and public notices associated with a specific docket number.
- Retrieve document text and attachment links using a known DA or FCC document number.
- Search for official FCC releases containing specific keywords in their titles.
- Collect document slugs to fetch full document records through the companion document endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fcc/edocs-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"docket": "17-108"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `da_number` | string | No | DA number without the prefix, e.g. `25-613` for DA-25-613. Pattern: ^[0-9]{1,2}-[0-9]{1,5}$. |
| `docket` | string | No | Docket / RM number, e.g. `17-108`. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{1,19}$. |
| `fcc_number` | string | No | FCC number without the prefix, e.g. `26-62` for FCC-26-62. Pattern: ^[0-9]{1,2}-[0-9]{1,5}$. |
| `page` | number | No | Zero-based page; pass `next_page` from the previous result. |
| `title` | string | No | Words that must appear in the document title. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "documents": [
    {
      "adopted_date": "2025-07-11T12:00:00Z",
      "attachments": [
        {
          "filename": "DA-25-613A1.docx",
          "format": "docx",
          "url": "https://docs.fcc.gov/public/attachments/DA-25-613A1.docx"
        }
      ],
      "bureaus": [
        "Wireline Competition"
      ],
      "comment_date": null,
      "da_fcc_number": "DA-25-613",
      "description": "The Wireline Competition Bureau removes certain provisions from Parts 8, 20, and 51 of the Commission's rules after regulatory review revealed the provisions...",
      "docket": "25-133",
      "document_type": "Order",
      "effective_date": null,
      "fcc_record_citation": "40 FCC Rcd 4914 (6)",
      "federal_register_citations": [
        {
          "href": "https://www.gpo.gov/fdsys/pkg/FR-2025-08-08/xml/FR-2025-08-08.xml",
          "text": "90 FR 38406 (08/08/2025)"
        }
      ],
      "file_number": null,
      "full_title": "Delete, Delete, Delete; Safeguarding and Securing the Open Internet; Restoring Internet Freedom; Implementation of the Local Competition Provisions in the Te...",
      "issue_date": null,
      "listed_date": "Friday, July 11, 2025",
      "released_date": "2025-07-11T12:00:00Z",
      "reply_comment_date": null,
      "report_number": null,
      "slug": "wcb-deletes-obsolete-rules-parts-8-20-and-51",
      "title": "WCB Deletes Obsolete Rules in Parts 8, 20, and 51",
      "url": "https://www.fcc.gov/document/wcb-deletes-obsolete-rules-parts-8-20-and-51"
    }
  ],
  "next_page": 1,
  "observed_at_ms": 1798476830151,
  "page": 0,
  "query_url": "https://www.fcc.gov/edocs/search-results?t=advanced&dockets=17-108&fccda=all&page=0",
  "showing_from": 1,
  "showing_to": 10,
  "total": 29
}
```

### Response fields

| Field | Meaning |
|---|---|
| `documents[].slug` | The unique identifier slug for the document page on fcc.gov. |
| `documents[].da_fcc_number` | The document identifier issued by the FCC, such as DA-25-613 or FCC-26-62. |
| `documents[].document_type` | The classification of the publication, such as Order or Public Notice. |
| `documents[].released_date` | The official release timestamp formatted as an ISO 8601 UTC string. |
| `documents[].attachments[].url` | Direct download link to an attached file on docs.fcc.gov. |
| `documents[].attachments[].format` | The file extension and format of the attachment, such as pdf, docx, or txt. |
| `documents[].fcc_record_citation` | The official citation string referencing the volume and page in the FCC Record. |
| `total` | The total count of documents matching the search parameters across all pages. |
| `next_page` | The zero-based page index to pass into subsequent requests to fetch the next set of results. |

### Notes

- Omit the letter prefixes when searching by `da_number` (use `25-613` rather than `DA-25-613`) and `fcc_number` (use `26-62` rather than `FCC-26-62`).
- Results return up to 10 documents per page; pass the integer from `next_page` into `page` to paginate through the full result set.
- Pass `documents[].slug` to [fcc/edocs-document](edocs-document.md) to retrieve full metadata and details for a specific document.
- Data comes from FCC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fcc/edocs-search.json`](../../../catalog/models/fcc/edocs-search.json) · Store page: https://www.sandbase.ai/model/fcc/edocs-search
