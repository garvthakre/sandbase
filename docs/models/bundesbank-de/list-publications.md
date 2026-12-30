# Deutsche Bundesbank Statistics & List Publications API: pricing, parameters and code examples

`bundesbank-de/list-publications` · data API · Deutsche Bundesbank Statistics & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/deutsche-bundesbank-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bundesbank-de%2Flist-publications#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking recent Deutsche Bundesbank monetary policy announcements, monthly report topics, executive speeches, research discussion papers, and open market tenders.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bundesbank-de%2Flist-publications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bundesbank-de%2Flist-publications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bundesbank-de/list-publications"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bundesbank-de/list-publications', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bundesbank-de/list-publications", {});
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
	result, err := c.Run(ctx, "bundesbank-de/list-publications", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bundesbank-de/list-publications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | Bundesbank RSS feed channel (default 'latest').  |
| `limit` | number |  | Maximum items to return (default 10).  |
| `query` | string |  | Optional case-insensitive keyword filter on title or summary.  |

## Details

This API retrieves recent English-language publications, news, speeches, research discussion papers, and open market operations from Deutsche Bundesbank RSS feeds. It accepts optional parameters to choose a specific feed channel, cap the number of returned items, and filter results by keyword.

### Use cases

- Monitor official Deutsche Bundesbank press releases regarding changes to key interest rates and monetary policy.
- Track newly published economic forecasts and research discussion papers for macroeconomic analysis.
- Ingest executive speeches and public statements into financial news and compliance feeds.
- Follow announcements regarding Bundesbank open market operations and liquidity tenders.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bundesbank-de/list-publications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed` | string | No | Bundesbank RSS feed channel (default 'latest'). |
| `limit` | number | No | Maximum items to return (default 10). |
| `query` | string | No | Optional case-insensitive keyword filter on title or summary. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed": "latest",
  "feed_title": "Latest",
  "items": [
    {
      "published_at": "Tue, 22 Dec 2026 12:00:00 GMT",
      "summary": "The Deutsche Bundesbank calculates the basic rate of interest pursuant to Section 247(1) of the German Civil Code (Bürgerliches Gesetzbuch) and publishes its...",
      "title": "Announcement of the basic rate of interest as of 1 January 2027: adjustment to 2.02 %",
      "url": "https://www.bundesbank.de/en/press/press-releases/announcement-of-the-basic-rate-of-interest-as-of-1-january-2027-adjustment-to-2-02--1019712"
    }
  ],
  "returned": 10,
  "total": 10,
  "url": "https://www.bundesbank.de/service/rss/en/633306/feed.rss"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed` | The identifier of the requested Bundesbank RSS feed channel, such as 'latest'. |
| `feed_title` | The human-readable title of the selected RSS channel. |
| `url` | The direct source URL of the queried Bundesbank RSS XML feed. |
| `returned` | The total number of publication entries included in the current response. |
| `total` | The total number of matching items available in the queried feed. |
| `items[].title` | The headline or title of the publication, speech, or press release. |
| `items[].summary` | A brief textual excerpt or summary of the item, or null if unavailable. |
| `items[].published_at` | The publication date and time formatted as an RFC 2822 timestamp string in GMT. |
| `items[].url` | The canonical web URL to the full publication on the Deutsche Bundesbank website. |

### Notes

- Requests take optional parameters: 'feed' defaults to 'latest', 'limit' defaults to 10, and 'query' applies a case-insensitive keyword search across item titles and summaries.
- The 'summary' field may return null for certain item types like speeches if no summary text is provided in the source feed.
- For quantitative financial and macroeconomic data series referenced in these publications, use [bundesbank-de/get-series](get-series.md).
- Data comes from Deutsche Bundesbank Statistics & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bundesbank-de/list-publications.json`](../../../catalog/models/bundesbank-de/list-publications.json) · Store page: https://www.sandbase.ai/model/bundesbank-de/list-publications
