# OECD Data Explorer SDMX API Records List API: pricing, parameters and code examples

`sdmx-oecd/records-list` · data API · OECD Data Explorer SDMX API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oecd-data-explorer-sdmx-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sdmx-oecd%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get OECD numbers for a country and period: G20 or national quarterly exports/imports (DF_IMTS, DF_BOP), tax revenue as % of GDP (DF_RSOECD), social spending (DF_SOCX_AGG), household saving or sector accounts (DF_QSA).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sdmx-oecd%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sdmx-oecd%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sdmx-oecd/records-list", "dataflow": "OECD.SDD.TPS:DSD_IMTS@DF_IMTS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sdmx-oecd/records-list', {'dataflow': 'OECD.SDD.TPS:DSD_IMTS@DF_IMTS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sdmx-oecd/records-list", {
  "dataflow": "OECD.SDD.TPS:DSD_IMTS@DF_IMTS"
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
	result, err := c.Run(ctx, "sdmx-oecd/records-list", sandbase.Params{
		"dataflow": "OECD.SDD.TPS:DSD_IMTS@DF_IMTS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sdmx-oecd/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `key` | string |  | Raw SDMX series key in dimension order (see structure_get); empty position = wildcard, `+` joins codes. Prefer `filters`, which cannot get the positions wrong. Pattern: ^(all\|[A-Za-z0-9_@+.-]*)$.  |
| `cursor` | string |  | `next_cursor` from the previous page; pins the dataflow version and segment hash.  |
| `filters` | object |  | Codes per dimension id, e.g. {"REF_AREA": "USA", "FREQ": "Q", "TRADE_FLOW": ["X", "M"]}. Countries go in REF_AREA as ISO3 codes; dimensions left out are wildcards. structure_get lists the dimension ids and the codes…  |
| `dataflow` | string | yes | AGENCY:ID(VERSION) or AGENCY:ID (latest), e.g. OECD.CTP.TPS:DSD_REV_COMP_OECD@DF_RSOECD.  |
| `page_size` | number |  | Page size.  |
| `end_period` | string |  | Pattern: ^[0-9]{4}(-(0[1-9]\|1[0-2]\|Q[1-4]\|S[12]\|W[0-5][0-9])(-(0[1-9]\|[12][0-9]\|3[01]))?)?$.  |
| `start_period` | string |  | Pattern: ^[0-9]{4}(-(0[1-9]\|1[0-2]\|Q[1-4]\|S[12]\|W[0-5][0-9])(-(0[1-9]\|[12][0-9]\|3[01]))?)?$.  |

## Details

This endpoint returns statistical observation records from an OECD SDMX dataflow. Queries require a dataflow identifier and accept dimension criteria either through a structured `filters` map or a raw SDMX series `key`. Optional `start_period` and `end_period` parameters restrict the time horizon of returned data.

### Use cases

- Retrieve quarterly merchandise export and import growth figures for G20 economies and individual member states.
- Fetch annual tax revenue as a percentage of GDP across multiple countries from Revenue Statistics dataflows.
- Extract social expenditure aggregates to compare welfare spending across OECD member nations.
- Monitor quarterly sector accounts and household savings rates over designated multi-quarter ranges.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sdmx-oecd/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataflow": "OECD.SDD.TPS:DSD_IMTS@DF_IMTS", "end_period": "2023-Q4", "filters": {"FREQ": "Q", "REF_AREA": "G20", "TRADE_FLOW": "M"}, "start_period": "2023-Q1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous page; pins the dataflow version and segment hash. |
| `dataflow` | string | Yes | AGENCY:ID(VERSION) or AGENCY:ID (latest), e.g. OECD.CTP.TPS:DSD_REV_COMP_OECD@DF_RSOECD. |
| `end_period` | string | No | Pattern: ^[0-9]{4}(-(0[1-9]/1[0-2]/Q[1-4]/S[12]/W[0-5][0-9])(-(0[1-9]/[12][0-9]/3[01]))?)?$. |
| `filters` | object | No | Codes per dimension id, e.g. {"REF_AREA": "USA", "FREQ": "Q", "TRADE_FLOW": ["X", "M"]}. Countries go in REF_AREA as ISO3 codes; dimensions left out are wildcards. structure_get lists the dimension ids and the codes with data. Use instead of `key`. |
| `key` | string | No | Raw SDMX series key in dimension order (see structure_get); empty position = wildcard, `+` joins codes. Prefer `filters`, which cannot get the positions wrong. Pattern: ^(all/[A-Za-z0-9_@+.-]*)$. |
| `page_size` | number | No | Page size. |
| `start_period` | string | No | Pattern: ^[0-9]{4}(-(0[1-9]/1[0-2]/Q[1-4]/S[12]/W[0-5][0-9])(-(0[1-9]/[12][0-9]/3[01]))?)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: OECD Data Explorer, https://data-explorer.oecd.org/ (SDMX API https://sdmx.oecd.org/public/rest/). OECD terms: https://www.oecd.org/en/about/terms-co...",
  "count": 16,
  "dataflow_ref": "OECD.SDD.TPS:DSD_IMTS@DF_IMTS(1.0)",
  "end_period": "2023-Q4",
  "key": "G20..M..Q...",
  "next_cursor": null,
  "obs_count": 16,
  "observed_at_ms": 1798476787644,
  "offset": 0,
  "publication_id": "OECD.SDD.TPS:DSD_IMTS@DF_IMTS(1.0)|sha256:cd99afb814132186a51cc837aa1a4b86b37496146c129207a8c69dd27f33896b",
  "records": [
    {
      "attributes": {
        "CURRENCY": "_Z",
        "DECIMALS": "2",
        "OBS_STATUS": "A",
        "PRICES": "V",
        "UNIT_MULT": "0"
      },
      "dataflow_ref": "OECD.SDD.TPS:DSD_IMTS@DF_IMTS(1.0)",
      "dimensions": {
        "ADJUSTMENT": "Y",
        "COUNTERPART_AREA": "W",
        "FREQ": "Q",
        "PRODUCT_TYPE": "C",
        "REF_AREA": "G20",
        "TRADE_FLOW": "M",
        "TRANSFORMATION": "G1",
        "UNIT_MEASURE": "PC"
      },
      "mapped": null,
      "obs_value": -0.5615981,
      "publication_id": "OECD.SDD.TPS:DSD_IMTS@DF_IMTS(1.0)|sha256:cd99afb814132186a51cc837aa1a4b86b37496146c129207a8c69dd27f33896b",
      "retrieved_at": "2026-12-28T16:53:07Z",
      "series_key": "G20.W.M.C.Q.PC.Y.G1",
      "source_record_id": "oecd:OECD.SDD.TPS:DSD_IMTS@DF_IMTS(1.0):G20.W.M.C.Q.PC.Y.G1:2023-Q1",
      "source_url": "https://sdmx.oecd.org/public/rest/data/OECD.SDD.TPS,DSD_IMTS@DF_IMTS,1.0/G20.W.M.C.Q.PC.Y.G1?startPeriod=2023-Q1&endPeriod=2023-Q1",
      "time_period": "2023-Q1"
    }
  ],
  "retrieved_at": "2026-12-28T16:53:07Z",
  "segment_hash": "cd99afb814132186a51cc837aa1a4b86b37496146c129207a8c69dd27f33896b",
  "source_url": "https://sdmx.oecd.org/public/rest/data/OECD.SDD.TPS,DSD_IMTS@DF_IMTS,1.0/G20..M..Q...?startPeriod=2023-Q1&endPeriod=2023-Q4",
  "start_period": "2023-Q1",
  "total_records": 16,
  "version": "1.0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataflow_ref` | Identifier and version of the queried OECD dataflow. |
| `publication_id` | Composite identifier of the dataflow release and segment hash, used to detect underlying publication updates. |
| `records[].series_key` | Canonical dot-separated SDMX dimension key identifying the time series. |
| `records[].time_period` | Observation period for the record, formatted as a year, quarter (such as `2023-Q1`), or month. |
| `records[].obs_value` | Reported numerical measurement value for the observation. |
| `records[].dimensions` | Object mapping all SDMX dimension names to their active codes for this series, including `REF_AREA` and `FREQ`. |
| `records[].attributes` | Object containing observation-level metadata codes such as `OBS_STATUS`, `UNIT_MULT`, and `DECIMALS`. |
| `records[].source_record_id` | Unique record identifier referencing the agency, dataflow version, series key, and observation time period. |

### Notes

- To identify valid dataflow IDs and their dimension codes prior to querying, consult [sdmx-oecd/dataflows-list](dataflows-list.md) and [sdmx-oecd/codelist-get](codelist-get.md).
- Selections exceeding 50,000 observations are rejected; narrow queries by adding dimension codes to `filters` or narrowing `start_period` and `end_period`.
- Pagination is handled via `cursor`, which encodes the `next_cursor` value and pins the dataflow version to prevent data mixing if the dataset is refreshed during paging.
- Invalid dimension names or codes without observations return an `invalid_input` error listing valid alternatives, while valid filter combinations that yield no observations return `not_found`.
- Data comes from OECD Data Explorer SDMX API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sdmx-oecd/records-list.json`](../../../catalog/models/sdmx-oecd/records-list.json) · Store page: https://www.sandbase.ai/model/sdmx-oecd/records-list
