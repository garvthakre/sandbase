# NHTSA Vehicle Options API: pricing, parameters and code examples

`nhtsa/vehicle-options` · data API · NHTSA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhtsa%2Fvehicle-options#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Build a valid model_year/make/model before calling the recall or complaint functions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fvehicle-options#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fvehicle-options#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhtsa/vehicle-options", "issue_type": "recalls", "make": "toyota", "model_year": 2020}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhtsa/vehicle-options', {'issue_type': 'recalls', 'make': 'toyota', 'model_year': 2020})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhtsa/vehicle-options", {
  "issue_type": "recalls",
  "make": "toyota",
  "model_year": 2020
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
	result, err := c.Run(ctx, "nhtsa/vehicle-options", sandbase.Params{
		"issue_type": "recalls",
		"make": "toyota",
		"model_year": 2020,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhtsa/vehicle-options` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string |  | Make as NHTSA lists it (case-insensitive), e.g. 'toyota'.  |
| `issue_type` | string |  | Which dataset the list is drawn from.  |
| `model_year` | number |  | Model year.  |

## Details

The NHTSA Vehicle Options API returns valid lists of model years, makes, or models available in NHTSA's recalls and complaints datasets. It accepts an issue type alongside optional vehicle make and model year parameters to narrow down the hierarchy. Use these exact string values as standardized inputs for downstream vehicle safety and recall lookups.

### Use cases

- Populate cascading dropdown menus for year, make, and model selectors in an automotive application.
- Validate user-submitted vehicle details before querying recall databases.
- Discover all Toyota models from the 2020 model year that have active recall campaigns.
- Generate valid parameter combinations for automated data ingestion pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhtsa/vehicle-options" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issue_type": "recalls", "make": "toyota", "model_year": 2020}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `issue_type` | string | No | Which dataset the list is drawn from. |
| `make` | string | No | Make as NHTSA lists it (case-insensitive), e.g. 'toyota'. |
| `model_year` | number | No | Model year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 23,
  "issue_type": "recalls",
  "level": "models",
  "make": "toyota",
  "model_year": 2020,
  "observed_at_ms": 1798442516676,
  "values": [
    "HIGHLANDER"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of matching items returned in the values array. |
| `issue_type` | The target dataset queried, matching the requested issue type such as 'recalls'. |
| `level` | The hierarchy level represented by the results, such as 'models', 'makes', or 'years'. |
| `make` | The vehicle manufacturer specified in the request. |
| `model_year` | The four-digit numeric model year specified in the request. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the records were retrieved. |
| `values` | An array containing the discovered string options for the requested level. |
| `values[]` | A single valid discovery string, such as a vehicle model name, returned in uppercase. |

### Notes

- Pass the returned values verbatim into [nhtsa/vehicle-recalls](vehicle-recalls.md) or [nhtsa/vehicle-complaints](vehicle-complaints.md) to avoid mismatched search queries.
- The make parameter is case-insensitive, but the API standardizes discovered model names in uppercase.
- Depending on the provided parameters, the response level transitions from model years down to makes and specific models.
- Data comes from NHTSA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhtsa/vehicle-options.json`](../../../catalog/models/nhtsa/vehicle-options.json) · Store page: https://www.sandbase.ai/model/nhtsa/vehicle-options
