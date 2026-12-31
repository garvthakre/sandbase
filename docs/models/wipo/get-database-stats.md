# WIPO Brand Database Statistics API: pricing, parameters and code examples

`wipo/get-database-stats` · data API · WIPO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wipo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wipo%2Fget-database-stats#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For the size of the database and the distribution of records by office or country.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wipo%2Fget-database-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wipo%2Fget-database-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wipo/get-database-stats"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wipo/get-database-stats', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wipo/get-database-stats", {});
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
	result, err := c.Run(ctx, "wipo/get-database-stats", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wipo/get-database-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Buckets kept per facet, largest first.  |

## Details

The WIPO Brand Database Get Database Stats API returns aggregate metrics about the entire brand registry, including overall record counts and distributions across applicant countries, designated territories, and filing offices. It accepts an optional limit parameter to specify the number of top buckets returned for each facet. The endpoint requires no mandatory parameters and provides a snapshot of database volume.

### Use cases

- Assess overall trademark volume and coverage across global registries before executing bulk lookups.
- Benchmark which national offices or applicant countries account for the highest filing volumes.
- Display database size and territory statistics on internal dashboards or analytics reports.
- Determine which jurisdictions to prioritize when querying trademark details via search endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wipo/get-database-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Buckets kept per facet, largest first. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applicant_country_code": {
    "bucket_count": 371,
    "buckets": [
      {
        "count": 14418935,
        "value": "US"
      }
    ]
  },
  "designation": {
    "bucket_count": 143,
    "buckets": [
      {
        "count": 13400709,
        "value": "US"
      }
    ]
  },
  "observed_at_ms": 1797150532047,
  "office": {
    "bucket_count": 90,
    "buckets": [
      {
        "count": 12990498,
        "value": "US"
      }
    ]
  },
  "total_records": 78293078
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_records` | The total number of brand and trademark records currently indexed in the database. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the statistics snapshot was generated. |
| `applicant_country_code.bucket_count` | The total number of distinct applicant countries represented across all records. |
| `applicant_country_code.buckets[].value` | The two-letter ISO country code representing the applicant's country of origin. |
| `applicant_country_code.buckets[].count` | The total number of trademark records associated with the corresponding applicant country code. |
| `designation.bucket_count` | The total number of distinct designated territories represented in the database. |
| `designation.buckets[].value` | The two-letter code for the territory or jurisdiction designated for trademark protection. |
| `office.bucket_count` | The total number of distinct intellectual property offices providing data. |
| `office.buckets[].value` | The identifier code of the specific intellectual property office that registered the record. |
| `office.buckets[].count` | The total count of records registered through the specified intellectual property office. |

### Notes

- The optional `limit` parameter controls how many top-ranking buckets are returned in each facet, ordered descending by record count.
- All bucket lists sort entries from highest record volume to lowest.
- To search and retrieve individual trademark records identified within these offices, use [wipo/search-trademarks](search-trademarks.md).
- Data comes from WIPO Brand Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wipo/get-database-stats.json`](../../../catalog/models/wipo/get-database-stats.json) · Store page: https://www.sandbase.ai/model/wipo/get-database-stats
