# FAA public records Airworthiness Directive Search API: pricing, parameters and code examples

`faa/airworthiness-directive-search` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Fairworthiness-directive-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the ADs and related documents for an aircraft make or model, a part or a topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fairworthiness-directive-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fairworthiness-directive-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/airworthiness-directive-search", "query": "SR22"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/airworthiness-directive-search', {'query': 'SR22'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/airworthiness-directive-search", {
  "query": "SR22"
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
	result, err := c.Run(ctx, "faa/airworthiness-directive-search", sandbase.Params{
		"query": "SR22",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/airworthiness-directive-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rows` | number |  | Rows.  |
| `query` | string | yes | Search text, e.g. `SR22` or `Cirrus Design Corporation`.  |
| `offset` | number |  | Zero-based offset of the first result; the continuation cursor is the next offset.  |
| `status` | string |  | Restrict to documents with this DRS status.  |

## Details

This API performs full-text search across the FAA Dynamic Regulatory System (DRS) for airworthiness directives, advisory circulars, and related regulatory records. It requires a text search query such as an aircraft make, model, or part number, with optional parameters to filter by document status and paginate results. Each response returns a page of matching documents with numbers, titles, publication and effective dates, and DRS identifiers.

### Use cases

- Checking for active airworthiness directives issued for a specific aircraft make or model prior to an inspection.
- Monitoring newly published regulatory updates and advisory circulars for a specific equipment manufacturer.
- Automating maintenance compliance audits by extracting AD numbers and effective dates across a fleet.
- Searching for Special Airworthiness Information Bulletins (SAIBs) covering specific airframe or avionics topics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/airworthiness-directive-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "SR22"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offset` | number | No | Zero-based offset of the first result; the continuation cursor is the next offset. |
| `query` | string | Yes | Search text, e.g. `SR22` or `Cirrus Design Corporation`. |
| `rows` | number | No | Rows. |
| `status` | string | No | Restrict to documents with this DRS status. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "document_types": [
    "ADFRAWD"
  ],
  "documents": [
    {
      "cfr_part_reference": "Part 39",
      "doc_unique_id": "4AD52854CD1EDE8A8625768C00590381.0001",
      "document_number": "2009-26-01",
      "document_type": "AD Final Rules",
      "effective_date": "2009-12-21",
      "has_attachment": false,
      "mime_type": "application/pdf",
      "office": null,
      "published_date": "2009-12-14",
      "source_url": "https://drs.faa.gov/browse/excelExternalWindow/4AD52854CD1EDE8A8625768C00590381.0001",
      "status": "Current",
      "teaser": "; Amendment 39-16136; AD 2009-26-01] RIN 2120-AA64 Airworthiness Directives; Cirrus Design Corporation Model SR22 Airplanes AGENCY: Federal Aviation Administ...",
      "title": "Airworthiness Directives; Cirrus Design Corporation Model SR22 Airplanes"
    }
  ],
  "next_offset": 25,
  "observed_at_ms": 1798441144034,
  "offset": 0,
  "query": "SR22",
  "rows": 25,
  "source_url": "https://drs.faa.gov/search?searchText=SR22",
  "status_filter": null,
  "total_hits": 66484
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_hits` | Total count of documents in the DRS that match the query and filter criteria. |
| `next_offset` | Zero-based index to pass as the offset parameter to retrieve the next page of results. |
| `documents[].doc_unique_id` | Unique DRS identifier for the document. |
| `documents[].document_number` | Official FAA document identifier, such as an AD or SAIB number. |
| `documents[].document_type` | Category of the regulatory record, such as "AD Final Rules". |
| `documents[].status` | Regulatory status of the document, such as "Current". |
| `documents[].effective_date` | Date when the directive or rule takes legal effect, in YYYY-MM-DD format. |
| `documents[].published_date` | Date the document was published by the FAA, in YYYY-MM-DD format. |
| `documents[].source_url` | URL to view the source document directly within the FAA Dynamic Regulatory System. |

### Notes

- Paginate through results by passing the returned `next_offset` value into the `offset` parameter on subsequent requests.
- Restrict results to legally in-force directives by setting the `status` parameter to `Current`.
- Use the returned `documents[].doc_unique_id` with [faa/airworthiness-directive](airworthiness-directive.md) to retrieve full document details.
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/airworthiness-directive-search.json`](../../../catalog/models/faa/airworthiness-directive-search.json) · Store page: https://www.sandbase.ai/model/faa/airworthiness-directive-search
