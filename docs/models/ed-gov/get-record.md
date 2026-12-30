# ERIC (US Department of Education) Get Record API: pricing, parameters and code examples

`ed-gov/get-record` · data API · ERIC (US Department of Education) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eric-us-department-of-education.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ed-gov%2Fget-record#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Fetching full metadata, abstract, authors, subjects, and publication details for a known ERIC document ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ed-gov%2Fget-record#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ed-gov%2Fget-record#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ed-gov/get-record", "id": "EJ632998"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ed-gov/get-record', {'id': 'EJ632998'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ed-gov/get-record", {
  "id": "EJ632998"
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
	result, err := c.Run(ctx, "ed-gov/get-record", sandbase.Params{
		"id": "EJ632998",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ed-gov/get-record` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | ERIC accession number (e.g. EJ632998, ED300667) or eric.ed.gov/?id=... URL.  |

## Details

This API retrieves a complete bibliographic record from the Education Resources Information Center (ERIC) database using a unique accession number or record URL. It returns publication metadata including authors, abstract descriptions, subject descriptors, publication year, and peer-review status.

### Use cases

- Retrieve full abstracts and metadata for known academic papers using their ERIC document ID.
- Verify whether a specific educational report or article is classified as peer-reviewed.
- Extract indexed ERIC subject headings to categorize educational literature.
- Fetch canonical eric.ed.gov URLs and publication dates for citation building.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ed-gov/get-record" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "EJ632998"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | ERIC accession number (e.g. EJ632998, ED300667) or eric.ed.gov/?id=... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    "Bawden, David"
  ],
  "description": "Examines the concepts of information literacy and digital literacy through a literature survey and analysis. Highlights include skills-based literacy, includ...",
  "full_text_url": null,
  "id": "EJ632998",
  "isbns": [],
  "issns": [
    "ISSN-0022-0418"
  ],
  "languages": [
    "English"
  ],
  "peer_reviewed": true,
  "publication_types": [
    "Information Analyses"
  ],
  "publication_year": 2001,
  "publisher": null,
  "source": null,
  "source_url": "https://api.ies.ed.gov/eric/?search=id%3AEJ632998&format=json",
  "subjects": [
    "Computer Literacy"
  ],
  "title": "Information and Digital Literacies: A Review of Concepts.",
  "url": "https://eric.ed.gov/?id=EJ632998"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique ERIC accession number for the record, beginning with an identifier like ED or EJ. |
| `title` | The title of the published document or journal article. |
| `description` | The complete abstract or summary text for the record. |
| `authors[]` | Name of an author attributed to the publication. |
| `publication_year` | Four-digit calendar year in which the document was published. |
| `peer_reviewed` | Boolean flag indicating whether the publication was peer-reviewed. |
| `subjects[]` | Controlled vocabulary subject descriptor assigned to index the document. |
| `publication_types[]` | Categorization of the document type, such as 'Journal Articles' or 'Information Analyses'. |
| `url` | Canonical web URL pointing to the record on eric.ed.gov. |

### Notes

- The `id` parameter accepts either an ERIC accession number (such as EJ632998 or ED300667) or a complete eric.ed.gov URL containing the ID query parameter.
- Fields such as `full_text_url`, `publisher`, and `source` return `null` if not provided in the original index data.
- To discover accession numbers by keyword or author query, use [ed-gov/search-records](search-records.md).
- Data comes from ERIC (US Department of Education) and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ed-gov/get-record.json`](../../../catalog/models/ed-gov/get-record.json) · Store page: https://www.sandbase.ai/model/ed-gov/get-record
