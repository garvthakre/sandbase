# BLS labor statistics Qcew Get API: pricing, parameters and code examples

`bls/qcew-get` · data API · BLS labor statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bls-labor-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bls%2Fqcew-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For one establishment/employment/wage cell such as Gallatin County, private ownership, all industries, 2026 Q1, with its location quotients and over-the-year changes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fqcew-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fqcew-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bls/qcew-get", "area_fips": "30031", "industry_code": "10", "own_code": "0", "qtr": "a", "year": "2025"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bls/qcew-get', {'area_fips': '30031', 'industry_code': '10', 'own_code': '0', 'qtr': 'a', 'year': '2025'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bls/qcew-get", {
  "area_fips": "30031",
  "industry_code": "10",
  "own_code": "0",
  "qtr": "a",
  "year": "2025"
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
	result, err := c.Run(ctx, "bls/qcew-get", sandbase.Params{
		"area_fips": "30031",
		"industry_code": "10",
		"own_code": "0",
		"qtr": "a",
		"year": "2025",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bls/qcew-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `qtr` | string | yes | 1-4 or a (annual averages). Pattern: ^([1-4]\|[aA])$.  |
| `year` | string | yes | Pattern: ^[0-9]{4}$.  |
| `own_code` | string | yes | 0, 1, 2, 3, 5, 8 or 9. Pattern: ^[0-9]$.  |
| `area_fips` | string | yes | 5-character area code (30031, 30000, US000, C1074).  |
| `size_code` | string |  | Default 0 (all sizes; area slices carry no other class). Pattern: ^[0-9]$.  |
| `agglvl_code` | string |  | Optional 2-digit aggregation level to disambiguate. Pattern: ^[0-9]{1,2}$.  |
| `industry_code` | string | yes | 10 (all industries), a NAICS code, or a range such as 31-33 / 31_33.  |
| `include_titles` | boolean |  | Join titles (default true).  |

## Details

Returns a single Quarterly Census of Employment and Wages (QCEW) data cell containing establishment counts, employment levels, wages, location quotients, and over-the-year changes. The endpoint requires a target year, quarter or annual indicator, 5-character area FIPS code, ownership code, and industry code. Suppressed metrics are returned as null, and descriptive titles for classification codes are included by default.

### Use cases

- Retrieve annual average employment and total wages for a specific county across all industries.
- Look up location quotients to measure industry employment concentration in a metropolitan statistical area.
- Track over-the-year percentage changes in average weekly wages for private-sector establishments.
- Check annual unemployment insurance contributions and taxable wages for a given local jurisdiction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bls/qcew-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"area_fips": "30031", "industry_code": "10", "own_code": "0", "qtr": "a", "year": "2025"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agglvl_code` | string | No | Optional 2-digit aggregation level to disambiguate. Pattern: ^[0-9]{1,2}$. |
| `area_fips` | string | Yes | 5-character area code (30031, 30000, US000, C1074). |
| `include_titles` | boolean | No | Join titles (default true). |
| `industry_code` | string | Yes | 10 (all industries), a NAICS code, or a range such as 31-33 / 31_33. |
| `own_code` | string | Yes | 0, 1, 2, 3, 5, 8 or 9. Pattern: ^[0-9]$. |
| `qtr` | string | Yes | 1-4 or a (annual averages). Pattern: ^([1-4]/[aA])$. |
| `size_code` | string | No | Default 0 (all sizes; area slices carry no other class). Pattern: ^[0-9]$. |
| `year` | string | Yes | Pattern: ^[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "etag": "42968-6598e1698dcb0",
  "kind": "annual",
  "last_modified": "Fri, 21 Aug 2026 12:50:59 GMT",
  "observed_at_ms": 1798477735862,
  "publication_id": "2025:a:42968-6598e1698dcb0",
  "record": {
    "agglvl_code": "70",
    "agglvl_title": "County, Total Covered",
    "annual_avg_emplvl": 74277,
    "annual_avg_estabs": 9632,
    "annual_avg_wkly_wage": 1356,
    "annual_contributions": 31223804,
    "area_fips": "30031",
    "area_title": "Gallatin County, Montana",
    "avg_annual_pay": 70519,
    "disclosure_code": null,
    "industry_code": "10",
    "industry_title": "10 Total, all industries",
    "kind": "annual",
    "lq_annual_avg_emplvl": 1,
    "lq_annual_avg_estabs": 1,
    "lq_annual_avg_wkly_wage": 1,
    "lq_annual_contributions": 1,
    "lq_avg_annual_pay": 1,
    "lq_disclosure_code": null,
    "lq_taxable_annual_wages": 1,
    "lq_total_annual_wages": 1,
    "oty_annual_avg_emplvl_chg": 1060,
    "oty_annual_avg_emplvl_pct_chg": 1.4,
    "oty_annual_avg_estabs_chg": -155,
    "oty_annual_avg_estabs_pct_chg": -1.6,
    "oty_annual_avg_wkly_wage_chg": 83,
    "oty_annual_avg_wkly_wage_pct_chg": 6.5,
    "oty_annual_contributions_chg": 1374347,
    "oty_annual_contributions_pct_chg": 4.6,
    "oty_avg_annual_pay_chg": 4306,
    "oty_avg_annual_pay_pct_chg": 6.5,
    "oty_disclosure_code": null,
    "oty_taxable_annual_wages_chg": 138144177,
    "oty_taxable_annual_wages_pct_chg": 5.2,
    "oty_total_annual_wages_chg": 390020328,
    "oty_total_annual_wages_pct_chg": 8,
    "own_code": "0",
    "own_title": "Total Covered",
    "publication_id": "2025:a:42968-6598e1698dcb0",
    "qtr": "A"
  },
  "retrieved_at": "2026-12-28T17:08:55Z",
  "source_url": "https://data.bls.gov/cew/data/api/2025/a/area/30031.csv"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `record.area_title` | Descriptive name of the geographic area matching the requested FIPS code. |
| `record.annual_avg_estabs` | Count of average active business establishments within the area and industry for the year. |
| `record.annual_avg_emplvl` | Average monthly employment level across the specified period. |
| `record.annual_avg_wkly_wage` | Average weekly wage in whole dollars. |
| `record.total_annual_wages` | Total annual wages paid across all covered workers in nominal dollars. |
| `record.lq_annual_avg_emplvl` | Location quotient for annual average employment relative to the national baseline. |
| `record.oty_annual_avg_emplvl_pct_chg` | Over-the-year percentage change in the annual average employment level. |
| `record.disclosure_code` | BLS suppression code indicating non-disclosure for confidentiality reasons, or null when data is published. |

### Notes

- The quarter parameter accepts values 1 through 4 or 'a'/'A' for full annual averages.
- Requests return a not_found error status for unknown areas or missing series, with an issue code of not_published if the period has not yet been released.
- If the combination of area, ownership, industry, and size is ambiguous, specify agglvl_code to select the exact aggregation level.
- To check data availability before requesting specific cells, query [bls/qcew-status](qcew-status.md).
- Data comes from BLS labor statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bls/qcew-get.json`](../../../catalog/models/bls/qcew-get.json) · Store page: https://www.sandbase.ai/model/bls/qcew-get
