# VA Loan Guaranty Hub Stations List Stations API: pricing, parameters and code examples

`lgy-va/stations-list-stations` · data API · VA Loan Guaranty Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/va-loan-guaranty-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lgy-va%2Fstations-list-stations#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Look up VA Regional Loan Center station numbers to filter condo or builder searches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lgy-va%2Fstations-list-stations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lgy-va%2Fstations-list-stations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lgy-va/stations-list-stations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lgy-va/stations-list-stations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lgy-va/stations-list-stations", {});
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
	result, err := c.Run(ctx, "lgy-va/stations-list-stations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lgy-va/stations-list-stations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `state_code` | string |  | Optional two-letter state code filter. Pattern: ^[A-Za-z]{2}$.  |

## Details

This API returns a directory of VA Regional Loan Center (RLC) stations, including their city, state, and unique station numbers. It requires no mandatory parameters, but accepts an optional two-letter state code to filter the results. Use this endpoint to discover station IDs required by downstream VA builder and condo lookup services.

### Use cases

- Look up station numbers to filter condo records in condo search endpoints.
- Obtain regional station IDs to narrow down builder search queries.
- Populate regional loan center selection menus in loan origination software.
- Map VA Regional Loan Center station numbers to their corresponding cities and states.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lgy-va/stations-list-stations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `state_code` | string | No | Optional two-letter state code filter. Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "stations": [
    {
      "city": "ALBUQUERQUE",
      "state": "AZ",
      "station_number": "340"
    }
  ],
  "total_count": 46
}
```

### Response fields

| Field | Meaning |
|---|---|
| `stations` | List of Regional Loan Center station objects matching the request criteria. |
| `stations[].city` | Name of the city where the VA station office is located. |
| `stations[].state` | Two-letter US state abbreviation associated with the station office. |
| `stations[].station_number` | Unique identifying number for the VA Regional Loan Center, returned as a string. |
| `total_count` | Total number of stations returned in the response. |

### Notes

- The optional `state_code` query parameter must be a two-letter alphabetic string matching `^[A-Za-z]{2}$`.
- Station numbers retrieved from this endpoint can be passed to [lgy-va/condos-search-condos](condos-search-condos.md) and lgy-va/builders-search-builders to restrict searches by loan center jurisdiction.
- An empty request body returns all 46 national Regional Loan Center stations in a single response.
- Data comes from VA Loan Guaranty Hub and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lgy-va/stations-list-stations.json`](../../../catalog/models/lgy-va/stations-list-stations.json) · Store page: https://www.sandbase.ai/model/lgy-va/stations-list-stations
