# Federal Register Public Inspection Current API: pricing, parameters and code examples

`federalregister/public-inspection-current` · data API · Federal Register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalregister%2Fpublic-inspection-current#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Seeing tomorrow's rules and notices before they are published.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fpublic-inspection-current#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fpublic-inspection-current#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalregister/public-inspection-current"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalregister/public-inspection-current', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalregister/public-inspection-current", {});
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
	result, err := c.Run(ctx, "federalregister/public-inspection-current", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalregister/public-inspection-current` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string |  | Case-insensitive substring of the title or subjects.  |
| `limit` | number |  | Maximum documents returned after filtering (default 100).  |
| `types` | array |  | Keep only these document types.  |
| `agencies` | array |  | Keep only documents from these agency slugs.  |
| `filing_type` | string |  | Regular (next issue) or special filings.  |

## Details

This API returns U.S. Federal Register documents currently on public inspection that have been filed with the Office of the Federal Register but not yet published. Users can request the entire active public inspection list or filter results by agency slugs, document type, filing type, or title search terms.

### Use cases

- Monitor upcoming federal rules and notices before they appear in tomorrow's official Federal Register publication.
- Track emergency or expedited special filings from specific regulatory agencies such as the FAA.
- Download raw preview text and PDF drafts of pending agency rules prior to final release.
- Track public inspection page view counts and upcoming publication dates for scheduled notices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalregister/public-inspection-current" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agencies` | array<string> | No | Keep only documents from these agency slugs. |
| `filing_type` | string | No | Regular (next issue) or special filings. |
| `limit` | number | No | Maximum documents returned after filtering (default 100). |
| `term` | string | No | Case-insensitive substring of the title or subjects. |
| `types` | array<string> | No | Keep only these document types. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 138,
  "matched": 138,
  "observed_at_ms": 1798437652370,
  "regular_filings_updated_at": "2026-12-23T08:45:00.000-05:00",
  "results": [
    {
      "agencies": [
        {
          "id": 159,
          "name": "Federal Aviation Administration",
          "parent_id": 492,
          "raw_name": "Federal Aviation Administration",
          "slug": "federal-aviation-administration",
          "url": "https://www.federalregister.gov/agencies/federal-aviation-administration"
        }
      ],
      "agency_letters": [],
      "docket_numbers": [],
      "document_number": "2026-26198",
      "editorial_note": null,
      "filed_at": "2026-12-22T11:15:00.000-05:00",
      "filing_type": "special",
      "html_url": "https://www.federalregister.gov/public-inspection/2026-26198/airworthiness-directives-airbus-helicopters",
      "last_public_inspection_issue": "2026-12-23",
      "num_pages": 12,
      "page_views": {
        "count": 54,
        "last_updated": "2026-12-28 00:15:22 -0500"
      },
      "pdf_file_size": 116693,
      "pdf_updated_at": "2026-12-22T11:15:09.000-05:00",
      "pdf_url": "https://public-inspection.federalregister.gov/2026-26198.pdf",
      "publication_date": "2026-12-28",
      "raw_text_url": "https://www.federalregister.gov/public-inspection/raw_text/202/626/198.txt",
      "subject_1": "Airworthiness Directives:",
      "subject_2": "Airbus Helicopters",
      "subject_3": null,
      "title": "Airworthiness Directives: Airbus Helicopters",
      "type": "Rule"
    }
  ],
  "returned": 100,
  "source_url": "https://www.federalregister.gov/api/v1/public-inspection-documents/current.json",
  "special_filings_updated_at": "2026-12-23T11:15:00.000-05:00"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of documents currently available on public inspection before optional filtering. |
| `matched` | Total number of public inspection documents matching the request filters. |
| `regular_filings_updated_at` | ISO 8601 timestamp with timezone indicating when regular filings were last updated. |
| `results[].document_number` | Unique identifying document number assigned to the filing, formatted as year and sequential digits. |
| `results[].filing_type` | Classification of the filing schedule, such as 'regular' or 'special'. |
| `results[].filed_at` | ISO 8601 timestamp with timezone recording when the document was filed on public inspection. |
| `results[].publication_date` | Scheduled calendar publication date in YYYY-MM-DD format. |
| `results[].pdf_url` | Direct URL to download the official PDF draft of the public inspection document. |
| `results[].agencies[].slug` | URL-friendly string identifier for the issuing agency, usable in agency filter parameters. |
| `results[].page_views.count` | Number of times the public inspection document page has been viewed. |

### Notes

- The `limit` parameter defines the maximum number of filtered documents to return, with a default of 100.
- The `agencies` parameter expects agency slug strings, which can be retrieved using [federalregister/agencies](agencies.md).
- To inspect a single entry by its document number once identified, query [federalregister/get-public-inspection-document](get-public-inspection-document.md).
- Data comes from Federal Register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalregister/public-inspection-current.json`](../../../catalog/models/federalregister/public-inspection-current.json) · Store page: https://www.sandbase.ai/model/federalregister/public-inspection-current
