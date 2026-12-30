# HUD USER Fair Market Records List API: pricing, parameters and code examples

`huduser/records-list` · data API · HUD USER Fair Market · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hud-user-fair-market.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=huduser%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Bulk collection of FMRs, Small Area FMRs, FMR history or income limits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=huduser%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=huduser%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "huduser/records-list", "dataset": "fmr"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('huduser/records-list', {'dataset': 'fmr'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("huduser/records-list", {
  "dataset": "fmr"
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
	result, err := c.Run(ctx, "huduser/records-list", sandbase.Params{
		"dataset": "fmr",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/huduser/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset` | string | yes | fmr: county/metro Fair Market Rents (FY{YY}_FMRs[_revised].xlsx, 4,764 rows); safmr: Small Area FMRs by ZIP (fy{YYYY}_safmrs[_revised].xlsx / FY{YY}_safmrs.xlsx, ~51,900 rows); fmr_history: FMR_All_1983_{YYYY}.csv…  |
| `page_size` | number |  | Page size.  |
| `fiscal_year` | number |  | Fiscal year. fmr/safmr: 2018 or later (the file published for that year, the newest `_revised` file winning); income_limits: 2020 or later; fmr_history: the year column group to unpivot (FY1983 onwards; default the…  |
| `continuation` | string |  | next_cursor of the previous page (`publication_id\|file_url\|fiscal_year\|offset`).  |

## Details

This API retrieves paginated records from HUD USER bulk datasets, including standard Fair Market Rents, Small Area FMRs, FMR historical series, and Section 8 income limits. Requests require a target dataset and accept optional parameters for fiscal year, page size, and a continuation cursor.

### Use cases

- Downloading complete county- and metro-level Fair Market Rent listings for a specific fiscal year.
- Extracting Small Area Fair Market Rents by ZIP code for local voucher program administration.
- Ingesting Section 8 area median income and income limit thresholds across all US housing markets.
- Reconstructing longitudinal rent trends using unpivoted multi-year FMR history series.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/huduser/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "fmr"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | next_cursor of the previous page (`publication_id/file_url/fiscal_year/offset`). |
| `dataset` | string | Yes | fmr: county/metro Fair Market Rents (FY{YY}_FMRs[_revised].xlsx, 4,764 rows); safmr: Small Area FMRs by ZIP (fy{YYYY}_safmrs[_revised].xlsx / FY{YY}_safmrs.xlsx, ~51,900 rows); fmr_history: FMR_All_1983_{YYYY}.csv unpivoted to one record per area and fiscal year (segment key: fiscal_year); income_limits: Section 8 income limits (il/il{YY}/Section8-FY{YY}.xlsx, 4,764 rows). |
| `fiscal_year` | number | No | Fiscal year. fmr/safmr: 2018 or later (the file published for that year, the newest `_revised` file winning); income_limits: 2020 or later; fmr_history: the year column group to unpivot (FY1983 onwards; default the newest year in the file). Omitted: the current publication. |
| `page_size` | number | No | Page size. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns": [
    "stusps"
  ],
  "count": 500,
  "dataset": "fmr",
  "file_fiscal_year": 2027,
  "file_url": "https://www.huduser.gov/portal/datasets/fmr/fmr2027/FY27_FMRs.xlsx",
  "fiscal_year": 2027,
  "has_more": true,
  "next_offset": 500,
  "observed_at_ms": 1798473385358,
  "offset": 0,
  "publication_id": "fmr:2027:257195c16735dd1:0",
  "published_at": "2026-08-26T14:32:43Z",
  "records": [
    {
      "county_town_name": null,
      "countyname": "Autauga County",
      "dataset": "fmr",
      "fair_market_rent": [
        986
      ],
      "fips": "0100199999",
      "fiscal_year": 2027,
      "fmr_0": 986,
      "fmr_1": 1003,
      "fmr_2": 1150,
      "fmr_3": 1476,
      "fmr_4": 1708,
      "geo_id": "0100199999",
      "hud_area_code": "METRO33860M33860",
      "hud_area_name": "Montgomery, AL MSA",
      "metro": 1,
      "period": "FY2027",
      "population": 59947,
      "population_year": 2024,
      "publication_id": "fmr:2027:257195c16735dd1:0",
      "retrieved_at": "2026-12-28T15:56:25Z",
      "source_record_id": "fmr:2027:0100199999",
      "source_url": "https://www.huduser.gov/portal/datasets/fmr/fmr2027/FY27_FMRs.xlsx",
      "state": "01",
      "stusps": "AL"
    }
  ],
  "source_url": "https://www.huduser.gov/portal/datasets/fmr/fmr2027/FY27_FMRs.xlsx",
  "total_records": 4764
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Unique identifier representing the specific file version and release published by HUD. |
| `total_records` | Total count of data rows present in the full dataset file. |
| `has_more` | Boolean indicating whether additional records exist beyond the current page. |
| `records[].source_record_id` | Unique identifier for the record constructed from dataset, year, and geographic FIPS code. |
| `records[].fips` | Ten-digit FIPS code for the county or geographic entity. |
| `records[].hud_area_code` | HUD-defined metropolitan area or non-metropolitan county identifier. |
| `records[].fair_market_rent[]` | List of monthly rent values in US dollars ordered by bedroom count, typically covering zero through four bedrooms. |
| `records[].population` | Estimated resident population for the area as reported by the publisher. |
| `records[].metro` | Metropolitan status flag, where 1 denotes a metropolitan area and 0 denotes a non-metropolitan area. |

### Notes

- Pagination is pinned to a specific file ETag; if HUD replaces the underlying file mid-traversal, requests fail with a publication_changed error and must be restarted from offset 0 without a continuation token.
- The dataset parameter accepts fmr (FY 2018+), safmr (FY 2018+), fmr_history (FY 1983+), or income_limits (FY 2020+).
- Passing fmr_history unpivots multi-year historical files to emit one record per geographic area and fiscal year.
- To look up targeted individual records rather than traversing full listings, use [huduser/records-get](records-get.md), or check upstream publication freshness using [huduser/source-status](source-status.md).
- Data comes from HUD USER Fair Market and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/huduser/records-list.json`](../../../catalog/models/huduser/records-list.json) · Store page: https://www.sandbase.ai/model/huduser/records-list
