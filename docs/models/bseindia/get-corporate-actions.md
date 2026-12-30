# BSE India Get Corporate Actions API: pricing, parameters and code examples

`bseindia/get-corporate-actions` · data API · BSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bseindia%2Fget-corporate-actions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Dividend history, upcoming board meetings or annual report links for a scrip.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fget-corporate-actions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fget-corporate-actions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bseindia/get-corporate-actions", "scripcode": "500325"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bseindia/get-corporate-actions', {'scripcode': '500325'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bseindia/get-corporate-actions", {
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
	result, err := c.Run(ctx, "bseindia/get-corporate-actions", sandbase.Params{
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

Same call via the path form: `POST /v1/api/bseindia/get-corporate-actions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `scripcode` | string | yes | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$.  |

## Details

This API retrieves corporate action history, board meeting schedules, and annual report filing links for a BSE-listed company. It requires a single 6-digit BSE security identifier (`scripcode`). The response provides details such as dividend amounts, ex-dates, meeting agendas, and direct PDF URLs.

### Use cases

- Tracking historical dividend amounts and ex-dates for stock yield calculations.
- Monitoring upcoming board meeting dates to anticipate earnings releases and corporate decisions.
- Downloading official annual report PDF documents for financial statement analysis.
- Identifying past bonus issues and stock distributions to adjust historical price and volume data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bseindia/get-corporate-actions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scripcode": "500325"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `scripcode` | string | Yes | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "actions": [
    {
      "amount": 6,
      "details": "6.00",
      "ex_date": "05 Jun 2026",
      "payment_date": "2026-07-19T00:00:00",
      "purpose": "Final Dividend",
      "purpose_code": "DP",
      "record_date": "RD 05/06/2026"
    }
  ],
  "annual_reports": [
    {
      "authorised_at": "2026-05-28T13:37:02.723",
      "pdf_url": "https://www.bseindia.com/xml-data/corpfiling/AttachHis/cc08294f-ec68-4f15-aaa4-c14a3c4bdfb2.pdf",
      "status": "New",
      "year": "2026"
    }
  ],
  "board_meetings": [
    {
      "date": "2026-10-30T00:00:00",
      "purpose": "General"
    }
  ],
  "currency": "INR",
  "name": "Reliance Industries Ltd",
  "observed_at_ms": 1798474662753,
  "scripcode": "500325",
  "url": "https://www.bseindia.com/stock-share-price/reliance-industries-ltd/reliance/500325/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `actions[].purpose` | Description of the corporate event, such as a final dividend or bonus issue. |
| `actions[].amount` | Cash distribution amount per share in the reported currency, or null for non-cash events. |
| `actions[].ex_date` | Ex-benefit date in DD Mon YYYY format indicating when the stock begins trading without entitlement. |
| `actions[].payment_date` | ISO 8601 timestamp for the dividend distribution payment date, or null if not applicable. |
| `annual_reports[].pdf_url` | Direct URL to download the annual report PDF file from the BSE filing repository. |
| `annual_reports[].year` | Four-digit financial year associated with the filed annual report. |
| `board_meetings[].date` | ISO 8601 timestamp of the scheduled board meeting date. |
| `board_meetings[].purpose` | Agenda item or primary topic scheduled for the board meeting, such as 'Results' or 'General'. |

### Notes

- The `scripcode` parameter must be an exact 6-digit numeric string, which can be found using [bseindia/search-securities](search-securities.md).
- Non-cash corporate actions, like bonus share issues, return null for both `amount` and `details`.
- Date values appear in inconsistent formats across sections: `ex_date` is formatted as DD Mon YYYY, while meeting and authorization dates use ISO 8601 timestamps.
- Data comes from BSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bseindia/get-corporate-actions.json`](../../../catalog/models/bseindia/get-corporate-actions.json) · Store page: https://www.sandbase.ai/model/bseindia/get-corporate-actions
