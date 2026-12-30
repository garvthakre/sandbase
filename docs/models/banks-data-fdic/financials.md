# FDIC BankFind Suite Financials API: pricing, parameters and code examples

`banks-data-fdic/financials` · data API · FDIC BankFind Suite · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-bankfind-suite.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banks-data-fdic%2Ffinancials#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A bank's balance sheet, earnings, capital and asset quality over time, or every bank in one quarter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Ffinancials#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Ffinancials#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banks-data-fdic/financials"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banks-data-fdic/financials', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banks-data-fdic/financials", {});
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
	result, err := c.Run(ctx, "banks-data-fdic/financials", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banks-data-fdic/financials` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Latest quarter-end report date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `cert` | number |  | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is…  |
| `from` | string |  | Earliest quarter-end report date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `state` | string |  | Two-letter state or territory code, matched against `STALP`, the headquarters state. Pattern: ^[A-Za-z]{2,3}$.  |
| `cursor` | string |  | next_cursor from the previous page of the same query (the record offset).  |
| `fields` | array |  | Projection: column names to return instead of the default set, e.g. ["ASSET", "DEP", "NETINC", "ROA", "IDT1CER", "DEPUNINS"]. The identity columns are always added and every record carries `ID`. An unknown name is…  |
| `filters` | string |  | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to…  |
| `sort_by` | array |  | Columns to sort by, in priority order, e.g. ["ASSET"]. Defaults to `REPDTE` descending (latest quarter first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is…  |
| `page_size` | number |  | Records per page.  |
| `sort_order` | string |  | Direction for every sort column. Defaults to the direction of the default sort.  |
| `report_date` | string |  | One quarter-end report date, YYYY-MM-DD (`2026-06-30`). Not combinable with `from` / `to`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

Returns quarterly Call Report and Thrift Financial Report financial data for FDIC-insured institutions dating back to March 1984. Each record contains balance sheet, income statement, capital ratio, and asset quality metrics for a single institution and quarter. You can query across all banks for a given report date or track a single institution across quarters using its certificate number.

### Use cases

- Track an individual bank's net income, non-performing loans, and capital ratios across multiple quarters.
- Compare total assets, domestic deposits, and efficiency ratios across all institutions for a specific quarter end.
- Analyze industry-wide exposure to uninsured deposits across reporting dates.
- Screen for institutions meeting specific return on assets (ROA) or regulatory capital thresholds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banks-data-fdic/financials" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cert` | number | No | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is not_found. |
| `cursor` | string | No | next_cursor from the previous page of the same query (the record offset). |
| `fields` | array<string> | No | Projection: column names to return instead of the default set, e.g. ["ASSET", "DEP", "NETINC", "ROA", "IDT1CER", "DEPUNINS"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's column definitions are at https://api.fdic.gov/banks/docs/. |
| `filters` | string | No | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to exclude, `AND`/`OR` between terms. Column names are upper case and values match exactly as stored, case included. An unknown column matches nothing (an empty result, not an error); a syntax error is invalid_input. |
| `from` | string | No | Earliest quarter-end report date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `page_size` | number | No | Records per page. |
| `report_date` | string | No | One quarter-end report date, YYYY-MM-DD (`2026-06-30`). Not combinable with `from` / `to`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `sort_by` | array<string> | No | Columns to sort by, in priority order, e.g. ["ASSET"]. Defaults to `REPDTE` descending (latest quarter first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is invalid_input. |
| `sort_order` | string | No | Direction for every sort column. Defaults to the direction of the default sort. |
| `state` | string | No | Two-letter state or territory code, matched against `STALP`, the headquarters state. Pattern: ^[A-Za-z]{2,3}$. |
| `to` | string | No | Latest quarter-end report date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": "financials",
  "filters": null,
  "index_created_at": "2026-11-19T16:41:28Z",
  "next_cursor": "25",
  "observed_at_ms": 1798474949939,
  "offset": 0,
  "records": [
    {
      "ACTIVE": 1,
      "AOA": 205,
      "AOAR": 0.02040410072658505,
      "ASDROTH": null,
      "ASDRRES": null,
      "ASSET": 10047,
      "ASTEMPM": null,
      "BKCLASS": "NC",
      "BKPREM": 0,
      "CALLFORM": 51,
      "CB": null,
      "CBLRIND": 1,
      "CBSA": "NEW YORK-NEWARK-JERSEY CITY, NY-NJ",
      "CERT": 91407,
      "CHBAL": 1000,
      "CITY": "NEW YORK",
      "COREDEP": 0,
      "DEP": 0,
      "DEPALLEX": 0,
      "DEPBEFEX": 0,
      "DEPCSBQ": 0,
      "DEPDASTR": 0,
      "DEPDOM": 0,
      "DEPFOR": null,
      "DEPIDOM": 0,
      "DEPINS": 0,
      "DEPNIDOM": 0,
      "DEPUNINS": 0,
      "EEFFR": 25.396825396825395,
      "EFFDATE": 20260928,
      "EINTEXP": 0,
      "ELNANTR": 0,
      "ELNATR": 0,
      "ELNATRY": 0,
      "ENDEFYMD": null,
      "EQ": 10040,
      "EQCDIV": 0,
      "EQCDIVNTINC": 0,
      "EQCSTKRX": 10000,
      "EQTOT": 10040
    }
  ],
  "search": null,
  "sort_by": [
    "REPDTE"
  ],
  "sort_order": "desc",
  "source_url": "https://api.fdic.gov/banks/financials?sort_by=REPDTE%2CCERT&sort_order=DESC&limit=25&offset=0",
  "total_count": 1687023
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].ID` | Composite identifier combining the institution's FDIC certificate number and the report date formatted as CERT_YYYYMMDD. |
| `records[].CERT` | FDIC certificate number assigned to the institution. |
| `records[].REPDTE` | Report date representing the end of the financial quarter, formatted as YYYYMMDD. |
| `records[].ASSET` | Total bank assets expressed in thousands of dollars. |
| `records[].DEP` | Total deposits held by the institution expressed in thousands of dollars. |
| `records[].DEPUNINS` | Estimated uninsured deposits held by the institution expressed in thousands of dollars. |
| `records[].NETINC` | Year-to-date net income expressed in thousands of dollars. |
| `records[].ROA` | Annualized return on assets expressed as a percentage. |
| `records[].RBC1AAJ` | Tier 1 leverage capital ratio expressed as a percentage. |
| `next_cursor` | Opaque cursor string representing the record offset to pass into the cursor parameter for subsequent pages. |

### Notes

- Financial monetary amounts are reported in thousands of dollars, while earnings and performance ratios are reported as percentages.
- Filter by `cert` to retrieve time-series reports for an institution; lookup numbers using [institutions](institutions.md).
- Dates for `report_date`, `from`, and `to` require `YYYY-MM-DD` format, though `REPDTE` in returned records is formatted as `YYYYMMDD`.
- For aggregate state or industry-level totals instead of institution-level reports, use [summary](summary.md).
- Data comes from FDIC BankFind Suite and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banks-data-fdic/financials.json`](../../../catalog/models/banks-data-fdic/financials.json) · Store page: https://www.sandbase.ai/model/banks-data-fdic/financials
