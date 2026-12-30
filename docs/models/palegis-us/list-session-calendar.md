# Pennsylvania General Assembly List Session Calendar API: pricing, parameters and code examples

`palegis-us/list-session-calendar` · data API · Pennsylvania General Assembly · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pennsylvania-general-assembly.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=palegis-us%2Flist-session-calendar#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking active bills scheduled on the Pennsylvania Senate or House floor calendar.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=palegis-us%2Flist-session-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=palegis-us%2Flist-session-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "palegis-us/list-session-calendar"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('palegis-us/list-session-calendar', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("palegis-us/list-session-calendar", {});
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
	result, err := c.Run(ctx, "palegis-us/list-session-calendar", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/palegis-us/list-session-calendar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum calendar items to return (default 25).  |
| `query` | string |  | Optional case-insensitive filter on bill title or description.  |
| `chamber` | string |  | Legislative chamber ('senate' or 'house', default 'senate').  |

## Details

This API retrieves active bills currently scheduled on the Pennsylvania Senate or House floor calendar. It accepts optional parameters to select the legislative chamber, restrict the number of results, or filter bills by keyword in their title or description.

### Use cases

- Monitor upcoming floor debates and votes in the Pennsylvania General Assembly.
- Filter scheduled calendar items to track specific legislation, such as transportation or tax bills.
- Display daily legislative chamber agendas on a public affairs dashboard.
- Receive alerts when high-priority bills are placed on the active voting schedule.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/palegis-us/list-session-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chamber` | string | No | Legislative chamber ('senate' or 'house', default 'senate'). |
| `limit` | number | No | Maximum calendar items to return (default 25). |
| `query` | string | No | Optional case-insensitive filter on bill title or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chamber": "senate",
  "items": [
    {
      "description": "An Act amending Title 75 (Vehicles) of the Pennsylvania Consolidated Statutes, in size, weight and load, further providing for permit for movement during cou...",
      "pub_date": "Thu, 22 Oct 2026 14:31:09 GMT",
      "title": "Senate Bill 481 Printer's Number 2020",
      "url": "https://www.palegis.us/legislation/bills/bill-info?SessYr=2025&SessInd=0&BillBody=S&BillType=B&BillNum=481"
    }
  ],
  "returned": 25,
  "total": 37,
  "url": "https://www.palegis.us/senate/rss/session/calendar"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chamber` | The legislative chamber queried, either 'senate' or 'house'. |
| `returned` | The number of calendar items returned in this response. |
| `total` | The total count of items available on the selected chamber's calendar. |
| `url` | The source RSS feed URL corresponding to the requested chamber calendar. |
| `items[].title` | The bill designation and printer's number, such as 'Senate Bill 481 Printer's Number 2020'. |
| `items[].description` | A summary or formal title describing the legislative act and affected statutes. |
| `items[].pub_date` | The publication timestamp of the calendar entry in GMT format. |
| `items[].url` | The direct URL to the bill's detail page on the official palegis.us website. |

### Notes

- The 'chamber' parameter defaults to 'senate' if omitted, and 'limit' defaults to 25 items.
- The 'query' parameter performs a case-insensitive string match across bill titles and descriptions.
- For detailed legislative history and bill text, look up the bill using [palegis-us/get-bill](get-bill.md).
- Data comes from Pennsylvania General Assembly and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/palegis-us/list-session-calendar.json`](../../../catalog/models/palegis-us/list-session-calendar.json) · Store page: https://www.sandbase.ai/model/palegis-us/list-session-calendar
