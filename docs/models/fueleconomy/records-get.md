# fueleconomy.gov vehicle fuel economy Records Get API: pricing, parameters and code examples

`fueleconomy/records-get` · data API · fueleconomy.gov vehicle fuel economy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fueleconomy-gov-vehicle-fuel-economy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fueleconomy%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Looking up one vehicle whose id came from records_list, search (options level) or a fueleconomy.gov URL (Find.do?action=sbs&id=...).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fueleconomy%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fueleconomy%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fueleconomy/records-get", "id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fueleconomy/records-get', {'id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fueleconomy/records-get", {
  "id": 10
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
	result, err := c.Run(ctx, "fueleconomy/records-get", sandbase.Params{
		"id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fueleconomy/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | Vehicle id.  |
| `include_emissions` | boolean |  | Also return the vehicle's emissions rows (default false).  |

## Details

One vehicle by its id from the REST service (/ws/rest/vehicle/{id}, JSON), stamped with the current vehicles.csv.zip publication; optionally its emissions rows. Falls back to the CSV when the REST service is unavailable. Unknown ids are not_found.

### When to use

Looking up one vehicle whose id came from records_list, search (options level) or a fueleconomy.gov URL (Find.do?action=sbs&id=...).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fueleconomy/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | Vehicle id. |
| `include_emissions` | boolean | No | Also return the vehicle's emissions rows (default false). |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "emissions": [
    {
      "efid": "SVGAV01.5V2Q",
      "id": 48000,
      "not_available_raw": {
        "scoreAlt": "-1.0",
        "smartwayScore": "-1"
      },
      "publication_id": "vehicles:2026-09-29:6637174b4b50dd1:0",
      "record_source": "rest",
      "retrieved_at": "2026-10-18T21:21:27Z",
      "salesArea": 7,
      "score": 6,
      "scoreAlt": null,
      "smartwayScore": null,
      "source_record_id": "48000:7:SVGAV01.5V2Q",
      "source_url": "https://www.fueleconomy.gov/ws/rest/vehicle/emissions/48000",
      "standard": "L3SULEV30",
      "stdText": "California LEV-III SULEV30"
    }
  ],
  "id": 48000,
  "observed_at_ms": 1792358488091,
  "publication_id": "vehicles:2026-09-29:6637174b4b50dd1:0",
  "published_at": "2026-09-29T19:47:00Z",
  "record": {
    "UCity": 37.8,
    "UHighway": 59.1,
    "VClass": "Compact Cars",
    "atvType": null,
    "barrels08": 9.015454545454546,
    "baseModel": "Jetta",
    "charge240": 0,
    "city08": 29,
    "cityA08": 0,
    "cityE": 0,
    "co2": 271,
    "co2A": null,
    "co2TailpipeAGpm": 0,
    "co2TailpipeGpm": 271,
    "comb08": 33,
    "combA08": 0,
    "combE": 0,
    "createdOn": "2024-08-07T00:00:00-04:00",
    "cylinders": 4,
    "displ": 1.5,
    "drive": "Front-Wheel Drive",
    "eng_dscr": "SIDI",
    "evMotor": null,
    "extra": {
      "UCityA": "0.0",
      "UHighwayA": "0.0",
      "barrelsA08": "0.0",
      "battery": "-1",
      "c240Dscr": null,
      "c240bDscr": null,
      "charge120": "0.0",
      "charge240b": "0.0",
      "city08U": "28.7509",
      "cityA08U": "0.0",
      "cityCD": "0.0",
      "cityMpk": "0",
      "cityUF": "0.0",
      "cityUmpk": "0.0",
      "comb08U": "32.8705",
      "combA08U": "0.0",
      "combMpk": "0",
      "combUmpk": "0.0",
      "combinedCD": "0.0",
      "combinedUF": "0.0",
      "cylDeact": "N",
      "cylDeactYesNo": "No",
      "engId": "34",
      "fuelCostA08": "0",
      "ghgScoreA": "-1",
      "highway08U": "39.8493",
      "highwayA08U": "0.0",
      "highwayCD": "0.0",
      "highwayMpk": "0",
      "highwayUF": "0.0",
      "highwayUmpk": "0.0",
      "hlv": "0",
      "hpv": "0",
      "lv2": "0",
      "lv4": "16",
      "mpgData": "N",
      "mpgRevised": "false",
      "phevBlended": "false",
      "pv2": "0",
      "pv4": "94"
    },
    "feScore": 6,
    "fuelCost08": 1950,
    "fuelType": "Regular",
    "fuelType1": "Regular Gasoline",
    "fuelType2": null,
    "ghgScore": 6,
    "guzzler": null,
    "highway08": 40,
    "highwayA08": 0,
    "highwayE": 0,
    "id": 48000,
    "make": "Volkswagen",
    "mfrCode": "VGA",
    "model": "Jetta Sport/SE/SEL",
    "modifiedOn": "2025-02-19T00:00:00-05:00",
    "not_available_raw": {
      "co2A": "-1"
    }
  },
  "record_source": "rest",
  "retrieved_at": "2026-10-18T21:21:27Z",
  "source_url": "https://www.fueleconomy.gov/ws/rest/vehicle/48000"
}
```

### Notes

- Data comes from fueleconomy.gov vehicle fuel economy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fueleconomy/records-get.json`](../../../catalog/models/fueleconomy/records-get.json) · Store page: https://www.sandbase.ai/model/fueleconomy/records-get
