# HUD USER Fair Market Records Get API: pricing, parameters and code examples

`huduser/records-get` · data API · HUD USER Fair Market · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hud-user-fair-market.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=huduser%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up one county, town or ZIP; also accepts a full source_record_id such as fmr:2027:0100199999.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=huduser%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=huduser%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "huduser/records-get", "dataset": "fmr", "id": "0100199999"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('huduser/records-get', {'dataset': 'fmr', 'id': '0100199999'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("huduser/records-get", {
  "dataset": "fmr",
  "id": "0100199999"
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
	result, err := c.Run(ctx, "huduser/records-get", sandbase.Params{
		"dataset": "fmr",
		"id": "0100199999",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/huduser/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | 10-digit FIPS entity id (0100199999 = Autauga County, AL; 2500343300 = Mount Washington town, MA), a 5-digit ZIP for safmr, or a full source_record_id.  |
| `dataset` | string | yes | fmr: county/metro Fair Market Rents (FY{YY}_FMRs[_revised].xlsx, 4,764 rows); safmr: Small Area FMRs by ZIP (fy{YYYY}_safmrs[_revised].xlsx / FY{YY}_safmrs.xlsx, ~51,900 rows); fmr_history: FMR_All_1983_{YYYY}.csv…  |
| `fiscal_year` | number |  | Fiscal year. fmr/safmr: 2018 or later (the file published for that year, the newest `_revised` file winning); income_limits: 2020 or later; fmr_history: the year column group to unpivot (FY1983 onwards; default the…  |
| `hud_area_code` | string |  | safmr only: the HUD area code when the ZIP belongs to several areas (METRO33860M33860).  |

## Details

This endpoint returns a single HUD housing data record matching a specific geographic identifier or source record ID. Requests require a dataset name and an identifier, such as a 10-digit FIPS code or 5-digit ZIP code. You can optionally specify a fiscal year or a HUD area code to target revisions or multi-area postal codes.

### Use cases

- Look up Fair Market Rent tiers for a specific county or town by its 10-digit FIPS code.
- Retrieve Small Area Fair Market Rent (SAFMR) values for an individual ZIP code.
- Inspect historical rent rates or Section 8 income limits for a given area in a past fiscal year.
- Directly resolve a full composite source_record_id string to fetch unit rent benchmarks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/huduser/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "fmr", "id": "0100199999"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | Yes | fmr: county/metro Fair Market Rents (FY{YY}_FMRs[_revised].xlsx, 4,764 rows); safmr: Small Area FMRs by ZIP (fy{YYYY}_safmrs[_revised].xlsx / FY{YY}_safmrs.xlsx, ~51,900 rows); fmr_history: FMR_All_1983_{YYYY}.csv unpivoted to one record per area and fiscal year (segment key: fiscal_year); income_limits: Section 8 income limits (il/il{YY}/Section8-FY{YY}.xlsx, 4,764 rows). |
| `fiscal_year` | number | No | Fiscal year. fmr/safmr: 2018 or later (the file published for that year, the newest `_revised` file winning); income_limits: 2020 or later; fmr_history: the year column group to unpivot (FY1983 onwards; default the newest year in the file). Omitted: the current publication. |
| `hud_area_code` | string | No | safmr only: the HUD area code when the ZIP belongs to several areas (METRO33860M33860). |
| `id` | string | Yes | 10-digit FIPS entity id (0100199999 = Autauga County, AL; 2500343300 = Mount Washington town, MA), a 5-digit ZIP for safmr, or a full source_record_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset": "fmr",
  "file_url": "https://www.huduser.gov/portal/datasets/fmr/fmr2027/FY27_FMRs.xlsx",
  "fiscal_year": 2027,
  "observed_at_ms": 1798473385246,
  "publication_id": "fmr:2027:257195c16735dd1:0",
  "published_at": "2026-08-26T14:32:43Z",
  "record": {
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
  },
  "source_url": "https://www.huduser.gov/portal/datasets/fmr/fmr2027/FY27_FMRs.xlsx"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Identifier for the specific HUD publication file release containing this data record. |
| `record.fips` | 10-digit FIPS entity identifier representing the state, county, and local jurisdiction. |
| `record.countyname` | Name of the county corresponding to the entity record. |
| `record.hud_area_name` | Name of the HUD-defined metropolitan area or non-metropolitan county designation. |
| `record.fmr_0` | Fair Market Rent for a zero-bedroom (studio) unit, in whole US dollars. |
| `record.fmr_2` | Fair Market Rent for a two-bedroom unit, in whole US dollars. |
| `record.fair_market_rent[]` | Ordered list of Fair Market Rent values across bedroom sizes, in whole US dollars. |
| `record.metro` | Binary indicator showing whether the area is inside a metropolitan statistical area (1) or non-metropolitan (0). |
| `record.population` | Total estimated population count for the designated jurisdiction. |

### Notes

- The id parameter accepts a 10-digit FIPS code, a 5-digit ZIP code (for safmr), or a composite string such as fmr:2027:0100199999.
- When querying the safmr dataset for a ZIP code that crosses multiple metropolitan regions, supply the hud_area_code parameter to resolve the specific area.
- To retrieve multiple records in batch or page through an entire file release, use [huduser/records-list](records-list.md).
- Data comes from HUD USER Fair Market and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/huduser/records-get.json`](../../../catalog/models/huduser/records-get.json) · Store page: https://www.sandbase.ai/model/huduser/records-get
