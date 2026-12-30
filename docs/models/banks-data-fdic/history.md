# FDIC BankFind Suite History API: pricing, parameters and code examples

`banks-data-fdic/history` · data API · FDIC BankFind Suite · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fdic-bankfind-suite.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banks-data-fdic%2Fhistory#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What happened to a bank or its branches over time: when it opened, merged, changed its name or charter, or opened and closed branches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Fhistory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banks-data-fdic%2Fhistory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banks-data-fdic/history"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banks-data-fdic/history', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banks-data-fdic/history", {});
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
	result, err := c.Run(ctx, "banks-data-fdic/history", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banks-data-fdic/history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Latest effective date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `cert` | number |  | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is…  |
| `from` | string |  | Earliest effective date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `name` | string |  | Fuzzy institution name search (BankFind `search=NAME:...`). Pattern: ^[^"\\]+$.  |
| `state` | string |  | Two-letter state or territory code, matched against `PSTALP`, the institution's headquarters state. Pattern: ^[A-Za-z]{2,3}$.  |
| `cursor` | string |  | next_cursor from the previous page of the same query (the record offset).  |
| `fields` | array |  | Projection: column names to return instead of the default set, e.g. ["INSTNAME", "EFFDATE", "CHANGECODE_DESC", "ACQ_INSTNAME", "OFF_NAME"]. The identity columns are always added and every record carries `ID`. An…  |
| `filters` | string |  | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to…  |
| `sort_by` | array |  | Columns to sort by, in priority order, e.g. ["PROCDATE"]. Defaults to `EFFDATE` descending (most recent first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is…  |
| `page_size` | number |  | Records per page.  |
| `sort_order` | string |  | Direction for every sort column. Defaults to the direction of the default sort.  |
| `change_code` | number |  | Event code: 110 new institution, 211 failure of the whole institution, 213 assisted merger, 221 absorption, 223 merger without assistance, 240 voluntary closing, 420 change of chartering agency, 510 legal name change,…  |

## Details

This API returns historical structure change events for FDIC-insured financial institutions and their individual branches. Records cover events such as new bank charters, mergers and acquisitions, failures, relocations, name updates, and branch openings or closings. Queries can be run without parameters or filtered by institution certificate number, change code, name, state, and effective date ranges.

### Use cases

- Track historical branch openings, sales, and closings across specific metropolitan areas or states.
- Monitor bank merger and acquisition activity to trace successor institutions and outgoing entities.
- Audit legal name changes and charter agency conversions for a specific bank over time.
- Analyze bank failure timelines and assisted liquidations across historic economic downturns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banks-data-fdic/history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cert` | number | No | FDIC certificate number, the institution id shared by every BankFind dataset (3511 = Wells Fargo Bank, N.A.; 628 = JPMorgan Chase Bank, N.A.). Find it with `institutions`. A number no institution has ever held is not_found. |
| `change_code` | number | No | Event code: 110 new institution, 211 failure of the whole institution, 213 assisted merger, 221 absorption, 223 merger without assistance, 240 voluntary closing, 420 change of chartering agency, 510 legal name change, 520 relocation, 711 branch opening, 712 branch purchased, 721 branch closing, 722 branch sold, 810 participated in a merger, among others. CHANGECODE_DESC says each in words. |
| `cursor` | string | No | next_cursor from the previous page of the same query (the record offset). |
| `fields` | array<string> | No | Projection: column names to return instead of the default set, e.g. ["INSTNAME", "EFFDATE", "CHANGECODE_DESC", "ACQ_INSTNAME", "OFF_NAME"]. The identity columns are always added and every record carries `ID`. An unknown name is ignored. The FDIC's column definitions are at https://api.fdic.gov/banks/docs/. |
| `filters` | string | No | Raw BankFind filter, ANDed with the other inputs. Lucene-style: `FIELD:value`, `FIELD:"two words"`, `FIELD:("A","B")` for any of several, `FIELD:[low TO high]` for an inclusive range (`*` open), `!(FIELD:value)` to exclude, `AND`/`OR` between terms. Column names are upper case and values match exactly as stored, case included. An unknown column matches nothing (an empty result, not an error); a syntax error is invalid_input. |
| `from` | string | No | Earliest effective date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `name` | string | No | Fuzzy institution name search (BankFind `search=NAME:...`). Pattern: ^[^"\\]+$. |
| `page_size` | number | No | Records per page. |
| `sort_by` | array<string> | No | Columns to sort by, in priority order, e.g. ["PROCDATE"]. Defaults to `EFFDATE` descending (most recent first). Unique tiebreak columns are always appended so offset paging is stable. An unsortable or unknown column is invalid_input. |
| `sort_order` | string | No | Direction for every sort column. Defaults to the direction of the default sort. |
| `state` | string | No | Two-letter state or territory code, matched against `PSTALP`, the institution's headquarters state. Pattern: ^[A-Za-z]{2,3}$. |
| `to` | string | No | Latest effective date to include, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": "history",
  "filters": null,
  "index_created_at": "2026-12-25T11:26:15Z",
  "next_cursor": "25",
  "observed_at_ms": 1798474949737,
  "offset": 0,
  "records": [
    {
      "ACQDATE": "2004-11-13T00:00:00",
      "ACQYEAR": "2004",
      "ACQ_UNINUM": 0,
      "ASSISTED_PAYOUT_FLAG": 0,
      "BANK_INSURED": "Y",
      "CERT": 628,
      "CHANGECODE": 721,
      "CHANGECODE_DESC": "Branch Closing",
      "CHARTAGENT": "OCC",
      "CHARTER_COM_TO_OTHER_FLAG": 0,
      "CHARTER_COM_TO_OTS_FLAG": 0,
      "CHARTER_OTHER_TO_COM_FLAG": 0,
      "CHARTER_OTS_TO_COM_FLAG": 0,
      "CLASS": "N",
      "CLASS_CHANGE_FLAG": 0,
      "CLASS_TYPE": "C",
      "CLASS_TYPE_DESC": "Commercial",
      "CLCODE": 3,
      "CNTYNAME": "Delaware",
      "CNTYNUM": 41,
      "EFFDATE": "2026-12-18T00:00:00",
      "EFFYEAR": "2026",
      "ENDDATE": "9999-12-31T00:00:00",
      "ENDYEAR": "9999",
      "ESTDATE": "1985-04-29T00:00:00",
      "ESTYEAR": "1985",
      "FAILED_COM_TO_COM_FLAG": 0,
      "FAILED_OTHER_TO_COM_FLAG": 0,
      "FAILED_OTS_TO_COM_FLAG": 0,
      "FAILED_OTS_TO_OTS_FLAG": 0,
      "FAILED_RTC_FLAG": 0,
      "FDICREGION": 16,
      "FDICREGION_DESC": "COMPLEX FINANCIAL INSTITUTIONS",
      "FI_EFFDATE": "2026-10-02T00:00:00",
      "FI_EFFYEAR": "2026",
      "FI_UNINUM": 417,
      "FRM_CLASS": "N",
      "FRM_CLASS_TYPE": "C",
      "FRM_CLASS_TYPE_DESC": "Commercial",
      "FRM_CLCODE": 0
    }
  ],
  "search": null,
  "sort_by": [
    "EFFDATE"
  ],
  "sort_order": "desc",
  "source_url": "https://api.fdic.gov/banks/history?sort_by=EFFDATE%2CTRANSNUM%2CCHANGECODE%2CUNINUM&sort_order=DESC&limit=25&offset=0",
  "total_count": 586442
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].CERT` | FDIC certificate number identifying the primary financial institution involved in the change event. |
| `records[].CHANGECODE` | Numeric event identifier indicating the type of structural change (e.g., 721 for branch closing, 110 for new institution). |
| `records[].CHANGECODE_DESC` | Text description corresponding to the event code, such as 'Branch Closing' or 'Merger without assistance'. |
| `records[].EFFDATE` | The date the structural event officially took effect, formatted as an ISO timestamp. |
| `records[].INSTNAME` | Legal name of the institution associated with the event at the time of processing. |
| `records[].OFF_NUM` | Branch or office number assigned by the institution where the event took place. |
| `records[].OFF_PADDR` | Street address of the specific branch or office location. |
| `records[].PROCDATE` | The date the event was recorded and processed by the regulator, formatted as an ISO timestamp. |
| `next_cursor` | Opaque pagination token representing the record offset to pass into the `cursor` parameter for the next page. |
| `count` | The number of change event records returned in the current response page. |

### Notes

- Pagination is offset-based; pass the string returned in `next_cursor` into the `cursor` parameter to fetch subsequent records.
- Dates for `from` and `to` filters must use the `YYYY-MM-DD` format.
- To obtain an institution's certificate number (`cert`) prior to querying history, search by name or location using the [banks-data-fdic/institutions](institutions.md) API.
- Advanced queries can be constructed using Lucene-style filter syntax in the `filters` parameter using uppercase field names (e.g., `OFF_PSTALP:"TX"`).
- Data comes from FDIC BankFind Suite and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banks-data-fdic/history.json`](../../../catalog/models/banks-data-fdic/history.json) · Store page: https://www.sandbase.ai/model/banks-data-fdic/history
