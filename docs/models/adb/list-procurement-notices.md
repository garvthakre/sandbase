# Asian Development Bank List Procurement Notices API: pricing, parameters and code examples

`adb/list-procurement-notices` · data API · Asian Development Bank · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/asian-development-bank.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adb%2Flist-procurement-notices#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring ADB procurement notices, invitations for bids, and tender opportunities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adb%2Flist-procurement-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adb%2Flist-procurement-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adb/list-procurement-notices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adb/list-procurement-notices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adb/list-procurement-notices", {});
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
	result, err := c.Run(ctx, "adb/list-procurement-notices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adb/list-procurement-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of procurement notices to return (default 15).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against notice title and description.  |

## Details

This API retrieves recent Asian Development Bank (ADB) procurement notices, invitations for bids, and tender announcements. It accepts an optional keyword query to filter results alongside a limit parameter to specify the maximum number of items returned.

### Use cases

- Monitoring new international competitive bidding notices for specific sectors or regions.
- Automating alerts for tender announcements matching relevant ADB loan or grant numbers.
- Ingesting tender opportunity feeds into vendor bid-tracking systems.
- Auditing open procurement postings for funded infrastructure development programs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adb/list-procurement-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of procurement notices to return (default 15). |
| `query` | string | No | Optional case-insensitive keyword filter matched against notice title and description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_url": "https://www.adb.org/rss/procurement-notices",
  "items": [
    {
      "description": null,
      "published_at": null,
      "title": "Loan No. 3265-IND: Orissa Integrated Irrigated Agriculture and Water Management Investment Program (OIIAWMIP) - Project 2 [NCB-PAT17-18-19-HLC3-4-MCI2-3]",
      "url": "https://www.adb.org/node/175833"
    }
  ],
  "total_in_feed": 30
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_url` | The URL of the source ADB procurement notices feed. |
| `total_in_feed` | The total number of procurement notices currently present in the feed. |
| `items[]` | A list of procurement notice entries matching the request criteria. |
| `items[].title` | The headline of the notice, typically including the loan/grant identifier, project name, and bid reference code. |
| `items[].url` | The web URL pointing to the notice page on the ADB website. |
| `items[].description` | The summary or body text of the notice, or null if no summary is supplied. |
| `items[].published_at` | The publication date and time of the procurement notice, or null if not provided. |

### Notes

- The limit parameter controls the maximum count of returned notices and defaults to 15.
- The query parameter evaluates search terms against both notice titles and descriptions in a case-insensitive manner.
- Fields such as description and published_at can return null when the upstream entry omits these details.
- For general project status and context related to these bids, query [adb/list-projects](list-projects.md).
- Data comes from Asian Development Bank and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adb/list-procurement-notices.json`](../../../catalog/models/adb/list-procurement-notices.json) · Store page: https://www.sandbase.ai/model/adb/list-procurement-notices
