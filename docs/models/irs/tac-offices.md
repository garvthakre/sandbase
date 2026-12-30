# IRS Tac Offices API: pricing, parameters and code examples

`irs/tac-offices` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Ftac-offices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the nearest IRS walk-in offices for a place.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Ftac-offices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Ftac-offices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/tac-offices", "query": "20001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/tac-offices', {'query': '20001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/tac-offices", {
  "query": "20001"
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
	result, err := c.Run(ctx, "irs/tac-offices", sandbase.Params{
		"query": "20001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/tac-offices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | A 5-digit ZIP code or `City, ST`.  |
| `radius_miles` | number |  | Default 50 (the UI offers 5-100).  |

## Details

Returns nearby IRS Taxpayer Assistance Center (TAC) walk-in offices based on a location query and search radius. It accepts a 5-digit ZIP code or a City, State string, with an optional radius in miles. The response includes the geocoded coordinates of the search query alongside office contact information, operating hours, and distance.

### Use cases

- Locating the nearest physical IRS facility for taxpayers needing in-person appointment assistance.
- Embedding an IRS walk-in center directory into tax preparation or accounting software.
- Calculating travel distances and checking temporary closure notes for regional IRS offices.
- Verifying contact phone numbers and weekly service hours for local tax assistance branches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/tac-offices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "20001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | A 5-digit ZIP code or `City, ST`. |
| `radius_miles` | number | No | Default 50 (the UI offers 5-100). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "geocode": {
    "lat": 38.912068,
    "lng": -77.0190228,
    "type": "postal_code"
  },
  "locator_url": "https://apps.irs.gov/app/office-locator/",
  "office_count": 8,
  "offices": [
    {
      "address": "77 K St. NE",
      "address_two": null,
      "city": "Washington",
      "country": "US",
      "id": "1326",
      "lat": 38.902065,
      "lng": -77.0064186,
      "location_services": "one",
      "miles": 0.6,
      "notes": [],
      "office_name": "Washington DC",
      "phone": "(202) 803-9000",
      "state": "DC",
      "virtual": false,
      "week_hours": "8:30am - 4:30pm",
      "zip": "20002"
    }
  ],
  "query": "20001",
  "radius_miles": 50,
  "retrieved_at": "2026-12-28T07:25:12Z",
  "source_url": "https://apps.irs.gov/tol/locations/get/20001/50"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `geocode.lat` | Latitude of the resolved search location as a floating-point number. |
| `geocode.type` | Geographic classification of the resolved query, such as postal_code. |
| `office_count` | Total number of IRS assistance offices found within the requested radius. |
| `offices[].id` | Unique string identifier for the IRS Taxpayer Assistance Center. |
| `offices[].office_name` | Name of the IRS office location, typically matching the city or jurisdiction. |
| `offices[].miles` | Straight-line distance from the geocoded search location to the office in miles. |
| `offices[].week_hours` | Standard operating hours during weekdays as a formatted string. |
| `offices[].notes[]` | Specific alerts or temporary closure schedules for the office location. |
| `offices[].virtual` | Boolean indicating whether the office operates solely as a virtual center. |
| `radius_miles` | Search radius applied to the query in miles. |

### Notes

- The query parameter requires either a standard 5-digit US ZIP code (e.g., '20001') or a 'City, ST' format.
- radius_miles defaults to 50 if not specified, with typical UI search values ranging from 5 to 100 miles.
- When researching tax-exempt status or filings near specific jurisdictions, cross-reference results using [irs/teos-search](teos-search.md).
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/tac-offices.json`](../../../catalog/models/irs/tac-offices.json) · Store page: https://www.sandbase.ai/model/irs/tac-offices
