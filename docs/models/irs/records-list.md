# IRS Records List API: pricing, parameters and code examples

`irs/records-list` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Bulk collection of a table.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/records-list", "table": "state"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/records-list', {'table': 'state'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/records-list", {
  "table": "state"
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
	result, err := c.Run(ctx, "irs/records-list", sandbase.Params{
		"table": "state",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page.  |
| `table` | string | yes | Table.  |
| `cursor` | string |  | Opaque `next_cursor` from the previous page. Pins the publication and the row offset; table and tax_year must match the page it came from.  |
| `tax_year` | number |  | Four-digit tax year. Omitted: the latest year linked for the table.  |

## Details

Returns rows of an IRS Statistics of Income (SOI) table for a specified tax year as a cursor-paginated list. Requests take a target table name, an optional four-digit tax year, and a cursor to advance through pages pinned to a single publication release. All financial amounts across standard fields and the measures map are reported in thousands of USD.

### Use cases

- Export aggregate state-level or county-level Adjusted Gross Income and tax liability figures for historical economic analysis.
- Ingest standardized tax filing volume counts, such as electronic filings or paid preparer usage, across geographic jurisdictions.
- Track deductions, credits, and refund allocations broken down by income brackets using AGI stubs.
- Synchronize complete bulk SOI tables into an internal data warehouse by following pagination cursors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"table": "state"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque `next_cursor` from the previous page. Pins the publication and the row offset; table and tax_year must match the page it came from. |
| `limit` | number | No | Rows per page. |
| `table` | string | Yes | Table. |
| `tax_year` | number | No | Four-digit tax year. Omitted: the latest year linked for the table. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "amount_unit": "thousands_usd",
  "count": 500,
  "next_cursor": "{\"v\":1,\"p\":\"state:2023:c9eca3d2\",\"o\":500,\"l\":{\"table\":\"state\",\"tax_year\":2023,\"latest_tax_year\":2023,\"index_url\":\"https://www.irs.gov/statistics/soi-tax-stat...",
  "offset": 0,
  "publication_id": "state:2023:c9eca3d2",
  "published_at": "2026-08-21T14:12:00Z",
  "records": [
    {
      "agi": 15234086106,
      "agi_stub": 0,
      "business_income": 389534282,
      "capital_gains": 943479996,
      "dividends": 497802404,
      "income_tax_after_credits": 2115085827,
      "interest": 311468789,
      "jurisdiction_id": "US",
      "keys": {
        "state": "US"
      },
      "mars1": 79879620,
      "mars2": 54480420,
      "mars4": 21382000,
      "measures": {
        "A00100": 15234086106,
        "A00200": 10171094747,
        "A00300": 311468789,
        "A00400": 64471481,
        "A00600": 497802404,
        "A00650": 330511932,
        "A00700": 4285242,
        "A00900": 389534282,
        "A01000": 943479996,
        "A01400": 434589540,
        "A01700": 928820112,
        "A02300": 30455671,
        "A02500": 523454692,
        "A02650": 15378445114,
        "A02900": 144359008,
        "A03150": 13326565,
        "A03210": 5204444,
        "A03220": 1139337,
        "A03270": 31114668,
        "A03300": 29493030,
        "A04100": 2727942703,
        "A04200": 62414214,
        "A04450": 2790356888,
        "A04470": 678049857,
        "A04475": 213733168,
        "A04800": 11904975416,
        "A05780": 7565805,
        "A05800": 2266127876,
        "A06500": 2115085827,
        "A07100": 151043533,
        "A07180": 3533047,
        "A07225": 83769784,
        "A07230": 7517401,
        "A07240": 2018110,
        "A07262": 7791024,
        "A07265": 2324249,
        "A07300": 31186906,
        "A09400": 80746376,
        "A09600": 2775547,
        "A10300": 2259884586
      },
      "n2": 293957500,
      "overpayments_refunded": 349346343,
      "period": 2023,
      "publication_id": "state:2023:c9eca3d2",
      "retrieved_at": "2026-12-28T06:58:06Z",
      "returns": 159949000,
      "source_record_id": "state:2023:US:0",
      "source_url": "https://www.irs.gov/pub/irs-soi/23in55cmcsv.csv",
      "table": "state",
      "tax_due": 264455501,
      "tax_year": 2023,
      "taxable_income_base": 11904975416,
      "total_tax_liability": 2259884586,
      "wages": 10171094747
    }
  ],
  "retrieved_at": "2026-12-28T06:58:06Z",
  "source_release_id": "2026-08-21T14:12:00Z crc32:c9eca3d2",
  "source_url": "https://www.irs.gov/pub/irs-soi/23in55cmcsv.csv",
  "table": "state",
  "tax_year": 2023
}
```

### Response fields

| Field | Meaning |
|---|---|
| `amount_unit` | Unit of measurement for monetary values in the response, indicating values are in thousands of USD. |
| `count` | Number of record objects returned in the current page. |
| `next_cursor` | Opaque pagination string required to fetch the next page of results, or null when all rows are retrieved. |
| `publication_id` | Identifier encoding the table, year, and file checksum to pin pagination to an exact release. |
| `records[].jurisdiction_id` | Code identifying the geographic entity represented by the row, such as a state abbreviation or 'US'. |
| `records[].agi_stub` | Numeric bracket identifier classifying the row into an Adjusted Gross Income size category. |
| `records[].returns` | Total count of tax returns filed for the specified jurisdiction and AGI bracket. |
| `records[].agi` | Total Adjusted Gross Income for the cohort, expressed in thousands of USD. |
| `records[].measures` | Key-value dictionary mapping raw SOI column identifiers (such as N-prefixed counts and A-prefixed amounts) to their numeric values. |
| `records[].source_url` | Direct URL to the IRS source CSV file used to generate the record. |

### Notes

- Page through complete datasets by passing the returned `next_cursor` into the `cursor` parameter of subsequent requests until `next_cursor` is null.
- When `cursor` is provided, `table` and `tax_year` must match the values from the initial request; if the underlying IRS release changes mid-pagination, the request fails with `publication_changed`.
- If `tax_year` is omitted, the API defaults to the latest available publication year for the requested table.
- For inspecting individual records or table metadata, see [irs/records-get](records-get.md).
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/records-list.json`](../../../catalog/models/irs/records-list.json) · Store page: https://www.sandbase.ai/model/irs/records-list
