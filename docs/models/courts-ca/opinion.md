# California Courts Opinion API: pricing, parameters and code examples

`courts-ca/opinion` · data API · California Courts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-courts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=courts-ca%2Fopinion#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After opinions_search, to get the DOCX link and confirm the record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fopinion#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=courts-ca%2Fopinion#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "courts-ca/opinion", "case_number": "S291235"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('courts-ca/opinion', {'case_number': 'S291235'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("courts-ca/opinion", {
  "case_number": "S291235"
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
	result, err := c.Run(ctx, "courts-ca/opinion", sandbase.Params{
		"case_number": "S291235",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/courts-ca/opinion` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Filing date, YYYY-MM-DD. Required unless case_number is a URL. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `kind` | string |  | Kind.  |
| `case_number` | string | yes | Case number such as `S126387`, or a pasted https://courts.ca.gov/opinion/published/2026-08-27/s126387 URL (then kind and date are taken from it).  |

## Details

This API retrieves metadata and document download links for a specific California slip opinion. It accepts either a complete courts.ca.gov opinion URL or an individual case number paired with the filing date and publication status.

### Use cases

- Retrieve direct DOCX and PDF download links for an opinion found in search results.
- Verify whether a specific appellate ruling is certified for publication.
- Fetch direct links to appellate docket details on appellatecases.courtinfo.ca.gov.
- Extract standardized filing dates and court names for legal document management systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/courts-ca/opinion" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"case_number": "S291235", "date": "2026-12-24", "kind": "published"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_number` | string | Yes | Case number such as `S126387`, or a pasted https://courts.ca.gov/opinion/published/2026-08-27/s126387 URL (then kind and date are taken from it). |
| `date` | string | No | Filing date, YYYY-MM-DD. Required unless case_number is a URL. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `kind` | string | No | Kind. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "case_details_url": "https://appellatecases.courtinfo.ca.gov/search/searchResults.cfm?dist=0&search=number&useSession=0&query_caseNumber=S291235",
  "case_number": "S291235",
  "court": "Supreme Court",
  "docx_url": "https://www.courts.ca.gov/opinions/documents/S291235.DOCX",
  "filing_date": "2026-12-24",
  "kind": "published",
  "observed_at_ms": 1798476896398,
  "pdf_url": "https://www.courts.ca.gov/opinions/documents/S291235.PDF",
  "published": true,
  "title": "P. v. Luu 12/24/26 SC",
  "url": "https://courts.ca.gov/opinion/published/2026-12-24/s291235"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_details_url` | Direct URL to the case docket and history on appellatecases.courtinfo.ca.gov. |
| `case_number` | Court case identifier, such as S291235. |
| `court` | Name of the issuing court, such as Supreme Court or a specific appellate district. |
| `docx_url` | Direct download URL for the opinion in DOCX format. |
| `filing_date` | Filing date of the opinion in YYYY-MM-DD format. |
| `kind` | Publication classification string, typically published or unpublished. |
| `observed_at_ms` | Epoch timestamp in milliseconds indicating when the record was captured. |
| `pdf_url` | Direct download URL for the opinion in PDF format. |
| `published` | Boolean flag indicating true if the opinion is officially published. |
| `title` | Short title and citation string for the case as formatted by the court. |

### Notes

- You can supply the `formats_url` returned by [courts-ca/opinions-search](opinions-search.md) directly into `case_number`, which automatically extracts `kind` and `date`.
- When querying with an alphanumeric case number alone, both `date` (YYYY-MM-DD) and `kind` are required.
- Requests with invalid case numbers or mismatched filing dates result in a not_found response.
- Data comes from California Courts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/courts-ca/opinion.json`](../../../catalog/models/courts-ca/opinion.json) · Store page: https://www.sandbase.ai/model/courts-ca/opinion
