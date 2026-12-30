# Supreme Court of the United States List Orders API: pricing, parameters and code examples

`supremecourt/list-orders` · data API · Supreme Court of the United States · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-the-united-states.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=supremecourt%2Flist-orders#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when retrieving Supreme Court order lists, miscellaneous orders, and PDF links for a term.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=supremecourt%2Flist-orders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=supremecourt%2Flist-orders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "supremecourt/list-orders"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('supremecourt/list-orders', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("supremecourt/list-orders", {});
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
	result, err := c.Run(ctx, "supremecourt/list-orders", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/supremecourt/list-orders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string |  | Two-digit October Term code (e.g. '24', '25') or four-digit year ('2024'). Defaults to '25'.  |
| `limit` | number |  | Maximum number of orders to return. Defaults to 50.  |

## Details

This API retrieves U.S. Supreme Court Orders of the Court, including miscellaneous orders and direct links to official PDF files. It accepts an optional October Term identifier and a limit to control the number of records returned.

### Use cases

- Download official Supreme Court order list PDFs published during a specific term.
- Track miscellaneous orders and procedural rulings issued by the Court.
- Monitor newly released Court actions on pending petitions and administrative matters.
- Archive historical order documents alongside docket data for legal research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/supremecourt/list-orders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of orders to return. Defaults to 50. |
| `term` | string | No | Two-digit October Term code (e.g. '24', '25') or four-digit year ('2024'). Defaults to '25'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "date": "10/01/26 Miscellaneous Order 10/01/26 Miscellaneous Order 09/29/26 Miscellaneous Order 09/29/26 Miscellaneous Order 09/29/26 Miscellaneous Order 09/29/26 Mis...",
      "pdf_url": "https://www.supremecourt.gov/orders/courtorders/100126zr1_j4el.pdf",
      "title": "Miscellaneous Order"
    }
  ],
  "source_url": "https://www.supremecourt.gov/orders/ordersofthecourt/25",
  "term": "25",
  "total_count": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | An array containing order entries matching the requested term and limit. |
| `items[].date` | The date or concatenated date and description text associated with the order, or null if omitted. |
| `items[].pdf_url` | The direct URL to the official Supreme Court PDF document for the order. |
| `items[].title` | The title or classification of the order document, such as 'Miscellaneous Order'. |
| `source_url` | The official Supreme Court webpage URL from which the order data was extracted. |
| `term` | The October Term identifier used for the query, matching a two-digit or four-digit year format. |
| `total_count` | The total number of order records returned in the response items array. |

### Notes

- The term parameter accepts a two-digit code (such as '24' or '25') or a four-digit year ('2024'), defaulting to '25' if omitted.
- The limit parameter controls the maximum number of items returned and defaults to 50.
- To review full case proceedings or signed rulings referenced in court actions, combine this endpoint with [supremecourt/get-docket](get-docket.md) or [supremecourt/list-slip-opinions](list-slip-opinions.md).
- Data comes from Supreme Court of the United States and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/supremecourt/list-orders.json`](../../../catalog/models/supremecourt/list-orders.json) · Store page: https://www.sandbase.ai/model/supremecourt/list-orders
