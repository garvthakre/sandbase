# FDIC BankFind Suite Institutions API: pricing, parameters and code examples

`banks-data-fdic/institutions` · data API · FDIC BankFind Suite · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-bankfind-suite.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banks-data-fdic%2Finstitutions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a US bank or savings institution and its FDIC certificate number (CERT), which every other function filters on, or list banks by state, size or status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Finstitutions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Finstitutions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banks-data-fdic/institutions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banks-data-fdic/institutions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banks-data-fdic/institutions", {});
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
	result, err := c.Run(ctx, "banks-data-fdic/institutions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banks-data-fdic/institutions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cert` | number |  | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is…  |
| `city` | string |  | Exact city, matched against `CITY` as BankFind stores it, case included (`Sioux Falls`, not `sioux falls`). Pattern: ^[^"\\]+$.  |
| `name` | string |  | Fuzzy name search over current and prior names (BankFind `search=NAME:...`), tolerant of misspelling: `Wells Fargo`, `Silvergate`. Pattern: ^[^"\\]+$.  |
| `state` | string |  | Two-letter state or territory code, matched against `STALP`, the headquarters state. Pattern: ^[A-Za-z]{2,3}$.  |
| `active` | boolean |  | true for institutions open and insured today, false for closed ones. Omit for both.  |
| `cursor` | string |  | next_cursor from the previous page of the same query (the record offset).  |
| `fields` | array |  | Projection: column names to return instead of the default set, e.g. ["ASSET", "DEP", "ROA", "WEBADDR"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's column…  |
| `filters` | string |  | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to…  |
| `sort_by` | array |  | Columns to sort by, in priority order, e.g. ["DEP"] or ["NAME"]. Defaults to `ASSET` descending (largest first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column…  |
| `page_size` | number |  | Records per page.  |
| `sort_order` | string |  | Direction for every sort column. Defaults to the direction of the default sort.  |

## Details

This API retrieves records for open and closed FDIC-insured institutions operating since 1934 from the BankFind dataset. It provides regulatory metadata, headquarters addresses, holding companies, prior names, and latest quarter balance sheet summaries like assets and deposits. Requests can be filtered by FDIC certificate number (CERT), state, city, active status, or fuzzy name search.

### Use cases

- Look up an institution's FDIC certificate number (CERT) to use as an identifier across related datasets.
- Filter banks by state and asset size to build regional market share rankings.
- Track historical name changes and successor entities (ULTCERT) for institutions involved in past mergers.
- Identify the primary regulator, charter class, and holding company for a specific bank.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banks-data-fdic/institutions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active` | boolean | No | true for institutions open and insured today, false for closed ones. Omit for both. |
| `cert` | number | No | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is not_found. |
| `city` | string | No | Exact city, matched against `CITY` as BankFind stores it, case included (`Sioux Falls`, not `sioux falls`). Pattern: ^[^"\\]+$. |
| `cursor` | string | No | next_cursor from the previous page of the same query (the record offset). |
| `fields` | array<string> | No | Projection: column names to return instead of the default set, e.g. ["ASSET", "DEP", "ROA", "WEBADDR"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's column definitions are at https://api.fdic.gov/banks/docs/. |
| `filters` | string | No | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to exclude, `AND`/`OR` between terms. Column names are upper case and values match exactly as stored, case included. An unknown column matches nothing (an empty result, not an error); a syntax error is invalid_input. |
| `name` | string | No | Fuzzy name search over current and prior names (BankFind `search=NAME:...`), tolerant of misspelling: `Wells Fargo`, `Silvergate`. Pattern: ^[^"\\]+$. |
| `page_size` | number | No | Records per page. |
| `sort_by` | array<string> | No | Columns to sort by, in priority order, e.g. ["DEP"] or ["NAME"]. Defaults to `ASSET` descending (largest first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is invalid_input. |
| `sort_order` | string | No | Direction for every sort column. Defaults to the direction of the default sort. |
| `state` | string | No | Two-letter state or territory code, matched against `STALP`, the headquarters state. Pattern: ^[A-Za-z]{2,3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": "institutions",
  "filters": null,
  "index_created_at": "2026-12-25T13:03:35Z",
  "next_cursor": "25",
  "observed_at_ms": 1798474952050,
  "offset": 0,
  "records": [
    {
      "ACTIVE": 1,
      "ADDRESS": "1111 Polaris Pkwy",
      "ADDRESS2": "",
      "ASSET": 4174631000,
      "BKCLASS": "N",
      "CALLFORM": 31,
      "CB": "0",
      "CBSA": "Columbus, OH",
      "CBSA_DIV": "",
      "CBSA_DIV_FLG": "0",
      "CBSA_DIV_NO": "",
      "CBSA_METRO": "18140",
      "CBSA_METRO_FLG": "1",
      "CBSA_METRO_NAME": "Columbus, OH",
      "CBSA_MICRO_FLG": "0",
      "CBSA_NO": "18140",
      "CERT": 628,
      "CFPBEFFDTE": "2011-07-21",
      "CFPBENDDTE": "9999-12-31",
      "CFPBFLAG": 1,
      "CHANGEC1": 820,
      "CHARTER": "8",
      "CHRTAGNT": "OCC",
      "CITY": "Columbus",
      "CITYHCR": "NEW YORK",
      "CLCODE": "3",
      "CONSERVE": "N",
      "COUNTY": "Delaware",
      "CSA": "Columbus-Marion-Zanesville, OH",
      "CSA_FLG": "1",
      "CSA_NO": "198",
      "DATEUPDT": "11/24/2026",
      "DENOVO": "0",
      "DEP": 2901316000,
      "DEPDOM": 2285468000,
      "DOCKET": "0",
      "EFFDATE": "10/02/2026",
      "ENDEFYMD": "12/31/9999",
      "EQ": "331583000",
      "ESTYMD": "01/01/1824"
    }
  ],
  "search": null,
  "sort_by": [
    "ASSET"
  ],
  "sort_order": "desc",
  "source_url": "https://api.fdic.gov/banks/institutions?sort_by=ASSET%2CCERT&sort_order=DESC&limit=25&offset=0",
  "total_count": 27839
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].CERT` | The institution's unique FDIC certificate number. |
| `records[].NAME` | Current legal name of the insured institution. |
| `records[].ACTIVE` | Institution status indicator, where 1 indicates an active open institution and 0 indicates closed. |
| `records[].ASSET` | Total assets reported for the most recent quarter, expressed in thousands of dollars. |
| `records[].DEP` | Total deposits reported for the most recent quarter, expressed in thousands of dollars. |
| `records[].ROA` | Annualized return on assets expressed as a percentage. |
| `records[].ULTCERT` | FDIC certificate number of the successor institution following a merger or acquisition. |
| `records[].WEBADDR` | Primary website address of the institution. |
| `next_cursor` | Pagination token representing the record offset to pass into subsequent requests. |

### Notes

- Results sort by `ASSET` descending by default; custom sorting requires valid column names in `sort_by`.
- Pagination uses `cursor` populated by the `next_cursor` value from the prior page response.
- Dates are formatted as `MM/DD/YYYY` strings, and financial metrics (such as `ASSET`, `DEP`, and `NETINC`) are reported in thousands of US dollars.
- To retrieve historical quarterly reporting beyond the latest figures, use the CERT with [banks-data-fdic/financials](financials.md).
- Data comes from FDIC BankFind Suite and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banks-data-fdic/institutions.json`](../../../catalog/models/banks-data-fdic/institutions.json) · Store page: https://www.sandbase.ai/model/banks-data-fdic/institutions
