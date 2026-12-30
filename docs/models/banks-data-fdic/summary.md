# FDIC BankFind Suite Summary API: pricing, parameters and code examples

`banks-data-fdic/summary` · data API · FDIC BankFind Suite · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-bankfind-suite.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banks-data-fdic%2Fsummary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

State or national banking totals by year: how many banks a state had, total industry assets or deposits, net income, new charters or failures per year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Fsummary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Fsummary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banks-data-fdic/summary"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banks-data-fdic/summary', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banks-data-fdic/summary", {});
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
	result, err := c.Run(ctx, "banks-data-fdic/summary", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banks-data-fdic/summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | One year. Not combinable with `from_year` / `to_year`.  |
| `state` | string |  | State or territory code matched against `STALP`; `USA` for all states and territories, `US` for the 50 states and DC, `OT` for the territories. Pattern: ^[A-Za-z]{2,3}$.  |
| `cursor` | string |  | next_cursor from the previous page of the same query (the record offset).  |
| `fields` | array |  | Projection: column names to return instead of the default set, e.g. ["BANKS", "ASSET", "DEP", "NETINC"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's…  |
| `filters` | string |  | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to…  |
| `sort_by` | array |  | Columns to sort by, in priority order, e.g. ["ASSET"]. Defaults to `YEAR` descending (latest first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is…  |
| `to_year` | number |  | Latest year to include.  |
| `from_year` | number |  | Earliest year to include.  |
| `page_size` | number |  | Records per page.  |
| `sort_order` | string |  | Direction for every sort column. Defaults to the direction of the default sort.  |
| `charter_group` | string |  | CB for commercial banks, SI for savings institutions. Omit for both (two records per state and year).  |

## Details

This API returns annual aggregate financial and operational statistics for FDIC-insured institutions grouped by state or territory and year since 1934. Results break down metrics such as institution counts, branch numbers, failures, assets, deposits, and income between commercial banks and savings institutions. Queries can filter by state code, year or year range, charter type, and custom field expressions.

### Use cases

- Tracking historical changes in total bank counts, office branches, and new charters within a specific state.
- Evaluating aggregate commercial bank assets, deposits, and loan volumes across the United States over time.
- Analyzing annual net income and net interest margin trends across savings institutions.
- Comparing year-over-year bank failure and merger volumes by state or territory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banks-data-fdic/summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `charter_group` | string | No | CB for commercial banks, SI for savings institutions. Omit for both (two records per state and year). |
| `cursor` | string | No | next_cursor from the previous page of the same query (the record offset). |
| `fields` | array<string> | No | Projection: column names to return instead of the default set, e.g. ["BANKS", "ASSET", "DEP", "NETINC"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's column definitions are at https://api.fdic.gov/banks/docs/. |
| `filters` | string | No | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to exclude, `AND`/`OR` between terms. Column names are upper case and values match exactly as stored, case included. An unknown column matches nothing (an empty result, not an error); a syntax error is invalid_input. |
| `from_year` | number | No | Earliest year to include. |
| `page_size` | number | No | Records per page. |
| `sort_by` | array<string> | No | Columns to sort by, in priority order, e.g. ["ASSET"]. Defaults to `YEAR` descending (latest first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is invalid_input. |
| `sort_order` | string | No | Direction for every sort column. Defaults to the direction of the default sort. |
| `state` | string | No | State or territory code matched against `STALP`; `USA` for all states and territories, `US` for the 50 states and DC, `OT` for the territories. Pattern: ^[A-Za-z]{2,3}$. |
| `to_year` | number | No | Latest year to include. |
| `year` | number | No | One year. Not combinable with `from_year` / `to_year`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": "summary",
  "filters": null,
  "index_created_at": "2026-09-16T13:42:38Z",
  "next_cursor": "25",
  "observed_at_ms": 1798474958392,
  "offset": 0,
  "records": [
    {
      "ACEPT": 0,
      "ADDITIONS": 0,
      "ALLOTHER": 0,
      "ASSET": 1002912,
      "ASSISTED_PAYOUT_FLAG": 0,
      "BANKS": 2,
      "BKPREM": 23207,
      "BRANCHES": 6,
      "BRANCHIN": 2,
      "BRO": 0,
      "BRWDMONY": 0,
      "CALLYM": "202512",
      "CALLYMD": "20251231",
      "CB_SI": "SI",
      "CHARTER_COM_TO_OTHER_FLAG": 0,
      "CHARTER_COM_TO_OTS_FLAG": 0,
      "CHARTER_OTHER_TO_COM_FLAG": 0,
      "CHARTER_OTS_TO_COM_FLAG": 0,
      "CHBAL": 39703,
      "CHBALI": 32792,
      "CONS": 0,
      "CORPBNDS": 179,
      "COUNT": 2,
      "CRLNLS": 214,
      "CUSLI": 0,
      "DDT": 384591,
      "DELETIONS": 0,
      "DEP": 867607,
      "DEPDOM": 867607,
      "DEPFOR": 0,
      "DEPI": 740822,
      "DEPIFOR": 0,
      "DEPIPCCF": 0,
      "DEPIPCF": 0,
      "DEPNI": 126785,
      "DEPNIFOR": 0,
      "DRLNLS": 1081,
      "EAMINTAN": 0,
      "EDEP": 18648,
      "EDEPDOM": 18648
    }
  ],
  "search": null,
  "sort_by": [
    "YEAR"
  ],
  "sort_order": "desc",
  "source_url": "https://api.fdic.gov/banks/summary?sort_by=YEAR%2CSTNAME%2CCB_SI&sort_order=DESC&limit=25&offset=0",
  "total_count": 8107
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of records returned in the current page. |
| `next_cursor` | Cursor string representing the record offset to pass into subsequent requests for the next page. |
| `records[].ID` | Unique record identifier combining charter group, year, and state code, such as 'SI_2025_WY'. |
| `records[].STALP` | Two-letter state or territory abbreviation, or summary region code such as 'USA', 'US', or 'OT'. |
| `records[].YEAR` | The four-digit reporting year represented as a string. |
| `records[].CB_SI` | Charter group category, either 'CB' for commercial banks or 'SI' for savings institutions. |
| `records[].BANKS` | Total count of active reporting institutions for the given year, state, and charter group. |
| `records[].ASSET` | Total year-end assets across reporting institutions, expressed in thousands of dollars. |
| `records[].DEP` | Total year-end deposits across reporting institutions, expressed in thousands of dollars. |
| `records[].NETINC` | Total net income for the reporting year, expressed in thousands of dollars. |

### Notes

- Monetary fields (such as ASSET, DEP, and NETINC) are reported in thousands of dollars.
- Setting `state` to 'USA' returns data for all states and territories combined, 'US' returns the 50 states plus DC, and 'OT' returns US territories.
- The `year` parameter cannot be combined with `from_year` or `to_year`.
- For individual bank-level balance sheet and income data rather than state aggregates, use [banks-data-fdic/financials](financials.md).
- Data comes from FDIC BankFind Suite and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banks-data-fdic/summary.json`](../../../catalog/models/banks-data-fdic/summary.json) · Store page: https://www.sandbase.ai/model/banks-data-fdic/summary
