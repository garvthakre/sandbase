# HAL Open Archive Document Metadata API: pricing, parameters and code examples

`hal-science/get-document` · data API · HAL Open Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hal-open-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hal-science%2Fget-document#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when you have a HAL identifier (such as hal-03950000) or a hal.science document URL and need its complete metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hal-science%2Fget-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hal-science%2Fget-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hal-science/get-document", "hal_id": "hal-03950000"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hal-science/get-document', {'hal_id': 'hal-03950000'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hal-science/get-document", {
  "hal_id": "hal-03950000"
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
	result, err := c.Run(ctx, "hal-science/get-document", sandbase.Params{
		"hal_id": "hal-03950000",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hal-science/get-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `hal_id` | string | yes | HAL document identifier (e.g. hal-03950000, hal-03950000v1, tel-01234567) or hal.science URL.  |

## Details

This API retrieves complete bibliographic metadata for a single document stored in the HAL Open Archive. It accepts either a HAL identifier or a complete hal.science publication URL. Returned records include the title, abstract, authors, classification codes, publication dates, and direct links to files.

### Use cases

- Retrieve the direct PDF download link for an open-access research paper using its HAL ID.
- Extract publication metadata such as authors, DOI, and journal title to populate reference management systems.
- Verify the open-access status and submission date of an academic paper for compliance reporting.
- Fetch abstracts and keywords from a hal.science URL to index or categorize research outputs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hal-science/get-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"hal_id": "hal-03950000"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `hal_id` | string | Yes | HAL document identifier (e.g. hal-03950000, hal-03950000v1, tel-01234567) or hal.science URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract_text": "Artificial Intelligence (AI) and Machine learning (ML) represents an important evolution in computer science and data processing systems which can be used in...",
  "affiliations": [],
  "authors": [
    "Mohsen Soori"
  ],
  "doc_type": "ART",
  "docid": "3950000",
  "doi": "10.1016/j.smse.2023.100009",
  "domains": [
    "0.spi"
  ],
  "hal_id": "hal-03950000",
  "journal_title": "Sustainable Manufacturing and Service Economics",
  "keywords": [
    "Machine learning Artificial intelligence CNC machine tools"
  ],
  "languages": [
    "en"
  ],
  "open_access": true,
  "pdf_url": "https://hal.science/hal-03950000/document",
  "publication_date": "2023-01",
  "submitted_date": "2023-01-21 05:24:28",
  "subtitle": null,
  "title": "Machine learning and artificial intelligence in CNC machine tools, A review",
  "uri": "https://hal.science/hal-03950000v1",
  "version": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hal_id` | The unique HAL document identifier (e.g., hal-03950000). |
| `title` | The primary title of the document. |
| `abstract_text` | The full text abstract or summary of the document. |
| `authors[]` | Full name of a contributing author. |
| `doc_type` | The document type classification code, such as 'ART' for journal article. |
| `doi` | Digital Object Identifier assigned to the published document. |
| `open_access` | Boolean indicating whether the document is available via open access. |
| `pdf_url` | Direct URL to access and download the document PDF. |
| `publication_date` | Date of publication formatted as YYYY-MM or YYYY. |
| `submitted_date` | Timestamp indicating when the document was submitted to HAL, in YYYY-MM-DD HH:MM:SS format. |

### Notes

- The hal_id parameter accepts base identifiers (e.g., hal-03950000), versioned IDs (e.g., hal-03950000v1), thesis identifiers (e.g., tel-01234567), or full hal.science document URLs.
- Optional attributes like subtitle and affiliations may return null or empty lists if not provided during submission.
- To find HAL identifiers by title, author, or keyword before fetching full metadata, use [hal-science/search-documents](search-documents.md).
- Data comes from HAL Open Archive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hal-science/get-document.json`](../../../catalog/models/hal-science/get-document.json) · Store page: https://www.sandbase.ai/model/hal-science/get-document
