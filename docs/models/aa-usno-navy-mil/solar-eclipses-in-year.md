# USNO astronomical data Solar Eclipses In Year API: pricing, parameters and code examples

`aa-usno-navy-mil/solar-eclipses-in-year` · data API · USNO astronomical data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usno-astronomical-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aa-usno-navy-mil%2Fsolar-eclipses-in-year#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which solar eclipses happen in 2027, when is the next total solar eclipse, find the date to pass to solar_eclipse_local.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aa-usno-navy-mil%2Fsolar-eclipses-in-year#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aa-usno-navy-mil%2Fsolar-eclipses-in-year#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aa-usno-navy-mil/solar-eclipses-in-year", "year": 1800}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aa-usno-navy-mil/solar-eclipses-in-year', {'year': 1800})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aa-usno-navy-mil/solar-eclipses-in-year", {
  "year": 1800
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
	result, err := c.Run(ctx, "aa-usno-navy-mil/solar-eclipses-in-year", sandbase.Params{
		"year": 1800,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aa-usno-navy-mil/solar-eclipses-in-year` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | Calendar year, 1800 to 2050.  |

## Details

This API returns all solar eclipses that occur in a specified calendar year, providing the date, descriptive event name, and eclipse classification for each event. It requires a single numeric year parameter between 1800 and 2050.

### Use cases

- Identify all solar eclipses scheduled to occur during a specific calendar year.
- Filter for upcoming total or annular eclipses to plan field expeditions or observations.
- Retrieve exact eclipse dates to supply into the [aa-usno-navy-mil/solar-eclipse-local](solar-eclipse-local.md) API for location-based visibility calculations.
- Build annual astronomical event calendars highlighting global eclipse occurrences.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aa-usno-navy-mil/solar-eclipses-in-year" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 1800}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `year` | number | Yes | Calendar year, 1800 to 2050. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "eclipses": [
    {
      "date": "1800-04-24",
      "event": "Annular Solar Eclipse of 24 April 1800",
      "type": "annular"
    }
  ],
  "observed_at_ms": 1798473498129,
  "source_url": "https://aa.usno.navy.mil/api/eclipses/solar/year?year=1800",
  "total": 2,
  "year": 1800
}
```

### Response fields

| Field | Meaning |
|---|---|
| `eclipses[]` | List of solar eclipse events occurring during the specified year. |
| `eclipses[].date` | Calendar date of the eclipse formatted as YYYY-MM-DD. |
| `eclipses[].event` | Full descriptive title of the eclipse event. |
| `eclipses[].type` | Eclipse classification, such as total, annular, partial, or hybrid. |
| `observed_at_ms` | Timestamp of the query or observation in milliseconds since the Unix epoch. |
| `source_url` | Direct URL of the upstream USNO data source used for this query. |
| `total` | Total number of solar eclipses found for the given year. |
| `year` | Calendar year corresponding to the returned eclipse data. |

### Notes

- The `year` parameter must be an integer between 1800 and 2050.
- Dates are returned as standard ISO-8601 calendar strings (`YYYY-MM-DD`).
- To determine local visibility times, duration, and magnitude for a specific coordinate, pass the returned `eclipses[].date` into [aa-usno-navy-mil/solar-eclipse-local](solar-eclipse-local.md).
- Data comes from USNO astronomical data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aa-usno-navy-mil/solar-eclipses-in-year.json`](../../../catalog/models/aa-usno-navy-mil/solar-eclipses-in-year.json) · Store page: https://www.sandbase.ai/model/aa-usno-navy-mil/solar-eclipses-in-year
