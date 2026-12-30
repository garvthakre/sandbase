# IRS Records Get API: pricing, parameters and code examples

`irs/records-get` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up one geography and AGI stub for a table and tax year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/records-get", "source_record_id": "state:2023:US:0"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/records-get', {'source_record_id': 'state:2023:US:0'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/records-get", {
  "source_record_id": "state:2023:US:0"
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
	result, err := c.Run(ctx, "irs/records-get", sandbase.Params{
		"source_record_id": "state:2023:US:0",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `source_record_id` | string | yes | `{table}:{tax_year}:{geo}:{agi_stub}`: geo is the two-letter state code, the 5-digit county FIPS, the 5-digit ZIP code or the CBSA code. Pattern:…  |

## Details

Returns a single IRS Statistics of Income (SOI) row containing aggregate tax return metrics for a specific geographic area and Adjusted Gross Income (AGI) bracket. The endpoint requires a structured source record identifier that specifies the table, tax year, geographic code, and AGI stub.

### Use cases

- Retrieve aggregate income and tax metrics for a specific county or state in a given tax year.
- Look up tax filing statistics for an individual AGI bracket or overall totals (AGI stub 0).
- Extract specific IRS SOI line-item counts and amounts using the standardized measures object.
- Verify detailed filing status counts (MARS fields) and refund totals for a target ZIP code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source_record_id": "state:2023:US:0"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `source_record_id` | string | Yes | `{table}:{tax_year}:{geo}:{agi_stub}`: geo is the two-letter state code, the 5-digit county FIPS, the 5-digit ZIP code or the CBSA code. Pattern: ^(state/county/county_noagi/zip/zip_noagi/cbsa):[0-9]{4}:[A-Za-z0-9]{2,5}:[0-9]{1,2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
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
  "retrieved_at": "2026-12-28T07:25:34Z",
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
```

### Response fields

| Field | Meaning |
|---|---|
| `source_record_id` | The unique colon-delimited identifier combining the table, tax year, geography code, and AGI stub. |
| `agi` | Total adjusted gross income reported across all returns in the specified segment, in thousands of dollars or raw dollars as reported by the table. |
| `agi_stub` | The income class bracket index, where 0 represents all brackets combined. |
| `returns` | Total count of tax returns filed for this segment (equivalent to measure N1). |
| `wages` | Total salaries and wages reported across returns in this segment. |
| `total_tax_liability` | Total tax liability across all returns in the record. |
| `measures` | Key-value mapping of IRS SOI variable codes (e.g., A-prefixed amounts and N-prefixed return counts) to their numeric values. |
| `keys.state` | The state or national jurisdiction code associated with the geographic filter. |
| `source_url` | Direct URL to the IRS SOI CSV source publication file. |

### Notes

- The `source_record_id` parameter must match the pattern `^(state|county|county_noagi|zip|zip_noagi|cbsa):[0-9]{4}:[A-Za-z0-9]{2,5}:[0-9]{1,2}$`.
- Geographic codes can be a two-letter state code, a 5-digit county FIPS code, a 5-digit ZIP code, or a CBSA code.
- To browse and discover multiple records instead of fetching a single known row, use [irs/records-list](records-list.md).
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/records-get.json`](../../../catalog/models/irs/records-get.json) · Store page: https://www.sandbase.ai/model/irs/records-get
