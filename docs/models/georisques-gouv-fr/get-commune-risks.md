# Géorisques Commune Risk Profiles API: pricing, parameters and code examples

`georisques-gouv-fr/get-commune-risks` · data API · Géorisques · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/g-orisques.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=georisques-gouv-fr%2Fget-commune-risks#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking all identified natural and technological risks (flooding, seismic, industrial, hazmat) for a French municipality.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=georisques-gouv-fr%2Fget-commune-risks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=georisques-gouv-fr%2Fget-commune-risks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "georisques-gouv-fr/get-commune-risks", "code_insee": "75056"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('georisques-gouv-fr/get-commune-risks', {'code_insee': '75056'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("georisques-gouv-fr/get-commune-risks", {
  "code_insee": "75056"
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
	result, err := c.Run(ctx, "georisques-gouv-fr/get-commune-risks", sandbase.Params{
		"code_insee": "75056",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/georisques-gouv-fr/get-commune-risks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code_insee` | string | yes | 5-character French INSEE commune code (e.g. '75056' for Paris, '06088' for Nice).  |

## Details

This API returns the official GASPAR inventory of natural and technological hazards identified for a French municipality. It requires a 5-character INSEE commune code as its input. The response provides the commune name alongside an array of registered risks such as flooding, seismic hazards, and hazardous material transport.

### Use cases

- Compiling mandatory environmental and technological risk disclosures (État des Risques et Pollutions) for French property transactions.
- Screening municipal areas for industrial and natural hazards during real estate underwriting and insurance policy pricing.
- Evaluating local environmental constraints for municipal urban planning, infrastructure development, and zoning projects.
- Auditing logistics hubs and transport routes against municipal hazard zones like hazardous goods transit corridors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/georisques-gouv-fr/get-commune-risks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code_insee": "75056"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code_insee` | string | Yes | 5-character French INSEE commune code (e.g. '75056' for Paris, '06088' for Nice). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code_insee": "75056",
  "libelle_commune": "PARIS",
  "risks": [
    {
      "libelle_risque_long": "Inondation",
      "num_risque": "11",
      "zone_sismicite": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code_insee` | The 5-character INSEE code identifying the French commune. |
| `libelle_commune` | The official name of the municipality. |
| `risks[]` | A list of documented natural and technological risks recorded for the commune. |
| `risks[].libelle_risque_long` | The full label of the risk category, such as flooding or dangerous goods transport. |
| `risks[].num_risque` | The official numerical identifier for the risk type, formatted as a string. |
| `risks[].zone_sismicite` | The regulatory seismic hazard classification level, or null if the risk entry does not specify seismic zoning. |

### Notes

- The input must be a 5-character INSEE commune code (e.g., '75056' for Paris), not a standard postal code.
- The risks array is empty if no natural or technological risks are officially recorded in the GASPAR database for the commune.
- For dedicated seismic and radon classifications, use [georisques-gouv-fr/get-seismic-and-radon](get-seismic-and-radon.md), or inspect past disaster declarations via [georisques-gouv-fr/list-catnat](list-catnat.md).
- Data comes from Géorisques and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/georisques-gouv-fr/get-commune-risks.json`](../../../catalog/models/georisques-gouv-fr/get-commune-risks.json) · Store page: https://www.sandbase.ai/model/georisques-gouv-fr/get-commune-risks
