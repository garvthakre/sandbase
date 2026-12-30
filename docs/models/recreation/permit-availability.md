# Recreation.gov Permit Availability API: pricing, parameters and code examples

`recreation/permit-availability` · data API · Recreation.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/recreation-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=recreation%2Fpermit-availability#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Remaining permit quota per entry point/zone and date for a permit_id from `search` (entity_type permit).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fpermit-availability#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fpermit-availability#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "recreation/permit-availability", "permit_id": "445859"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('recreation/permit-availability', {'permit_id': '445859'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("recreation/permit-availability", {
  "permit_id": "445859"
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
	result, err := c.Run(ctx, "recreation/permit-availability", sandbase.Params{
		"permit_id": "445859",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/recreation/permit-availability` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `month` | string |  | Month YYYY-MM (the site only answers whole months). Default: the current month (UTC), or the next month when the current one has no remaining published dates (quotas are published about three days ahead). The `month`…  |
| `permit_id` | string | yes | Recreation.gov permit id (digits), e.g. from `search`, or a pasted https://www.recreation.gov/permits/{id} URL.  |
| `division_ids` | array |  | Return only these division ids (`{permit_id}{nn}`).  |

## Details

This API returns daily permit quota availability across an entire calendar month for wilderness and land permits. It requires a Recreation.gov permit ID and optionally accepts a specific target month and a list of division IDs. For each day and division, the response includes total quota, remaining quota, walk-up restrictions, and release status.

### Use cases

- Monitor remaining permit quotas across entry trailheads for a target wilderness area.
- Check whether specific permit dates are restricted to in-person walk-up reservations.
- Track permit release dates to schedule automated availability alerts before bookings open.
- Filter high-division permits down to specific entry zones or camps using division IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/recreation/permit-availability" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"permit_id": "445859"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `division_ids` | array<string> | No | Return only these division ids (`{permit_id}{nn}`). |
| `month` | string | No | Month YYYY-MM (the site only answers whole months). Default: the current month (UTC), or the next month when the current one has no remaining published dates (quotas are published about three days ahead). The `month` field of the output says which month was read. A month of a 50-division permit is about 200 KB of output; filter with `division_ids`. Pattern: ^[0-9]{4}-(0[1-9]/1[0-2])$. |
| `permit_id` | string | Yes | Recreation.gov permit id (digits), e.g. from `search`, or a pasted https://www.recreation.gov/permits/{id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "days": [
    {
      "date": "2027-01-01",
      "divisions": [
        {
          "division_id": "44585901",
          "is_walkup": false,
          "not_yet_released": false,
          "quota_remaining": 30,
          "quota_total": 30,
          "release_date": null
        }
      ]
    }
  ],
  "division_ids": [
    "44585901"
  ],
  "end_date": "2027-01-31",
  "month": "2027-01",
  "observed_at_ms": 1798473194768,
  "permit_id": "445859",
  "source_url": "https://www.recreation.gov/permits/445859",
  "start_date": "2027-01-01"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `days[].date` | The calendar date for the permit quota record in YYYY-MM-DD format. |
| `days[].divisions[].division_id` | Identifier string for the permit division or entry zone. |
| `days[].divisions[].quota_remaining` | Number of permits currently available to book for the given division and date. |
| `days[].divisions[].quota_total` | Total maximum permit allocation for the given division and date. |
| `days[].divisions[].is_walkup` | Whether permits for this division and date can only be issued in person as a walk-up. |
| `days[].divisions[].not_yet_released` | Whether the quota for this date is held back and not yet open for reservation. |
| `days[].divisions[].release_date` | Date when unreleased quota becomes available for reservation, or null if already released. |
| `month` | Calendar month retrieved by the query in YYYY-MM format. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the availability record was read. |
| `source_url` | Web URL for the permit on Recreation.gov. |

### Notes

- Queries only return entire calendar months; the `month` parameter must match the pattern YYYY-MM.
- To find a valid `permit_id`, search for permits using [recreation/search](search.md).
- Division names are not included in this endpoint and must be referenced on the permit's web page.
- Permits with dozens of divisions can produce responses over 200 KB; provide `division_ids` to limit output size.
- Data comes from Recreation.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/recreation/permit-availability.json`](../../../catalog/models/recreation/permit-availability.json) · Store page: https://www.sandbase.ai/model/recreation/permit-availability
