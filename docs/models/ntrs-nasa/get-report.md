# NASA Technical Reports Server Document Metadata API: pricing, parameters and code examples

`ntrs-nasa/get-report` · data API · NASA Technical Reports Server · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-technical-reports-server.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ntrs-nasa%2Fget-report#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Citing a NASA report, getting its PDF link, or checking whether its full text is public before get_report_text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ntrs-nasa%2Fget-report#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ntrs-nasa%2Fget-report#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ntrs-nasa/get-report", "id": "19830007081"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ntrs-nasa/get-report', {'id': '19830007081'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ntrs-nasa/get-report", {
  "id": "19830007081"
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
	result, err := c.Run(ctx, "ntrs-nasa/get-report", sandbase.Params{
		"id": "19830007081",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ntrs-nasa/get-report` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | NTRS citation id (digits), such as 19830007081, as a string or a number.  |
| `url` | string |  | An https://ntrs.nasa.gov/citations/<id> or /api/citations/<id> URL.  |

## Details

This endpoint returns detailed metadata and document links for a single NASA Technical Reports Server (NTRS) record. Requests require either an NTRS citation ID or a direct citation URL. The response provides citation data such as title, abstract, publication details, and direct links to hosted PDFs and text extracts.

### Use cases

- Fetch direct download URLs for a technical report's PDF document.
- Verify whether a report's text is public before requesting plain text via ntrs-nasa/get-report-text.
- Extract citation metadata, including title, abstract, and publication date, for academic bibliographies.
- Identify parent conference proceedings and related publications associated with an individual paper.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ntrs-nasa/get-report" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "19830007081"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | NTRS citation id (digits), such as 19830007081, as a string or a number. |
| `url` | string | No | An https://ntrs.nasa.gov/citations/<id> or /api/citations/<id> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "Automation of lunar mining and manufacturing facility maintenance and repair is addressed. Designing the factory as an automated, multiproduct, remotely cont...",
  "authors": [],
  "center": {
    "code": "CDMS",
    "name": "Legacy CDMS"
  },
  "copyright": "GOV_PUBLIC_USE_PERMITTED",
  "distribution_date": "2016-06-06",
  "doi": null,
  "downloads": [
    {
      "fulltext_url": "https://ntrs.nasa.gov/api/citations/19830007081/downloads/19830007081.txt",
      "mimetype": "application/pdf",
      "name": "19830007081.pdf",
      "original_url": "https://ntrs.nasa.gov/api/citations/19830007081/downloads/19830007081.pdf",
      "pdf_url": "https://ntrs.nasa.gov/api/citations/19830007081/downloads/19830007081.pdf",
      "type": "STI"
    }
  ],
  "fulltext_permitted": true,
  "funding_numbers": [],
  "has_fulltext": true,
  "id": "19830007081",
  "keywords": [],
  "meetings": [],
  "modified": "2025-08-31T18:39:21.7150190+00:00",
  "observed_at_ms": 1798442894051,
  "pdf_url": "https://ntrs.nasa.gov/api/citations/19830007081/downloads/19830007081.pdf",
  "publication": {
    "date": "1982-11-01",
    "issn": null,
    "issue": null,
    "name": "Advan. Automation for Space Missions",
    "publisher": null,
    "url": null,
    "volume": null
  },
  "published": "1982-11-01",
  "related": [
    {
      "id": "19830007077",
      "relation": "ANALYTIC_PRIMARY",
      "report_type": "CONFERENCE_PROCEEDINGS",
      "title": "Advanced Automation for Space Missions"
    }
  ],
  "report_numbers": [],
  "report_type": "CONFERENCE_PAPER",
  "report_type_label": "Conference Paper",
  "source_url": "https://ntrs.nasa.gov/api/citations/19830007081",
  "subjects": [
    "Spacecraft Instrumentation"
  ],
  "title": "Replicating systems concepts: Self-replicating lunar factory and demonstration",
  "url": "https://ntrs.nasa.gov/citations/19830007081"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric NTRS citation identifier as a string. |
| `title` | The title of the report or publication. |
| `abstract` | A summary description of the document's content. |
| `published` | The primary publication date in YYYY-MM-DD format. |
| `pdf_url` | The direct URL to download the report's primary PDF file. |
| `has_fulltext` | Boolean flag indicating whether machine-readable full text exists for this citation. |
| `fulltext_permitted` | Boolean flag indicating whether access to the document's full text is publicly allowed. |
| `copyright` | The copyright and usage determination code, such as GOV_PUBLIC_USE_PERMITTED. |
| `downloads[].fulltext_url` | URL pointing to the extracted plain-text file for the document. |
| `related[].id` | Citation ID of a linked record, such as the parent conference proceedings. |

### Notes

- You can identify citation IDs by first querying [ntrs-nasa/search-reports](search-reports.md).
- Provide either an `id` value (e.g., "19830007081") or a full `url` pointing to an NTRS citation path.
- Inspect `has_fulltext` and `fulltext_permitted` to verify whether you can retrieve document text with [ntrs-nasa/get-report-text](get-report-text.md).
- Data comes from NASA Technical Reports Server and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ntrs-nasa/get-report.json`](../../../catalog/models/ntrs-nasa/get-report.json) · Store page: https://www.sandbase.ai/model/ntrs-nasa/get-report
