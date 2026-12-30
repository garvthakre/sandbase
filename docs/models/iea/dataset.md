# IEA Dataset API: pricing, parameters and code examples

`iea/dataset` · data API · IEA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/iea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=iea%2Fdataset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One dataset's metadata with a live probe of api.iea.org: year_min/year_max actually served, last_updated (MES latest published month or prices updated_at), coverage count, license, endpoint and cadence.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=iea%2Fdataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=iea%2Fdataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "iea/dataset", "dataset_id": "world-energy-balances-highlights"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('iea/dataset', {'dataset_id': 'world-energy-balances-highlights'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("iea/dataset", {
  "dataset_id": "world-energy-balances-highlights"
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
	result, err := c.Run(ctx, "iea/dataset", sandbase.Params{
		"dataset_id": "world-energy-balances-highlights",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/iea/dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset_id` | string | yes | dataset_id from `datasets`. Pattern: ^[a-z0-9-]+$.  |

## Details

This API returns metadata and live status information for a specific International Energy Agency (IEA) dataset. It requires a valid `dataset_id` string identifying the collection. The response details data coverage years, access endpoints, licensing terms, and update cadences.

### Use cases

- Verify the minimum and maximum data years currently available before executing a data sync.
- Retrieve the canonical attribution string and CC license requirements for data publication.
- Check the direct API endpoint and standard unit of measurement for a targeted energy series.
- Inspect refresh frequency and cadence schedules to time automated data ingestion pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/iea/dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "world-energy-balances-highlights"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | Yes | dataset_id from `datasets`. Pattern: ^[a-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "count": 1,
  "next_cursor": null,
  "observed_at_ms": 1798476203088,
  "records": [
    {
      "access": "api",
      "api_endpoint": "https://api.iea.org/stats?series=BALANCES",
      "attribution": "IEA (2026), <dataset title>, IEA, Paris, <source_url>, Licence: CC BY 4.0",
      "cadence": "Annual; highlights refreshed once a year around the World Energy Balances release (July/August) with a preliminary latest year.",
      "coverage": {
        "countries": 165,
        "year_max": 2024,
        "year_min": 1990
      },
      "dataset_id": "world-energy-balances-highlights",
      "description": "Free highlights of the IEA World Energy Balances: indigenous production, imports, exports, total energy supply, transformation and total final consumption by...",
      "download_url": "https://www.iea.org/data-and-statistics/data-product/world-energy-balances-highlights",
      "frequency": "A",
      "indicators": [
        "TESbySource"
      ],
      "last_updated": null,
      "license": {
        "spdx": "CC-BY-4.0",
        "url": "https://www.iea.org/terms/creative-commons-cc-licenses"
      },
      "source_updated_at": null,
      "source_url": "https://www.iea.org/data-and-statistics/data-product/world-energy-balances-highlights",
      "title": "World Energy Balances Highlights",
      "unit": "TJ"
    }
  ],
  "retrieved_at": "2026-12-28T16:43:23Z",
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": "https://api.iea.org/stats?series=BALANCES&countries=WORLD&flows=TFC&products=TOTAL",
  "vintage": null,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].dataset_id` | Unique identifier for the IEA dataset matching the query parameter. |
| `records[].api_endpoint` | The primary HTTP endpoint for querying the dataset series directly. |
| `records[].coverage.year_min` | Earliest reporting year currently returned by the dataset, formatted as an integer. |
| `records[].coverage.year_max` | Latest reporting year currently returned by the dataset, formatted as an integer. |
| `records[].coverage.countries` | Total count of distinct countries or geographic entities covered in the dataset. |
| `records[].frequency` | Reporting interval code for the data series, such as 'A' for annual. |
| `records[].unit` | Standard unit of measurement used across the dataset's values, such as 'TJ' for terajoules. |
| `records[].license.spdx` | SPDX standard identifier for the dataset's usage license. |
| `records[].indicators[]` | Available metric and flow identifiers provided within the dataset series. |

### Notes

- The `dataset_id` input must match the regex pattern `^[a-z0-9-]+$` and corresponds to identifiers listed in [iea/datasets](datasets.md).
- Live probe details such as `last_updated` and `source_updated_at` return `null` if the underlying endpoint does not report explicit modification timestamps.
- Once the endpoint, indicators, and coverage years are verified, you can fetch actual time-series observations using [iea/data](data.md).
- Data comes from IEA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/iea/dataset.json`](../../../catalog/models/iea/dataset.json) · Store page: https://www.sandbase.ai/model/iea/dataset
