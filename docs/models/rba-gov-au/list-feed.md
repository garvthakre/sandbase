# Reserve Bank of Australia Announcements Feed API: pricing, parameters and code examples

`rba-gov-au/list-feed` · data API · Reserve Bank of Australia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/reserve-bank-of-australia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rba-gov-au%2Flist-feed#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring latest RBA media releases, monetary policy statements, speeches, or statistical updates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rba-gov-au%2Flist-feed#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rba-gov-au%2Flist-feed#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rba-gov-au/list-feed"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rba-gov-au/list-feed', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rba-gov-au/list-feed", {});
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
	result, err := c.Run(ctx, "rba-gov-au/list-feed", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rba-gov-au/list-feed` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | RBA RSS feed slug (default 'media-releases').  |
| `limit` | number |  | Maximum number of feed items to return (default 15).  |

## Details

This API retrieves items from official Reserve Bank of Australia RSS feeds, covering publications such as media releases, speeches, research papers, and statistical notices. It accepts an optional feed slug and an optional count limit. If no parameters are provided, it defaults to the latest media releases.

### Use cases

- Tracking official RBA monetary policy announcements and media releases in real time.
- Monitoring when new governor speeches or research discussion papers are released.
- Detecting updates and revisions to RBA statistical tables and exchange rates.
- Collecting publication URLs to retrieve full text pages using rba-gov-au/get-page.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rba-gov-au/list-feed" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed` | string | No | RBA RSS feed slug (default 'media-releases'). |
| `limit` | number | No | Maximum number of feed items to return (default 15). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "channel_title": "Reserve Bank of Australia | Media Releases",
  "feed": "media-releases",
  "feed_url": "https://www.rba.gov.au/rss/rss-cb-media-releases.xml",
  "items": [
    {
      "date": "2026-12-10T15:45+10:00",
      "description": "The Reserve Bank of Australia welcomes the announcement by the Treasurer of appointments to the Payments System Board.",
      "title": "Appointments to the Payments System Board",
      "url": "https://www.rba.gov.au/media-releases/2026/mr-26-35.html"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `channel_title` | The title of the RBA RSS feed channel. |
| `feed` | The slug identifier of the returned feed, such as media-releases. |
| `feed_url` | The full URL to the source XML feed on rba.gov.au. |
| `items[]` | A list of individual publication entries from the feed. |
| `items[].date` | Publication date and time formatted in ISO 8601 with a timezone offset. |
| `items[].description` | A summary or abstract describing the published item. |
| `items[].title` | The headline or title of the published item. |
| `items[].url` | The full web URL pointing to the publication on the RBA website. |

### Notes

- The feed parameter defaults to 'media-releases' when not provided.
- The limit parameter controls the maximum number of items returned and defaults to 15.
- You can pass the URL from items[].url into [rba-gov-au/get-page](get-page.md) to retrieve full article contents, or inspect statistical updates using [rba-gov-au/get-statistical-table](get-statistical-table.md).
- Data comes from Reserve Bank of Australia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rba-gov-au/list-feed.json`](../../../catalog/models/rba-gov-au/list-feed.json) · Store page: https://www.sandbase.ai/model/rba-gov-au/list-feed
