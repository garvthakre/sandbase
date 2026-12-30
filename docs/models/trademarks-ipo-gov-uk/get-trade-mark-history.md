# UK IPO trade mark register Get Trade Mark History API: pricing, parameters and code examples

`trademarks-ipo-gov-uk/get-trade-mark-history` · data API · UK IPO trade mark register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-ipo-trade-mark-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trademarks-ipo-gov-uk%2Fget-trade-mark-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For assignment, ownership-change and status timelines of a known trade mark number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trademarks-ipo-gov-uk%2Fget-trade-mark-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trademarks-ipo-gov-uk%2Fget-trade-mark-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trademarks-ipo-gov-uk/get-trade-mark-history", "number": "UK00003500001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trademarks-ipo-gov-uk/get-trade-mark-history', {'number': 'UK00003500001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trademarks-ipo-gov-uk/get-trade-mark-history", {
  "number": "UK00003500001"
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
	result, err := c.Run(ctx, "trademarks-ipo-gov-uk/get-trade-mark-history", sandbase.Params{
		"number": "UK00003500001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trademarks-ipo-gov-uk/get-trade-mark-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `domain` | string |  | Register domain as the site encodes it (see get_trade_mark).  |
| `number` | string | yes | Trade mark number (UK00003000001, or an international registration number with domain 2) or a pasted case detail / history URL.  |

## Details

This API retrieves the historical record of a UK trade mark, including status transitions, official events such as ownership or representative changes, and chronological amendments to its goods and services. It requires a trade mark number or case URL, and optionally accepts a register domain code.

### Use cases

- Auditing past ownership assignments and transfer history for a specific trade mark.
- Tracking historical modifications made to specification terms and Nice classification classes.
- Reconstructing the lifecycle timeline of a mark from initial filing to publication and registration.
- Verifying dates and recordal reference IDs for past representative or address amendments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trademarks-ipo-gov-uk/get-trade-mark-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"number": "UK00003500001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `domain` | string | No | Register domain as the site encodes it (see get_trade_mark). |
| `number` | string | Yes | Trade mark number (UK00003000001, or an international registration number with domain 2) or a pasted case detail / history URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "detail_url": "https://trademarks.ipo.gov.uk/ipo-tmcase/page/Results/1/UK00003500001",
  "domain": "1",
  "events": [
    {
      "date": "2024-10-02",
      "text": "Full Assignment RC000496264 received on date 23/09/2024 has been recorded, resulting to the change of ownership from SANOFI (id: 1983347, country: FR) to Ope...",
      "type": "Recordal registration. Recordal type: Full assignment"
    }
  ],
  "goods_history": [
    {
      "date_amended": "2020-06-29",
      "goods_services": [
        {
          "class": "5",
          "terms": "Pharmaceutical products; Nutritional supplements; Food supplements for medical use; Creams, sprays, serums, balms and lotions for medical use to prevent or r..."
        }
      ]
    }
  ],
  "number": "UK00003500001",
  "observed_at_ms": 1798437629961,
  "source_url": "https://trademarks.ipo.gov.uk/ipo-tmcase/page/History/1/UK00003500001",
  "status_history": [
    {
      "date": "2020-10-09",
      "status": "Registered"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `events[].date` | The date when the event was recorded by the registry, in YYYY-MM-DD format. |
| `events[].type` | The classification of the event, such as full assignment, owner detail change, or representative edit. |
| `events[].text` | A text summary of the recorded action, including filing dates, recordal reference codes, and party identifiers. |
| `goods_history[].date_amended` | The effective date of a revision to the goods and services list, in YYYY-MM-DD format. |
| `goods_history[].goods_services[].class` | The Nice classification class number as a string. |
| `goods_history[].goods_services[].terms` | The specific list of goods and services registered under the class at that amendment date. |
| `status_history[].date` | The date the trade mark transitioned to the status, in YYYY-MM-DD format. |
| `status_history[].status` | The status applied to the trade mark, such as Pre-Publication, Application Published, or Registered. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was read from the registry. |

### Notes

- Input the trade mark number (e.g., UK00003500001), an international registration number with domain 2, or a pasted case detail/history URL.
- The registry does not provide historical details for international registrations or marks without recorded history; these return a not_found error.
- Trade marks registered before April 2013 may return empty lists for status_history and events.
- To obtain current details or determine the domain value prior to querying history, use [trademarks-ipo-gov-uk/get-trade-mark](get-trade-mark.md).
- Data comes from UK IPO trade mark register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trademarks-ipo-gov-uk/get-trade-mark-history.json`](../../../catalog/models/trademarks-ipo-gov-uk/get-trade-mark-history.json) · Store page: https://www.sandbase.ai/model/trademarks-ipo-gov-uk/get-trade-mark-history
