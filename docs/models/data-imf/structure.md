# IMF Data Structure API: pricing, parameters and code examples

`data-imf/structure` · data API · IMF Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/imf-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-imf%2Fstructure#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Describe one dataflow: its dimensions in SDMX key order, the concept/codelist each one uses, the codes that currently carry data, attribute ids, series count and time coverage.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-imf%2Fstructure#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-imf%2Fstructure#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-imf/structure", "dataflow_id": "IMF.STA:ER"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-imf/structure', {'dataflow_id': 'IMF.STA:ER'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-imf/structure", {
  "dataflow_id": "IMF.STA:ER"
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
	result, err := c.Run(ctx, "data-imf/structure", sandbase.Params{
		"dataflow_id": "IMF.STA:ER",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-imf/structure` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataflow_id` | string | yes | AGENCY:ID (IMF.RES:WEO), AGENCY:ID(VERSION) (IMF.RES:WEO(6.0.0)) or a bare id (BOP, ER, IMTS, CPI, GFS_SOO, FM, WEO_2025_OCT_VINTAGE).  |

## Details

This API retrieves the structural definition of a specific International Monetary Fund (IMF) dataflow, including its dimensions, allowed codes, series counts, and time coverage. It requires a dataflow identifier, which can be formatted as an agency and ID pair, a versioned identifier, or a bare dataset code. Use this endpoint to inspect how a dataset is indexed before querying actual observations.

### Use cases

- Discover the exact order and position of dimensions required to construct query keys for an IMF dataset.
- Retrieve the list of active country, indicator, and transformation codes that currently contain data.
- Determine the full historical date range and series count available for a dataflow before running bulk extractions.
- Identify data-level attributes such as scale and precision associated with a dataflow definition.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-imf/structure" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataflow_id": "IMF.STA:ER"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataflow_id` | string | Yes | AGENCY:ID (IMF.RES:WEO), AGENCY:ID(VERSION) (IMF.RES:WEO(6.0.0)) or a bare id (BOP, ER, IMTS, CPI, GFS_SOO, FM, WEO_2025_OCT_VINTAGE). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: International Monetary Fund (IMF) Data, https://data.imf.org. IMF terms of use: https://www.imf.org/external/terms.htm",
  "complete": true,
  "next_cursor": null,
  "observed_at_ms": 1798474765743,
  "operation": "structure",
  "record_count": 1,
  "records": [
    {
      "agency": "IMF.STA",
      "attributes": [
        "SCALE"
      ],
      "data_structure": {
        "id": "DSD_ER_PUB",
        "name": "Exchange Rates (ER)"
      },
      "dataflow_id": "IMF.STA:ER",
      "description": "This dataset contains historical exchange rate data between the US Dollar, Special Drawing Rights (SDR), Euro, and various national currencies. It includes b...",
      "dimensions": [
        {
          "code_count": 227,
          "codelist": "urn:sdmx:org.sdmx.infomodel.conceptscheme.Concept=IMF.STA:CS_ER_PUB(5.0.0).COUNTRY",
          "codes": [
            "ABW"
          ],
          "concept": "urn:sdmx:org.sdmx.infomodel.conceptscheme.Concept=IMF.STA:CS_ER_PUB(5.0.0).COUNTRY",
          "id": "COUNTRY",
          "name": "COUNTRY",
          "position": 0
        }
      ],
      "id": "ER",
      "is_final": true,
      "last_updated": null,
      "name": "Exchange Rates (ER)",
      "series_count": 10730,
      "source_url": "https://data.imf.org/en/datasets/IMF.STA:ER",
      "time_dimension": "TIME_PERIOD",
      "time_period_end": "2027-04-01",
      "time_period_start": "1924-01-01",
      "version": "4.0.1"
    }
  ],
  "retrieved_at": "2026-12-28T16:19:25Z",
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": "https://api.imf.org/external/sdmx/2.1/dataflow/IMF.STA/ER/latest?references=children&detail=full",
  "total_records": 1,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].dataflow_id` | Identifier of the dataflow, typically formatted as agency and ID such as 'IMF.STA:ER'. |
| `records[].name` | Full descriptive name of the data structure definition. |
| `records[].time_period_start` | Earliest observation date available in the dataset, formatted as YYYY-MM-DD. |
| `records[].time_period_end` | Latest observation or projection date available in the dataset, formatted as YYYY-MM-DD. |
| `records[].series_count` | Total count of individual data series contained in this dataflow. |
| `records[].dimensions[].position` | Zero-indexed numerical position defining the dimension order within the SDMX key. |
| `records[].dimensions[].id` | Identifier and name of the dimension, such as 'COUNTRY' or 'INDICATOR'. |
| `records[].dimensions[].codes[]` | List of valid codes that currently carry observations for this dimension. |
| `records[].attributes[]` | Array of observation-level or series-level attribute identifiers used by the dataset, such as 'SCALE'. |

### Notes

- The 'dataflow_id' parameter accepts 'AGENCY:ID' (e.g., 'IMF.STA:ER'), 'AGENCY:ID(VERSION)', or a bare identifier like 'ER' or 'BOP'.
- Use the dimensions and allowed codes discovered here to construct valid filter keys when requesting time series data through [data-imf/data](data.md).
- To find valid dataflow identifiers across all available datasets, query the [data-imf/dataflows](dataflows.md) endpoint first.
- Data comes from IMF Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-imf/structure.json`](../../../catalog/models/data-imf/structure.json) · Store page: https://www.sandbase.ai/model/data-imf/structure
