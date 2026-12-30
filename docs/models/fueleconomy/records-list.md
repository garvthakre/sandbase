# fueleconomy.gov vehicle fuel economy Records List API: pricing, parameters and code examples

`fueleconomy/records-list` · data API · fueleconomy.gov vehicle fuel economy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fueleconomy-gov-vehicle-fuel-economy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fueleconomy%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collecting the whole fuel_economy_emissions table or one model year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fueleconomy%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fueleconomy%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fueleconomy/records-list", "dataset": "vehicles"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fueleconomy/records-list', {'dataset': 'vehicles'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fueleconomy/records-list", {
  "dataset": "vehicles"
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
	result, err := c.Run(ctx, "fueleconomy/records-list", sandbase.Params{
		"dataset": "vehicles",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fueleconomy/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Model year filter (vehicles only), e.g. 2026.  |
| `dataset` | string | yes | `vehicles` (84 columns, ~50k rows) or `emissions` (8 columns, ~53k rows keyed by vehicle id).  |
| `page_size` | number |  | Records per page, 1 to 5000 (default 5000).  |
| `continuation` | string |  | Opaque cursor from the previous page (`next_cursor`); it carries dataset, year, offset and publication id.  |

## Details

The full current list of one dataset from a single zip download (vehicles.csv.zip, 2.2 MB inflating to 21.8 MB; or emissions.csv.zip), ordered by numeric id, up to 5000 records per page. The cursor pins the publication (Last-Modified date + ETag); when the publisher replaces the file mid-listing the call fails with invalid_input at /continuation, issue code publication_changed, instead of mixing versions. `year` filters vehicles before paging.

### When to use

Collecting the whole fuel_economy_emissions table or one model year. Each page re-downloads the zip; the runner keeps nothing between calls.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fueleconomy/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "vehicles"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque cursor from the previous page (`next_cursor`); it carries dataset, year, offset and publication id. |
| `dataset` | string | Yes | `vehicles` (84 columns, ~50k rows) or `emissions` (8 columns, ~53k rows keyed by vehicle id). |
| `page_size` | number | No | Records per page, 1 to 5000 (default 5000). |
| `year` | number | No | Model year filter (vehicles only), e.g. 2026. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "33d32caa0343cdb11c47be631e8a80b7ed7c351ee8503646a4e96485bd67b22f",
  "content_type": "application/x-zip-compressed",
  "count": 1,
  "dataset": "vehicles",
  "etag": "6637174b4b50dd1:0",
  "file_record_count": 50407,
  "file_url": "https://www.fueleconomy.gov/feg/epadata/vehicles.csv.zip",
  "has_more": true,
  "next_cursor": "vehicles|2026|1|vehicles:2026-09-29:6637174b4b50dd1:0",
  "observed_at_ms": 1792358477271,
  "offset": 0,
  "order": "id ascending (numeric)",
  "publication_id": "vehicles:2026-09-29:6637174b4b50dd1:0",
  "published_at": "2026-09-29T19:47:00Z",
  "records": [
    {
      "UCity": 25.4,
      "UHighway": 37.3,
      "VClass": "Small Sport Utility Vehicle 4WD",
      "atvType": null,
      "barrels08": 14.167142857142858,
      "baseModel": "Passport",
      "charge240": 0,
      "city08": 19,
      "cityA08": 0,
      "cityE": 0,
      "co2": 424,
      "co2A": null,
      "co2TailpipeAGpm": 0,
      "co2TailpipeGpm": 424,
      "comb08": 21,
      "combA08": 0,
      "combE": 0,
      "createdOn": "2025-03-14T00:00:00-04:00",
      "cylinders": 6,
      "displ": 3.5,
      "drive": "All-Wheel Drive",
      "eng_dscr": "SIDI",
      "evMotor": null,
      "extra": {
        "UCityA": "0.0",
        "UHighwayA": "0.0",
        "barrelsA08": "0.0",
        "c240Dscr": null,
        "c240bDscr": null,
        "charge120": "0.0",
        "charge240b": "0.0",
        "city08U": "19.0",
        "cityA08U": "0.0",
        "cityCD": "0.0",
        "cityUF": "0.0",
        "comb08U": "21.0",
        "combA08U": "0.0",
        "combinedCD": "0.0",
        "combinedUF": "0.0",
        "engId": "381",
        "fuelCostA08": "0",
        "ghgScoreA": "-1",
        "highway08U": "25.0",
        "highwayA08U": "0.0",
        "highwayCD": "0.0",
        "highwayUF": "0.0",
        "hlv": "0",
        "hpv": "0",
        "lv2": "0",
        "lv4": "0",
        "mpgData": "N",
        "phevBlended": "false",
        "pv2": "0",
        "pv4": "0",
        "rangeCityA": "0.0",
        "rangeHwyA": "0.0",
        "sCharger": null,
        "tCharger": null,
        "trans_dscr": null,
        "youSaveSpend": "-4000"
      },
      "feScore": 4,
      "fuelCost08": 3200,
      "fuelType": "Regular",
      "fuelType1": "Regular Gasoline",
      "fuelType2": null,
      "ghgScore": 4,
      "guzzler": null,
      "highway08": 25,
      "highwayA08": 0,
      "highwayE": 0,
      "id": 48983,
      "make": "Honda",
      "mfrCode": "HNX",
      "model": "Passport AWD",
      "modifiedOn": "2025-04-01T00:00:00-04:00",
      "not_available_raw": {
        "co2A": "-1"
      }
    }
  ],
  "retrieved_at": "2026-10-18T21:21:16Z",
  "size": 2212193,
  "total_records": 1172,
  "year": 2026
}
```

### Notes

- Data comes from fueleconomy.gov vehicle fuel economy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fueleconomy/records-list.json`](../../../catalog/models/fueleconomy/records-list.json) · Store page: https://www.sandbase.ai/model/fueleconomy/records-list
