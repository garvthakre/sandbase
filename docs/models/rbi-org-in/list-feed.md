# Reserve Bank of India Publications Feed API: pricing, parameters and code examples

`rbi-org-in/list-feed` · data API · Reserve Bank of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/reserve-bank-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rbi-org-in%2Flist-feed#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing latest RBI notifications, master directions, press releases, speeches, or tenders with optional keyword filtering.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rbi-org-in%2Flist-feed#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rbi-org-in%2Flist-feed#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rbi-org-in/list-feed"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rbi-org-in/list-feed', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rbi-org-in/list-feed", {});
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
	result, err := c.Run(ctx, "rbi-org-in/list-feed", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rbi-org-in/list-feed` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | Official RBI RSS feed to read (default 'notifications').  |
| `limit` | number |  | Maximum number of feed items to return (default 10, max 50).  |
| `query` | string |  | Optional keyword filter on item title or summary.  |

## Details

This API retrieves structured listings of recent circulars, press releases, speeches, and tenders published by the Reserve Bank of India (RBI). It accepts an optional feed category identifier, an item count limit, and an optional keyword search query. Requests with an empty body default to returning the most recent notifications.

### Use cases

- Monitor newly published master directions and regulatory circulars for banking compliance updates.
- Track official RBI press releases and policy speeches for changes in macroeconomic stance.
- Filter official tenders by keyword to identify procurement and operational opportunities.
- Build automated alerts for digital payment guidelines and customer protection mandates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rbi-org-in/list-feed" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed` | string | No | Official RBI RSS feed to read (default 'notifications'). |
| `limit` | number | No | Maximum number of feed items to return (default 10, max 50). |
| `query` | string | No | Optional keyword filter on item title or summary. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed": "notifications",
  "feed_title": "NOTIFICATIONS FROM RBI",
  "feed_url": "https://www.rbi.org.in/notifications_rss.xml",
  "items": [
    {
      "link": "https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13808&Mode=0",
      "pub_date": "Thu, 24 Dec 2026 16:50:00",
      "summary": "RBI/DPSS/2026-27/485 CO.DPSS.POLC.No.S993/02-10-007/2026-2027 December 24, 2026 Reserve Bank of India (Payment Systems - Miscellaneous) Directions, 2026 Tabl...",
      "title": "Reserve Bank of India (Payment Systems – Miscellaneous) Directions, 2026"
    }
  ],
  "total_matches": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed` | The internal identifier of the requested RBI RSS feed category, such as 'notifications'. |
| `feed_title` | The display name of the selected RSS feed as defined by the RBI. |
| `feed_url` | The source XML URL of the official RBI feed. |
| `items` | A list of individual document entries matching the feed and filter parameters. |
| `items[].title` | The headline or subject line of the published notification or document. |
| `items[].pub_date` | The publication date and time formatted as an RFC 822 date-time string. |
| `items[].summary` | A brief text excerpt or document reference header summarizing the entry. |
| `items[].link` | The direct web URL to view the full document on the official RBI website. |
| `total_matches` | The total count of items returned in the current response. |

### Notes

- The 'limit' parameter accepts integer values up to a maximum of 50, defaulting to 10 if omitted.
- The 'query' parameter performs a case-insensitive keyword match across document titles and summaries.
- To retrieve the full text content of a notification found in the feed, use the document URL with [rbi-org-in/get-document](get-document.md).
- Data comes from Reserve Bank of India and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rbi-org-in/list-feed.json`](../../../catalog/models/rbi-org-in/list-feed.json) · Store page: https://www.sandbase.ai/model/rbi-org-in/list-feed
