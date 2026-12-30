# FDA Records Drug Application Documents API: pricing, parameters and code examples

`fda/records-drug-application-documents` · data API · FDA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fda.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fda%2Frecords-drug-application-documents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull FDA regulatory documents, approval letters, and product labels across NDA, ANDA, or BLA submissions using a formatted drug application number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fda%2Frecords-drug-application-documents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fda%2Frecords-drug-application-documents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fda/records-drug-application-documents", "application_number": "NDA020702"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fda/records-drug-application-documents', {'application_number': 'NDA020702'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fda/records-drug-application-documents", {
  "application_number": "NDA020702"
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
	result, err := c.Run(ctx, "fda/records-drug-application-documents", sandbase.Params{
		"application_number": "NDA020702",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fda/records-drug-application-documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `application_number` | string | yes | Drugs@FDA application, e.g. NDA020702, ANDA076477 or BLA761069. No match is not_found. Pattern: ^(NDA\|ANDA\|BLA)[0-9]{6}$.  |

## Details

This API retrieves historical regulatory documents associated with a specific FDA drug application (NDA, ANDA, or BLA). It requires a formatted application number and returns a reverse-chronological list of documents including approval letters, labels, and medical reviews. Each entry provides metadata about the document and its associated submission.

### Use cases

- Locate the direct PDF link for a drug's most recently approved product labeling.
- Retrieve historical FDA approval and action letters for a specific new drug application.
- Access clinical review documents and summary reviews for regulatory due diligence.
- Track regulatory submission classes and document release dates across an application's lifecycle.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fda/records-drug-application-documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"application_number": "NDA020702"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `application_number` | string | Yes | Drugs@FDA application, e.g. NDA020702, ANDA076477 or BLA761069. No match is not_found. Pattern: ^(NDA/ANDA/BLA)[0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "application_number": "NDA020702",
  "brand_names": [
    "LIPITOR"
  ],
  "disclaimer": "Do not rely on openFDA to make decisions regarding medical care. While we make every effort to ensure that data is accurate, you should assume all results ar...",
  "documents": [
    {
      "date": "2024-04-03",
      "document_id": "78041",
      "submission_class": "Labeling",
      "submission_number": "81",
      "submission_status": "AP",
      "submission_status_date": "2024-04-02",
      "submission_type": "SUPPL",
      "title": null,
      "type": "Letter",
      "url": "https://www.accessdata.fda.gov/drugsatfda_docs/appletter/2024/020702Orig1s081ltr.pdf"
    }
  ],
  "documents_total": 90,
  "drugs_at_fda_url": "https://www.accessdata.fda.gov/scripts/cder/daf/index.cfm?event=overview.process&ApplNo=020702",
  "last_updated": "2026-12-11",
  "observed_at_ms": 1797196917632,
  "source_url": "https://api.fda.gov/drug/drugsfda.json?search=application_number%3A%22NDA020702%22&limit=1",
  "sponsor_name": "UPJOHN"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `application_number` | The regulatory application identifier, including the application type prefix (NDA, ANDA, or BLA) and a six-digit number. |
| `sponsor_name` | The name of the company or sponsor holding the application. |
| `documents_total` | The total count of regulatory documents returned for the specified application. |
| `documents[].document_id` | The internal Drugs@FDA numeric identifier for the specific document. |
| `documents[].date` | The document date in YYYY-MM-DD format. |
| `documents[].type` | The classification of the regulatory document, such as Letter or Label. |
| `documents[].url` | The direct web URL to view or download the document PDF. |
| `documents[].submission_type` | The type of regulatory submission associated with the document, such as SUPPL for a supplement. |
| `documents[].submission_status` | The status code of the submission, such as AP for approved. |
| `drugs_at_fda_url` | The direct URL to the official Drugs@FDA web page for this application. |

### Notes

- The application_number must match the regex pattern ^(NDA|ANDA|BLA)[0-9]{6}$; invalid formats or missing records result in a not_found error.
- The presence of documents does not verify that the drug is currently active, approved, or marketed in the United States.
- Application numbers can be sourced using [fda/records-orange-book](records-orange-book.md) or [fda/records-drug-applications](records-drug-applications.md).
- Data comes from FDA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fda/records-drug-application-documents.json`](../../../catalog/models/fda/records-drug-application-documents.json) · Store page: https://www.sandbase.ai/model/fda/records-drug-application-documents
