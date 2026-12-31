# NASA POWER Parameter Codes API: pricing, parameters and code examples

`power-larc-nasa/list-parameters` · data API · NASA POWER · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-power.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=power-larc-nasa%2Flist-parameters#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the code for a quantity (soil wetness, dew point, growing degree days) before asking for its history.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=power-larc-nasa%2Flist-parameters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=power-larc-nasa%2Flist-parameters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "power-larc-nasa/list-parameters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('power-larc-nasa/list-parameters', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("power-larc-nasa/list-parameters", {});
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
	result, err := c.Run(ctx, "power-larc-nasa/list-parameters", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/power-larc-nasa/list-parameters` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring matched against code, name and definition. No match is an empty `parameters` list, not an error.  |
| `temporal` | string |  | Temporal.  |
| `community` | string |  | POWER user community: AG agroclimatology (default; the units the other functions use), RE renewable energy, SB sustainable buildings.  |

## Details

This API returns the NASA POWER catalog of weather and solar parameters, including their request codes, descriptive names, measurement units, and scientific definitions. It accepts an optional user community, temporal resolution, and a text search string to filter the list. The retrieved parameter codes can be passed directly into data query endpoints.

### Use cases

- Discover the exact parameter code needed to query historical data like solar irradiance or dew point.
- Verify the measurement units and calculation status of metrics across agroclimatology and renewable energy categories.
- Search for available environmental variables matching specific keywords such as insolation or temperature.
- Inspect the underlying methodology and literature references for specific NASA POWER variables.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/power-larc-nasa/list-parameters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `community` | string | No | POWER user community: AG agroclimatology (default; the units the other functions use), RE renewable energy, SB sustainable buildings. |
| `query` | string | No | Case-insensitive substring matched against code, name and definition. No match is an empty `parameters` list, not an error. |
| `temporal` | string | No | Temporal. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "community": "AG",
  "count": 152,
  "observed_at_ms": 1798476141662,
  "parameters": [
    {
      "calculated": false,
      "code": "AIRMASS",
      "definition": "Air Mass according to Perez et al. 1990.",
      "name": "Air Mass",
      "source": "POWER",
      "type": "RADIATION",
      "units": "dimensionless"
    }
  ],
  "query": null,
  "sources": [
    {
      "name": "NASA POWER System Manager API",
      "observed_at": "2026-12-28T16:42:15Z",
      "url": "https://power.larc.nasa.gov/api/system/manager/parameters?community=AG&temporal=daily"
    }
  ],
  "temporal": "daily"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `community` | The user community context applied to the parameter catalog, such as AG for agroclimatology, RE for renewable energy, or SB for sustainable buildings. |
| `count` | The total number of parameters matching the supplied criteria. |
| `temporal` | The temporal frequency context applied to the parameters, such as daily or hourly. |
| `parameters[].code` | The uppercase alphanumeric identifier used to request this variable in NASA POWER data endpoints. |
| `parameters[].name` | The full human-readable title of the parameter. |
| `parameters[].units` | The physical unit of measurement for the parameter, or dimensionless if none. |
| `parameters[].definition` | A technical description explaining what the parameter represents and how it is defined. |
| `parameters[].type` | The broad scientific classification of the parameter, such as RADIATION or METEOROLOGY. |
| `parameters[].calculated` | A boolean indicating whether the parameter is calculated by the POWER system rather than directly ingested. |

### Notes

- The query parameter runs a case-insensitive substring search against parameter code, name, and definition fields.
- If a search query yields no matches, the API returns a 200 response containing an empty parameters array and a count of 0 rather than an error.
- By default, the community parameter is set to AG and temporal is set to daily if omitted.
- Data comes from NASA POWER and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/power-larc-nasa/list-parameters.json`](../../../catalog/models/power-larc-nasa/list-parameters.json) · Store page: https://www.sandbase.ai/model/power-larc-nasa/list-parameters
