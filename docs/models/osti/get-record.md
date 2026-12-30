# OSTI.GOV Research Records API Get Record API: pricing, parameters and code examples

`osti/get-record` · data API · OSTI.GOV Research Records API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/osti-gov-research-records-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=osti%2Fget-record#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching detailed bibliographic metadata, abstract, authors, DOI, subjects, and links for a known OSTI ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=osti%2Fget-record#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=osti%2Fget-record#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "osti/get-record", "osti_id": "1800000"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('osti/get-record', {'osti_id': '1800000'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("osti/get-record", {
  "osti_id": "1800000"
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
	result, err := c.Run(ctx, "osti/get-record", sandbase.Params{
		"osti_id": "1800000",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/osti/get-record` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `osti_id` | string | yes | Numeric OSTI identifier (e.g. 1800000). Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves full bibliographic metadata, abstracts, and access links for a single OSTI.GOV research document. It requires a numeric OSTI identifier as the primary input parameter. The output provides publication attributes including DOIs, author affiliations, subjects, and funding agencies.

### Use cases

- Fetching the complete abstract and subject classifications for an item discovered in a catalog search.
- Resolving direct full-text and citation URLs using a known OSTI record identifier.
- Extracting author names, ORCIDs, and affiliated research organizations for citation indexing.
- Verifying Department of Energy funding and sponsoring agency details for a specific publication.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/osti/get-record" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"osti_id": "1800000"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `osti_id` | string | Yes | Numeric OSTI identifier (e.g. 1800000). Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    "Ma, Meng K. [Princeton Univ., NJ (United States); OSTI] (ORCID:0000000208128055)"
  ],
  "citation_url": "https://www.osti.gov/biblio/1800000",
  "description": "A sufficiently large perpendicular magnetic field quenches the kinetic (Fermi) energy of an interacting two-dimensional (2D) system of fermions, making them ...",
  "doi": "10.1103/physrevlett.125.036601",
  "entry_date": "2023-07-03T22:09:30Z",
  "fulltext_url": "https://www.osti.gov/servlets/purl/1800000",
  "journal_name": "Physical Review Letters",
  "language": "English",
  "osti_id": "1800000",
  "product_type": "Journal Article",
  "publication_date": "2020-07-14T00:00:00Z",
  "publisher": "American Physical Society (APS)",
  "report_number": null,
  "research_orgs": [
    "Princeton Univ., NJ (United States)"
  ],
  "source_url": "https://www.osti.gov/api/v1/records/1800000",
  "sponsor_orgs": [
    "Gordon and Betty Moore Foundation"
  ],
  "subjects": [
    "75 CONDENSED MATTER PHYSICS, SUPERCONDUCTIVITY AND SUPERFLUIDITY"
  ],
  "title": "Thermal and Quantum Melting Phase Diagrams for a Magnetic-Field-Induced Wigner Solid"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `osti_id` | The unique numeric identifier assigned to the research record by OSTI. |
| `title` | The full title of the publication or research report. |
| `authors[]` | Author names, typically followed by institution affiliation and ORCID identifier in brackets or parentheses. |
| `description` | The abstract or text summary describing the research. |
| `doi` | The Digital Object Identifier assigned to the published work. |
| `publication_date` | The date the document was published, formatted as an ISO 8601 UTC timestamp. |
| `fulltext_url` | Direct URL to access or download the full text of the document. |
| `sponsor_orgs[]` | Names of funding agencies and organizations that supported the research. |

### Notes

- The osti_id parameter accepts a numeric string between 1 and 12 digits matching the pattern ^[0-9]{1,12}$.
- To look up records using keywords, author names, or dates instead of an identifier, use [osti/search-records](search-records.md).
- Fields without applicable information, such as report_number, return null.
- Data comes from OSTI.GOV Research Records API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/osti/get-record.json`](../../../catalog/models/osti/get-record.json) · Store page: https://www.sandbase.ai/model/osti/get-record
