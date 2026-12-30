# FDIC BankFind Suite Locations API: pricing, parameters and code examples

`banks-data-fdic/locations` · data API · FDIC BankFind Suite · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-bankfind-suite.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banks-data-fdic%2Flocations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Where a bank has branches, or which banks have offices in a city, ZIP or state.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Flocations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Flocations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banks-data-fdic/locations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banks-data-fdic/locations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banks-data-fdic/locations", {});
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
	result, err := c.Run(ctx, "banks-data-fdic/locations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banks-data-fdic/locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit ZIP code of the office. Pattern: ^[0-9]{5}$.  |
| `cert` | number |  | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is…  |
| `city` | string |  | Exact city, matched against `CITY` as BankFind stores it, case included (`Sioux Falls`, not `sioux falls`). Pattern: ^[^"\\]+$.  |
| `state` | string |  | Two-letter state or territory code, matched against `STALP`, the office's state. Pattern: ^[A-Za-z]{2,3}$.  |
| `cursor` | string |  | next_cursor from the previous page of the same query (the record offset).  |
| `fields` | array |  | Projection: column names to return instead of the default set, e.g. ["ADDRESS", "CITY", "LATITUDE", "LONGITUDE", "SERVTYPE_DESC"]. The identity columns are always added and every record carries `ID`. An unknown name is…  |
| `filters` | string |  | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to…  |
| `sort_by` | array |  | Columns to sort by, in priority order, e.g. ["ESTYMD"]. Defaults to `CERT`, then office number ascending (main office first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or…  |
| `page_size` | number |  | Records per page.  |
| `sort_order` | string |  | Direction for every sort column. Defaults to the direction of the default sort.  |

## Details

This API returns active main offices and branch locations for FDIC-insured institutions, including street addresses, coordinates, service types, and established dates. Queries can be filtered using geographic parameters like city, state, and ZIP code, or by an institution's FDIC certificate number. It supports field projection, Lucene-style filter strings, and cursor-based pagination.

### Use cases

- Map all active branch locations for a single institution using its FDIC certificate number.
- List every bank office currently operating within a specific city, state, or ZIP code.
- Filter locations by service category to separate brick-and-mortar branches from limited-service offices.
- Retrieve geographic coordinates and CBSA metadata to analyze local banking market coverage.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banks-data-fdic/locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cert` | number | No | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is not_found. |
| `city` | string | No | Exact city, matched against `CITY` as BankFind stores it, case included (`Sioux Falls`, not `sioux falls`). Pattern: ^[^"\\]+$. |
| `cursor` | string | No | next_cursor from the previous page of the same query (the record offset). |
| `fields` | array<string> | No | Projection: column names to return instead of the default set, e.g. ["ADDRESS", "CITY", "LATITUDE", "LONGITUDE", "SERVTYPE_DESC"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's column definitions are at https://api.fdic.gov/banks/docs/. |
| `filters` | string | No | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to exclude, `AND`/`OR` between terms. Column names are upper case and values match exactly as stored, case included. An unknown column matches nothing (an empty result, not an error); a syntax error is invalid_input. |
| `page_size` | number | No | Records per page. |
| `sort_by` | array<string> | No | Columns to sort by, in priority order, e.g. ["ESTYMD"]. Defaults to `CERT`, then office number ascending (main office first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is invalid_input. |
| `sort_order` | string | No | Direction for every sort column. Defaults to the direction of the default sort. |
| `state` | string | No | Two-letter state or territory code, matched against `STALP`, the office's state. Pattern: ^[A-Za-z]{2,3}$. |
| `zip` | string | No | Five-digit ZIP code of the office. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": "locations",
  "filters": null,
  "index_created_at": "2026-12-25T12:52:07Z",
  "next_cursor": "25",
  "observed_at_ms": 1798474952007,
  "offset": 0,
  "records": [
    {
      "ACQDATE": null,
      "ADDRESS": "730 N Margaret St",
      "ADDRESS2": "",
      "BKCLASS": "NM",
      "CBSA": "",
      "CBSA_DIV": "",
      "CBSA_DIV_FLG": 0,
      "CBSA_DIV_NO": 0,
      "CBSA_METRO": "0",
      "CBSA_METRO_FLG": 0,
      "CBSA_MICRO_FLG": 0,
      "CBSA_NO": 0,
      "CERT": "10004",
      "CITY": "Markesan",
      "COUNTY": "Green Lake",
      "CSA": "",
      "CSA_FLG": 0,
      "CSA_NO": 0,
      "ESTYMD": "01/20/1910",
      "FI_UNINUM": 6394,
      "ID": "6394",
      "LATITUDE": 43.714717688837,
      "LONGITUDE": -88.989642750933,
      "MAINOFF": 1,
      "MDI_STATUS_CODE": "",
      "MDI_STATUS_DESC": "NONE",
      "NAME": "Ergo Bank",
      "OFFNAME": "Ergo Bank",
      "OFFNUM": 0,
      "RUNDATE": "12/25/2026",
      "SERVTYPE": 11,
      "SERVTYPE_DESC": "Full Service - Brick and Mortar",
      "STALP": "WI",
      "STCNTY": "55047",
      "STNAME": "Wisconsin",
      "UNINUM": 6394,
      "ZIP": "53946"
    }
  ],
  "search": null,
  "sort_by": [
    "CERT"
  ],
  "sort_order": "asc",
  "source_url": "https://api.fdic.gov/banks/locations?sort_by=CERT%2COFFNUM%2CUNINUM&sort_order=ASC&limit=25&offset=0",
  "total_count": 77869
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].CERT` | FDIC certificate number of the parent institution, stored as a string. |
| `records[].UNINUM` | Unique numeric identifier assigned by the FDIC to the individual branch or office. |
| `records[].MAINOFF` | Indicator for whether the record is the main office (1) or a branch office (0). |
| `records[].OFFNAME` | Name of the branch or office facility. |
| `records[].SERVTYPE_DESC` | Description of the facility service type, such as full-service brick and mortar or retail. |
| `records[].ESTYMD` | Original establishment date of the office formatted as an MM/DD/YYYY string. |
| `records[].LATITUDE` | Latitude coordinate of the physical office location in decimal degrees. |
| `records[].LONGITUDE` | Longitude coordinate of the physical office location in decimal degrees. |
| `next_cursor` | Record offset string to pass into the cursor parameter to retrieve the next page of results. |
| `total_count` | Total count of active bank locations matching the applied filters. |

### Notes

- Text searches such as `city` and Lucene expressions in `filters` are case-sensitive and must match BankFind storage conventions exactly.
- Obtain institution certificate IDs through [banks-data-fdic/institutions](institutions.md) before querying branch networks via `cert`.
- This dataset tracks currently operating offices only; use [banks-data-fdic/history](history.md) to investigate historical branch openings and closures.
- Pagination is handled using offset values; provide the returned `next_cursor` string as the `cursor` parameter on subsequent requests.
- Data comes from FDIC BankFind Suite and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banks-data-fdic/locations.json`](../../../catalog/models/banks-data-fdic/locations.json) · Store page: https://www.sandbase.ai/model/banks-data-fdic/locations
