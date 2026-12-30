# NIH RePORTER Source Status API: pricing, parameters and code examples

`reporter-nih/source-status` · data API · NIH RePORTER · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-reporter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reporter-nih%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before and between records_list pages, to see whether the segment moved; to plan FY x IC segments; to hand bulk ExPORTER files to a downloader.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reporter-nih/source-status", "fiscal_year": 1985}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reporter-nih/source-status', {'fiscal_year': 1985})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reporter-nih/source-status", {
  "fiscal_year": 1985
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
	result, err := c.Run(ctx, "reporter-nih/source-status", sandbase.Params{
		"fiscal_year": 1985,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reporter-nih/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `fiscal_year` | number | yes | Federal fiscal year of the award records (October to September), e.g. 2025.  |
| `agency_ic_admin` | string |  | Administering institute or center abbreviation as RePORTER spells it, e.g. NIGMS, NCI, NIAID (criteria.agencies with is_agency_admin). Pattern: ^[A-Za-z]{2,10}$.  |

## Details

This API returns versioning and partition status for an NIH RePORTER project segment, along with bulk annual export file URLs and index build dates. It calculates whether the selected record segment exceeds RePORTER's 15,000-row pagination limit and provides a monthly split plan if it does. A target federal fiscal year is required, with an optional administering institute or center code.

### Use cases

- Verify whether a dataset segment has added new records before paging through results with the records-list API.
- Retrieve a monthly partition plan when a fiscal year segment exceeds the 15,000-record query limit.
- Fetch direct download URLs and file metadata for bulk annual ExPORTER CSV zip archives.
- Monitor when the RePORTER search index was last rebuilt and track the latest weekly data additions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reporter-nih/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fiscal_year": 1985}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_ic_admin` | string | No | Administering institute or center abbreviation as RePORTER spells it, e.g. NIGMS, NCI, NIAID (criteria.agencies with is_agency_admin). Pattern: ^[A-Za-z]{2,10}$. |
| `fiscal_year` | number | Yes | Federal fiscal year of the award records (October to September), e.g. 2025. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_ic_admin": null,
  "changes_note": "RePORTER exposes additions only (criteria.date_added, weekly batches sharing one timestamp; see records_changes). It publishes no update or delete feed: diff...",
  "exporter_files": [
    {
      "created_date": "2026-07-09T15:06:16",
      "display_name": "FY 2025 RePORTER Project Data",
      "doc_type_code": "EXPPRJ",
      "file_name": "RePORTER_PRJ_C_FY2025.zip",
      "file_type": "CSV",
      "fiscal_year": 2025,
      "size_approx": "~63MB",
      "to_fiscal_year": null,
      "url": "https://reporter.nih.gov/services/exporter/DownloadFromDocService?DocType=EXPPRJ&KeyId=2025"
    }
  ],
  "exporter_list_url": "https://reporter.nih.gov/exporter",
  "fiscal_year": 1985,
  "index_built_on": "2026-12-20",
  "listable_whole": false,
  "max_listable": 15000,
  "newest_date_added": "2011-03-09T00:00:00",
  "observed_at_ms": 1798473339451,
  "publication_id": "1985:ALL:49745:2011-03-09T00:00:00",
  "search_url": "https://reporter.nih.gov/search/b8_l22jwfE2ccJgB5aJHvQ/projects",
  "split_plan": {
    "by": "award_notice_month",
    "covered": 0,
    "sub_segments": [
      {
        "award_notice_month": "1984-10",
        "listable_whole": true,
        "total": 0
      }
    ],
    "uncovered": 49745
  },
  "total": 49745
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | A composite string of fiscal year, agency filter, total count, and newest addition timestamp acting as a version identifier. |
| `total` | Total count of award records matching the query segment. |
| `listable_whole` | Boolean indicating whether the total record count is within the maximum offset limit. |
| `max_listable` | The maximum record offset supported for direct pagination, fixed at 15000. |
| `newest_date_added` | ISO 8601 timestamp of the most recently added project record in this segment. |
| `index_built_on` | Date in YYYY-MM-DD format showing when the RePORTER search index was last generated. |
| `split_plan.sub_segments[].award_notice_month` | Year and month in YYYY-MM format representing a partition segment for paginated queries. |
| `exporter_files[].url` | Download URL for the corresponding fiscal year bulk project data CSV zip file. |

### Notes

- Omitting agency_ic_admin evaluates the entire fiscal year, which usually exceeds the 15,000-record limit and returns a split plan.
- RePORTER does not provide an update or delete feed; track new weekly additions through [reporter-nih/records-changes](records-changes.md).
- When listable_whole is false, execute partitioned queries on [reporter-nih/records-list](records-list.md) using the award_notice_month values from the split plan.
- Data comes from NIH RePORTER and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reporter-nih/source-status.json`](../../../catalog/models/reporter-nih/source-status.json) · Store page: https://www.sandbase.ai/model/reporter-nih/source-status
