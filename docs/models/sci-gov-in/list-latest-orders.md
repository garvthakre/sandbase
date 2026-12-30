# Supreme Court of India List Latest Orders API: pricing, parameters and code examples

`sci-gov-in/list-latest-orders` · data API · Supreme Court of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sci-gov-in%2Flist-latest-orders#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring recent Supreme Court of India judgments and daily orders or filtering them by party name, diary number, or type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sci-gov-in%2Flist-latest-orders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sci-gov-in%2Flist-latest-orders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sci-gov-in/list-latest-orders"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sci-gov-in/list-latest-orders', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sci-gov-in/list-latest-orders", {});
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
	result, err := c.Run(ctx, "sci-gov-in/list-latest-orders", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sci-gov-in/list-latest-orders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum entries to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter across party names, case number, or diary number.  |
| `order_type` | string |  | Filter by document type (default 'all').  |

## Details

This API retrieves recently published judgments and daily orders from the Supreme Court of India. It accepts optional filters for document type, text search queries, and result count limits. Responses include case identifiers, issuance dates, and direct links to official PDF files.

### Use cases

- Track newly uploaded daily orders and judgments involving specific parties or corporate entities.
- Retrieve direct PDF links for recent court orders matching a known diary number.
- Feed automated legal compliance systems with daily court rulings filtered by order type.
- Monitor litigation updates across multiple ongoing Supreme Court proceedings using keyword searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sci-gov-in/list-latest-orders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum entries to return (default 25, max 100). |
| `order_type` | string | No | Filter by document type (default 'all'). |
| `query` | string | No | Optional case-insensitive keyword filter across party names, case number, or diary number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "items": [
    {
      "case_title": "SHAILESH KUNTAL VS. SHRISHTI BALYAN - T.P.(Crl.) No. 1341/2026 - Diary Number 76444 / 2026 - 18-Dec-2026 (Uploaded On 24-12-2026 17:25:57)",
      "diary_number": "764442026",
      "order_date": "2026-12-18",
      "order_type": "order",
      "pdf_url": "https://www.sci.gov.in/view-pdf/?diary_no=764442026&type=o&order_date=2026-12-18&from=latest_judgements_order"
    }
  ],
  "order_type": "all",
  "total_count": 28
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of order items returned in the current response payload. |
| `total_count` | The total number of available records matching the specified criteria. |
| `order_type` | The document type filter applied to the request, such as 'all'. |
| `items[]` | An array containing details for each matching judgment or daily order. |
| `items[].case_title` | The full case title string containing party names, case number, diary number, and upload timestamp. |
| `items[].diary_number` | The unique court registry diary number assigned to the case as an unspaced alphanumeric string. |
| `items[].order_date` | The date the order was passed, formatted as YYYY-MM-DD. |
| `items[].order_type` | The classification of the returned document, such as 'order'. |
| `items[].pdf_url` | The full HTTPS URL pointing directly to the order's PDF viewer on sci.gov.in. |

### Notes

- The `limit` parameter controls page size, defaulting to 25 with a maximum allowed value of 100 entries.
- The `query` parameter provides case-insensitive matching across party names, case numbers, and diary numbers.
- For official announcements and procedural updates from the court, refer to [sci-gov-in/list-notices](list-notices.md).
- Data comes from Supreme Court of India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sci-gov-in/list-latest-orders.json`](../../../catalog/models/sci-gov-in/list-latest-orders.json) · Store page: https://www.sandbase.ai/model/sci-gov-in/list-latest-orders
