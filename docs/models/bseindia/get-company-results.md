# BSE India Get Company Results API: pricing, parameters and code examples

`bseindia/get-company-results` · data API · BSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bseindia%2Fget-company-results#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Headline results for a company, or the detailed P&L lines of one filed quarter (qtrid from list_financial_results or get_shareholding).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fget-company-results#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fget-company-results#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bseindia/get-company-results", "scripcode": "500325"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bseindia/get-company-results', {'scripcode': '500325'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bseindia/get-company-results", {
  "scripcode": "500325"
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
	result, err := c.Run(ctx, "bseindia/get-company-results", sandbase.Params{
		"scripcode": "500325",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bseindia/get-company-results` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `qtrid` | string |  | BSE quarter id as a decimal string, e.g. 130.00 (Jun-2026). When given, the line-item statement for that quarter is included. Pattern: ^[0-9]{1,4}\.[0-9]{2}$.  |
| `scripcode` | string | yes | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$.  |

## Details

This API retrieves financial results for a specific BSE-listed company using its 6-digit scrip code. By default, it returns a quote-page summary covering revenue, net profit, and EPS across the latest two quarters and the previous fiscal year. Providing an optional quarter ID also populates a detailed line-item statement for that specific filing period.

### Use cases

- Displaying quarterly revenue and net profit trends directly on an equity quote page.
- Tracking EPS and cash EPS changes across recent quarters for fundamental stock screening.
- Fetching detailed line-item profit and loss statements for deep financial modeling.
- Extracting direct BSE financial result page URLs for audit and verification workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bseindia/get-company-results" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scripcode": "500325"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `qtrid` | string | No | BSE quarter id as a decimal string, e.g. 130.00 (Jun-2026). When given, the line-item statement for that quarter is included. Pattern: ^[0-9]{1,4}\.[0-9]{2}$. |
| `scripcode` | string | Yes | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "INR",
  "detail": null,
  "name": "Reliance Industries Ltd",
  "observed_at_ms": 1798474662034,
  "scripcode": "500325",
  "summary": {
    "periods": [
      "Sep-26"
    ],
    "result_page_urls": {
      "fiscal_year": "https://www.bseindia.com/corporates/results.aspx?Code=500325&Company=Reliance-Industries-Ltd&qtr=129.50&RType=",
      "latest_quarter": "https://www.bseindia.com/corporates/results.aspx?Code=500325&Company=Reliance-Industries-Ltd&qtr=131.00&RType=",
      "previous_quarter": "https://www.bseindia.com/corporates/results.aspx?Code=500325&Company=Reliance-Industries-Ltd&qtr=130.00&RType="
    },
    "rows": [
      {
        "title": "Revenue",
        "values": [
          174668
        ]
      }
    ],
    "unit": "(in Cr.)"
  },
  "url": "https://www.bseindia.com/stock-share-price/reliance-industries-ltd/reliance/500325/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | The currency of the reported financial figures, such as INR. |
| `detail` | Detailed line-item financial statement for a quarter, populated only when a qtrid parameter is supplied in the request; otherwise null. |
| `name` | The official registered name of the BSE-listed company. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |
| `scripcode` | The 6-digit BSE security identification code passed in the request. |
| `summary.periods[]` | List of reporting period labels corresponding in sequence to the values in each summary row. |
| `summary.result_page_urls.latest_quarter` | Direct URL to the BSE results disclosure page for the most recent reported quarter. |
| `summary.rows[].title` | The financial metric name, such as Revenue, Net Profit, or EPS. |
| `summary.rows[].values[]` | Reported values matching each period in summary.periods, expressed in the units specified by summary.unit. |
| `summary.unit` | The reporting denomination for values in the summary table, typically in INR crore. |

### Notes

- The scripcode parameter must be a 6-digit string, which can be discovered using [bseindia/search-securities](search-securities.md).
- The optional qtrid parameter must follow the decimal string pattern `^[0-9]{1,4}\.[0-9]{2}$` (e.g., 130.00), which can be retrieved from [bseindia/list-financial-results](list-financial-results.md) or [bseindia/get-shareholding](get-shareholding.md).
- When qtrid is omitted, the detail field returns null and only the 3-period summary table is populated.
- Data comes from BSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bseindia/get-company-results.json`](../../../catalog/models/bseindia/get-company-results.json) · Store page: https://www.sandbase.ai/model/bseindia/get-company-results
