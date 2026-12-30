# FDIC BankFind Suite Deposits API: pricing, parameters and code examples

`banks-data-fdic/deposits` · data API · FDIC BankFind Suite · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-bankfind-suite.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banks-data-fdic%2Fdeposits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Deposit market share: how much each bank holds in a city, county, state or MSA, or where one bank's deposits sit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Fdeposits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Fdeposits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banks-data-fdic/deposits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banks-data-fdic/deposits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banks-data-fdic/deposits", {});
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
	result, err := c.Run(ctx, "banks-data-fdic/deposits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banks-data-fdic/deposits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cert` | number |  | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is…  |
| `city` | string |  | Exact city, matched against `CITYBR` as BankFind stores it, case included (`Sioux Falls`, not `sioux falls`). Pattern: ^[^"\\]+$.  |
| `year` | number |  | One survey year (deposits as of June 30), 1994 onward. Not combinable with `from_year` / `to_year`.  |
| `state` | string |  | Two-letter state or territory code, matched against `STALPBR`, the branch's state. Pattern: ^[A-Za-z]{2,3}$.  |
| `cursor` | string |  | next_cursor from the previous page of the same query (the record offset).  |
| `fields` | array |  | Projection: column names to return instead of the default set, e.g. ["NAMEBR", "CITYBR", "DEPSUMBR", "ASSET"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's…  |
| `filters` | string |  | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to…  |
| `sort_by` | array |  | Columns to sort by, in priority order, e.g. ["DEPSUMBR"]. Defaults to `YEAR` then `DEPSUMBR`, descending. Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is…  |
| `to_year` | number |  | Latest survey year to include.  |
| `from_year` | number |  | Earliest survey year to include.  |
| `page_size` | number |  | Records per page.  |
| `sort_order` | string |  | Direction for every sort column. Defaults to the direction of the default sort.  |

## Details

This API returns annual branch-level deposit records from the FDIC Summary of Deposits survey for every FDIC-insured institution as of June 30 each year since 1994. Each record reports branch location details, branch deposits, and institution-level metadata such as total assets and charter information. Queries can be filtered by FDIC certificate number (`cert`), survey year or year range, branch geographic location (`city`, `state`), or raw Lucene filter expressions (`filters`).

### Use cases

- Calculate bank deposit market share across specific cities, counties, metropolitan areas, or states.
- Track the geographic expansion, branch consolidation, and deposit growth of an individual banking institution over time.
- Identify the largest individual bank branches by deposit volume within a target market or nationwide.
- Map branch network locations using geographic coordinates alongside branch deposit figures.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banks-data-fdic/deposits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cert` | number | No | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is not_found. |
| `city` | string | No | Exact city, matched against `CITYBR` as BankFind stores it, case included (`Sioux Falls`, not `sioux falls`). Pattern: ^[^"\\]+$. |
| `cursor` | string | No | next_cursor from the previous page of the same query (the record offset). |
| `fields` | array<string> | No | Projection: column names to return instead of the default set, e.g. ["NAMEBR", "CITYBR", "DEPSUMBR", "ASSET"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's column definitions are at https://api.fdic.gov/banks/docs/. |
| `filters` | string | No | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to exclude, `AND`/`OR` between terms. Column names are upper case and values match exactly as stored, case included. An unknown column matches nothing (an empty result, not an error); a syntax error is invalid_input. |
| `from_year` | number | No | Earliest survey year to include. |
| `page_size` | number | No | Records per page. |
| `sort_by` | array<string> | No | Columns to sort by, in priority order, e.g. ["DEPSUMBR"]. Defaults to `YEAR` then `DEPSUMBR`, descending. Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is invalid_input. |
| `sort_order` | string | No | Direction for every sort column. Defaults to the direction of the default sort. |
| `state` | string | No | Two-letter state or territory code, matched against `STALPBR`, the branch's state. Pattern: ^[A-Za-z]{2,3}$. |
| `to_year` | number | No | Latest survey year to include. |
| `year` | number | No | One survey year (deposits as of June 30), 1994 onward. Not combinable with `from_year` / `to_year`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": "deposits",
  "filters": null,
  "index_created_at": "2026-09-18T13:38:54Z",
  "next_cursor": "25",
  "observed_at_ms": 1798474949827,
  "offset": 0,
  "records": [
    {
      "ADDRESBR": "390 Madison Ave",
      "ADDRESS": "1111 Polaris Pkwy",
      "ASSET": 4091315000,
      "BKCLASS": "N",
      "BKMO": 0,
      "BRCENM": null,
      "BRNUM": 544,
      "BRSERTYP": 11,
      "CALL": "CALL",
      "CB": 0,
      "CBSA_DIV_NAMB": "New York-Jersey City-White Plains, NY-NJ",
      "CERT": 628,
      "CHARTER": "FED",
      "CHRTAGNN": "Comptroller of the Currency",
      "CHRTAGNT": "OCC",
      "CITY": "Columbus",
      "CITY2BR": "New York",
      "CITYBR": "New York",
      "CITYHCR": "NEW YORK",
      "CLCODE": 3,
      "CNTRYNA": "United States",
      "CNTRYNAB": "United States",
      "CNTYNAMB": "New York",
      "CNTYNUMB": 61,
      "CONSOLD": null,
      "CSABR": 408,
      "CSANAMBR": "New York-Newark, NY-NJ-CT-PA",
      "DENOVO": 0,
      "DEPDOM": 2226790000,
      "DEPSUM": 0,
      "DEPSUMBR": 759452554,
      "DIVISIONB": 35614,
      "DOCKET": 0,
      "ESCROW": null,
      "FDICDBS": 9,
      "FDICNAME": "Chicago",
      "FED": 4,
      "FEDNAME": "Cleveland",
      "HCTMULT": "MULT",
      "ID": "2026_628_544"
    }
  ],
  "search": null,
  "sort_by": [
    "YEAR"
  ],
  "sort_order": "desc",
  "source_url": "https://api.fdic.gov/banks/sod?sort_by=YEAR%2CDEPSUMBR%2CCERT%2CBRNUM&sort_order=DESC&limit=25&offset=0",
  "total_count": 2898836
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].ID` | Unique record identifier composed of the survey year, FDIC certificate number, and branch number. |
| `records[].CERT` | FDIC certificate number identifying the parent banking institution. |
| `records[].NAMEFULL` | Legal name of the FDIC-insured institution. |
| `records[].NAMEBR` | Name assigned to the specific branch location. |
| `records[].CITYBR` | City where the branch is physically located. |
| `records[].STALPBR` | Two-letter postal abbreviation for the state or territory where the branch is located. |
| `records[].DEPSUMBR` | Total deposits held at the branch as of June 30, denominated in thousands of dollars. |
| `records[].ASSET` | Total consolidated assets of the parent institution, denominated in thousands of dollars. |
| `records[].YEAR` | Survey year for the deposit record, beginning in 1994. |
| `total_count` | Total number of branch deposit records matching the query parameters across all pages. |

### Notes

- Deposit figures (`DEPSUMBR`) and institution assets (`ASSET`) are reported in thousands of dollars.
- Specify an individual survey year with `year` (1994 onward) or a range using `from_year` and `to_year`; combining `year` with range parameters is not supported.
- Pagination is offset-based; pass the `next_cursor` string from the previous page into `cursor` on subsequent requests.
- To look up valid institution certificate numbers (`cert`), use the [banks-data-fdic/institutions](institutions.md) API.
- Data comes from FDIC BankFind Suite and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banks-data-fdic/deposits.json`](../../../catalog/models/banks-data-fdic/deposits.json) · Store page: https://www.sandbase.ai/model/banks-data-fdic/deposits
