# Regulations.gov Dockets API: pricing, parameters and code examples

`regulations/dockets` · data API · Regulations.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/regulations-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=regulations%2Fdockets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find the docket id for a rulemaking when you only know words from its title or the agency.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fdockets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fdockets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "regulations/dockets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('regulations/dockets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("regulations/dockets", {});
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
	result, err := c.Run(ctx, "regulations/dockets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/regulations/dockets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number. Regulations.gov serves at most 40 pages per filter set; narrow the filters (dates) to reach deeper records.  |
| `sort` | string |  | `-lastModifiedDate` (newest first, default) or `lastModifiedDate`.  |
| `agency_id` | string |  | Agency acronym as regulations.gov uses it (`EPA`, `FDA`, `DOT`); see `agencies`. Pattern: ^[A-Za-z0-9-]{1,20}$.  |
| `page_size` | number |  | Records per page, 5-250 (regulations.gov refuses fewer than 5 and more than 250).  |
| `docket_type` | string |  | Docket type.  |
| `search_term` | string |  | Full-text search over docket titles and ids.  |
| `last_modified_from` | string |  | Only dockets modified at or after this UTC instant, `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}( [0-9]{2}:[0-9]{2}:[0-9]{2})?$.  |

## Details

This API searches federal agency dockets on Regulations.gov and returns paginated summary records matching the criteria. It accepts optional filter parameters including free-text keywords, agency acronyms, docket types, modification timestamps, and page specifications.

### Use cases

- Find the docket ID for a specific agency rulemaking when you only have words from its title.
- Track recently updated dockets for a specific agency like the EPA or FDA using modification date filters.
- Identify all active rulemaking initiatives published across agencies over a specified time window.
- Retrieve high-level docket counts grouped by agency to analyze regulatory volume.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/regulations/dockets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_id` | string | No | Agency acronym as regulations.gov uses it (`EPA`, `FDA`, `DOT`); see `agencies`. Pattern: ^[A-Za-z0-9-]{1,20}$. |
| `docket_type` | string | No | Docket type. |
| `last_modified_from` | string | No | Only dockets modified at or after this UTC instant, `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}( [0-9]{2}:[0-9]{2}:[0-9]{2})?$. |
| `page` | number | No | 1-based page number. Regulations.gov serves at most 40 pages per filter set; narrow the filters (dates) to reach deeper records. |
| `page_size` | number | No | Records per page, 5-250 (regulations.gov refuses fewer than 5 and more than 250). |
| `search_term` | string | No | Full-text search over docket titles and ids. |
| `sort` | string | No | `-lastModifiedDate` (newest first, default) or `lastModifiedDate`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_counts": [
    {
      "agency_id": "FDA",
      "count": 66352
    }
  ],
  "dockets": [
    {
      "agency_id": "FAA",
      "docket_id": "FAA-2025-0425",
      "docket_type": "Nonrulemaking",
      "last_modified_date": "2026-12-28T15:44:53Z",
      "object_id": "0b00006486999883",
      "title": "Deadeye Drone Services LLC - Exemption/Rulemaking",
      "url": "https://www.regulations.gov/docket/FAA-2025-0425"
    }
  ],
  "has_next": true,
  "next_page": 2,
  "observed_at_ms": 1798473453794,
  "page": 1,
  "page_size": 25,
  "source_url": "https://api.regulations.gov/v4/dockets?sort=-lastModifiedDate&page%5Bsize%5D=25&page%5Bnumber%5D=1",
  "total_count": 282677,
  "total_pages": 40
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dockets[].docket_id` | Unique regulatory docket identifier, such as 'FAA-2025-0425'. |
| `dockets[].title` | Official title or subject description of the docket. |
| `dockets[].agency_id` | Standard acronym for the managing federal agency, such as 'FAA' or 'DOJ'. |
| `dockets[].docket_type` | Classification of the docket, such as 'Rulemaking' or 'Nonrulemaking'. |
| `dockets[].last_modified_date` | Timestamp of the most recent docket modification in ISO 8601 UTC format. |
| `dockets[].url` | Direct URL to view the docket on the public Regulations.gov website. |
| `agency_counts[].count` | Total number of matching dockets associated with the specified agency. |
| `page` | 1-based current page number returned in the response. |
| `total_count` | Total number of dockets matching the search parameters across all pages. |
| `has_next` | Boolean indicator showing whether another page of results exists. |

### Notes

- The page size must be an integer between 5 and 250 records, defaulting to 25.
- Results are capped at 40 pages per filter set; use `last_modified_from` or narrower search terms to access older or deeper records.
- The `last_modified_from` filter accepts UTC timestamps formatted as `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`.
- To retrieve individual docket metadata or agency acronym lists, query [regulations/docket](docket.md) or [regulations/agencies](agencies.md).
- Data comes from Regulations.gov and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/regulations/dockets.json`](../../../catalog/models/regulations/dockets.json) · Store page: https://www.sandbase.ai/model/regulations/dockets
