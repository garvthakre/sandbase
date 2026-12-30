# Federal Register Facet Counts API: pricing, parameters and code examples

`federalregister/facet-counts` · data API · Federal Register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalregister%2Ffacet-counts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Sizing a query before paging, splitting a large result set into date windows (the search caps at 50 pages) or seeing which agencies post on a subject.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Ffacet-counts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Ffacet-counts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalregister/facet-counts", "facet": "daily"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalregister/facet-counts', {'facet': 'daily'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalregister/facet-counts", {
  "facet": "daily"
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
	result, err := c.Run(ctx, "federalregister/facet-counts", sandbase.Params{
		"facet": "daily",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalregister/facet-counts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rin` | string |  | Regulation Identifier Number (e.g. `1653-AB01`). Pattern: ^[0-9]{4}-[A-Z0-9]{4}$.  |
| `term` | string |  | Full-text search term; the site's boolean grammar (`\|`, `-`, quotes) is passed through.  |
| `facet` | string | yes | Grouping. `daily`/`weekly` need a publication date window (`publication_date_from`/`_to`).  |
| `types` | array |  | RULE (final rule), PRORULE (proposed rule), NOTICE, PRESDOCU.  |
| `agencies` | array |  | Agency slugs (`federal-aviation-administration`); see `agencies`.  |
| `cfr_part` | string |  | CFR part or part range (`107`, `1-50`). Pattern: ^[0-9]+(-[0-9]+)?$.  |
| `sections` | array |  | federalregister.gov sections: business-and-industry, environment, health-and-public-welfare, money, science-and-technology, world.  |
| `cfr_title` | number |  | CFR title affected; required when `cfr_part` is set.  |
| `docket_id` | string |  | Agency docket number (e.g. `ICEB-2026-0100`).  |
| `presidents` | array |  | Signing president slugs (`donald-trump`, `joe-biden`, `barack-obama`, ...).  |
| `near_within` | number |  | Miles from `near_location` (default 25 on the site).  |
| `significant` | boolean |  | Deemed significant under EO 12866 (true) or not (false).  |
| `near_location` | string |  | Location search: ZIP code or `City, ST`.  |
| `effective_date_to` | string |  | Effective on or before (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `effective_date_from` | string |  | Effective on or after (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `publication_date_on` | string |  | Exact publication date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `publication_date_to` | string |  | Published on or before (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `publication_date_from` | string |  | Published on or after (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `publication_date_year` | number |  | Published in this year.  |
| `presidential_document_types` | array |  | Presidential document subtype; only meaningful with `types: ["PRESDOCU"]`.  |

## Details

The Federal Register Facet Counts API returns document counts grouped by categories such as agency, topic, section, document type, or time intervals. It requires a target `facet` parameter and accepts standard search filters like dates, keywords, CFR references, and agency slugs to define the document pool. Use it to analyze posting patterns or measure result set sizes before executing document queries.

### Use cases

- Check total matching records before paginating queries in the search API to avoid hitting the 50-page retrieval limit.
- Divide high-volume searches into balanced date windows using daily, weekly, or monthly document counts.
- Identify which federal agencies publish the most rules or notices on a specific topic or keyword.
- Track the volume of final rules, proposed rules, or presidential determinations issued over a calendar year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalregister/facet-counts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facet": "daily", "publication_date_year": 2026}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agencies` | array<string> | No | Agency slugs (`federal-aviation-administration`); see `agencies`. |
| `cfr_part` | string | No | CFR part or part range (`107`, `1-50`). Pattern: ^[0-9]+(-[0-9]+)?$. |
| `cfr_title` | number | No | CFR title affected; required when `cfr_part` is set. |
| `docket_id` | string | No | Agency docket number (e.g. `ICEB-2026-0100`). |
| `effective_date_from` | string | No | Effective on or after (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `effective_date_to` | string | No | Effective on or before (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `facet` | string | Yes | Grouping. `daily`/`weekly` need a publication date window (`publication_date_from`/`_to`). |
| `near_location` | string | No | Location search: ZIP code or `City, ST`. |
| `near_within` | number | No | Miles from `near_location` (default 25 on the site). |
| `presidential_document_types` | array<string> | No | Presidential document subtype; only meaningful with `types: ["PRESDOCU"]`. |
| `presidents` | array<string> | No | Signing president slugs (`donald-trump`, `joe-biden`, `barack-obama`, ...). |
| `publication_date_from` | string | No | Published on or after (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `publication_date_on` | string | No | Exact publication date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `publication_date_to` | string | No | Published on or before (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `publication_date_year` | number | No | Published in this year. |
| `rin` | string | No | Regulation Identifier Number (e.g. `1653-AB01`). Pattern: ^[0-9]{4}-[A-Z0-9]{4}$. |
| `sections` | array<string> | No | federalregister.gov sections: business-and-industry, environment, health-and-public-welfare, money, science-and-technology, world. |
| `significant` | boolean | No | Deemed significant under EO 12866 (true) or not (false). |
| `term` | string | No | Full-text search term; the site's boolean grammar (`/`, `-`, quotes) is passed through. |
| `types` | array<string> | No | RULE (final rule), PRORULE (proposed rule), NOTICE, PRESDOCU. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "buckets": [
    {
      "count": 0,
      "key": "2026-01-01",
      "name": "01/01/2026"
    }
  ],
  "facet": "daily",
  "observed_at_ms": 1798442585476,
  "source_url": "https://www.federalregister.gov/api/v1/documents/facets/daily?conditions%5Bpublication_date%5D%5Byear%5D=2026",
  "total": 25678
}
```

### Response fields

| Field | Meaning |
|---|---|
| `buckets` | An array of grouping objects containing document counts for each facet partition. |
| `buckets[].count` | The total number of Federal Register documents matching the query within this bucket. |
| `buckets[].key` | The machine-readable identifier for the bucket, such as an ISO 8601 date string (YYYY-MM-DD) or an agency slug. |
| `buckets[].name` | The display label for the bucket, such as a formatted date (MM/DD/YYYY) or human-readable title. |
| `facet` | The grouping dimension requested for the aggregation, such as daily, weekly, or agency. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the facet data was generated. |
| `source_url` | The canonical URL on federalregister.gov representing the upstream faceted query. |
| `total` | The cumulative count of all matching documents across all returned buckets. |

### Notes

- Setting `facet` to `daily` or `weekly` requires providing a publication date range using parameters such as `publication_date_from` and `publication_date_to`, or `publication_date_year`.
- If you specify `cfr_part`, the `cfr_title` parameter is mandatory.
- Use this endpoint to plan result windows before fetching full document lists with [federalregister/search-documents](search-documents.md), which caps results at 50 pages.
- Data comes from Federal Register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalregister/facet-counts.json`](../../../catalog/models/federalregister/facet-counts.json) · Store page: https://www.sandbase.ai/model/federalregister/facet-counts
