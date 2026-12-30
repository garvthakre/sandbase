# BLS labor statistics Qcew List API: pricing, parameters and code examples

`bls/qcew-list` · data API · BLS labor statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bls-labor-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bls%2Fqcew-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To collect a county, state, MSA or national employment and wage table (area slice), one industry across every area (industry slice), or size-class detail (size slice, Q1), or to fetch the code books for joins.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fqcew-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fqcew-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bls/qcew-list", "code": "30031", "qtr": "1", "slice": "area", "year": "2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bls/qcew-list', {'code': '30031', 'qtr': '1', 'slice': 'area', 'year': '2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bls/qcew-list", {
  "code": "30031",
  "qtr": "1",
  "slice": "area",
  "year": "2026"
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
	result, err := c.Run(ctx, "bls/qcew-list", sandbase.Params{
		"code": "30031",
		"qtr": "1",
		"slice": "area",
		"year": "2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bls/qcew-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `qtr` | string |  | 1-4 for a quarter, a for annual averages. Size slices exist for qtr 1 only. Pattern: ^([1-4]\|[aA])$.  |
| `code` | string |  | The key: area_fips (30031, US000, C1074), industry_code (10, 236, 31-33 or 31_33), or size_code 1-9.  |
| `year` | string |  | 4-digit year (slices answer from 2014; BLS documents the latest five years). Pattern: ^[0-9]{4}$.  |
| `limit` | number |  | Rows per page, default 250.  |
| `slice` | string |  | Which dimension the file is keyed on.  |
| `cursor` | string |  | Opaque `next_cursor` from the previous page (`<offset>@<etag>`). Pass the same year/qtr/slice/code (or titles) with it. A cursor whose slice has since been re-published fails with invalid_input, issue code…  |
| `titles` | string |  | Alternative mode: list a title file instead of a slice. Exclusive with year/qtr/slice/code.  |
| `include_titles` | boolean |  | Join area/industry/ownership/agglevel/size titles onto every row (default true; false saves two upstream fetches).  |

## Details

Returns paginated Quarterly Census of Employment and Wages (QCEW) records sliced by geographic area, industry, or establishment size class. Requests require a four-digit year, a quarter identifier (or 'a' for annual), the slice dimension, and the corresponding area, industry, or size code. Alternatively, it can return complete title reference tables when querying with the titles parameter alone.

### Use cases

- Retrieve county-level employment counts and total quarterly wages across all ownership sectors and industry breakdowns.
- Compare establishment counts and average weekly wages for a single NAICS industry across every US area.
- Analyze private sector employment distribution by establishment size class during the first quarter of a given year.
- Fetch canonical area or industry code lookups to map FIPS and NAICS keys to human-readable names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bls/qcew-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "30031", "qtr": "1", "slice": "area", "year": "2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | No | The key: area_fips (30031, US000, C1074), industry_code (10, 236, 31-33 or 31_33), or size_code 1-9. |
| `cursor` | string | No | Opaque `next_cursor` from the previous page (`<offset>@<etag>`). Pass the same year/qtr/slice/code (or titles) with it. A cursor whose slice has since been re-published fails with invalid_input, issue code publication_changed: restart without a cursor. |
| `include_titles` | boolean | No | Join area/industry/ownership/agglevel/size titles onto every row (default true; false saves two upstream fetches). |
| `limit` | number | No | Rows per page, default 250. |
| `qtr` | string | No | 1-4 for a quarter, a for annual averages. Size slices exist for qtr 1 only. Pattern: ^([1-4]/[aA])$. |
| `slice` | string | No | Which dimension the file is keyed on. |
| `titles` | string | No | Alternative mode: list a title file instead of a slice. Exclusive with year/qtr/slice/code. |
| `year` | string | No | 4-digit year (slices answer from 2014; BLS documents the latest five years). Pattern: ^[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "30031",
  "count": 250,
  "etag": "479bd-6608f5f98900b",
  "kind": "quarterly",
  "last_modified": "Wed, 18 Nov 2026 16:19:20 GMT",
  "mode": "slice",
  "observed_at_ms": 1798477738532,
  "offset": 0,
  "publication_id": "2026:1:479bd-6608f5f98900b",
  "qtr": "1",
  "records": [
    {
      "agglvl_code": "70",
      "agglvl_title": "County, Total Covered",
      "area_fips": "30031",
      "area_title": "Gallatin County, Montana",
      "avg_wkly_wage": 1353,
      "disclosure_code": null,
      "industry_code": "10",
      "industry_title": "10 Total, all industries",
      "kind": "quarterly",
      "lq_avg_wkly_wage": 1,
      "lq_disclosure_code": null,
      "lq_month1_emplvl": 1,
      "lq_month2_emplvl": 1,
      "lq_month3_emplvl": 1,
      "lq_qtrly_contributions": 1,
      "lq_qtrly_estabs": 1,
      "lq_taxable_qtrly_wages": 1,
      "lq_total_qtrly_wages": 1,
      "month1_emplvl": 75382,
      "month2_emplvl": 75462,
      "month3_emplvl": 75114,
      "oty_avg_wkly_wage_chg": 1,
      "oty_avg_wkly_wage_pct_chg": 0.1,
      "oty_disclosure_code": null,
      "oty_month1_emplvl_chg": 1921,
      "oty_month1_emplvl_pct_chg": 2.6,
      "oty_month2_emplvl_chg": 2066,
      "oty_month2_emplvl_pct_chg": 2.8,
      "oty_month3_emplvl_chg": 1601,
      "oty_month3_emplvl_pct_chg": 2.2,
      "oty_qtrly_contributions_chg": -607595,
      "oty_qtrly_contributions_pct_chg": -5.5,
      "oty_qtrly_estabs_chg": 698,
      "oty_qtrly_estabs_pct_chg": 7.4,
      "oty_taxable_qtrly_wages_chg": 69348270,
      "oty_taxable_qtrly_wages_pct_chg": 7.2,
      "oty_total_qtrly_wages_chg": 34163938,
      "oty_total_qtrly_wages_pct_chg": 2.6,
      "own_code": "0",
      "own_title": "Total Covered"
    }
  ],
  "retrieved_at": "2026-12-28T17:08:58Z",
  "size_bytes": 293309,
  "slice": "area",
  "source_url": "https://data.bls.gov/cew/data/api/2026/1/area/30031.csv",
  "total_rows": 1751,
  "year": "2026"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Identifier linking the year, quarter, and data release version tag. |
| `total_rows` | Total count of records present in the full queried data slice. |
| `records[].area_fips` | Five-character FIPS code representing the geographic county, MSA, or state area. |
| `records[].industry_code` | NAICS industry code or high-level domain code associated with the row. |
| `records[].avg_wkly_wage` | Average weekly wage paid per employee in US dollars. |
| `records[].month1_emplvl` | Total monthly employment count recorded during the first month of the quarter. |
| `records[].qtrly_estabs` | Number of reporting establishments operating during the quarter. |
| `records[].total_qtrly_wages` | Total gross wages paid across the quarter expressed in US dollars. |
| `records[].disclosure_code` | Data non-disclosure flag; when set to 'N', employment and wage amounts are null to protect establishment confidentiality while establishment counts remain visible. |

### Notes

- Establishment size slices are only available for quarter 1 (`qtr: '1'`), and annual averages are requested by setting `qtr: 'a'`.
- Pagination cursors lock to the slice's specific ETag; if the BLS re-publishes a revised slice, the cursor will fail with `publication_changed` and require restarting without a cursor.
- Industry codes with hyphens can be submitted using either hyphens or underscores (for example, `31-33` or `31_33`).
- To check data availability or retrieve specific individual record cuts, refer to [qcew-status](qcew-status.md) and [qcew-get](qcew-get.md).
- Data comes from BLS labor statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bls/qcew-list.json`](../../../catalog/models/bls/qcew-list.json) · Store page: https://www.sandbase.ai/model/bls/qcew-list
