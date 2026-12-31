# BSE India Shareholding Pattern API: pricing, parameters and code examples

`bseindia/get-shareholding` · data API · BSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bseindia%2Fget-shareholding#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Promoter vs public holding of a company and the quarter ids BSE uses for it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fget-shareholding#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fget-shareholding#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bseindia/get-shareholding", "scripcode": "500325"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bseindia/get-shareholding', {'scripcode': '500325'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bseindia/get-shareholding", {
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
	result, err := c.Run(ctx, "bseindia/get-shareholding", sandbase.Params{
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

Same call via the path form: `POST /v1/api/bseindia/get-shareholding` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `qtrid` | string |  | Quarter id as a decimal string (from the quarters list, e.g. 130.00). When given, the quarter's summary table is included. Pattern: ^[0-9]{1,4}\.[0-9]{2}$.  |
| `scripcode` | string | yes | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$.  |
| `max_quarters` | number |  | How many of the most recent filed quarters to list.  |

## Details

This API returns quarterly shareholding pattern filings for a specified BSE-listed equity, including quarter identifiers, filing timestamps, and links to XBRL documents. When a specific quarter identifier is provided, the response also includes an ownership summary detailing promoter, public, and depository receipt holdings. The API requires a 6-digit BSE scrip code as input.

### Use cases

- Tracking shifts in promoter versus public ownership percentages over consecutive quarters.
- Retrieving links to XBRL-formatted shareholding filings for automated parsing.
- Looking up valid BSE quarter IDs to request granular quarterly holding breakdowns.
- Auditing filing submission times and revision statuses across fiscal years.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bseindia/get-shareholding" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scripcode": "500325"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_quarters` | number | No | How many of the most recent filed quarters to list. |
| `qtrid` | string | No | Quarter id as a decimal string (from the quarters list, e.g. 130.00). When given, the quarter's summary table is included. Pattern: ^[0-9]{1,4}\.[0-9]{2}$. |
| `scripcode` | string | Yes | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798474664843,
  "quarters": [
    {
      "filed_at": "2026-10-21T15:48:32.963",
      "fiscal_year": "2026 - 2027",
      "qtrid": "131.00",
      "quarter": "September 2026",
      "revised_at": null,
      "status": "New",
      "url": "https://www.bseindia.com/stock-share-price/reliance-industries-ltd/reliance/500325/qtrid/131.00/shareholding-pattern/Sep-2026/",
      "xbrl_file": "500325_21102026154832_SHP.xml",
      "xbrl_url": "https://www.bseindia.com/XBRLFILES/SHPXBRLDataXML/500325_21102026154832_SP.html"
    }
  ],
  "scripcode": "500325",
  "summary": null,
  "total_quarters": 107,
  "url": "https://www.bseindia.com/stock-share-price/reliance-industries-ltd/reliance/500325/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the data was recorded. |
| `total_quarters` | Total count of historical shareholding quarters available for the company. |
| `quarters[].qtrid` | BSE decimal identifier for the quarter, formatted with two decimal places. |
| `quarters[].quarter` | Month and year label identifying the ending period of the quarter. |
| `quarters[].fiscal_year` | Applicable fiscal year span for the filing, such as '2026 - 2027'. |
| `quarters[].filed_at` | ISO 8601 timestamp recording when the filing was officially submitted to BSE. |
| `quarters[].status` | Filing status string indicating whether the record is initial ('New') or revised. |
| `quarters[].xbrl_url` | Direct URL to the web-rendered HTML representation of the XBRL filing. |
| `summary` | Summary table of promoter and public holding distributions, which is null unless qtrid is provided in the request. |

### Notes

- The 6-digit scripcode can be found using [bseindia/search-securities](search-securities.md).
- To retrieve the summary object, provide a valid qtrid string matching the pattern ^[0-9]{1,4}\.[0-9]{2}$ (e.g., '130.00').
- Use max_quarters to restrict how many recent quarterly filing records are returned in the quarters array.
- Data comes from BSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bseindia/get-shareholding.json`](../../../catalog/models/bseindia/get-shareholding.json) · Store page: https://www.sandbase.ai/model/bseindia/get-shareholding
