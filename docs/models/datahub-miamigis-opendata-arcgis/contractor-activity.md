# City of Miami Open Data Contractor Activity API: pricing, parameters and code examples

`datahub-miamigis-opendata-arcgis/contractor-activity` · data API · City of Miami Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-miami-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datahub-miamigis-opendata-arcgis%2Fcontractor-activity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who is most active in Miami for a kind of work or period, or contractor market share; then search_permits with contractor for one company's permits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datahub-miamigis-opendata-arcgis%2Fcontractor-activity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datahub-miamigis-opendata-arcgis%2Fcontractor-activity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datahub-miamigis-opendata-arcgis/contractor-activity", "issued_since": "2025-01-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datahub-miamigis-opendata-arcgis/contractor-activity', {'issued_since': '2025-01-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datahub-miamigis-opendata-arcgis/contractor-activity", {
  "issued_since": "2025-01-01"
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
	result, err := c.Run(ctx, "datahub-miamigis-opendata-arcgis/contractor-activity", sandbase.Params{
		"issued_since": "2025-01-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datahub-miamigis-opendata-arcgis/contractor-activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Contractors per page.  |
| `cursor` | string |  | next_cursor from the previous page. Pattern: ^[0-9]+$.  |
| `permit_type` | string |  | Only permits whose scope of work, property type or work items contain these words (roof, electrical, new construction, residential).  |
| `issued_since` | string | yes | First issue day, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Last issue day, inclusive (YYYY-MM-DD); open-ended when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns a ranked list of contractor companies named on building permits issued by the City of Miami within a specified date window. Records are aggregated and ordered by total permit count followed by total valuation, with optional keyword filtering for specific trades or project types. Requests accept issue date boundaries, a keyword filter for permit types, and a numeric limit for pagination.

### Use cases

- Identify the most active general or specialty contractors in Miami across a specified quarter or year.
- Measure contractor market share by permit volume and aggregate project valuation.
- Find leading roofing, electrical, or residential contractors for competitive benchmarking.
- Detect high-volume builders to cross-reference their project history.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datahub-miamigis-opendata-arcgis/contractor-activity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issued_since": "2025-01-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page. Pattern: ^[0-9]+$. |
| `issued_since` | string | Yes | First issue day, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Last issue day, inclusive (YYYY-MM-DD); open-ended when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Contractors per page. |
| `permit_type` | string | No | Only permits whose scope of work, property type or work items contain these words (roof, electrical, new construction, residential). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "1d6fc60b087c4bcaa22345f429a2ec5a_0",
    "name": "Building Permits Since 2014",
    "portal": "datahub-miamigis.opendata.arcgis.com",
    "updated_at": "2026-12-28T14:02:00Z",
    "url": "https://datahub-miamigis.opendata.arcgis.com/datasets/MiamiGIS::building-permits-since-2014"
  },
  "issued_since": "2025-01-01",
  "issued_until": null,
  "jurisdiction": {
    "county": "Miami-Dade County",
    "name": "City of Miami",
    "state": "FL"
  },
  "license": {
    "attribution": "City of Miami, Department of Innovation and Technology, GIS Team: Building Permits Since 2014 (City of Miami Building Department), https://datahub-miamigis.o...",
    "name": "Creative Commons Attribution 4.0 International (CC BY 4.0)",
    "url": "https://creativecommons.org/licenses/by/4.0/"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473878458,
  "records": [
    {
      "first_issued_date": "2025-01-07",
      "last_issued_date": "2026-12-22",
      "license": {
        "attribution": "City of Miami, Department of Innovation and Technology, GIS Team: Building Permits Since 2014 (City of Miami Building Department), https://datahub-miamigis.o...",
        "name": "Creative Commons Attribution 4.0 International (CC BY 4.0)",
        "url": "https://creativecommons.org/licenses/by/4.0/"
      },
      "name": "POWER DESIGN INC",
      "permits": 344,
      "source_url": "https://services1.arcgis.com/CvuPhqcTQpZPT9qY/arcgis/rest/services/Building_Permits_Since_2014/FeatureServer/0/query?where=UPPER%28TRIM%28BOTH+%27+%27+FROM+C...",
      "total_valuation_usd": 183652475.2
    }
  ],
  "source_url": "https://services1.arcgis.com/CvuPhqcTQpZPT9qY/arcgis/rest/services/Building_Permits_Since_2014/FeatureServer/0/query?where=CompanyName+IS+NOT+NULL+AND+UPPER%..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of contractor records returned in the current page. |
| `next_cursor` | A numeric pagination cursor to pass in the next request's cursor parameter, or null if no further pages exist. |
| `records[].name` | The trimmed, uppercase name of the contractor company as recorded on the permits. |
| `records[].permits` | The total number of permits issued to the contractor within the queried time frame. |
| `records[].total_valuation_usd` | The sum of declared project valuations across all permits issued to the contractor, in US dollars. |
| `records[].first_issued_date` | The earliest permit issue date for this contractor in the queried window, in YYYY-MM-DD format. |
| `records[].last_issued_date` | The latest permit issue date for this contractor in the queried window, in YYYY-MM-DD format. |
| `records[].source_url` | A query URL pointing to the underlying permit records for this contractor. |

### Notes

- Dates for issued_since and issued_until must strictly follow the YYYY-MM-DD pattern.
- Contractor names are grouped solely by trimmed uppercase text, so differences in internal spaces or punctuation appear as separate entries.
- Date windows with no matching permits return a successful response with count set to 0 and an empty records array.
- Use [datahub-miamigis-opendata-arcgis/search-permits](search-permits.md) to inspect individual permit details for an identified company.
- Data comes from City of Miami Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datahub-miamigis-opendata-arcgis/contractor-activity.json`](../../../catalog/models/datahub-miamigis-opendata-arcgis/contractor-activity.json) · Store page: https://www.sandbase.ai/model/datahub-miamigis-opendata-arcgis/contractor-activity
