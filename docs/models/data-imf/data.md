# IMF Data API: pricing, parameters and code examples

`data-imf/data` · data API · IMF Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/imf-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-imf%2Fdata#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Retrieve observations from any IMF dataflow (BOP current account, ER exchange rates, IL reserves, IMTS bilateral trade, CPI, GFS, FM, WEO) by dimension key.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-imf%2Fdata#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-imf%2Fdata#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-imf/data", "dataflow_id": "IMF.STA:ER"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-imf/data', {'dataflow_id': 'IMF.STA:ER'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-imf/data", {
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
	result, err := c.Run(ctx, "data-imf/data", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-imf/data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `key` | object |  | Dimension -> codes. Dimension names follow the structure (COUNTRY, INDICATOR, FREQUENCY, COUNTERPART_COUNTRY, UNIT, ...); REF_AREA, FREQ and COUNTERPART_AREA are accepted aliases. Omitted dimensions are wildcards.  |
| `cursor` | string |  | Cursor.  |
| `page_size` | number |  | Page size.  |
| `end_period` | string |  | End period.  |
| `dataflow_id` | string | yes | AGENCY:ID, AGENCY:ID(VERSION) or bare id.  |
| `start_period` | string |  | SDMX period: 2020, 2024-Q1, 2025-01.  |
| `last_n_observations` | number |  | Last n observations.  |

## Details

This API retrieves statistical observations from IMF dataflows, including exchange rates, balance of payments, consumer prices, and international trade. It requires a dataflow identifier and a dimension key object mapping dimensions such as country, indicator, and frequency to specific codes. Requests can also be filtered by SDMX-formatted start and end periods.

### Use cases

- Tracking historical monthly exchange rate movements between domestic currencies and the US Dollar.
- Ingesting balance of payments and national reserve observations for cross-country macroeconomic research.
- Monitoring national consumer price index (CPI) series across standardized reporting frequencies.
- Analyzing bilateral international merchandise trade statistics over custom date ranges.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-imf/data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataflow_id": "IMF.STA:ER", "end_period": "2025-03", "key": {"COUNTRY": ["JPN"], "FREQUENCY": ["M"], "INDICATOR": ["USD_XDC"], "TYPE_OF_TRANSFORMATION": ["PA_RT"]}, "start_period": "2025-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Cursor. |
| `dataflow_id` | string | Yes | AGENCY:ID, AGENCY:ID(VERSION) or bare id. |
| `end_period` | string | No | End period. |
| `key` | object | No | Dimension -> codes. Dimension names follow the structure (COUNTRY, INDICATOR, FREQUENCY, COUNTERPART_COUNTRY, UNIT, ...); REF_AREA, FREQ and COUNTERPART_AREA are accepted aliases. Omitted dimensions are wildcards. |
| `last_n_observations` | number | No | Last n observations. |
| `page_size` | number | No | Page size. |
| `start_period` | string | No | SDMX period: 2020, 2024-Q1, 2025-01. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: International Monetary Fund (IMF) Data, https://data.imf.org. IMF terms of use: https://www.imf.org/external/terms.htm",
  "complete": true,
  "dataflow_id": "IMF.STA:ER",
  "dataflow_ref": "IMF.STA,ER",
  "dimensions": [
    "COUNTRY"
  ],
  "next_cursor": null,
  "observed_at_ms": 1798477887232,
  "operation": "data",
  "publication_date": "2026-12-28T06:27:10.266702400Z",
  "record_count": 3,
  "records": [
    {
      "attributes": {
        "ACCESS_SHARING_LEVEL": {
          "code": "PUBLIC_OPEN",
          "name": "Public (Unrestricted)"
        },
        "IFS_FLAG": {
          "code": "true",
          "name": "true"
        },
        "OVERLAP": {
          "code": "OL",
          "name": "Overlapping Indicator"
        },
        "SCALE": {
          "code": "0",
          "name": "Units"
        },
        "SECURITY_CLASSIFICATION": {
          "code": "PUB",
          "name": "Public or Unrestricted"
        }
      },
      "counterpart_area": null,
      "dataflow_id": "IMF.STA:ER",
      "dataflow_ref": "IMF.STA,ER",
      "edition": null,
      "frequency": "M",
      "id": "IMF.STA,ER|JPN.USD_XDC.PA_RT.M|2025-M01",
      "indicator": {
        "code": "USD_XDC",
        "name": "US Dollar per domestic currency"
      },
      "is_estimate": null,
      "last_updated": "2026-12-28T06:27:10.310118900Z",
      "latest_actual_period": null,
      "license": null,
      "obs_status": null,
      "observation_attributes": {
        "DERIVATION_TYPE": {
          "code": "R",
          "name": "Raw data (no derivation)"
        }
      },
      "period_end": "2025-01-31T23:59:59Z",
      "period_start": "2025-01-01T00:00:00Z",
      "publication_date": "2026-12-28T06:27:10.266702400Z",
      "ref_area": {
        "code": "JPN",
        "iso3": "JPN",
        "name": "Japan"
      },
      "scale": "Units",
      "scale_code": "0",
      "sdmx_key": "JPN.USD_XDC.PA_RT.M",
      "series_key": {
        "COUNTRY": "JPN",
        "FREQUENCY": "M",
        "INDICATOR": "USD_XDC",
        "TYPE_OF_TRANSFORMATION": "PA_RT"
      },
      "series_last_updated": null,
      "source_url": "https://api.imf.org/external/sdmx/2.1/data/IMF.STA,ER/JPN.USD_XDC.PA_RT.M?startPeriod=2025-01&endPeriod=2025-03",
      "suggested_citation": null,
      "time_period": "2025-M01",
      "unit": null,
      "value": "0.006393501194080369"
    }
  ],
  "resolved_key": {
    "COUNTRY": [
      "JPN"
    ],
    "FREQUENCY": [
      "M"
    ],
    "INDICATOR": [
      "USD_XDC"
    ],
    "TYPE_OF_TRANSFORMATION": [
      "PA_RT"
    ]
  },
  "retrieved_at": "2026-12-28T17:11:27Z",
  "schema_version": "1.0.0",
  "sdmx_key": "JPN.USD_XDC.PA_RT.M",
  "source_updated_at": "2026-12-28T06:27:10.310118900Z",
  "source_url": "https://api.imf.org/external/sdmx/2.1/data/IMF.STA,ER/JPN.USD_XDC.PA_RT.M?startPeriod=2025-01&endPeriod=2025-03",
  "total_records": 3,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `complete` | Boolean flag indicating whether the query completed successfully across the requested series. |
| `dataflow_id` | The IMF agency and dataflow identifier used for the query, such as 'IMF.STA:ER'. |
| `records[].id` | Unique compound identifier for the specific observation, combining dataflow reference, SDMX series key, and time period. |
| `records[].ref_area.code` | Standardized area or country code associated with the observation, such as 'JPN'. |
| `records[].indicator.name` | Full text description of the economic indicator. |
| `records[].time_period` | The reporting period of the observation in SDMX format, such as '2025-M01'. |
| `records[].value` | The observed numeric value represented as a string. |
| `records[].scale` | Magnitude or unit scale of the observed value, such as 'Units'. |
| `total_records` | Total number of observation records returned in the response. |

### Notes

- To look up valid dataflow identifiers and dimension structures before querying, use [data-imf/dataflows](dataflows.md) and [data-imf/structure](structure.md).
- Invalid dimension codes trigger an invalid_input error listing valid alternatives, while a valid key with no data returns complete=true with an empty records array.
- Dimensions omitted from the key object act as wildcards, and start_period and end_period accept SDMX time expressions like YYYY, YYYY-QX, or YYYY-MM.
- Pagination is controlled using page_size, cursor, and the next_cursor token returned in the response.
- Data comes from IMF Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-imf/data.json`](../../../catalog/models/data-imf/data.json) · Store page: https://www.sandbase.ai/model/data-imf/data
