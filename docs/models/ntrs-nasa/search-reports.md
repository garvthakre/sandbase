# NASA Technical Reports Server Document Search API: pricing, parameters and code examples

`ntrs-nasa/search-reports` · data API · NASA Technical Reports Server · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-technical-reports-server.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ntrs-nasa%2Fsearch-reports#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding NASA engineering and science reports, technical memoranda, contractor reports or conference papers on a topic, by an author or from a center, or a report's id before get_report or get_report_text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ntrs-nasa%2Fsearch-reports#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ntrs-nasa%2Fsearch-reports#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ntrs-nasa/search-reports", "query": "self-replicating factory"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ntrs-nasa/search-reports', {'query': 'self-replicating factory'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ntrs-nasa/search-reports", {
  "query": "self-replicating factory"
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
	result, err := c.Run(ctx, "ntrs-nasa/search-reports", sandbase.Params{
		"query": "self-replicating factory",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ntrs-nasa/search-reports` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order by relevance, or by publication date.  |
| `limit` | number |  | Reports per page.  |
| `query` | string |  | Words matched against title, abstract and keywords, such as 'MMRTG power degradation'. Quote a phrase for an exact match.  |
| `author` | string |  | Author exactly as NTRS lists it, usually 'Last, First' ('Woerner, David') or 'Last, F.'; a loose name belongs in query.  |
| `center` | string |  | NASA center code: AFRC, ARC, CDMS (legacy records), GRC, GSFC, HQ, JPL, JSC, KSC, LaRC, MSFC, SSC, WFF or WSTF. Case-insensitive.  |
| `subject` | string |  | A full NTRS subject category, such as 'Spacecraft Propulsion And Power' or 'Lunar And Planetary Science And Exploration'; case is normalized.  |
| `report_type` | string |  | Only this report type.  |
| `continuation` | string |  | Cursor from a previous call's continuation.  |
| `has_fulltext` | boolean |  | Only citations whose document NTRS hosts.  |
| `published_to` | string |  | Latest publication date, YYYY-MM-DD or YYYY.  |
| `published_from` | string |  | Earliest publication date, YYYY-MM-DD or YYYY.  |

## Details

Searches the NASA Technical Reports Server (NTRS) and returns a list of matching scientific and engineering publications. It accepts full-text search keywords alongside filters for author names, NASA centers, publication dates, report types, and document availability. Each result includes document metadata, abstracts, author affiliations, and direct PDF download links when available.

### Use cases

- Find report IDs to look up complete citation records or extracted text in downstream endpoints.
- Search for aerospace research papers, technical memoranda, and contractor reports matching specific keyword phrases.
- List historical and recent publications originating from a specific NASA center such as JPL or Langley.
- Filter technical documents published within a target date range that have downloadable full-text PDFs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ntrs-nasa/search-reports" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "self-replicating factory"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author` | string | No | Author exactly as NTRS lists it, usually 'Last, First' ('Woerner, David') or 'Last, F.'; a loose name belongs in query. |
| `center` | string | No | NASA center code: AFRC, ARC, CDMS (legacy records), GRC, GSFC, HQ, JPL, JSC, KSC, LaRC, MSFC, SSC, WFF or WSTF. Case-insensitive. |
| `continuation` | string | No | Cursor from a previous call's continuation. |
| `has_fulltext` | boolean | No | Only citations whose document NTRS hosts. |
| `limit` | number | No | Reports per page. |
| `published_from` | string | No | Earliest publication date, YYYY-MM-DD or YYYY. |
| `published_to` | string | No | Latest publication date, YYYY-MM-DD or YYYY. |
| `query` | string | No | Words matched against title, abstract and keywords, such as 'MMRTG power degradation'. Quote a phrase for an exact match. |
| `report_type` | string | No | Only this report type. |
| `sort` | string | No | Order by relevance, or by publication date. |
| `subject` | string | No | A full NTRS subject category, such as 'Spacecraft Propulsion And Power' or 'Lunar And Planetary Science And Exploration'; case is normalized. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "observed_at_ms": 1798442894921,
  "offset": 0,
  "query": {
    "author": null,
    "center": null,
    "has_fulltext": false,
    "published_from": null,
    "published_to": null,
    "query": "self-replicating factory",
    "report_type": null,
    "sort": "relevance",
    "subject": null
  },
  "reports": [
    {
      "abstract": "Automation of lunar mining and manufacturing facility maintenance and repair is addressed. Designing the factory as an automated, multiproduct, remotely cont...",
      "authors": [],
      "center": {
        "code": "CDMS",
        "name": "Legacy CDMS"
      },
      "copyright": "GOV_PUBLIC_USE_PERMITTED",
      "doi": null,
      "fulltext_permitted": true,
      "has_fulltext": true,
      "id": "19830007081",
      "keywords": [],
      "pdf_url": "https://ntrs.nasa.gov/api/citations/19830007081/downloads/19830007081.pdf",
      "published": "1982-11-01",
      "report_numbers": [],
      "report_type": "CONFERENCE_PAPER",
      "report_type_label": "Conference Paper",
      "subjects": [
        "Spacecraft Instrumentation"
      ],
      "title": "Replicating systems concepts: Self-replicating lunar factory and demonstration",
      "url": "https://ntrs.nasa.gov/citations/19830007081"
    }
  ],
  "source_url": "https://ntrs.nasa.gov/api/citations/search?q=self-replicating+factory&page.size=10&page.from=0",
  "total": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of reports matching the query criteria across all pages. |
| `reports[].id` | Unique NTRS identifier for the report citation. |
| `reports[].title` | Title of the technical paper, presentation, or report. |
| `reports[].abstract` | Full text summary or abstract of the document. |
| `reports[].published` | Publication date formatted as YYYY-MM-DD. |
| `reports[].center.code` | NASA center code associated with the report, such as CDMS, JPL, or GRC. |
| `reports[].authors[].name` | Author name, typically formatted as Last, First. |
| `reports[].has_fulltext` | Boolean flag indicating whether NTRS hosts the document file. |
| `reports[].pdf_url` | Direct URL to download the report PDF, or null if full text is not hosted. |
| `reports[].report_numbers[]` | Official agency report identifiers and document tracking numbers. |

### Notes

- The `author` parameter requires exact NTRS formatting (usually 'Last, First'); use the general `query` field for partial or loose name searches.
- Date filters `published_from` and `published_to` accept either YYYY-MM-DD or four-digit YYYY strings.
- Page through results using `limit` and the `continuation` cursor returned by previous calls.
- Pass a document's `id` to [ntrs-nasa/get-report](get-report.md) for complete record details or [ntrs-nasa/get-report-text](get-report-text.md) to retrieve the document text.
- Data comes from NASA Technical Reports Server and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ntrs-nasa/search-reports.json`](../../../catalog/models/ntrs-nasa/search-reports.json) · Store page: https://www.sandbase.ai/model/ntrs-nasa/search-reports
