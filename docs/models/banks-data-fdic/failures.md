# FDIC BankFind Suite Failures API: pricing, parameters and code examples

`banks-data-fdic/failures` · data API · FDIC BankFind Suite · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-bankfind-suite.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banks-data-fdic%2Ffailures#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which banks failed in a period or state, who acquired them, how large they were and what they cost the Deposit Insurance Fund.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Ffailures#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Ffailures#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banks-data-fdic/failures"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banks-data-fdic/failures', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banks-data-fdic/failures", {});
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
	result, err := c.Run(ctx, "banks-data-fdic/failures", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banks-data-fdic/failures` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Latest failure date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `cert` | number |  | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is…  |
| `from` | string |  | Earliest failure date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `state` | string |  | Two-letter state or territory code, matched against `PSTALP`. Pattern: ^[A-Za-z]{2,3}$.  |
| `cursor` | string |  | next_cursor from the previous page of the same query (the record offset).  |
| `fields` | array |  | Projection: column names to return instead of the default set, e.g. ["NAME", "FAILDATE", "COST", "BIDNAME"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's…  |
| `filters` | string |  | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to…  |
| `sort_by` | array |  | Columns to sort by, in priority order, e.g. ["COST"] or ["QBFASSET"]. Defaults to `FAILDATE` descending (most recent first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or…  |
| `page_size` | number |  | Records per page.  |
| `sort_order` | string |  | Direction for every sort column. Defaults to the direction of the default sort.  |

## Details

Returns records of all FDIC-insured bank failures and assistance transactions dating back to 1934. Each record contains details on the failed institution, resolution type, acquiring entity, total assets, total deposits, and estimated losses to the insurance fund. Queries can run without parameters to fetch the latest events or be filtered by certificate number, state, date range, or custom BankFind queries.

### Use cases

- Track all bank failures occurring within a specific state or date range.
- Look up the resolution details, acquiring bank, and transaction structure for a known failed institution.
- Calculate historical estimated losses to the Deposit Insurance Fund across bank failures.
- Analyze the total assets and deposits held by failed banks over various economic cycles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banks-data-fdic/failures" \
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
| `fields` | array<string> | No | Projection: column names to return instead of the default set, e.g. ["NAME", "FAILDATE", "COST", "BIDNAME"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's column definitions are at https://api.fdic.gov/banks/docs/. |
| `filters` | string | No | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to exclude, `AND`/`OR` between terms. Column names are upper case and values match exactly as stored, case included. An unknown column matches nothing (an empty result, not an error); a syntax error is invalid_input. |
| `from` | string | No | Earliest failure date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `page_size` | number | No | Records per page. |
| `sort_by` | array<string> | No | Columns to sort by, in priority order, e.g. ["COST"] or ["QBFASSET"]. Defaults to `FAILDATE` descending (most recent first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is invalid_input. |
| `sort_order` | string | No | Direction for every sort column. Defaults to the direction of the default sort. |
| `state` | string | No | Two-letter state or territory code, matched against `PSTALP`. Pattern: ^[A-Za-z]{2,3}$. |
| `to` | string | No | Latest failure date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": "failures",
  "filters": null,
  "index_created_at": "2026-12-07T19:29:29Z",
  "next_cursor": "25",
  "observed_at_ms": 1798474950015,
  "offset": 0,
  "records": [
    {
      "BANKNO": "",
      "BIDCITY": "RALEIGH",
      "BIDNAME": "FIRST-CITIZENS BANK&TRUST CO",
      "BIDSTATE": "NC",
      "BRDATE": "",
      "BSTATUS": "",
      "CERT": 29566,
      "CHCLASS": "SB",
      "CHCLASS1": "SB",
      "CITY": "EVANSVILLE",
      "CITYST": "EVANSVILLE, IN",
      "CLOSCD": "",
      "COMMENTS": "",
      "COST": null,
      "COSTMOSTRECENTASOF": "",
      "FAILDATE": "11/27/2026",
      "FAILYR": "2026",
      "FIN": "10556",
      "FSL_PROG": "",
      "FUND": "5",
      "ID": "4120",
      "NAME": "UNITED FIDELITY BANK FSB",
      "PSTALP": "IN",
      "PTRDATE": "0",
      "QBFASSET": 5915451,
      "QBFDEP": 5369687,
      "RESDATE": "11/27/2026",
      "RESTYPE": "FAILURE",
      "RESTYPE1": "PA",
      "SAVR": "DIF",
      "TERMI": "",
      "UNINSDEP": "",
      "URL": ""
    }
  ],
  "search": null,
  "sort_by": [
    "FAILDATE"
  ],
  "sort_order": "desc",
  "source_url": "https://api.fdic.gov/banks/failures?sort_by=FAILDATE%2CFIN%2CNAME&sort_order=DESC&limit=25&offset=0",
  "total_count": 4120
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of failure and assistance records matching the query. |
| `next_cursor` | The offset value to supply as the cursor parameter on the next request to fetch the subsequent page of records. |
| `records[].NAME` | Legal name of the failed or assisted financial institution. |
| `records[].CERT` | FDIC certificate number identifying the institution, which may be null for some historical failures. |
| `records[].FAILDATE` | Date the bank failed or received assistance, formatted as M/D/YYYY. |
| `records[].RESTYPE` | Resolution category, such as FAILURE or ASSISTANCE. |
| `records[].BIDNAME` | Name of the acquiring institution that assumed deposits or purchased assets. |
| `records[].QBFASSET` | Total assets of the institution at the time of failure, reported in thousands of dollars. |
| `records[].QBFDEP` | Total deposits of the institution at the time of failure, reported in thousands of dollars. |
| `records[].COST` | Estimated loss to the Deposit Insurance Fund in thousands of dollars, or null if uncalculated. |

### Notes

- Date filters `from` and `to` expect YYYY-MM-DD format, while returned record fields like `FAILDATE` and `RESDATE` are formatted as M/D/YYYY.
- Pagination uses offset tracking via `next_cursor` passed into the `cursor` query parameter alongside a customizable `page_size`.
- Values for financial figures such as `QBFASSET`, `QBFDEP`, and `COST` are expressed in thousands of dollars.
- You can find active institution certificate numbers (`CERT`) to filter this endpoint using [banks-data-fdic/institutions](institutions.md).
- Data comes from FDIC BankFind Suite and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banks-data-fdic/failures.json`](../../../catalog/models/banks-data-fdic/failures.json) · Store page: https://www.sandbase.ai/model/banks-data-fdic/failures
